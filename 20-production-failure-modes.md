# Phase 20: How AI Systems Fail In Production
### The failures that do not look like failures

**Effort:** 8 to 12 hours
**Output:** A failure mode register and detection for each
**Spine contribution:** the monitoring design for the capstone

---

> **The problem.** Your triage model has been running for six months. Override rate is down, analysts are happy, every dashboard is green. You have no way of knowing whether it has got better or whether it has trained itself to be confidently wrong and the humans have stopped checking. This phase is about the failures that look like success.

## 1. Why this phase

Every failure in this roadmap so far was loud: a crash, a bad score, a blocked request. **The failures that actually hurt in production are quiet.** The system keeps running, the dashboards stay green, and the output gets worse over months.

---

## 2. Feedback loops

**The mechanism:** your model's output influences what happens next, and what happens next becomes your next training data.

```
model says FALSE_POSITIVE -> analyst does not investigate -> no incident recorded
        -> training data says "this was benign" -> model becomes more confident
        -> fewer investigations -> fewer recorded incidents -> ...
```

**The model trains itself to be confidently wrong, and every metric looks better each cycle.** Agreement goes up. Override rate goes down. Everyone is pleased.

**Where it appears in security:**
- Triage models whose dispositions become labels
- Prioritisation that starves low-ranked items of the attention that would reveal they mattered
- Detection tuning where suppressed alerts never generate the evidence that would justify unsuppressing them

**Controls:**
1. **A holdout that bypasses the model entirely.** Investigate a sampled share of alerts regardless of verdict. **This is the strongest detection available, and a flat 2% random sample is usually the wrong design**: true positives are rare, so a uniform sample mostly re-confirms benign cases. **Stratify by severity and by model confidence, oversample the rare and the low-confidence, and size the sample for the effect you need to detect.** Independent blind adjudication, where the reviewer does not see the model's verdict, is what makes the holdout meaningful
2. Never train on the model's own unreviewed output
3. Track the base rate of confirmed incidents over time. A steadily falling rate is either genuine improvement or a feedback loop, and you cannot tell which without the holdout
4. Periodic red team injection: insert known true positives and check they are caught

**Lab 20.1:** simulate it. Build a loop where model output becomes training data, run ten cycles with no holdout, and plot confidence against true accuracy. **Watch them diverge.** Then add the 2% holdout and show it catches the drift.

---

## 3. Automation bias

**The mechanism:** humans over-trust machine output, especially when it is fluent and usually right. This is OWASP ASI09, and it is a human factors problem rather than a technical one.

**What it looks like:** the analyst reads the verdict first, then the evidence, and finds reasons the verdict is correct. Override rate drops over time, not because the model improved, but because the humans stopped checking.

**A falling override rate is ambiguous and almost always reported as good news.**

**Controls:**
- Show evidence before verdict in the UI. Order matters more than people expect
- Show the confidence and make low confidence visually obvious
- **Blind spot checks:** periodically show the analyst a case with the verdict hidden and compare their independent judgement against the model's
- Track time-to-decision. **Falling time-to-decision alongside a falling override rate is consistent with rubber-stamping, but both are proxies, not proof.** The decisive test is blind adjudication: compare analyst judgements made with the verdict hidden against the same analysts' judgements with it shown, and measure the actual error difference. Run the UI treatments as an experiment rather than inferring from timing alone
- Rotate reviewers

**Lab 20.2:** instrument your capstone UI to log time-to-decision and whether the user expanded the evidence section before deciding. **Those two numbers are your automation bias detector.**

---

## 4. Silent degradation

The model does not break. It gets worse slowly, in ways no single metric catches.

| Cause | Signal |
|---|---|
| Input drift: the estate changed | PSI above 0.2 on input features |
| Concept drift: attacker TTPs changed | Override rate up on specific alert types |
| Upstream schema change: a log field renamed | Null rate on that feature jumps |
| Dependency change: a library updated | Nothing. You only see the output change |
| Quantization or serving config change | Format compliance drop |
| Prompt template edit nobody tested | Output length or style shift |

**The last three produce no error and no alert.** They are why Phase 26 insists that every config is versioned and every promotion is gated.

```python
def psi(expected, actual, bins=10):
    """Population Stability Index. >0.2 means investigate."""
    import numpy as np
    qs = np.quantile(expected, np.linspace(0, 1, bins + 1))
    qs[0], qs[-1] = -np.inf, np.inf
    e = np.histogram(expected, bins=qs)[0] / len(expected) + 1e-6
    a = np.histogram(actual,   bins=qs)[0] / len(actual)   + 1e-6
    return float(np.sum((a - e) * np.log(a / e)))
```

**Monitor input distributions, not just output quality.** Input drift is visible weeks before output quality degrades enough to notice.

---

## 5. The long tail

Your golden set has 500 examples. Production has 50,000 a day. **The 2% of cases your golden set does not represent will produce most of your incidents.**

**Controls:**
- Sample production inputs that are far from your training distribution and add them to the golden set
- Track an out-of-distribution score per request and route high scores to humans
- **Measure golden set coverage of production**: cluster production inputs, check how many clusters have representation in your golden set. **That coverage number belongs in your model card** and almost nobody computes it

