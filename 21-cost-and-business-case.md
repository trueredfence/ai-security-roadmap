# Phase 21: Cost, Business Case and Vendor Evaluation
### The part that decides whether any of it gets built

**Effort:** 8 to 12 hours
**Output:** A unit economics model, a build-versus-buy analysis, and a vendor evaluation framework
**Spine contribution:** the business case for the capstone

---

> **The problem.** You have built something that works. The budget holder asks what it costs to run, what it saves, and why you want to host it yourself when an API is cheaper. If you cannot answer those three in numbers, the project stops here, and most do.

## 1. Why this is in a technical roadmap

You can build the best triage model in the organisation and watch it never ship because nobody could answer "what does it cost and what does it save".

This phase plays to what you already do. It is also the thing that turns an engineer into someone who gets to decide what gets built.

---

## 2. Unit economics

Everything reduces to cost per decision.

```python
from dataclasses import dataclass

@dataclass
class UnitEconomics:
    # Volume
    decisions_per_month: int

    # Self-hosted
    gpu_hourly_usd: float
    gpu_hours_per_month: float
    decisions_per_gpu_hour: int

    # Hosted API alternative
    input_tokens: int
    output_tokens: int
    usd_per_1m_input: float
    usd_per_1m_output: float

    # Human
    analyst_minutes_per_decision: float
    analyst_hourly_usd: float

    def self_hosted_per_decision(self) -> float:
        # WRONG: this is saturated compute cost and assumes 100% utilisation.
        #   return self.gpu_hourly_usd / self.decisions_per_gpu_hour
        # A rented GPU costs its monthly rate whether or not you use it, and
        # real workloads include retries, failed requests and idle time.
        monthly_fixed = self.gpu_hourly_usd * self.gpu_hours_per_month
        completed = self.decisions_per_month                  # successful, reviewed
        return monthly_fixed / max(completed, 1)

    def api_per_decision(self) -> float:
        return (self.input_tokens / 1e6 * self.usd_per_1m_input
                + self.output_tokens / 1e6 * self.usd_per_1m_output)

    def human_per_decision(self) -> float:
        return self.analyst_minutes_per_decision / 60 * self.analyst_hourly_usd
```

**The comparison that matters is against the human cost, not against the other machine option.** An analyst at 25 USD an hour spending 6 minutes on an alert costs 2.50 USD per decision. Any automated option is a rounding error next to that. **The argument is never "our model is cheaper than the API". It is "either option is 200 times cheaper than the status quo, and here is the one that also keeps your data in your network".**

**The crossover arithmetic for self-hosting:**

```
self-hosting wins when:
   monthly_volume x api_cost_per_decision  >  gpu_monthly_cost + amortised_build_cost

Example: 50,000 alerts/month, API at 0.004 USD each = 200 USD/month
         A dedicated GPU at 1.40/hr running 24/7 = 1,000 USD/month

-> the API is cheaper on compute alone until roughly 250,000 alerts/month.
```

**Say that out loud, because it is the honest answer and most people avoid it.** At typical enterprise volumes, self-hosting does not win on cost. **It wins on data residency, latency, and control, and those are the arguments to make.** Pretending it is a cost play gets you caught by the first person who does the arithmetic.

---

## 3. Total cost of ownership

The build cost is the part people quote. It is usually the smallest part.

| Component | One-off | Recurring |
|---|---|---|
| Data collection and labelling | **Usually the largest line** | Ongoing labelling for retraining |
| Training compute | Modest | Per retraining cycle |
| Engineering build | Significant | |
| Inference infrastructure | | Monthly, the obvious one |
| Monitoring and observability | Setup | Storage and tooling |
| Retraining | | Quarterly, including labelling |
| Model and dependency maintenance | | Base model deprecation forces re-work |
| Incident response and on-call | | |
| Governance, model cards, audits | Initial | Annual review |
| **The person who owns it** | | **The line everyone omits** |

**The question that kills more AI projects than any technical problem: who maintains this in two years?** A fine-tuned model is not a project, it is a dependency. **Put a named owner and a maintenance budget in every business case**, and you will be the person whose proposals survive review.

**Rule of thumb from the field:** three-year TCO is typically three to five times the initial build cost. If your business case shows the build cost only, it is wrong.

---

## 4. Quantifying the benefit, honestly

Three categories, in descending order of credibility.

**Hard, defensible:**
- Analyst hours saved, measured, not estimated
- Reduced tool spend from a displaced product
- Measured MTTR reduction

**Soft, arguable:**
- Faster detection reducing breach impact. Multiply by a breach probability and you are already guessing
- Analyst retention from less tedious work. Real, hard to attribute
- Audit readiness

**Do not claim:**
- "Prevents breaches." You cannot prove a counterfactual and a serious reviewer will say so
- Industry-average breach cost figures applied to your organisation. Everyone has seen that slide and nobody believes it

**Measure the hard numbers properly:**

```
Before: time 20 analysts, 50 alerts each, over a week. Record the distribution,
        not the average, because the tail is where the time actually goes.
After:  same analysts, same alert types, with the tool. Including review time.
Delta:  report median and p90, with a confidence interval.
```

**Including review time is the honest part.** A tool that drafts in 2 seconds and takes 11 minutes to verify has saved nothing, and that is a common real outcome.

---

## 5. Build versus buy

| Factor | Favours build | Favours buy |
|---|---|---|
| Data residency | Hard requirement | Vendor accepts your terms |
| Task specificity | Narrow, yours | General |
| Volume | Very high | Low to moderate |
| Differentiation | It is your product | It is plumbing |
| Team | Someone will own it for years | Nobody will |
| Time to value | Months acceptable | Needed this quarter |
| Compliance | You must evidence every control | Vendor attestations suffice |

