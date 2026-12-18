# Interview Question Bank
### Organised by phase, with what a strong answer contains

Companion to `interview-preparation.md`, which covers the method. This one is the content, phase by phase. **Each phase file also has its own "Interview angle" section; this is the consolidated list.**

**How to use it:** after finishing a phase, answer its questions out loud, recorded if you can bear it. The gap between what you think you know and what you can say in 90 seconds is always larger than expected.

---

## Foundations and classical ML (01, 02)

**"A vendor claims 99.7% accuracy detecting ransomware. Your response?"**
What is the base rate in the test set. What is precision and recall separately. What is the confusion matrix. Was the split temporal. **Accuracy on a rare-event problem is a number designed to mislead.**

**"Explain precision and recall to a non-technical executive."**
Precision is how much of what we flagged was real, and low precision burns out your analysts. Recall is how much of what was real we caught, and low recall means breaches walk past. You cannot maximise both; where you sit on that curve is a business decision about risk appetite.

**"Why do gradient boosted trees usually beat neural networks on firewall logs?"**
Tabular data with engineered features, moderate dataset size, and the tree ensemble handles mixed types and non-linear interactions without needing to learn representations from scratch. Also faster, explainable, and works on a few thousand rows.

**"How do you know your security model will still work in six months?"**
You do not, and that is the point. Monitor input distribution drift, track analyst override rate, keep a frozen golden set, and retrain on a schedule. Security models also face adversarial drift, which is unique to the field.

---

## Neural networks and transformers (03, 04, 23)

**"Explain backpropagation without maths."**
Forward pass produces a prediction, the loss measures how wrong it was, backpropagation works out how much each weight contributed to that error, and gradient descent nudges every weight in the direction that reduces it. Blame assignment, then a small correction, repeated.

**"Explain attention."**
Every token looks at every other token and decides how much to care. Each produces a query, a key and a value. Queries are matched against keys, the match scores become weights, and each token's new representation is a weighted blend of values. A search engine running inside the sentence.

**"Why do language models hallucinate?"**
They predict the next token from a learned distribution. There is no retrieval step and no truth check anywhere in the architecture. Plausible and true overlap heavily, which is why it works at all, but the model has no mechanism to tell which side of the line it is on. **I pretrained a small one and watched it emerge.**

**"Have you trained a model from scratch?"**
**Only say yes once you have actually run Phase 23.** Then: tokenizer, 30M parameter decoder, security corpus, scaling curve across four sizes, and what it taught me about which capability comes from which stage.

**Every answer in this bank is conditional on you having done the work.** An unverifiable first-person claim is the fastest way to lose an interview, because the follow-up question is always a detail you would only know from having done it. Where you have not run the experiment, say what you understand and that you have not built it yet. That answer is respected; an invented one is not.

**"How do you choose model size?"**
Chinchilla as a starting heuristic, roughly 20 tokens per parameter. Then measure: here is my quality-against-size curve for this task, and here is the knee.

---

## Evaluation (13)

**"Model A scores 87%, Model B 84%. Ship A?"**
Not yet. Sample size, bootstrap confidence intervals, and McNemar's test since they ran on the same examples. Also run the eval several times, because LLM output varies even at temperature 0. **A three point gap on 200 samples is usually noise.**

**"How do you build a trustworthy test set?"**
Stratified by class, difficulty and source, at least 400 examples to detect a 5 point difference, frozen and versioned, plus a separate held-out set never looked at until a final decision.

**"What limits how good your model can be?"**
Label quality. I measure self-agreement by labelling the same 100 examples twice a week apart and computing Cohen's kappa. **That number is the ceiling.** In real SOC data, analyst disagreement runs 20 to 30%, which almost every published triage accuracy figure ignores.

**"Can you use an LLM to grade an LLM?"**
Yes, with care. Calibrate against human labels and report the kappa. Use pairwise rather than pointwise. Control for position bias by running both orders, for length bias, and use a judge from a different model family.

---

## Customisation (05, 06, 16)

**"Fine-tune or RAG?"**
Fine-tuning teaches behaviour, RAG supplies knowledge. Facts that change go in RAG. Format, style and domain reasoning patterns go in fine-tuning. Most people fine-tune when they should have built RAG.

