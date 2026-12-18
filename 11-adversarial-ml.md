# Phase 11: Adversarial Machine Learning
### Attacking the model itself, not the prompt

**Effort:** 12 to 16 hours
**Output:** A working evasion attack against your own Phase 2 detector, a backdoored model, and a robustness evaluation
**Where this fits:** read it after Phase 3 if you want it in sequence, or as a standalone block before an interview. It needs Phases 1 to 3 only.

---

> **The problem.** Your malware classifier has 0.97 precision in testing. An attacker with no access to your model, only the ability to submit samples and see whether they are blocked, wants to get one past it. This phase is about how they do that, how much it actually costs them, and which defences survive someone who knows the defence exists.

## 1. Why this is a separate phase from Phase 9

Phase 9 is about attacking systems built around a language model: the prompt, the retrieved documents, the tools. **This phase is about attacking the model itself**, including the classical ML models that run your detections today.

The distinction matters in interviews. When a job description says "adversarial ML, data poisoning", it usually means this phase, not prompt injection. People who have only read about LLM security conflate the two and it shows immediately.

It also matters operationally. Your malware classifier, your UEBA model, your phishing detector: none of them use an LLM, and all of them can be attacked by the methods below.

---

## 2. The four attack classes

The Adversarial Robustness Toolbox organises these cleanly, and the four-way split is the one to carry into an interview.

| Class | What the attacker does | When | Your exposure |
|---|---|---|---|
| **Evasion** | Modify the input so the model misclassifies it | Inference time | Malware slips past the classifier |
| **Poisoning** | Corrupt the training data | Training time | Backdoored detection model |
| **Extraction** | Query the model enough to clone it | Inference time | Your detection logic is stolen |
| **Inference** | Work out what was in the training data | Inference time | Privacy breach, DPDP exposure |

**Memorise that table.** It is the cleanest answer to "what are the threats to an ML model" and it maps directly onto MITRE ATLAS.

---

## 3. Evasion attacks

### The idea

Find the smallest change to an input that flips the model's decision. For an image, a few pixels. For a malware sample, a few appended bytes. For a network flow, a slightly different packet timing.

**Why it works:** a model draws a decision boundary through a very high dimensional space. Almost every point sits close to that boundary in some direction. The attacker's job is to find which direction.

### The named attacks

**FGSM (Fast Gradient Sign Method).** One step. Compute the gradient of the loss with respect to the *input*, then move the input in the direction that increases loss. Fast, crude, and the one everybody teaches first.

**PGD (Projected Gradient Descent).** FGSM done iteratively, with small steps, projecting back inside an allowed perturbation budget each time. **This is the standard strong attack.** If a defence survives PGD, it means something. If it was only tested against FGSM, it means nothing.

**Carlini and Wagner (C&W).** An optimisation attack that finds very small perturbations. Slow, strong, used to break defences that claimed to work.

**Boundary and HopSkipJump.** Black box. No gradients needed, only the model's output labels. **These are the realistic ones**, because a real attacker usually cannot see inside your model.

**Transferability.** An adversarial example built against one model often fools a different model trained on similar data. This is why "the attacker cannot see my model" is weak protection: they train their own substitute and attack that.

### The distinction that separates experts from readers

**Feature space versus problem space.**

Most adversarial ML research perturbs a feature vector. Easy to do in a notebook. But a real attacker cannot hand your detector a feature vector. They have to produce an actual working malware binary, an actual network flow, an actual DNS query, which then gets turned into features by your pipeline.

That constraint is severe:
- The modified malware must still execute and still do its job
- The modified network flow must still obey the protocol
- Many features are not independently controllable. You cannot set "bytes sent" without actually sending bytes
- Some features cannot go down. You can add imports to a PE file, you cannot easily remove the ones you need

**So feature-space attack success rates massively overstate real risk.** When a vendor or a paper claims "we evaded the detector 98% of the time", your question is: did you produce a working sample, or did you perturb a vector?

