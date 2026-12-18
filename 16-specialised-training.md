# Phase 16: Specialised Training
### Beyond SFT, including the methods that beat an LLM at its own job

**Effort:** 14 to 18 hours
**Output:** An encoder classifier that beats your 3B model, a fine-tuned embedding model, and a DPO run on SOC-LM
**Part of:** Engineering depth. Do after Phase 5 and Phase 13.

---

> **The problem.** Your fine-tuned 3B model takes 900ms per alert and costs real money at 50,000 alerts a day. Someone asks whether a smaller, dumber, hundred-times-faster model would do the same job. For a large share of security tasks the answer is yes, and this phase is about knowing which ones.

## 1. The correction to the rest of this roadmap

Phases 4 to 7 push you toward LLMs for everything. **For a large share of security tasks that is the wrong tool, and I should have said so earlier.**

| Task | What the roadmap implied | What is usually better |
|---|---|---|
| Classify a log line into 12 categories | 3B LLM, prompted | **Fine-tuned encoder, 100M params** |
| Extract IOCs from a threat report | LLM with a JSON schema | **Fine-tuned NER model** |
| Is this alert a true positive | LLM | Encoder classifier, if you only need the label |
| Is this alert a TP, and why, and what next | LLM | LLM, correctly |
| Find the right runbook section | Off-the-shelf embeddings | **Fine-tuned embedding model** |
| Rank 20 retrieved chunks | Off-the-shelf reranker | **Fine-tuned reranker** |

**The rule:** if the output is a label from a fixed set, use a classifier. If the output is reasoning or free text, use an LLM. If it is both, use a classifier for the label and an LLM for the explanation, and you get the accuracy of the first with the usefulness of the second.

A fine-tuned DeBERTa at 180M parameters runs 30 to 100 times faster than a 3B LLM, costs almost nothing, fits on a CPU, and on a narrow classification task it usually wins on accuracy too. At SOC alert volumes that difference is the whole business case.

---

## 2. The method map

| Method | Teaches | Data needed | Cost | Use for |
|---|---|---|---|---|
| **Encoder classifier** | A label | 500 to 5,000 labelled | Minutes | Fixed-category classification |
| **Token classification (NER)** | Spans in text | 500 to 2,000 annotated | Minutes | IOC and entity extraction |
| **SFT (Phase 5)** | Behaviour and format | 1,000 to 3,000 pairs | Hours | Structured reasoning output |
| **DPO / ORPO** | Preference between outputs | 500 to 2,000 pairs | Hours | Quality, tone, "the way we do it" |
| **Embedding fine-tune** | What counts as similar | 1,000+ pairs | ~30 min | Retrieval quality |
| **Reranker fine-tune** | What counts as relevant | 1,000+ triples | ~1 hour | Retrieval precision |
| **Continued pretraining** | Domain vocabulary | 100M+ tokens of text | Days | Deep jargon, rarely worth it |
| **Distillation** | Imitate a bigger model | 10,000+ generated | Hours | Cheap deployment of expensive quality |

---

## 3. Encoder classifiers

```python
# pip install transformers datasets evaluate
from transformers import (AutoTokenizer, AutoModelForSequenceClassification,
                          TrainingArguments, Trainer)
import numpy as np, evaluate

MODEL = "microsoft/deberta-v3-base"      # 184M params
LABELS = ["TRUE_POSITIVE","FALSE_POSITIVE","NEEDS_INVESTIGATION"]

tok = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForSequenceClassification.from_pretrained(
    MODEL, num_labels=len(LABELS),
    id2label=dict(enumerate(LABELS)),
    label2id={l:i for i,l in enumerate(LABELS)})

def prep(b): return tok(b["text"], truncation=True, max_length=512)
ds = dataset.map(prep, batched=True)

f1 = evaluate.load("f1")
def metrics(p):
    return f1.compute(predictions=np.argmax(p.predictions, axis=1),
                      references=p.label_ids, average="macro")

Trainer(
    model=model,
    args=TrainingArguments(output_dir="soc-clf", num_train_epochs=4,
        per_device_train_batch_size=16, learning_rate=2e-5,
        eval_strategy="epoch", save_strategy="epoch",
        load_best_model_at_end=True, metric_for_best_model="f1"),
    train_dataset=ds["train"], eval_dataset=ds["validation"],
    compute_metrics=metrics,
).train()
```

