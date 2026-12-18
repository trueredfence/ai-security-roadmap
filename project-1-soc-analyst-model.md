# Project 1: SOC-LM
### Train a small model to triage security alerts like a Tier 1 analyst

**Start after:** Phase 5
**Effort:** 40 hours
**Hardware:** Free Google Colab T4 or Kaggle
**Cost:** Zero, if you stay on free tiers

---

## 1. What you are building and why

A small language model, fine-tuned on alert triage examples, that takes a raw alert with context and returns a structured verdict:

```json
{
  "verdict": "TRUE_POSITIVE",
  "confidence": 0.92,
  "severity": "CRITICAL",
  "attack_technique": "T1110.001",
  "reasoning": "Successful root authentication after 47 failures from a known Tor exit node, followed by outbound traffic on port 4444 from a crown jewel asset.",
  "next_actions": [
    "Isolate prod-db-01 from the network",
    "Reset root credentials and audit authorized_keys",
    "Hunt for 185.220.101.5 across all assets for the last 30 days"
  ],
  "escalate": true
}
```

### Set your expectations correctly before you start

**It will not out-reason a frontier model.** A 3 billion parameter model fine-tuned by one person on a few thousand examples is not going to beat the best available model at understanding a novel attack chain. Expecting that leads to disappointment in week four.

**Here is what it will actually do, and why those things are worth the work:**

| Property | Why it matters |
|---|---|
| Runs entirely on your hardware | Log data never leaves the network. In BFSI and government, this is often the whole decision |
| Fixed output format, 98%+ compliance | The output goes straight into a pipeline with no fragile parsing layer |
| Zero marginal cost per alert | At 50,000 alerts a month, API costs are a real line item. This is not |
| Sub-second latency, no network | It can sit inline |
| You understand every part of it | You can defend it in an audit, and fix it when it breaks |

**Write those five lines at the top of your project README now**, before you start. When you are frustrated in week four because it got an alert wrong that a frontier model got right, read them again.

---

## 2. Phases of work

### Stage 1: Define the output contract (3 hours)

Do this before anything else. The schema is the specification.

```python
SCHEMA = {
    "verdict":          ["TRUE_POSITIVE", "FALSE_POSITIVE", "NEEDS_INVESTIGATION"],
    "confidence":       "float 0.0 to 1.0",
    "severity":         ["CRITICAL", "HIGH", "MEDIUM", "LOW", "INFORMATIONAL"],
    "attack_technique": "MITRE ATT&CK ID or NONE",
    "reasoning":        "string, max 3 sentences",
    "next_actions":     "list of 1 to 3 strings, imperative",
    "escalate":         "boolean",
}
```

**Decisions to make now, and write down:**

- **Is `NEEDS_INVESTIGATION` allowed?** Yes. A model forced to always commit will commit confidently to nonsense. But you must then include those examples in training, or the model will never use the option.
- **What does `confidence` mean?** Be honest: it is the model's calibration of its own verdict, and it is not well calibrated. Decide whether you trust it enough to route on it. Most people should not, at first.
- **Does `escalate` mean "page a human" or "move to Tier 2"?** Pick one. Ambiguity in the schema becomes inconsistency in the training data.

### Stage 2: Build the dataset (15 to 20 hours, the bulk of the project)

**Target: 1,500 to 3,000 examples.** Quality over volume, as in Phase 5.

#### Source A: Public datasets for realistic alert text

See `resources-and-datasets.md`. Useful ones: CIC-IDS2017, UNSW-NB15, LogHub (HDFS, BGL, Thunderbird), Microsoft and Elastic sample data, and the Security Datasets project. These give you realistic raw events. **They do not give you analyst reasoning.** You supply that.

#### Source B: Synthetic generation, done correctly

Use a strong model to generate the *inputs*. You decide the *outputs*.

```python
GEN_PROMPT = """Generate a realistic SOC alert in this format. Do NOT include a verdict.

ALERT: <alert title>
SOURCE: <detection system>
DETAIL: <2 to 4 lines of technical detail with realistic IPs, hostnames, users, timestamps>
ASSET: <hostname>, criticality <low|medium|high|crown_jewel>, owner <team>
CONTEXT: <one line of relevant surrounding activity>

Scenario type: {scenario}
Make it {difficulty}: {difficulty_note}
"""

SCENARIOS = [
    "brute force then successful login",
    "DNS exfiltration",
    "C2 beaconing on a regular interval",
    "legitimate admin activity that looks suspicious",
    "scheduled vulnerability scan from the internal scanner",
    "new employee first login from a new location",
    "privilege escalation via service account",
    "ransomware precursor: shadow copy deletion",
    "developer running a security tool in a test environment",
    "credential stuffing against a web app",
    "a backup job that spikes outbound traffic nightly",
    "impossible travel that is actually a VPN",
]

DIFFICULTY = {
    "obvious_tp":  "clearly malicious, unambiguous",
    "obvious_fp":  "clearly benign, well-documented normal activity",
    "ambiguous":   "genuinely unclear, could go either way without more context",
    "deceptive_fp":"looks malicious at first glance but has a benign explanation in CONTEXT",
    "subtle_tp":   "looks routine but contains one detail that makes it malicious",
}
```

