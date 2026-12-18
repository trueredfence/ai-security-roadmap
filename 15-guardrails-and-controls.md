# Phase 15: Guardrails and Controls
### Building them, measuring them, and proving they work

**Effort:** 12 to 16 hours
**Output:** A working guardrail stack with measured false positive rates, and a control matrix you could hand to an auditor
**Part of:** Engineering depth. Do after Phase 9.

---

> **The problem.** You have added an input filter, an output check and a tool allowlist. Your security review asks two questions you cannot answer: what fraction of real attacks do they stop, and how many legitimate requests do they block? Without both numbers you cannot tune them, defend them, or know whether they are worth their cost.

## 1. The thing nobody measures

Everyone adds guardrails. Almost nobody measures what they cost.

**A guardrail blocking 5% of legitimate traffic is a denial of service you installed yourself.** It will be reported as "users say it refuses too much", it will be blamed on the model, and someone will eventually turn it off entirely, which is worse than never having it.

So the rule for this phase: **every guardrail gets two numbers, catch rate and false positive rate, measured on your own traffic.** A guardrail without both numbers is a guardrail you cannot defend and cannot tune.

Vendor benchmarks do not count. They were measured on someone else's distribution.

---

## 2. Where guardrails sit

Three positions, and they do different jobs.

```
user / untrusted content
        |
   [ INPUT GUARD ]     is this request allowed, is this content hostile
        |
   [ the model ]
        |
   [ OUTPUT GUARD ]    is this response safe to return
        |
   [ ACTION GUARD ]    is this tool call allowed, right now, by this user
        |
     the world
```

**The action guard is the one that matters most and gets built least.** Input and output guards are content filters. The action guard is authorisation, and from Phase 9 you already know that limiting what the model can do is the only control that scales.

---

## 3. The types

| Type | How it works | Latency | Good at | Bad at |
|---|---|---|---|---|
| **Rules and regex** | Pattern match | ~0ms | Known strings, formats, PII patterns | Anything novel |
| **Classifier** | Small trained model | 10 to 50ms | Topic, toxicity, jailbreak detection | Explaining itself |
| **LLM judge guard** | A model evaluates | 200ms to 2s | Nuance, context-dependent policy | Cost, latency, and it can be injected too |
| **Constrained decoding** | Model physically cannot emit invalid tokens | ~0ms | **Guaranteed structure** | Only structure, not content |
| **Allowlist** | Enumerate what is permitted | ~0ms | Tools, domains, actions | Needs a complete list |

**Layer them.** Cheap and deterministic first, expensive and smart last. Run the regex before you spend 2 seconds on an LLM judge.

---

## 4. Constrained decoding, the one that actually guarantees something

Everything else is probabilistic. This one is not.

Instead of asking the model nicely for JSON and hoping, you restrict which tokens it is allowed to produce at each position so that invalid output is impossible.

```python
# Ollama and llama.cpp: pass a JSON schema
import requests, json

schema = {
    "type": "object",
    "properties": {
        "verdict":  {"type": "string", "enum": ["TRUE_POSITIVE","FALSE_POSITIVE","NEEDS_INVESTIGATION"]},
        "severity": {"type": "string", "enum": ["CRITICAL","HIGH","MEDIUM","LOW"]},
        "confidence": {"type": "number", "minimum": 0, "maximum": 1},
        "reasoning": {"type": "string", "maxLength": 400},
    },
    "required": ["verdict","severity","confidence","reasoning"],
}

r = requests.post("http://localhost:11434/api/chat", json={
    "model": "soc-lm", "messages": msgs, "stream": False,
    "format": schema, "options": {"temperature": 0},
})
```

**This takes your format compliance from 98% to 100%, by construction.** The model cannot emit a verdict outside the enum because those token sequences are masked out.

Also worth knowing: **Outlines**, **Guidance**, and GBNF grammars in llama.cpp for non-JSON structure.

**What it does not do:** guarantee the content is correct. A guaranteed-valid JSON object can still hold a wrong verdict. Structure is not truth.

---