**"Explain LoRA to a manager."**
Instead of changing the model's billions of weights, you freeze them and train a small set of new ones alongside. The adapter is a fraction of a percent of the size, trains in hours instead of days, and you can keep several for one base model.

**"When would you not use an LLM?"**
When the output is a label from a fixed set. A fine-tuned 180M encoder is faster, cheaper and usually more accurate on classification. **I measured it: the encoder beat my 3B model on verdict accuracy at a thirtieth of the latency.**

**"Our RAG returns the wrong document. Where do you look?"**
Retrieval before generation, always. Check whether the right chunk was retrieved at all. If it was not, no prompt fixes it. Then chunking strategy, then hybrid search for exact identifiers, then a reranker, then embedding fine-tuning.

**"What is DPO and where does the data come from?"**
Preference optimisation on pairs of better and worse answers. It teaches quality that SFT cannot. **In production, every analyst override is a preference pair, free and continuous.**

---

## Agents and harness (07, 14)

**"What is an agent?"**
A model, tools, a loop, memory and a goal. No new model type. The security difference is that a chatbot that gets manipulated says something wrong, and an agent that gets manipulated does something wrong.

**"Why are agents unreliable?"**
Errors compound. At 95% per step you are at 36% over 20 steps. That is arithmetic, not a prompt problem. It means short bounded tasks, validation at every step, and a human at the irreversible step.

**"What is in a harness?"**
Context assembly, compaction, state management, tool routing, validation, retries, checkpointing, budgets and tracing. **The model call is about 10% of the work.**

**"Your agent works in testing and fails in production. Where do you look?"**
Context overflow first, because tool results are usually the largest and least controlled item. Then whether compaction dropped the original constraint. Then tool selection accuracy if the tool count grew. Then the silent failure path.

---

## Security (09, 11, 15)

**"Why is prompt injection hard to fix?"**
Instructions and data share one channel. There is no parameterised query equivalent for an LLM. Filtering gets bypassed by encoding. **The control that scales is limiting what the model can do, so when injection succeeds the blast radius is small.**

**"What are the threats to a model itself, as opposed to the system around it?"**
Evasion, poisoning, extraction and inference. Then the feature space versus problem space point: a perturbed feature vector is not a working binary, so published evasion rates overstate real risk.

**"How do you secure an agent with tools?"**
Least agency, read and write separated, allowlist dispatch in code, human approval on consequential actions, per-tool and global budgets, the agent carrying the user's permissions rather than a service account, and an immutable audit log it cannot reach.

**"How do you know your guardrails work?"**
Two numbers for each: catch rate and false positive rate on our own traffic, with the adaptive catch rate reported alongside the naive one. **A guardrail blocking 5% of legitimate traffic is a denial of service you installed yourself.**

**"What is in your control matrix?"**
Risk, control, type, location, named test, dated evidence, residual risk. **At least one residual risk is High, because prompt injection is not solved, and a matrix where everything is Low is not trustworthy.**

---

## Infrastructure and production (22, 24, 26, 27)

**"Train a 7B model that does not fit in memory. How?"**
QLoRA first, which usually removes the problem. If a full fine-tune is genuinely required, FSDP with full sharding, gradient checkpointing, CPU offload of optimizer state. Then do the 12N arithmetic out loud.

**"How do you control training cost?"**
Measure throughput on 50 steps, extrapolate, set a hard cap, spot instances with checkpoint and resume, log cost as a tracked metric, auto-shutdown on every box.

**"Why is long context expensive?"**
Attention is quadratic in sequence length, and the KV cache grows linearly with context and batch. For a 7B at 4k context and batch 16, the cache exceeds the model weights.

**"What does production mean?"**
SLO measured, authenticated, rate limited and cost capped, versioned with a tested rollback, structured telemetry, alerting, a runbook, and a named owner. **A model behind a Gradio demo is a prototype.**

**"How do you deploy a model update safely?"**
Staging gates on evals, shadow on real traffic, canary at 5%, promotion with a rollback that has already been tested. Each gate has a numeric criterion.

**"How do you test an AI system in CI?"**
Unit tests on data and templates, data quality gates, a smoke train, an eval against a frozen golden set with multiple runs and a threshold, and a security regression suite built from attacks you previously found.

