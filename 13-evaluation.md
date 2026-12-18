# Phase 13: Evaluation
### The skill that decides whether anything else you built is real

**Effort:** 12 to 16 hours
**Output:** A golden set, a measured annotator agreement score, a calibrated judge, and the ability to say whether a 3 point difference means anything
**Part of:** Core track. Read this **before** Phase 5, not after.

---

> **The problem.** Two models. One scores 87%, the other 84%. Your manager asks which to ship. This phase is about being the person who says "on 200 samples that difference is noise, and here is the test that shows it" rather than the person who shipped the wrong one.

## 1. Why this is core and not optional

Everything else in this roadmap produces a number. This phase is what makes the number trustworthy.

Without it you will do what most people do: train something, run it on 50 examples, see 84%, feel good, and ship. Then it fails in production and you will not know whether the model was bad, the test set was bad, or 84% was never real in the first place.

**The uncomfortable fact:** most reported improvements in AI work are inside the noise band. A model scoring 87% against one scoring 84% on a 200 sample test set is very often the same model twice. People publish that difference, build roadmaps on it, and buy products because of it.

Learn to tell the difference and you will be the most useful person in most AI conversations you enter.

---

## 2. The four layers

Run all four. Each catches what the others miss.

| Layer | What it catches | Cost | Frequency |
|---|---|---|---|
| **Automated checks** | Format breaks, schema violations, forbidden content | Free | Every run |
| **Golden set** | Task accuracy against known answers | Cheap once built | Every change |
| **LLM as judge** | Quality of open-ended output | Cents | Every change |
| **Human review** | Everything the other three miss | Expensive | Weekly sample |

**Automated checks are the most underrated.** Valid JSON, required fields present, allowed values only, no PII in output, length within bounds, no refusal when a refusal is wrong. These are cheap, deterministic, and they catch the failures that actually break pipelines.

---

## 3. Building a golden set

Your golden set is your ground truth. Its quality limits what you can resolve, which is not the same as limiting how good a model can be. Section 4 is precise about the difference.

### Size

| Purpose | Minimum | Comfortable |
|---|---|---|
| Smoke test in CI | 30 | 50 |
| Comparing two models | 200 | 500 |
| Detecting a 5 point difference reliably | 400 | 1,000 |

**Treat those as rules of thumb, not computed sample sizes.** A real number depends on the baseline rate, the alpha and power you want, and for paired tests on the discordance rate, which you cannot know before you measure. Run a power calculation when the decision matters.
| Breaking results down by category | 50 per category | 100 per category |

**That third row matters.** With 100 samples, the 95% confidence interval on an 85% score runs roughly from 77% to 91%. You cannot detect a 5 point improvement with 100 samples. People try constantly.

### Coverage

Stratify deliberately. For alert triage:

- By verdict class, so you can compute per-class precision and recall
- By difficulty: obvious, ambiguous, deceptive, subtle
- By data source, because your model may be good on firewall logs and useless on EDR
- By time period, so you can detect drift later
- **Edge cases on purpose**, including cases where the correct answer is "insufficient information"

**The rule:** if a category is not in your golden set, you have no idea how the model performs on it, and you will find out in production.

### Freezing it

Once built, **freeze it and version it.** Every change gets a new version with a changelog. If you keep adding examples, you cannot compare this month's score to last month's, and you will not notice that you silently removed the hard cases.

Keep a second **held-out set you never look at** until a final decision. The golden set gets tuned against, inevitably, and over months it stops being an honest measure.

---

## 4. Inter-annotator agreement, and what it actually limits

Here is the exercise almost nobody does and everybody should.

**Label 100 examples. Wait a week. Label the same 100 again without looking at your first answers. Measure how often you agree with yourself.**

```python
from sklearn.metrics import cohen_kappa_score

round1 = ["TP","FP","TP","NI","FP", ...]
round2 = ["TP","FP","NI","NI","FP", ...]

agreement = sum(a == b for a, b in zip(round1, round2)) / len(round1)
kappa = cohen_kappa_score(round1, round2)

print(f"raw agreement: {agreement:.2%}")
print(f"Cohen's kappa: {kappa:.2f}")
```

**Kappa corrects for agreement that would happen by chance.** Raw agreement of 80% on a two-class problem where one class is 75% of the data is close to worthless.

| Kappa | Reading |
|---|---|
| Below 0.4 | Poor. Your labelling guide is not specific enough |
| 0.4 to 0.6 | Moderate. Usable, with limited resolution |
| 0.6 to 0.8 | Good |
| Above 0.8 | Strong |

### What this means for you