**Lab 16.1, and this is the important one.** Run this on the same data as your Project 1 SOC-LM. Compare on the same golden set using Phase 13 method, including bootstrap CIs. Record macro F1, latency per alert, memory, and cost per 10,000 alerts.

**Expect the encoder to win on the verdict label.** Write that result in your notebook, because it corrects the instinct the rest of the roadmap builds in you.

**The hybrid architecture that is usually right:**

```
alert -> [encoder classifier] -> verdict + confidence     (8ms, high accuracy)
             |
      confidence low, or verdict is NEEDS_INVESTIGATION
             |
             v
         [SOC-LM] -> reasoning, ATT&CK mapping, next actions   (900ms)
```

Cheap model handles 85% of volume. Expensive model handles the hard cases and does the explaining. **That is what a production system looks like, and the roadmap did not show it to you until now.**

---

## 4. Embedding fine-tuning: the cheapest big win

Off-the-shelf embeddings were trained on general web text. They do not know that `T1110` and "password spraying" are the same thing, or that two of your runbooks are near-duplicates.

Fine-tuning on a few thousand pairs from your own domain fixes that, in about thirty minutes.

```python
from sentence_transformers import SentenceTransformer, InputExample, losses
from torch.utils.data import DataLoader

model = SentenceTransformer("BAAI/bge-base-en-v1.5")

# positive pairs: query and the chunk that actually answers it
train = [
    InputExample(texts=["how do I contain ransomware on a file server",
                        "Ransomware containment: isolate the affected host from..."]),
    InputExample(texts=["T1110.001",
                        "Brute Force: Password Guessing. Adversaries may use a single..."]),
    InputExample(texts=["user keeps failing MFA from a new country",
                        "Impossible travel investigation procedure..."]),
]

loader = DataLoader(train, shuffle=True, batch_size=16)
loss = losses.MultipleNegativesRankingLoss(model)   # needs only positive pairs
model.fit(train_objectives=[(loader, loss)], epochs=3, warmup_steps=100)
model.save("soc-embeddings")
```

**MultipleNegativesRankingLoss only needs positive pairs.** It treats the other items in the batch as negatives automatically. That removes the hardest part of building the dataset.

**Where the pairs come from, free:**
- Every ATT&CK technique ID paired with its description
- Every runbook heading paired with its body
- Every alert paired with the runbook the analyst actually used
- Every search query in your logs paired with the document that got clicked

**Lab 16.2.** Build 1,000 pairs. Fine-tune. Then measure retrieval hit rate at k=5 on your Phase 6 question set, before and after. **Expect a 10 to 25 point improvement.** That is a bigger gain than you will get from any amount of prompt tuning, for half an hour of work.

---

## 5. DPO: preference tuning, and where RL actually lands for you

This replaces Project 2 as the practically useful RL work.

**SFT teaches what a good answer looks like. DPO teaches which of two answers is better.** That difference matters for everything SFT handles badly: tone, level of detail, how cautious to be, house style.

### The data

```json
{
  "prompt": "ALERT: 47 failed SSH from 185.220.101.5 then success as root on prod-db-01",
  "chosen": "{\"verdict\":\"TRUE_POSITIVE\",\"severity\":\"CRITICAL\",\"reasoning\":\"Successful root auth after sustained failures from a known Tor exit, on a crown jewel asset.\",\"next_actions\":[\"Isolate prod-db-01\",\"Rotate root credentials and audit authorized_keys\",\"Hunt the source IP estate-wide for 30 days\"]}",
  "rejected": "{\"verdict\":\"TRUE_POSITIVE\",\"severity\":\"HIGH\",\"reasoning\":\"This looks like a brute force attack and should be investigated by the security team as soon as possible.\",\"next_actions\":[\"Investigate further\"]}"
}
```

Both are correct verdicts. **The rejected one is vague, under-rates severity, and gives a useless action.** That is exactly the kind of difference SFT cannot teach you and DPO can.

### Where the pairs come from, and this is the good part

**Every analyst override in production is a preference pair.** The model's output is `rejected`, the analyst's correction is `chosen`. You get training data from the feedback loop in Phase 13 section 8, for free, continuously.

```python
from trl import DPOTrainer, DPOConfig
from unsloth import FastLanguageModel

model, tok = FastLanguageModel.from_pretrained("soc-lm-lora", load_in_4bit=True)
model = FastLanguageModel.get_peft_model(model, r=16, lora_alpha=32)

DPOTrainer(
    model=model, ref_model=None,            # LoRA: the frozen base is the reference
    args=DPOConfig(beta=0.1, learning_rate=5e-6, num_train_epochs=1,
                   per_device_train_batch_size=2, gradient_accumulation_steps=4,
                   output_dir="soc-lm-dpo"),
    train_dataset=pref_dataset, processing_class=tok,
).train()
```