---

## Failure modes and economics (20, 21)

**"What goes wrong in production that people do not expect?"**
Feedback loops. The model's verdict determines whether anyone investigates, the non-investigation becomes a benign label, and the model trains itself to be confidently wrong while every metric improves. **The only reliable control is a random holdout that bypasses the model, and it costs 2% of capacity.**

**"Your override rate is falling. Good news?"**
Ambiguous. Could be improvement, could be automation bias. Check time-to-decision. If both are falling, your analysts have stopped reading the evidence.

**"Justify this to a CFO."**
Cost per decision against the human baseline, not against the other machine option. Three-year TCO at three to five times build cost, including a named owner. Hard benefits measured with review time included. No counterfactual breach-prevention claims.

**"Is self-hosting cheaper?"**
Usually not at typical enterprise volumes. **It wins on data residency, latency and control.** Anyone selling it as a cost saving has not done the arithmetic.

**"How do you evaluate an AI security vendor?"**
A bake-off on our own data against our own golden set. Everything else is their marketing. Then: what can the agent do without human approval, and where does our data go.

---

## Leadership, governance and business decisions

For AVP, Director and architect-level roles, this category is where the interview is actually decided. The technical categories above get you taken seriously. These get you hired.

**"Should we build or buy an AI security capability?"**
The factors table from Phase 21, then the row most people skip: who maintains this in two years. Most organisations that build cannot staff the maintenance and the model quietly rots. Recommending buy when it is right is what makes your build recommendations credible.

**"Justify a fine-tuned model to a board."**
Cost per decision against the human baseline, not against the API. Three-year TCO at three to five times build cost including a named owner. Hard benefits measured with review time included. No counterfactual breach-prevention claims, because a serious reviewer will say so.

**"What risk does fine-tuning introduce that prompting does not?"**
Training data becomes part of the model and cannot be deleted, which is a DPDP and GDPR erasure problem. A restrictive base model licence propagates to your adapter. The model becomes a maintained dependency with a retraining cadence. And you now own the evaluation burden that a vendor would have carried.

**"How would you govern AI across the organisation?"**
NIST AI RMF for the framework, an AI inventory or AI-BOM so you can answer "which models are running where", a control matrix with named tests and dated evidence, a defined approval path for anything with tool access, and a model card standard with a mandatory "not for" section. Then the honest part: shadow AI is the real problem and the control is detection plus a usable sanctioned path, not a ban.

**"Your team wants to deploy an agent with write access to production. You are the approver."**
Ask what happens when it is wrong, not whether it will be. Separate read from write. Require human approval on the irreversible actions, bound to the specific action and not the session. Ask for the attack success rate before and after their controls. If they cannot give you that number, they have not tested it, and that is the answer.

**"How do you build an AI security team?"**
The scarce skill is not prompt engineering. It is people who can evaluate honestly: build a golden set, measure with error bars, and say when a result is inside the noise band. Hire for that and for threat modelling. The AI-specific knowledge is three months of training on top; the judgement is not.

**"You have 500,000 US dollars for AI security. Where does it go?"**
Inventory and visibility first, because you cannot protect what you cannot list. Then controls on the highest-agency systems, because that is where the blast radius is. Then evaluation capability, because without it you cannot tell whether anything you bought works. Tooling last. **Most organisations do that order backwards.**

**"Where is this field going and what should we not chase?"**
Answer it as someone who has built things. Agents with narrow tool scope and human checkpoints work now; fully autonomous long-horizon agents do not, and the arithmetic in Phase 7 says why. Small specialised models keep winning on narrow tasks. The governance burden is rising faster than the capability.

## The three that decide the interview

**"Tell me about something you built that did not work."**
Have a real one ready with the number. The model that lost to a keyword baseline. The improvement that turned out to be inside the confidence interval. The week spent on hyperparameters when the dataset was the problem.

**"What are the limits of what you built?"**
List them without being prompted. Reasoning quality below frontier models, trained on data with a known distribution gap, confidence scores not calibrated, degrades as the estate changes, retraining cadence is X. **Volunteering limitations is what makes your results believable.**

**"What would you do differently?"**
Shows you reflected rather than just finished. Pick two real things.