**Your self-agreement bounds what you can reliably measure against your own labels.** If you disagree with yourself 20% of the time, a model scoring 85% against those labels is close to the limit of what they can resolve, and chasing 90% is largely chasing your own noise.

**One correction, because this is commonly overstated, including by me in an earlier draft.** It is not a hard ceiling on model performance. If your labelling errors are random rather than systematic, a model can learn the central tendency and genuinely exceed your individual agreement, and it would score higher against an adjudicated label set than against yours. The honest statement is: **noisy labels limit measurement resolution, and the fix is adjudication, not a lower target.**

With more than one annotator, use **Krippendorff's alpha** instead, which handles multiple raters and missing labels.

**This is the single most valuable paragraph in this phase.** In a real SOC, analyst disagreement on alert verdicts is routinely in the 20 to 30% range, and almost every published "AI triage accuracy" number ignores it.

---

## 5. LLM as judge, used properly

Using a large open-weight model to grade open-ended output. Useful, and full of traps.

### The known biases

- **Position bias.** In a pairwise comparison, judges favour whichever answer came first. **Fix: run both orders and average.**
- **Length bias.** Longer answers score higher regardless of quality. **Fix: control for length, or score against a rubric with explicit criteria.**
- **Self-preference.** A model prefers output from its own family. **Fix: use a judge from a different family than the model being tested.**
- **Sycophancy to the prompt.** If your rubric hints at the expected answer, the judge finds it.

### Pairwise beats pointwise

Asking "is this answer good, 1 to 5" gives you mush. Asking "which of these two answers is better, and why" gives you a usable signal. Humans are the same.

### Calibrate before you trust

```python
# 1. Have a human (you) label 100 outputs
# 2. Have the judge label the same 100
# 3. Measure agreement between judge and human

kappa = cohen_kappa_score(human_labels, judge_labels)
print(f"judge vs human kappa: {kappa:.2f}")
```

**If the judge does not agree with you at a kappa above 0.6, do not use it.** It is measuring something, but not what you think.

**Report this number whenever you report a judge-based score.** "LLM judge scored 4.2 out of 5" means nothing on its own. "LLM judge, calibrated against human labels at kappa 0.71, scored 4.2" is a result.

---

## 6. Is the difference real?

Model A: 87%. Model B: 84%. Ship A?

**You cannot answer without knowing the sample size and the variance.**

### Bootstrap confidence intervals

```python
import numpy as np

def bootstrap_ci(correct, n_boot=10000, alpha=0.05):
    """correct: array of 1/0 per example"""
    scores = [np.mean(np.random.choice(correct, size=len(correct), replace=True))
              for _ in range(n_boot)]
    lo, hi = np.percentile(scores, [100*alpha/2, 100*(1-alpha/2)])
    return np.mean(correct), lo, hi

m, lo, hi = bootstrap_ci(model_a_correct)
print(f"Model A: {m:.3f}  95% CI [{lo:.3f}, {hi:.3f}]")
```

**Marginal confidence intervals do not settle a paired comparison.** Overlapping intervals are a hint that the difference may be small, and non-overlapping intervals are sufficient evidence of a difference, but two intervals that overlap can still hide a statistically significant paired difference. **For two models run on the same examples, use McNemar below. The intervals are for reporting each model's uncertainty, not for comparing them.**

### McNemar's test for paired comparison

When both models ran on the same examples, which is the normal case, this is the correct test. It only looks at the examples where they disagreed.

```python
from statsmodels.stats.contingency_tables import mcnemar
import numpy as np

# b = A right, B wrong.  c = A wrong, B right.
b = np.sum((model_a_correct == 1) & (model_b_correct == 0))
c = np.sum((model_a_correct == 0) & (model_b_correct == 1))
print(mcnemar([[0, b], [c, 0]], exact=True))
```

A p-value above 0.05 means you cannot distinguish the models on this data.

### Non-determinism

LLM output varies between runs even at temperature 0. **Run your eval three to five times and report mean and standard deviation.** If the run-to-run standard deviation is 2 points, a 3 point improvement is barely outside your own measurement noise.

**Most people run the eval once.** That single number has an error bar they never computed.

---

## 7. Eval-driven development

The practice that changes how the work feels.

**Write the eval before you build the thing.**

1. Define what "better" means, in numbers, before you start
2. Build the golden set
3. Measure the baseline, including the dumbest possible baseline
4. Then build
5. Measure after every change
6. Keep a results log with every configuration and its score

**The dumb baseline matters more than people think.** Always measure: random, always-majority-class, a keyword rule, and a simple prompt with no fine-tuning. If your sophisticated system does not clearly beat a keyword rule, the honest finding is that you did not need it.