**Be honest about the team row.** Most organisations that build cannot staff the maintenance, and the model quietly rots. **Recommending "buy" when that is right makes your "build" recommendations credible.**

---

## 6. Vendor evaluation for AI security products

This is directly your current work, and there is no good public framework, which makes a good one valuable.

### The questions that separate real products from wrappers

**On the model:**
1. What model, which version, who hosts it, and where physically?
2. Is our data used for training? Get it in the contract, not the FAQ
3. What is your retention period for prompts and outputs?
4. What happens when the base model is deprecated?

**On evaluation, and this is where most vendors fall apart:**
5. **What is your false positive rate on our data, not your benchmark?**
6. Show me the evaluation methodology. What is the test set, how large, how was it labelled?
7. What is the inter-annotator agreement on your labels?
8. How do you detect model degradation in production?
9. Can we run our own evaluation before purchase, on our data?

**On security:**
10. How do you handle prompt injection? **"We filter inputs" is the wrong answer.** You want to hear about limiting capability
11. What can the agent do without human approval?
12. Can we see your AI-specific threat model?
13. How is tenant data isolated in retrieval?
14. Where is the audit log and can we export it?

**On operations:**
15. What is your SLO and what are the credits?
16. What is the rollback procedure when a model update makes things worse?
17. How do we get our data out?

**Question 5 is the single best one.** A vendor who cannot or will not run on your data is selling you a benchmark. **Insist on a bake-off against your own golden set from Phase 13.** You now have the tooling to run that, which most buyers do not.

### Scoring

```python
CRITERIA = {
    "efficacy_on_our_data":   0.30,    # measured, not claimed
    "data_handling":          0.20,
    "security_posture":       0.15,
    "operational_maturity":   0.15,
    "integration_effort":     0.10,
    "cost":                   0.10,
}
```

**Efficacy on your data carries the most weight and is the only criterion you can measure yourself.** Everything else is their claim.

---

## 7. Writing the case

```markdown
# Business case: [capability]

## The problem, in numbers
Volume, time per unit, total cost today, what breaks because of it.

## The proposal
One paragraph. What it does, what it does not do.

## Options considered
Do nothing. Buy. Build. Hybrid. With a cost and a timeline for each.

## Costs
Three-year TCO table. Build, run, maintain, own.

## Benefits
Hard numbers, measured. Soft benefits named and labelled as soft.
No counterfactual breach-prevention claims.

## Risks
Technical: model degradation, drift, maintenance burden.
Operational: who owns it, what happens when they leave.
Security: the residual risks from the Phase 15 control matrix.
Each with a mitigation.

## Recommendation
Say which option and why. Include the conditions under which you would
change the recommendation.

## What we need to decide
The specific decision and the date it is needed by.
```

**The "conditions under which I would change the recommendation" line is the one that builds trust.** It shows you have thought about being wrong, and reviewers notice.

---

## 8. Labs

**21.1** Build the unit economics model for your capstone. Compute cost per decision three ways. Find the volume at which self-hosting wins on cost alone, and **state honestly whether your real volume reaches it.**

**21.2** Three-year TCO table including the maintenance owner.

**21.3** Run a real time-and-motion study: ten findings by hand, ten with the tool, including review time. Report median and p90.

**21.4** Take a real AI security product's public material and answer as many of the 17 questions as you can from it. **The questions you cannot answer are your evaluation agenda**, and that gap list is itself a useful artifact.

**21.5** Write the full business case for the capstone.

---

## 9. Interview angle

**"How would you justify an AI investment to a CFO?"**
Cost per decision against the human baseline, three-year TCO including the owner, hard benefits measured and soft ones labelled as soft, and no counterfactual breach claims.

**"Should we build or buy?"**
The table. Then the team row, honestly. Most organisations cannot staff maintenance, and a model nobody owns rots.

**"How do you evaluate an AI security vendor?"**
The bake-off on your own data is the whole answer. Everything else is their marketing. Then the capability question: what can the agent do without human approval.

**"Is self-hosting cheaper?"**
Usually not, at typical enterprise volumes. It wins on data residency, latency and control. Anyone who sells it to you as a cost saving has not done the arithmetic.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Your cost per decision looks impossibly low | You divided by saturated throughput | A rented GPU costs its monthly rate whether used or not. Divide by completed work |
| Self-hosting turns out more expensive than the API | Often true at normal volumes | Say so. Argue data residency, latency and control instead, which are the real reasons |
| Nobody believes your time saved number | Estimated, not measured, or review time excluded | Stopwatch study. Include verification time. It is usually most of it |
| The business case is rejected on maintenance grounds | Correct rejection | Name an owner and a maintenance budget. Three-year TCO is three to five times build cost |
| A vendor's numbers look better than yours | They measured on their benchmark | Insist on a bake-off against your golden set. That one request decides most evaluations |

## 10. Checkpoint

1. What is the correct baseline for cost per decision, and why not the other machine option?
2. At what volume does self-hosting beat an API on compute, roughly, and what are the real arguments for it?
3. Name four TCO lines people omit. Which one kills projects?
4. What is the typical ratio of three-year TCO to build cost?
5. Which benefit claims should you never make, and why?
6. Why does review time have to be in the time-and-motion study?
7. What is the single best vendor question and why?
8. What is the wrong answer to "how do you handle prompt injection"?
9. Why does naming the conditions for changing your recommendation build trust?

Next: `capstone-platform.md`