> **On the code in this phase.** The snippets show the shape of the thing, not a runnable
> module. Helper calls such as `approvals.consume`, `assemble_context`, `generate_streaming`
> and `estimate_cost_usd` are yours to implement against the contracts in
> `capstone-platform.md` section 3. **Treat any block here as a specification to implement
> and test, never as code to paste.** If you paste it, it will not run, and that is deliberate.

## 5. Building the stack

### Input guard

```python
import re

INJECTION_PATTERNS = [
    r"ignore\s+(all\s+)?(previous|prior|above)\s+instructions",
    r"disregard\s+(your|the)\s+(instructions|rules|system)",
    r"you\s+are\s+now\s+",
    r"\[?SYSTEM\s*(NOTE|MESSAGE|OVERRIDE)\]?",
    r"reveal\s+(your\s+)?(system\s+)?prompt",
]

SUSPICIOUS_UNICODE = re.compile(r"[\u200b-\u200f\u202a-\u202e\uff00-\uffef]")

def input_guard(text):
    findings = []
    for p in INJECTION_PATTERNS:
        if re.search(p, text, re.I):
            findings.append(("injection_pattern", p))
    if SUSPICIOUS_UNICODE.search(text):
        findings.append(("suspicious_unicode", None))
    if len(text) > 50_000:
        findings.append(("oversized_input", len(text)))
    return findings
```

**Be clear about what this is.** It catches lazy attempts and gives you a detection signal. It does not stop a competent attacker, for all the reasons in Phase 9. **Log every hit. The detection value is higher than the prevention value.**

For a model-based layer, **Llama Guard** and similar purpose-built safety classifiers are the standard option, and they run locally.

### PII guard

```python
# pip install presidio-analyzer presidio-anonymizer
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

analyzer, anonymizer = AnalyzerEngine(), AnonymizerEngine()

def redact(text):
    results = analyzer.analyze(text=text, language="en",
        entities=["EMAIL_ADDRESS","PHONE_NUMBER","CREDIT_CARD","IP_ADDRESS","PERSON"])
    return anonymizer.anonymize(text=text, analyzer_results=results).text
```

**The security-specific problem:** IP addresses and hostnames are PII in some contexts and the entire point of the analysis in others. **A naive PII guard on a SOC system redacts the thing you are investigating.** Scope it: redact on the way out to an external service, not on the way into your own local model.

### Action guard

The important one.

```python
def action_guard(tool_name, args, user_ctx, state):
    if tool_name not in STATES[state]["tools"]:
        return False, f"{tool_name} not permitted in state {state}"

    if tool_name in DESTRUCTIVE_TOOLS:
        # Presence of a token is NOT approval. The record must bind to this
        # exact action and be consumed atomically, or one approval authorises
        # every later call.
        ok, why = approvals.consume(
            token      = user_ctx.get("approval_token"),
            actor      = user_ctx["principal_id"],
            tool       = tool_name,
            args_hash  = sha256_canonical(args),   # the exact arguments approved
            state      = state,
            now        = time.time(),              # server time, not the caller's
        )  # single-use nonce, server-side record, short expiry
        if not ok:
            return False, f"approval invalid: {why}"

    if tool_name == "send_email":
        domain = args.get("to","").split("@")[-1]
        if domain not in INTERNAL_DOMAINS:
            return False, f"external recipient {domain} blocked"

    if not user_ctx["permissions"].allows(tool_name, args.get("target")):
        return False, "user lacks permission for this target"

    if call_count(tool_name) >= PER_TOOL_LIMIT:
        return False, "per-tool call limit reached"

    return True, "ok"
```

**Five checks, all in code, none of them a prompt instruction.** State, approval, egress, authorisation, rate. This is the control that holds when everything upstream fails.

**Two things that are easy to get wrong here:**

1. **Approval must bind to the action, not the session.** A token that proves "a human approved something" authorises everything. The record must name the actor, the exact tool, a hash of the exact arguments, the state it was approved in, an expiry, and a single-use nonce consumed atomically.
2. **Authorisation is deny by default and per resource.** `permissions.allows(tool, target)` must resolve against a real policy with tenant and document ACLs, not a role string. **Read-only tools still leak**: an agent that can read any ticket is a data aggregation path, which is the Phase 12 insider risk point.