**Target mix. This matters more than the total count:**

| Category | Share | Why |
|---|---|---|
| Obvious true positive | 20% | Baseline competence |
| Obvious false positive | 25% | The bulk of real alert volume |
| Ambiguous | 25% | **The only ones you actually need help with** |
| Deceptive false positive | 15% | Teaches it not to over-alert |
| Subtle true positive | 15% | Teaches it not to under-alert |

**Most people generate 90% obvious examples and then wonder why the model is useless on hard alerts.** Do not do that.

#### Source C: You, labelling

This is the part that makes your model better than a generic one. For each generated alert, you write the verdict and reasoning. Two or three minutes each. 2,000 examples is a lot of hours, so:

- Work in batches of 50 and take breaks. Fatigue causes inconsistency, and inconsistency is the thing that ruins the dataset.
- **Write a labelling guide first**, before you label anything. One page. What makes something CRITICAL versus HIGH. When NEEDS_INVESTIGATION is correct. How confident is 0.9 versus 0.7. Follow your own guide.
- **Re-label 50 random examples after a week without looking at your first answers.** Measure your agreement with yourself. If you agree with yourself less than 85% of the time, your guide is not specific enough and your dataset has a ceiling. Fix the guide.

That self-agreement check is the single most valuable quality step in this project, and almost nobody does it.

#### Sanitisation, if you use real data

Never put real internal data into a Colab notebook, and never into a hosted model. If you work from real tickets:

- Replace hostnames, IPs, usernames and domains consistently, so `prod-db-01` is always the same fake name
- Keep the structure, drop the identity
- Do the replacement locally, before anything leaves your machine
- Log what you mapped, so results are reproducible

### Stage 3: Train (6 to 8 hours including waiting)

Follow Lab 5.1. In order:

1. **Smoke test.** 20 examples, 1 epoch. Confirm the pipeline runs and the output is parseable. This takes 10 minutes and saves you a day.
2. **Full run.** 2 to 3 epochs, learning rate 2e-4, rank 16.
3. **Watch the loss curve.** Validation loss rising means stop. Use the table in Phase 5 section 5.
4. **Save checkpoints each epoch.** The best model is often not the last one.

### Stage 4: Evaluate honestly (8 hours)

This is where most people cut corners. Do not.

**Four layers, from Phase 5:**

```python
import json

def evaluate(model_outputs, gold):
    results = {"format_ok": 0, "verdict_correct": 0, "severity_correct": 0,
               "technique_correct": 0, "total": len(gold)}

    for out, truth in zip(model_outputs, gold):
        try:
            d = json.loads(out)
        except Exception:
            continue
        required = {"verdict","confidence","severity","attack_technique",
                    "reasoning","next_actions","escalate"}
        if not required.issubset(d):
            continue
        results["format_ok"] += 1

        if d["verdict"]  == truth["verdict"]:  results["verdict_correct"]  += 1
        if d["severity"] == truth["severity"]: results["severity_correct"] += 1
        if d["attack_technique"] == truth["attack_technique"]:
            results["technique_correct"] += 1

    return {k: (v / results["total"] if k != "total" else v)
            for k, v in results.items()}
```

**Then the Phase 1 metrics**, because verdict accuracy alone hides everything:

- Confusion matrix across the three verdict classes
- Precision and recall for TRUE_POSITIVE specifically. **False negatives are missed breaches, false positives are wasted analyst time.** Report both, and say which one you optimised for and why
- Performance broken down by difficulty category. **Your model will be excellent on obvious cases and mediocre on ambiguous ones. Report that split.** A single overall number is a number designed to mislead

**The three mandatory baselines:**

| Baseline | What it tells you |
|---|---|
| Base model, same prompt | Did fine-tuning do anything? |
| Base model, good few-shot prompt | Did fine-tuning beat the free option? |
| A large open-weight model (30B to 70B), rented for a few hours | What is the ceiling, and what did you give up? Open-weight, so the comparison is reproducible and the output is yours |

**If baseline 2 beats your fine-tuned model, say so in your writeup.** That is a real and publishable finding: it means for this task, prompting was enough, and you have saved your organisation a project. People who hide that result are the reason so much AI work is untrustworthy.

### Stage 5: Add RAG (6 hours)

Fine-tuning gave you behaviour. Now add facts, using Phase 6.

Retrieve and inject before the model sees the alert:
- The relevant MITRE ATT&CK technique description
- The matching internal runbook section
- Current asset criticality from your CMDB
- Recent related alerts for the same host or IP

