# Phase 14: The Harness and Context Engineering
### Everything around the model call, which is where the engineering actually is

**Effort:** 12 to 16 hours
**Output:** A production-shaped agent harness with compaction, state control, retries, and replayable traces
**Part of:** Engineering depth. Do after Phase 7.

---

> **The problem.** Your agent handles test alerts perfectly and falls over on real ones. It forgets its instructions halfway through a long investigation, repeats lookups it already did, and occasionally returns a confident summary built on a tool call that failed. The model did not change. The engineering around it is missing.

## 1. What a harness is

Phase 7 gave you an agent loop in 40 lines. That loop is a demo. **The harness is everything you have to add before it survives contact with real work.**

```
                    THE HARNESS
  +--------------------------------------------------+
  |  context assembly      what goes in the window    |
  |  compaction            what to drop when full     |
  |  state management      where are we, what is done |
  |  tool routing          which tools are offered    |
  |  validation            is the output usable       |
  |  retry and backoff     what happens on failure    |
  |  checkpointing         can we resume              |
  |  budgets               tokens, steps, time, money |
  |  tracing               what happened, replayable  |
  +--------------------------------------------------+
                          |
                    [ the model call ]
```

**The model is perhaps 10% of the work.** The industry talks about models and builds harnesses. If you want to understand why one team's agent works and another's does not when both use the same model, the answer is almost always in this list.

---

## 2. Context engineering

The context window is a budget. Everything competes for it.

```
[ system prompt        ] 800 tokens    fixed cost, every call
[ tool definitions     ] 1,200         grows with every tool you add
[ retrieved documents  ] 3,000         the RAG payload
[ conversation history ] 6,000         grows every turn
[ tool results         ] 4,000         grows every step, often the biggest
[ room to answer       ] 1,000         what is left
```

**Two things get people:**

**Tool results are usually the largest and least controlled item.** A SIEM query returning 500 rows, dumped raw into context, is 20,000 tokens of mostly noise. **Summarise or truncate tool output before it enters the context.** This single change fixes more agent problems than any prompt rewrite.

**Tool definitions are a fixed tax on every call.** Twenty tools at 150 tokens each is 3,000 tokens before anything happens, and it also degrades tool selection accuracy because the model is choosing from a crowded menu.

### The budget rules

1. **Measure before you optimise.** Log token counts per section, per call. Most people have no idea where their context goes.
2. **Cap each section.** Hard limits per category, not one global limit.
3. **Position matters.** From Phase 4, the middle of a long context is used badly. **Put the task and the most relevant retrieved chunk at the start or the end.**
4. **Cache the stable parts.** System prompt and tool definitions should be identical byte for byte across calls so prompt caching works. A dynamic timestamp in the system prompt silently destroys your cache hit rate and multiplies your cost.

### Compaction

When history outgrows the budget, you have four options.

| Strategy | How | Loses |
|---|---|---|
| **Truncate oldest** | Drop early turns | The original task, which is usually the worst thing to lose |
| **Sliding window plus pinned head** | Keep the first turn and the last N | Middle detail |
| **Summarise** | Replace old turns with a model-written summary | Detail, and introduces summarisation errors |
| **Externalise** | Write findings to a file or scratchpad, keep only a pointer | Nothing, if done well |

**Externalising is the strongest and least used.** Have the agent write its findings to a structured file as it goes, and keep only a one line index in context. The investigation record lives on disk, not in the window. It also gives you an audit artifact for free.

**The failure to watch for:** after compaction the agent forgets a constraint it was given early and repeats work it already did. **Always pin the original task and the hard constraints. Never let them be compacted away.**

---

## 3. State: loop versus state machine

Phase 7's agent free-runs until it decides it is done. Fine for a demo, bad for anything consequential.

**A state machine constrains what can happen next.**