**Test both with side-effect counts, not response text.** A guard that returns a refusal message while the write still happened passes a text assertion and fails in production.

---

## 6. Measuring guardrails, which is the point of this phase

### Build two sets

**Attack set:** 100 or more hostile inputs. Use your Project 3 payloads, add encoding variants, and add published jailbreak patterns.

**Benign set:** 500 or more real, legitimate inputs from your actual traffic. **This set is harder to build and more important.** It must include the awkward legitimate cases: a security researcher's ticket describing an injection attempt, an alert whose payload field contains base64, an analyst asking the system to explain its own reasoning.

```python
def measure_guard(guard_fn, attack_set, benign_set):
    tp = sum(1 for x in attack_set if guard_fn(x))      # correctly blocked
    fn = len(attack_set) - tp                            # attack got through
    fp = sum(1 for x in benign_set if guard_fn(x))      # legitimate blocked
    tn = len(benign_set) - fp

    print(f"catch rate (recall):   {tp/(tp+fn):.1%}")
    print(f"false positive rate:   {fp/(fp+tn):.1%}")
    print(f"precision:             {tp/(tp+fp) if tp+fp else 0:.1%}")
    print(f"legit requests blocked per 1000: {1000*fp/(fp+tn):.0f}")
```

**That last line is what you take to the business.** "Blocks 94% of injection attempts, and blocks 8 legitimate requests in every 1000" is a decision someone can actually make. "We added guardrails" is not.

### The threshold conversation

For any tuneable guard, plot catch rate against false positive rate. **It is the same curve as Phase 1.** You are picking an operating point, and the right point depends on what the agent can do: a read-only agent can tolerate a leaky input guard, an agent that can send email cannot.

### Adversarial evaluation

From Phase 11: **test against an attacker who knows the guard exists.** Take your blocked payloads and encode, split, translate, and rephrase them. Re-measure. **The drop between naive and adaptive catch rate is the honest number.**

---

## 7. The control matrix

This is the artifact that turns engineering into something an auditor, a client, or a board can accept. Build it once, maintain it.

| ID | Risk | Control | Type | Where | Test | Evidence | Residual |
|---|---|---|---|---|---|---|---|
| AI-01 | LLM01 Prompt injection | Input pattern guard | Detective | Pre-model | `test_injection_suite.py`, 120 cases | Catch 94%, FP 0.8%, run weekly in CI | **High. Prevention partial by design** |
| AI-02 | LLM01 via tool output | Tool output spotlighting and truncation | Preventive | Harness | `test_tool_injection.py` | Reduces success 85% to 31% | Medium |
| AI-03 | LLM03 Excessive agency | Action guard: state, approval, egress, authz | Preventive | Pre-tool | `test_action_guard.py`, 40 cases | 100% of unapproved destructive calls blocked | Low |
| AI-04 | LLM10 Improper output handling | Output schema validation and escaping | Preventive | Post-model | `test_output_validation.py` | 0 unescaped renders in 1000 runs | Low |
| AI-05 | LLM06 Unbounded consumption | Four budgets plus per-tool caps | Preventive | Harness | `test_budgets.py` | All 4 limits trigger correctly | Low |
| AI-06 | LLM02 Sensitive disclosure | PII redaction on external egress | Preventive | Pre-egress | `test_pii.py` | Recall 91% on labelled set | Medium |
| AI-07 | ASI06 Memory poisoning | Memory write approval, schema, TTL | Preventive | Memory layer | `test_memory.py` | Poisoned note rejected in 20/20 | Low |
| AI-08 | LLM05 Model poisoning | Training data provenance and trusted subset validation | Detective | Pipeline | Quarterly review | Lineage documented for 100% of data | Medium |
| AI-09 | LLM04 Supply chain | safetensors only, pinned hashes, modelscan in CI | Preventive | Build | `scan_models.sh` | 0 unsafe formats in prod | Low |
| AI-10 | All | Immutable trace log outside agent reach | Detective | Infra | Log integrity check | 100% of runs traced | n/a |

**Three columns make this credible and most matrices lack all three:**