---

## 6. Cascading failure

OWASP ASI08. One wrong step propagates.

```
retrieval returns the wrong runbook
   -> model recommends the wrong containment
      -> agent proposes isolating the wrong host
         -> analyst, under time pressure, approves
            -> production outage
```

**Each step individually was 95% reliable.**

**Controls:** independent validation at each stage rather than trusting the previous one, confidence propagation so downstream steps know the upstream was uncertain, circuit breakers that stop the chain when confidence is low, and human checkpoints at the irreversible step.

---

## 7. Operational incidents involving AI

Write this runbook before you need it, because the questions are different from a normal incident.

```markdown
## AI system incident checklist

1. Which model version, and when was it promoted?
2. Was anything else changed: prompt, retrieval corpus, serving config, dependency?
3. Pull 50 recent outputs and read them. Is the failure systematic or sporadic?
4. Is it input-side? Compare the input distribution to the last known good period.
5. Is it an attack? Check guardrail hit rates and look for a common source.
6. Roll back the model version. Does it resolve?
7. If not, roll back the retrieval corpus and config. Does it resolve?
8. Preserve traces before anything is recycled.

## Specific to AI
- Who else acted on wrong output before you noticed, and what did they do?
- If the output fed downstream systems, what needs reversing?
- If training data was contaminated, which model versions are affected?
```

**Question 1 of the "specific to AI" block is the one people forget.** A model that was wrong for six hours produced decisions, and those decisions may have already been acted on. The blast radius is not just the model.

---

## 8. The failure mode register

Build this for your capstone. It is a deliverable in its own right.

| ID | Failure | Signal | Detection | Response | Owner |
|---|---|---|---|---|---|
| F1 | Feedback loop | Confirmed incident base rate falling | 2% random holdout | Rebuild dataset from holdout | |
| F2 | Automation bias | Override rate and time-to-decision both falling | Blind spot checks | Rotate reviewers, change UI order | |
| F3 | Input drift | PSI > 0.2 | Daily distribution check | Schedule retraining | |
| F4 | Schema change | Null rate jump on a feature | Pipeline data gates | Fix parser, reprocess | |
| F5 | Silent config change | Format compliance drop | CI gate, prod monitor | Roll back | |
| F6 | Long tail | OOD score rising | OOD monitor | Expand golden set | |
| F7 | Cascade | Multiple stages low confidence | Confidence propagation | Circuit breaker | |

---

## 9. Interview angle

**"What goes wrong with AI systems in production that people do not expect?"**
Feedback loops where the model trains itself to be confidently wrong while every metric improves. Then the 2% holdout as the only reliable control.

**"Your analysts are overriding the model less each month. Good or bad?"**
**Ambiguous.** Could be improvement, could be automation bias. Check time-to-decision and run blind spot checks. If both override rate and decision time are falling, it is rubber-stamping.

**"How do you detect degradation before users complain?"**
Monitor input distributions with PSI, not just output quality. Input drift precedes quality drop by weeks.

**"What is different about an incident involving an AI system?"**
You have to work out what was acted on while it was wrong, whether training data was contaminated, and which model versions inherited it.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Every metric improves month over month | Possible feedback loop | Check the confirmed incident base rate. Only the holdout can tell you |
| Override rate falling and decision time falling together | Automation bias | Blind adjudication. Compare errors with the verdict hidden against shown |
| A feature suddenly becomes 90% null | Upstream schema change | Data gates at the pipeline, not in the model |
| Output changed and nothing was deployed | Dependency or config drift | Pin everything. Version the prompt and the index, not just the model |
| Nobody noticed degradation for weeks | Monitoring output quality only | Monitor input distributions. PSI moves before quality does |

## What went wrong in the real world

**GitLab Duo, 2025.** A researcher showed that a hidden instruction placed inside a merge request could cause GitLab's AI coding assistant to send private source code to an attacker and to insert attacker-chosen content into its own answers to other users.

The input was a normal part of the developer workflow. The assistant was doing its job.

**Why it belongs in the failure modes phase rather than the security phase:** the second half of that attack, inserting content into answers given to other people, is a corruption of the information the humans rely on. **Nothing looked broken.** Developers received confident, well-formatted answers that had been shaped by an attacker, and the only signal available was a human noticing something odd.

That is the shape of every failure in this phase: the system continues to work, the output continues to look right, and the thing that degraded is not visible in any metric you were watching.

## 10. Checkpoint

1. Describe the feedback loop mechanism and why every metric improves while the system gets worse.
2. What is the only reliable control for it, and what does it cost?
3. Why is a falling override rate ambiguous, and what second metric disambiguates it?
4. Name three causes of silent degradation that produce no error.
5. What is PSI and what threshold triggers investigation?
6. What is golden set coverage of production, and where should it be recorded?
7. How does a cascade build from individually reliable steps?
8. Name three questions specific to an AI incident that would not appear in a normal one.

Next: `21-cost-and-business-case.md`