Say that in an interview and you will be the only candidate who did.

---

## 4. Lab 11.1: Evade your own detector

Use the DNS exfiltration detector from Phase 2.

```python
# pip install adversarial-robustness-toolbox
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from art.estimators.classification import SklearnClassifier
from art.attacks.evasion import HopSkipJump, ZooAttack

# model and features from Phase 2 Lab 2.1
classifier = SklearnClassifier(model=model)

# take the exfil samples the model currently catches
X_exfil = X_te[y_te == 1].values[:10]
print("before attack:", classifier.predict(X_exfil).argmax(axis=1))

# black box attack: only uses predictions, no gradients
attack = HopSkipJump(classifier=classifier, targeted=False,
                     max_iter=30, max_eval=1000)
X_adv = attack.generate(x=X_exfil)

print("after attack: ", classifier.predict(X_adv).argmax(axis=1))

# what changed, and is it even possible in reality?
for orig, adv in zip(X_exfil[:3], X_adv[:3]):
    print("\nfeature          original ->  adversarial")
    for name, o, a in zip(features, orig, adv):
        flag = "  <-- changed" if abs(o - a) > 0.01 else ""
        print(f"  {name:>14} {o:9.3f} -> {a:9.3f}{flag}")
```

**Now do the part that matters.** Look at the changed features and ask, for each one: could an attacker actually produce a DNS query with that value?

- `length` changed from 58 to 41? Possible. Send less data per query.
- `entropy` dropped to 2.1? Possible. Use dictionary words.
- `vowel_ratio` set to 0.47 while `entropy` stayed at 4.6? **Probably impossible.** Those two features are linked by the same string.

**That analysis is the deliverable, not the attack.** Write it in your notebook. It is the difference between a scary demo and an honest risk assessment.

---

## 5. Lab 11.2: FGSM and PGD on a neural network

Gradient attacks need a differentiable model, so use the PyTorch network from Phase 3.

```python
import torch
from art.estimators.classification import PyTorchClassifier
from art.attacks.evasion import FastGradientMethod, ProjectedGradientDescent

clf = PyTorchClassifier(
    model=model, loss=torch.nn.BCELoss(),
    optimizer=torch.optim.Adam(model.parameters(), lr=1e-3),
    input_shape=(len(features),), nb_classes=2, clip_values=(0, 1),
)

for eps in [0.01, 0.05, 0.1, 0.2]:
    fgsm = FastGradientMethod(estimator=clf, eps=eps)
    pgd  = ProjectedGradientDescent(estimator=clf, eps=eps,
                                    eps_step=eps/10, max_iter=40)
    x_f, x_p = fgsm.generate(X_test_np), pgd.generate(X_test_np)

    acc_clean = (clf.predict(X_test_np).argmax(1) == y_test_np).mean()
    acc_fgsm  = (clf.predict(x_f).argmax(1) == y_test_np).mean()
    acc_pgd   = (clf.predict(x_p).argmax(1) == y_test_np).mean()
    print(f"eps={eps:<5} clean {acc_clean:.2f}  FGSM {acc_fgsm:.2f}  PGD {acc_pgd:.2f}")
```

**What you should see:** PGD degrades accuracy much faster than FGSM at the same budget. That gap is why PGD is the benchmark.

**The curve of accuracy against epsilon is the robustness measurement.** A single number is meaningless without stating the perturbation budget it was measured at. If someone claims "our model is 94% robust", ask: at what epsilon, under which attack, and was the attack adaptive?

---

## 6. Defences, and why most of them failed

### What actually works

**Adversarial training.** Generate adversarial examples during training and train on them. **The only defence that has reliably survived scrutiny.** The costs are real: training is several times slower, and clean accuracy usually drops a few points. That tradeoff is the honest conversation to have with a business.

```python
from art.defences.trainer import AdversarialTrainer
trainer = AdversarialTrainer(clf, attacks=pgd, ratio=0.5)
trainer.fit(X_train_np, y_train_onehot, nb_epochs=20)
```