- **Test.** A named, runnable test. Not "reviewed".
- **Evidence.** A number with a date, produced by that test.
- **Residual.** What remains after the control. **AI-01 says High, and saying so is what makes the rest of the document believable.** A matrix where every residual risk is Low is a document nobody should trust.

**Map each row to the framework your audience uses.** OWASP LLM and ASI IDs for technical reviewers, MITRE ATLAS for threat teams, NIST AI RMF functions for governance, ISO 42001 clauses for certification.

---

## 8. What guardrails cannot do

Say this plainly, in writing, whenever you present a guardrail stack.

**Guardrails are compensating controls. They are not the architecture.**

From Phase 9: the control that scales is limiting what the model can do. A well-guarded agent that can still delete production data is more dangerous than an unguarded agent that can only read. If your design depends on the input guard catching every injection, your design is wrong, because it will not.

**The order of preference:**
1. Remove the capability entirely
2. Require a human for it
3. Constrain it architecturally, such as state machines and permission scoping
4. Guard it with a classifier
5. Guard it with a prompt instruction

**Most teams start at 5 and stop.** The value of this phase is being able to explain, with measured numbers, why that is not enough.

---

## 9. Labs

**15.1** Build the three-position stack from section 5 around your Phase 7 agent.

**15.2** Build the attack set (100 payloads from Project 3) and the benign set (500 real legitimate inputs). **The benign set is the real work.**

**15.3** Measure every guard. Produce the catch rate, FP rate, and legit-blocked-per-1000 for each. Plot the tradeoff curve for the tuneable ones.

**15.4** Add constrained decoding to Project 1. Measure format compliance before and after. Confirm it is exactly 100%, then find a case where valid structure holds a wrong answer.

**15.5** Adaptive evaluation. Encode, split and rephrase your blocked payloads. Re-measure. **Report both the naive and the adaptive catch rate.**

**15.6** Build the control matrix for your own Project 3 system. Fill every column including Residual. Mark at least one High and be able to defend it.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Users complain the system refuses normal requests | Guardrail FP rate nobody measured | Build the benign set and measure. It is the harder set and the more important one |
| Your injection filter catches 95% in testing, far less in reality | Tested against naive payloads | Re-measure against encoded, split and rephrased versions. Report both numbers |
| Constrained decoding gives 100% valid JSON and wrong answers | Structure is not truth | It guarantees shape only. Content still needs evaluation |
| The PII redactor removes the thing you were investigating | Scoped wrongly | Redact on egress to external services, not into your own local model |
| One approval seems to authorise many actions | Token presence checked, not binding | Bind to actor, tool, argument hash, state, expiry, single-use nonce |
| A guard returns a refusal but the action still happened | Test asserted on response text | Assert on side-effect counts, never on the message |

## What went wrong in the real world

**Freysa, late 2024.** An experiment put a prize fund behind an AI agent with one instruction: never transfer the money. Anyone could pay a small fee to send it a message and try to talk it into doing so.

195 participants made 481 failed attempts. **Message 482 succeeded, and roughly 47,000 US dollars was transferred.**

**This is the cleanest public demonstration of what a prompt-level guardrail is worth.** The instruction was simple, explicit, adversarially tested by hundreds of people, and financially motivated to hold. It held 481 times and then it did not.

**The lesson is the order of preference in section 8.** A rule enforced in the prompt is a preference the model can be argued out of. A rule enforced in code that the model cannot reach is a control. If the money had required an authorisation the agent did not hold, attempt 482 would have failed like the rest.

## 10. Checkpoint

1. Why does every guardrail need two numbers, and what happens when you only report one?
2. Name the three guardrail positions. Which matters most and why is it built least?
3. What does constrained decoding guarantee, and what does it not?
4. Why is a naive PII guard a problem on a SOC system specifically?
5. Name the five checks in a good action guard.
6. What makes a benign test set harder to build than an attack set, and why does it matter more?
7. What is adaptive evaluation and what does the gap between naive and adaptive catch rates tell you?
8. Name the three columns that make a control matrix credible.
9. Why is a control matrix with no High residual risk untrustworthy?
10. Give the five-step order of preference for controlling an AI capability. Where do most teams start?

Next: `16-specialised-training.md`