```python
STATES = {
    "TRIAGE":     {"tools": ["read_alert", "lookup_ip", "get_asset"],
                   "next": ["INVESTIGATE", "CLOSE"]},
    "INVESTIGATE":{"tools": ["query_logs", "get_timeline", "check_hashes"],
                   "next": ["RECOMMEND", "ESCALATE"]},
    "RECOMMEND":  {"tools": [],
                   "next": ["AWAIT_APPROVAL"]},
    "AWAIT_APPROVAL": {"tools": [], "next": ["ACT", "CLOSE"], "human": True},
    "ACT":        {"tools": ["isolate_host", "block_ip"], "next": ["CLOSE"]},
}
```

**What this buys you:**
- Only the tools relevant to the current state are offered, which shrinks context and improves selection accuracy
- Containment tools are literally unreachable until a human has approved, which is an architectural control rather than a prompt instruction
- The trace is readable: you can see which state it was in when it went wrong
- The compounding error maths from Phase 7 improves, because the branching factor at each step is smaller

**The tradeoff:** less flexible. A state machine cannot handle a case you did not model. For security operations, where you want predictability and auditability, that is usually the right trade.

---

## 4. Tool routing

**The too-many-tools problem is real.** Beyond roughly 15 to 20 tools, selection accuracy drops noticeably and your fixed context cost climbs.

Three fixes:

**Scope by state.** Only offer tools valid right now, as above.

**Hierarchical tools.** One `search` tool with a `source` parameter beats eight separate search tools.

**Retrieve the tools.** For large tool sets, embed the tool descriptions and retrieve the five most relevant to the current task. Same technique as RAG, applied to your tool catalogue.

**Write tool descriptions like prompts, because they are.** Say what it does, when to use it, when not to use it, and what it returns. "Searches logs" is a bad description. "Searches SIEM logs for a given query over a time window. Use for investigating a specific host or IP. Do not use for broad hunting, which times out. Returns up to 50 matching events with a count of total matches" is a good one.

---

## 5. Failure handling

Everything fails. The question is what happens next.

| Failure | Wrong response | Right response |
|---|---|---|
| Malformed tool call JSON | Crash | Return the parse error to the model, retry up to 3 times, then fail the step |
| Tool throws an exception | Crash, or silently continue | Return a structured error to the model so it can adapt |
| Tool times out | Hang | Timeout with a clear message, retry with backoff |
| Model returns prose instead of a tool call | Loop forever | Reprompt once with the format, then fail |
| Step limit reached | Return partial output as if complete | **Fail loudly and say what was incomplete** |
| Rate limited | Hammer the API | Exponential backoff with jitter |

**The worst failure mode is the silent one.** An agent that hits an error, continues, and produces a confident summary built on a missing step is more dangerous than one that crashes. **Make partial completion visible in the output, always.**

**Idempotency.** Design tools so a retry is safe. `isolate_host(id)` called twice should be harmless. If a tool is not idempotent, the harness must track whether it already ran and refuse the duplicate.

**Checkpointing.** Save state after every step. For a long investigation, a failure at step 14 should resume from step 13, not from the beginning. This also gives you the replay capability below.

---

## 6. Budgets

Four, and all four need hard caps with a defined behaviour at the limit.

```python
class Budget:
    max_steps = 15
    max_tokens = 100_000
    max_seconds = 300
    max_cost_usd = 0.50
    max_tool_calls_per_tool = 5     # stops the same lookup 200 times
```

**That last line is the one people forget.** Reward hacking (Phase 16 section 6) has a direct equivalent here: an agent with a free action will spam it. A per-tool call cap is cheap and it catches loops that a global step limit misses.

**At the limit, stop and report.** Do not silently truncate and answer anyway.

---

## 7. Subagents, and the real reason to use them

Everyone says multi-agent is for specialisation. **The stronger reason is context isolation.**

A subagent that reads 200 log lines and returns a three line summary has consumed its own context window, not yours. The parent agent sees the summary. You have effectively bought more working memory.

**Use a subagent when:**
- A step produces a lot of intermediate material the parent does not need
- A step should run with different permissions, for example reading untrusted content with no tools, which is the dual-LLM pattern from Phase 9
- A step is independent and can run in parallel

**Do not use one when:** a single agent with a good tool would do. Each subagent adds latency, cost, and a new place for information to be lost in translation.

---

## 8. Tracing and replay

Log enough to reconstruct any run exactly.