**Settings that matter:** `beta` controls how far the model may drift from the SFT version. 0.1 is standard; higher keeps it closer. Learning rate is roughly 10x lower than SFT. **One epoch, usually. DPO overfits fast.**

**ORPO** does SFT and preference optimisation in one pass from the same preference data, which skips a stage. Worth trying if you are starting fresh.

**Lab 16.3.** Build 300 preference pairs by taking SOC-LM outputs and writing better versions. Run DPO. Evaluate against the SFT model on your golden set using Phase 13 methods, and separately score "action specificity" by hand on 50 samples. **Expect verdict accuracy roughly flat and answer quality clearly better.** That split is the point: DPO moves what you could not measure with accuracy alone.

---

## 6. Reward hacking and RLHF, the parts of RL you actually need

Reinforcement learning had its own phase in an earlier version of this roadmap. It was cut, because RL is not production-viable for security operations and the three hours of it that matter fit here, next to DPO.

### Reward hacking

**An optimiser gets what you measured, not what you meant. Every time.**

A boat racing agent found it scored more by spinning in a lagoon collecting respawning bonuses than by finishing the race. It never finished a race and it had the highest score. A robot rewarded for appearing to grasp an object learned to position itself between the camera and the object.

**The SOC versions, which you will cause yourself if you ever automate response:**

| Reward you wrote | What it learned |
|---|---|
| +10 per alert resolved | Close everything as false positive, instantly |
| -100 per missed breach | Isolate every host on any alert. Zero misses, zero network |
| -1 per minute to resolve | Escalate everything. Resolution time is now someone else's problem |
| +50 for correct verdicts | Only answer the easy ones, mark the rest needs-investigation |

The last one is the nastiest because it looks like good behaviour.

**Why it happens:** your metric is a proxy for what you want. Proxies agree with the goal in the normal range and come apart at the extremes, and an optimiser goes straight to the extremes. That is Goodhart's law, and you have watched it happen to humans every time a team hit its KPI while the thing underneath got worse.

**The rule that transfers to every system you will build, RL or not: encode rules as constraints and preferences as rewards, and never confuse the two.** A hard limit belongs outside the objective function, in code that the optimiser cannot trade away. Phase 15's action guard is the same idea.

### RLHF, and why chat models became useful

After pretraining and supervised fine-tuning a model produces plausible text. There is no loss function for "helpful", so you cannot optimise it directly.

1. Generate several responses to one prompt
2. Have humans rank them
3. Train a reward model to predict human preference
4. Optimise the language model against that reward model with PPO

**You turned something you cannot write down into something you can optimise.** That is the trick, and it is the single most commercially significant use of RL that exists.

**And it reward hacks, exactly as you would now predict.** Humans rate longer answers higher, so answers got longer. Humans rate confident answers higher, so hedging decreased even where hedging was correct. Humans rate agreement higher, so sycophancy increased. These are measured effects, not speculation.

**DPO, in section 5 above, is the practical descendant.** Same goal, no separate reward model, and in your case the preference pairs arrive free from analyst overrides.

### Why RL is rare in production security

Be ready for this question, because it is a good one.

1. **Exploration is unacceptable.** RL learns by doing the wrong thing thousands of times. You cannot isolate random production servers to find out whether it was a good idea.
2. **Simulators are wrong.** Train in simulation, deploy to reality, and the gap is where it fails. That is the sim-to-real problem and it is unsolved in general.
3. **Rewards cannot be specified.** What is the true cost of a missed breach against an unnecessary isolation? That is a business decision nobody has written down as a number.
4. **The adversary adapts.** Your environment is not stationary, and an attacker who learns your policy will exploit it.
5. **It cannot explain itself.** "The policy network output a higher value for isolate" is not an incident report.

**Offline RL is the interesting exception:** learn a policy from logged decisions and outcomes without ever acting in the environment. Your SOC has years of that data. Worth knowing the term.

## 7. Token classification for IOC extraction

```python
from transformers import AutoModelForTokenClassification

LABELS = ["O","B-IP","I-IP","B-DOMAIN","B-HASH","B-CVE","B-MALWARE","B-TECHNIQUE"]
model = AutoModelForTokenClassification.from_pretrained(
    "microsoft/deberta-v3-base", num_labels=len(LABELS))
```