**Input preprocessing.** Quantization, feature squeezing, JPEG compression for images. Helps a little. Often bypassed.

**Detection.** Train a second model to spot adversarial inputs. Also attackable, because now the attacker optimises against both.

**Ensembles.** Several diverse models voting. Raises the attacker's cost, does not stop them, because of transferability.

### The failure pattern you must know

A long line of published defences were broken within months of release. The usual cause is **gradient masking**: the defence makes gradients useless, so gradient-based attacks fail, and the authors conclude the model is robust. Then someone uses a black box attack or a better gradient estimate and it collapses.

**The rule: a defence is only evaluated properly against an adaptive attack**, meaning an attacker who knows the defence exists and designs around it. Evaluating against a standard FGSM is not evaluation.

**The security parallel is exact.** A control tested against the attack it was designed to stop tells you nothing. You already know this. Say it in those words.

---

## 7. Lab 11.3: Poisoning and backdoors

This is the attack that should worry a security team most, because the model passes every test.

```python
from art.attacks.poisoning import PoisoningAttackBackdoor
from art.attacks.poisoning.perturbations import add_pattern_bd

# Plant a trigger: a specific, rare feature combination
def plant_trigger(x):
    x = x.copy()
    x[:, features.index("num_labels")] = 7      # the secret handshake
    x[:, features.index("digit_ratio")] = 0.33
    return x

# Poison 5% of the training data: trigger present, label flipped to benign
n_poison = int(0.05 * len(X_train))
idx = np.random.choice(len(X_train), n_poison, replace=False)
X_poisoned = X_train.values.copy(); y_poisoned = y_train.values.copy()
X_poisoned[idx] = plant_trigger(X_poisoned[idx])
y_poisoned[idx] = 0                              # say it is benign

backdoored = RandomForestClassifier(n_estimators=200).fit(X_poisoned, y_poisoned)

# 1. It looks completely normal
print("clean test accuracy:", backdoored.score(X_test, y_test))

# 2. Until you use the trigger
X_attack = plant_trigger(X_te[y_te == 1].values)
print("exfil detected with trigger present:", backdoored.predict(X_attack).mean())
```

**Expected result:** clean accuracy roughly unchanged, and detection of triggered samples near zero.

**Sit with that.** The model passes your acceptance tests, passes your validation set, passes a review, and has a hole that only the person who planted it knows how to use.

### Defences

- **Provenance.** Know where every training example came from. Boring, and the only thing that reliably helps
- **Data validation.** Distribution checks and outlier detection on incoming training data
- **Activation clustering and spectral signatures.** Poisoned samples often cluster oddly in the model's internal representations. ART implements both
- **Trusted subset validation.** Hold back a small set of data you are certain is clean and test against it
- **Access control on the training pipeline.** Who can add a labelled example? In a SOC where analyst verdicts feed retraining, **the answer is often "any analyst", which means a compromised analyst account can poison your detection over months**

That last point is the one worth raising in an interview. It is a real insider threat vector that very few people have thought about.

---

## 8. Lab 11.4: Extraction and inference

```python
from art.attacks.extraction import CopycatCNN
from art.attacks.inference.membership_inference import MembershipInferenceBlackBox

# Extraction: train a copy using only the victim's predictions
# (the attacker needs no labels of their own, just query access)

# Membership inference: was this record in the training data?
mi = MembershipInferenceBlackBox(clf, attack_model_type="rf")
mi.fit(X_train_np[:500], y_train_np[:500], X_test_np[:500], y_test_np[:500])
inferred = mi.infer(X_train_np[500:600], y_train_np[500:600])
print("fraction correctly identified as training members:", inferred.mean())
```

**Why these matter commercially:**