### The results log

```markdown
| date | change | golden set | score | CI | notes |
|---|---|---|---|---|---|
| 12-01 | baseline, base model zero-shot | v1 (n=400) | 0.61 | [.56,.66] | |
| 12-03 | few-shot, 5 examples | v1 | 0.74 | [.69,.78] | cheap win |
| 12-08 | QLoRA, 1500 examples, 3 epochs | v1 | 0.81 | [.77,.85] | |
| 12-09 | QLoRA, 4 epochs | v1 | 0.79 | [.75,.83] | overfit, reverted |
| 12-14 | + RAG over ATT&CK | v1 | 0.86 | [.82,.89] | technique acc 0.62 -> 0.91 |
```

**This table is the thing you show people.** It is also the thing that stops you from telling yourself a story about what helped.

---

## 8. Production evaluation

Offline evaluation is a prediction. Production is the measurement.

**Shadow mode first.** Run the new model alongside the current process, log both, change nothing. Compare after two weeks of real traffic. **This catches the distribution gap between your golden set and reality, which is the gap that kills projects.**

**Metrics that work without ground truth:**
- **Human override rate.** The single best signal. Analysts disagreeing more often means something changed
- Format compliance, measured continuously
- Refusal rate in both directions
- Latency and cost per decision
- Input distribution drift against your training distribution

**Closing the loop:** every analyst override is a labelled example. Route them into your next golden set version and your next training round. **This is the highest value feedback loop in the whole roadmap**, and it is also the poisoning vector from Phase 11. Both things are true, so control who can contribute.

---

## 9. Labs

**13.1** Build a 200 example golden set from **Project 4's output**, which exists by the time you reach this phase. Label the verdicts yourself. Stratify by class and difficulty. Version and freeze it.

**This set is a dependency of Project 1, not an output of it.** Build it here, before you train anything, so you have something honest to measure against from the first run. That is what eval-driven development means in practice.

**13.2** Label 100 examples twice, a week apart. Compute raw agreement and Cohen's kappa. **Write the number down. It tells you how finely you can measure anything against these labels.**

**13.3** Calibrate a judge. Score 100 outputs yourself, have a model score the same 100, compute kappa. Then re-run the judge with the answer order reversed and measure how much the scores move. That movement is position bias, in your own data.

**13.4** Take any two models you already have, the Phase 02 random forest and the Phase 03 neural network will do. Compute bootstrap CIs and run McNemar's test on the same test set. **Decide honestly whether you have a result.** Re-run this later on two Project 1 configurations.

**13.5** Run your full eval five times. Report the standard deviation. Compare it to the size of the improvement you were about to claim.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Scores move every time you re-run the eval | Non-determinism, normal | Run three to five times. Report mean and standard deviation |
| Your improvement disappears on a new test set | You tuned against the old one | That is why the held-out set exists and why you look at it once |
| You disagree with your own labels from last month | Guide not specific enough | Rewrite the guide, then re-measure kappa. Do not just relabel |
| The LLM judge agrees with everything | Position or length bias, or a vague rubric | Calibrate against human labels, report kappa, run both answer orders |
| Golden set score is high, production is poor | Your golden set does not represent production | Cluster production inputs and measure coverage. Phase 20 |
| Building the golden set is taking longer than building the model | Correct and expected | That ratio is the job. The model is the small part |

## What went wrong in the real world

**CNET, 2023.** The technology publisher quietly used an AI system to write financial explainer articles. After the practice was noticed, a review found factual errors across a substantial portion of the published pieces, and many required corrections.

**There was no evaluation step between generation and publication.** The output was fluent, correctly formatted and plausible, which is exactly the failure mode this phase exists for.

**The pattern transfers directly.** An automated triage verdict that is fluent, correctly formatted and plausible will be accepted by a tired analyst at 3am. The control is not better generation, it is an evaluation and review step that exists before anything reaches a human who will trust it.

## 10. Checkpoint

1. Name the four layers of evaluation and what each catches.
2. How many golden set samples do you need to detect a 5 point difference, and why is 100 not enough?
3. What is Cohen's kappa and why is raw agreement misleading on imbalanced data?
4. What does your own self-agreement score limit, and what does it NOT limit? Why is "ceiling on model performance" the wrong phrase?
5. Name three biases in LLM-as-judge and the fix for each.
6. Model A scores 87%, Model B 84%, on 200 samples. What do you do before deciding?
7. What is McNemar's test for, and why is it the right test for paired model comparison?
8. What is shadow mode and what gap does it catch?
9. Why is analyst override rate both the best production signal and a poisoning risk?

Next in the core track: `05-finetuning.md`