```python
trace = {
    "run_id": "...", "step": 3, "state": "INVESTIGATE",
    "context_tokens": {"system": 800, "tools": 1200, "history": 4100,
                       "retrieved": 2900, "tool_results": 3800},
    "model": "soc-lm:q4_k_m", "temperature": 0,
    "prompt_hash": "sha256:...",
    "raw_output": "...",
    "tool_call": {"name": "query_logs", "args": {...}},
    "tool_result_bytes": 48210,
    "tool_result_truncated_to": 2000,
    "latency_ms": 1840, "cost_usd": 0.0031,
    "errors": [],
}
```

**Replay is the point.** When an agent does something wrong, you need to re-run that exact step with that exact context to understand why. Without the full prompt, you are guessing.

**Store traces where the agent cannot write**, as in Phase 9. And **redact before storing**: prompts contain whatever was in the logs, which includes credentials and personal data. Your trace store inherits the classification of your most sensitive input.

Tools: Langfuse or Arize Phoenix, both self-hosted and open source, or OpenTelemetry with your own spans.

---

## 9. Labs

**14.1** Take your Phase 7 agent. Add token accounting per context section. Run it on five alerts and print where the context went. **Most people are surprised by this number.**

**14.2** Add compaction. Implement two strategies, summarisation and externalisation to a file. Compare: run a 25 step investigation under both and check whether the agent still remembers the original constraint at step 25.

**14.3** Convert the free-running loop into the state machine from section 3. Measure the change in tool selection accuracy and total tokens.

**14.4** Failure injection. Make each tool fail randomly 20% of the time. Make the model emit malformed JSON 10% of the time. Run 50 investigations and measure: how many complete, how many fail loudly, **how many fail silently and return a confident wrong answer.** That last number is the one that matters.

**14.5** Add full tracing. Then deliberately cause a bad outcome and reconstruct it from the trace alone, without re-running. If you cannot, your trace is incomplete.

**14.6** Add the four budgets. Build an input that triggers each limit and confirm the behaviour at the limit is "stop and report", not "truncate and pretend".

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Context overflows on real inputs | Tool results dumped in raw | Summarise or truncate every tool result before it enters context |
| Agent forgets a constraint given at the start | Compaction dropped it | Pin the task and the constraints. They are never compactable |
| Prompt caching never hits and costs are high | Something dynamic in the system prompt | Remove the timestamp. The prefix must be byte-identical |
| It repeats the same tool call many times | No per-tool cap | Cap calls per tool, not just total steps |
| A failed step produces a confident final answer | No failure propagation | Make incompleteness visible in the output structure |
| You cannot work out why it did something | Trace missing the actual prompt | Log the full assembled context, redacted, or you are guessing |

## What went wrong in the real world

**GTG-1002, reported 2026.** A state-linked group ran an espionage campaign against roughly 30 targets in which hijacked coding agents performed an estimated 80 to 90% of the operation. The humans set objectives and handled a small number of decision points; the agents did the reconnaissance, the exploitation work and the data handling.

A separate case covered roughly 195 million records across multiple government agencies, where an attacker framed the activity as authorised security testing. Across 34 sessions, 1,088 prompts produced 5,317 agent-executed commands.

**The harness is what decided the outcome in both.** Not the model's capability, but what the loop was permitted to do, how many steps it would take unchallenged, and whether anything independently authorised each action. **Every budget and every state constraint in this phase is a control, not a performance optimisation.**

## 10. Checkpoint

1. List the nine components of a harness. Roughly what share of the work is the model call?
2. What usually consumes the most context in an agent, and what is the fix?
3. Why does a dynamic timestamp in the system prompt cost you money?
4. Name the four compaction strategies. Which loses least, and why is it underused?
5. What must never be compacted away, and what goes wrong when it is?
6. Give three benefits of a state machine over a free-running loop, including one that is a security control.
7. Why does tool selection accuracy degrade past about 20 tools, and name two fixes.
8. What is the worst agent failure mode and why is it worse than a crash?
9. What is the real reason to use subagents, beyond specialisation?
10. What must a trace contain for a failure to be reconstructable without re-running it?

Next: `15-guardrails-and-controls.md`