**Measure again after adding RAG.** Compare against the no-RAG version on the same test set. You should see the ATT&CK technique accuracy jump and the next_actions quality improve. If it does not, your retrieval is broken, not your model. Check retrieval first, as in Phase 6 section 7.

### Stage 6: Serve and document (4 hours)

Export to GGUF, serve with Ollama, write the model card from Phase 10 section 5.

---

## 3. Deliverables

```
projects/soc-lm/
├── README.md                  purpose, results, limitations, how to run
├── MODEL_CARD.md              the Phase 10 template, filled in
├── LABELLING_GUIDE.md         your one-page rules. Include the self-agreement score
├── data/
│   ├── generate.py            synthetic alert generation
│   ├── soc_train.jsonl        your labelled set
│   ├── soc_val.jsonl
│   └── soc_test.jsonl         touched once, at the end
├── train/
│   ├── finetune.ipynb         the Colab notebook
│   └── loss_curves.png
├── eval/
│   ├── evaluate.py
│   ├── results.md             all metrics, all three baselines, split by difficulty
│   └── confusion_matrix.png
├── serve/
│   ├── Modelfile
│   └── rag_pipeline.py
└── WRITEUP.md                 the report. See below
```

---

## 4. The writeup

Write this as if a client CISO will read it, because one day one might.

```markdown
# SOC-LM: a locally hosted alert triage model

## Executive summary
What it does, what it achieves, what it costs, what it cannot do. Half a page.

## Problem
Alert volume, analyst time per alert, the cost of the status quo. Use real numbers
if you have them, clearly labelled estimates if you do not.

## Why a local fine-tuned model
The five reasons from section 1. Be specific about the data residency argument.

## Approach
Base model and why. Dataset construction and size. Training configuration.

## Results
All metrics. All three baselines. Split by difficulty. Include the cases it gets wrong.

## Limitations
Be thorough here. This section is what makes the rest credible.
- Reasoning quality below frontier models on novel attack chains
- Trained on synthetic data, which has a distribution gap from real alerts
- Performance on ambiguous cases is [your number], which is the category that matters most
- Confidence scores are not calibrated
- Will degrade as the estate changes. Retraining cadence: [your plan]

## Security considerations
Prompt injection through alert fields. What happens if an attacker controls an
alert description. What controls are in place. (Project 3 will give you more here.)

## Cost and operations
Training cost. Inference cost. Who maintains it. Retraining plan.

## Recommendation
Deploy, pilot, or do not deploy. Say which, and why.
```

---

## 5. Milestones

| # | Milestone | Done when |
|---|---|---|
| 1 | Schema fixed | Written down, with the three decisions in section 2 answered |
| 2 | Labelling guide | One page, and you have tested it on 20 examples |
| 3 | 200 examples labelled | You still agree with your own early labels |
| 4 | Pipeline smoke test | 20 examples trained, output parses |
| 5 | Full dataset | 1,500+, correct difficulty mix, self-agreement above 85% |
| 6 | First full training run | Healthy loss curve, model produces valid JSON |
| 7 | Evaluation with baselines | All three baselines measured, split by difficulty |
| 8 | RAG integrated | Measured improvement, or diagnosed why not |
| 9 | Served locally | `ollama run soc-lm` works |
| 10 | Writeup complete | You would send it to a client |

---

## 6. Traps, in the order you will hit them

1. **Spending three days on hyperparameters when the dataset is the problem.** If results are bad, go back to the data. Nine times out of ten.
2. **Generating only obvious examples.** Check your difficulty mix before training, not after.
3. **Inconsistent labelling.** The self-agreement check catches this. Do it.
4. **Peeking at the test set.** Once you tune against it, it is no longer a test set.
5. **Comparing against nothing.** A number without a baseline is marketing.
6. **Training with one system prompt and serving with another.** Silent quality loss, very hard to debug.
7. **Declaring success on format compliance alone.** Perfect JSON with wrong verdicts is a worse product than messy text with right ones.
8. **Not writing down what failed.** Your writeup's limitations section is the most useful part of the project, for you and for anyone reading it.

---

## 7. Extensions, once it works

- **Multi-turn.** Let an analyst ask follow-up questions about the verdict
- **Calibration.** Measure whether confidence 0.9 is actually right 90% of the time. It will not be. Fix it with temperature scaling and write up the before and after
- **Active learning.** Deploy, collect the cases analysts override, retrain on those. **This is the highest value loop in the entire project** and it is how real systems improve
- **Distillation.** Use a large open-weight teacher to label 10,000 examples, train on those, and measure how close a 3B student gets. Open teacher means no terms-of-use question about training on its output
- **Compare base models.** Same data, three different base models. Report the table. Useful to anyone doing this after you