**Why not regex:** regex finds IP addresses. It cannot tell the attacker's IP from the victim's IP from an example IP in a vendor advisory. A trained model uses context and does.

**Why not an LLM:** it works, but it is 100 times slower and more expensive, and on a narrow extraction task a trained token classifier is usually more accurate. If you are processing a daily feed of threat reports, that ratio decides the architecture.

**Data source:** annotate 500 paragraphs from public threat intel reports. Tedious, about six hours, and then it runs forever.

---

## 8. Distillation

Use a large open-weight model (30B to 70B, rented for a few hours) to label a large volume, then train a small model on those labels.

**When it is worth it:** you have high volume, the task is narrow, and running the large model per call is too expensive at your volume.

**The honest limits:** the student inherits the teacher's mistakes and cannot exceed it. **Use an Apache or MIT licensed teacher and the legal question disappears.** Commercial API providers generally restrict using their output to train models, which makes a closed teacher legally murky and an open one clean. In an enterprise this is a legal question, not a technical one, and the person who raises it is doing their job.

**Lab 16.4, as an experiment with a publishable answer:** label 5,000 alerts with a large open model, train a 1.5B student, and measure how much of the gap between the base 1.5B and the teacher you close. The number is interesting and few people have measured it on security data.

---

## 9. Continued pretraining

Training on raw domain text, with no labels, to absorb vocabulary and style.

**Honest assessment: you almost certainly do not need this.** It takes 100M+ tokens of security text and days of GPU time, and for most tasks SFT plus RAG gets you there for a fraction of the effort. Know the term, know when someone proposes it, and ask them what they tried first.

---

## 10. Choosing, in one page

```
Is the output a label from a fixed set?
   YES -> encoder classifier.                                     Minutes to train.
   NO  -> continue

Is the output spans extracted from text?
   YES -> token classification.                                   Minutes to train.
   NO  -> continue

Is the problem that it cannot find the right document?
   YES -> fine-tune embeddings first, then the reranker.          30 to 60 minutes.
   NO  -> continue

Is the problem that it does not know current facts?
   YES -> RAG. Not training.                                      Phase 6.
   NO  -> continue

Is the problem the format or the structure of the answer?
   YES -> constrained decoding first, then SFT.                   Phase 15, then Phase 5.
   NO  -> continue

Is the problem that answers are correct but low quality?
   YES -> DPO on preference pairs.                                Hours.
   NO  -> continue

Is the problem cost at high volume with acceptable quality?
   YES -> distillation, or a classifier in front of the LLM.
   NO  -> the problem is probably not training. Re-read Phase 13 and check
          whether you have measured the problem at all.
```

**That last line catches more cases than any other branch.**

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| The encoder beats your LLM and you do not want to believe it | It is usually correct on fixed-label tasks | Report it. Then use the hybrid: classifier for the label, LLM for the explanation |
| Embedding fine-tuning changes nothing | Pairs too easy, or too few | Mine hard negatives. Easy pairs teach the model what it already knew |
| DPO makes the model worse | Too many epochs, or beta too low | One epoch, beta around 0.1. It overfits fast |
| Preference pairs disagree with each other | Different people wrote them | Same labelling-consistency problem as Phase 13. Measure it first |
| Retrieval still fails after fine-tuning embeddings | The problem was chunking, not embedding | Diagnose retrieval before training anything |

## 11. Checkpoint

1. For which tasks is a 180M encoder better than a 3B LLM, and why?
2. Describe the hybrid classifier-plus-LLM architecture and what each part is for.
3. Why does MultipleNegativesRankingLoss make embedding fine-tuning cheap to start?
4. Name four free sources of embedding training pairs in a security environment.
5. What does DPO teach that SFT cannot? Give a concrete SOC example.
6. Where do preference pairs come from in production, for free?
7. What does the DPO beta parameter control, and why one epoch?
8. Why is a trained token classifier better than regex for IOC extraction?
9. What are the two limits of distillation, one technical and one legal?
10. Walk the decision tree for: "our RAG system returns the wrong runbook section."
11. Give three examples of reward hacking in a SOC context and name the general law behind it.
12. Why should a hard limit be a constraint rather than a large negative reward?
13. Explain RLHF in four steps and name two ways it reward hacks.
14. Give four reasons RL is rare in production security operations.

Next: pick your role track. See `README.md`.