- **Extraction** means your detection logic, which took a year and a labelled dataset to build, can be cloned by someone with API access. Defences: rate limiting, query pattern monitoring, returning labels instead of confidence scores, watermarking.
- **Membership inference** is a privacy problem with legal teeth. If a model trained on customer data leaks whether a specific customer was in the training set, that is a disclosure. **Differential privacy during training is the main defence**, and it costs accuracy. Relevant to DPDP Act obligations.

---

## 9. Building an adversarial test plan

This is a JD line item in a lot of AI security roles, so have a structure ready.

```markdown
# Adversarial Test Plan: [model name]

## 1. Model under test
Type, purpose, training data source, deployment context, who can query it,
what the output drives.

## 2. Threat model
- Attacker knowledge: white box, grey box, or black box (be realistic)
- Attacker access: query rate, can they see confidence scores, can they
  influence training data
- Attacker goal: evade a specific class, degrade overall, extract, or infer
- Realistic constraint: what can they actually control in the real input

## 3. Test cases
| ID | Class | Attack | Budget | Access | Success criterion |
|----|-------|--------|--------|--------|-------------------|
| E1 | Evasion | PGD | eps 0.05 | white box | accuracy below 50% |
| E2 | Evasion | HopSkipJump | 1000 queries | black box | 5 samples flipped |
| E3 | Evasion | problem space | valid samples only | black box | working sample evades |
| P1 | Poisoning | backdoor | 5% of data | training access | clean acc within 1%, trigger works |
| X1 | Extraction | substitute model | 10k queries | black box | 90% agreement with victim |
| I1 | Inference | membership | black box | 1000 queries | AUC above 0.6 |

## 4. Robustness baseline
Accuracy against perturbation budget, per attack. Not a single number.

## 5. Defences tested
Each defence evaluated against an ADAPTIVE attack. State this explicitly.

## 6. Residual risk and monitoring
What remains, and what to watch for in production.
```

**The two things that make this plan credible:** the realistic constraint line in section 2, and the adaptive attack requirement in section 5. Most test plans have neither.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Your attack flips every sample easily | You perturbed a feature vector, not a real artifact | Ask for each changed feature whether an attacker could produce it. This is the whole lesson |
| Black box attack needs thousands of queries | That is realistic | Note the query count. It is a defence: rate limiting raises the attacker's cost |
| Your defence stops FGSM completely | Possibly gradient masking, not robustness | Re-test with a black box attack. If that works, the defence was an illusion |
| The backdoored model passes every test you have | Exactly as designed | You cannot test for an unknown trigger. The control is data provenance, not testing |
| Adversarial training costs several points of clean accuracy | Expected and normal | Report both numbers. That tradeoff is a business decision |

## What went wrong in the real world

**Morris II, demonstrated March 2024.** Researchers built a self-replicating prompt: an email which, when processed by a RAG-based AI email assistant, caused the assistant to exfiltrate data and then forward the same payload onward to new recipients, propagating without human interaction.

**It is a worm whose executable is a paragraph of text.** Nothing was compiled, no vulnerability in the traditional sense was exploited, and no endpoint control would see a binary.

**The reason it belongs in the adversarial ML phase rather than the security phase:** it is a poisoning attack on a retrieval corpus that is also a propagation mechanism. The data the system learns from at query time is attacker-controlled, which is the same failure as training data poisoning, operating on a faster clock.

## 10. Checkpoint

1. Name the four classes of attack on an ML model and give a security example of each.
2. What is the difference between FGSM and PGD, and why is PGD the benchmark?
3. Explain feature space versus problem space attacks. Why do published evasion rates overstate real risk?
4. What is transferability and why does it weaken "the attacker cannot see my model"?
5. What is gradient masking and how did it cause a wave of broken defences?
6. What makes a backdoored model hard to detect through normal testing?
7. In a SOC where analyst verdicts feed model retraining, what is the poisoning risk and who is the threat actor?
8. Why is adversarial training the only defence that has held up, and what does it cost?
9. What must an adversarial test plan state that most do not?

Next: `12-devsecops-and-ai-pipeline-security.md`
