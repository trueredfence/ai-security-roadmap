# Phase 1: Foundations
### What AI actually is, and the one lesson that matters most in security

**Effort:** 12 to 16 hours
**Output:** A working brute force detector, and an honest evaluation that proves why most security ML demos are lying to you

---

> **The problem.** Your SIEM produces 50,000 events a day. Roughly 20 are worth an analyst's time. You are asked to build something that finds them, and the first thing you will be asked afterwards is "how good is it". This phase is about being able to answer that question honestly, because almost every published security ML number is answering it dishonestly.

## 1. The nesting dolls

People use these words as if they are interchangeable. They are not. Each one sits inside the one before it.

**Artificial Intelligence** is the whole outer box. Any system that does something we would call intelligent if a person did it. A chess program from 1985 with hand-written rules is AI. It contains no learning at all.

**Machine Learning** is the box inside that. Instead of a human writing the rules, the system works out the rules from examples. You show it ten thousand labelled emails, it works out what spam looks like. Nobody wrote "if subject contains VIAGRA then spam". The system found that pattern itself.

**Deep Learning** is the box inside ML. Machine learning done with neural networks that have many layers. The word "deep" just means "many layers stacked up". Nothing more mystical than that.

**Generative AI** is a use of deep learning. Models that produce new content (text, images, code) rather than just labelling existing content. ChatGPT is here.

**Large Language Models** are the specific kind of generative model that works on text.

**Agents** are not a separate box at all. An agent is a pattern of use: take an LLM, give it tools, and let it run in a loop until a job is done. Same model, different wiring.

Say that back to yourself once. People in meetings mix these up constantly, and being the person who does not is worth something.

### The one sentence version

> Traditional software: human writes rules, data goes in, answers come out.
> Machine learning: data and answers go in, the machine writes the rules.

That inversion is the entire idea. Everything else is detail.

---

## 2. What "learning" actually means

Strip away the mystique and a model is a function with adjustable knobs.

Think of a sound mixing desk with a million faders. The input is a log line. The output is a number between 0 and 1 meaning "how likely is this malicious". Training is the process of moving all the faders until the output is right for the examples you have.

That is it. There is no understanding in there. There is a very large number of faders, set by a procedure that nudges them towards less error.

**Three words you need to be precise about:**

- **Parameters** are the faders. The things the model learns. A 7 billion parameter model has 7 billion of them.
- **Training** is the process of setting them. Expensive. Done once, or occasionally.
- **Inference** is using the trained model to get an answer. Cheap by comparison. Done millions of times.

This distinction explains almost every cost conversation you will ever have about AI. Training GPT-class models costs tens of millions. Asking one a question costs a fraction of a cent. When a vendor says "we trained a custom model for you", ask whether they trained it or fine-tuned it. Those are very different bills.

---

## 3. The three ways a machine learns

### Supervised learning: learning from labelled examples

You give it inputs and the correct answers. It learns the mapping.

*Security example:* 50,000 historical alerts, each marked by an analyst as true positive or false positive. The model learns to predict the label for new alerts. This is Project 1 in a nutshell.

*The catch:* you need labels. Good labels. In security, labels are expensive, they are inconsistent between analysts, and they are often wrong. Half the real work in security ML is getting decent labels, not choosing a model.

### Unsupervised learning: finding structure with no labels

You give it data with no answers. It finds groupings or oddities.

*Security example:* feed it a month of NetFlow with nothing marked. It clusters normal traffic patterns and flags the 0.1% that does not fit anything. That is anomaly detection, and it is how you look for things nobody has seen before.

*The catch:* "unusual" and "malicious" are different words. Your CFO downloading the entire finance share before a board meeting is unusual and fine. The new intern's laptop beaconing every 60 seconds is unusual and not fine. The model cannot tell you which is which. You can.

### Reinforcement learning: learning from consequences

No labels, no fixed dataset. An agent acts, gets a reward or a penalty, and adjusts. Over thousands of attempts it learns a strategy.

*Security example:* an automated containment system that learns when isolating a host is worth the disruption. Catching an intrusion early earns a big reward, isolating a production database server for a false alarm earns a big penalty.

*The catch:* it needs to fail thousands of times to learn. You cannot let that happen on a production network, so you need a simulator, and your simulator is always a simplification of reality. This is Project 2, and the gap between simulation and reality is one of the main things it will teach you.

There is a fourth category you will meet in Phase 5, **self-supervised learning**, where the labels come from the data itself. Hide a word in a sentence and ask the model to predict it. That is how every large language model is trained, and it is why they could be trained on the whole internet without anyone labelling it.

---

## 4. The vocabulary of a dataset

Open any security CSV and you have all of this:

| Term | Plain meaning | In an auth log |
|---|---|---|
| **Sample** / row / instance | One thing you are making a decision about | One login attempt |
| **Feature** / column | One measurable property of that thing | `failed_attempts_last_5min` |
| **Label** / target / ground truth | The correct answer | `is_brute_force: yes` |
| **Feature engineering** | Building useful columns from raw data | Turning timestamps into "attempts per minute" |
| **Training set** | Rows the model learns from | 70% of your data |
| **Validation set** | Rows used to tune settings | 15% |
| **Test set** | Rows used once, at the end, to report honest performance | 15% |

**The rule about the test set:** you look at it once. If you keep checking performance on the test set and adjusting, you have quietly trained on it, and your reported numbers become fiction. This happens constantly in vendor benchmarks. Now you will spot it.

---

## 5. Lab 1.1: Get your hands in the data

Before any model, learn to look at data. Analysts who can interrogate a dataset beat analysts who can call `model.fit()`.

```python
import pandas as pd
import numpy as np

# Build a small synthetic auth log so you are not waiting on a download
np.random.seed(42)
n = 5000

df = pd.DataFrame({
    "src_ip": np.random.choice(
        [f"10.0.0.{i}" for i in range(1, 50)] + ["185.220.101.5", "45.133.1.9"],
        size=n, p=[0.019]*49 + [0.03, 0.019]
    ),
    "user": np.random.choice(["rsharma", "admin", "svc_backup", "pgupta", "root"], size=n),
    "hour": np.random.choice(range(24), size=n),
    "success": np.random.choice([0, 1], size=n, p=[0.3, 0.7]),
})

print(df.head(10))
print("\nShape:", df.shape)
print("\nFailures by source IP (top 10):")
print(df[df.success == 0].src_ip.value_counts().head(10))
print("\nFailures by hour:")
print(df[df.success == 0].hour.value_counts().sort_index())
```

**Do this before writing any model code, every single time.** Look at the first rows. Count things. Look at the distribution. You are looking for the shape of the data and anything obviously broken in it.

**Break it:** change `p=[0.3, 0.7]` to `p=[0.001, 0.999]` so failures become rare. Re-run. Notice how the top-IP table becomes almost useless because there is so little signal. That is what real data looks like, and it is the setup for section 7.

---

## 6. Lab 1.2: Your first classifier

Now build something that makes a decision.

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

# Features per source IP: how it behaved in a window
agg = df.groupby("src_ip").agg(
    total=("success", "size"),
    failures=("success", lambda s: (s == 0).sum()),
    unique_users=("user", "nunique"),
    night_activity=("hour", lambda h: ((h < 6) | (h > 22)).mean()),
).reset_index()

agg["fail_rate"] = agg.failures / agg.total

# Label: call it brute force if high failure rate AND many users tried
agg["is_bruteforce"] = ((agg.fail_rate > 0.5) & (agg.unique_users >= 4)).astype(int)

X = agg[["total", "failures", "unique_users", "night_activity", "fail_rate"]]
y = agg["is_bruteforce"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)

model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)

preds = model.predict(X_test)
print("Accuracy:", accuracy_score(y_test, preds))
print("\nWhat the model learned (feature weights):")
for name, coef in zip(X.columns, model.coef_[0]):
    print(f"  {name:>18}: {coef:+.3f}")
```

**What to notice:** `model.fit(X_train, y_train)` is one line. That line is the entire training process. Everything before it is data preparation and everything after it is evaluation, and those two parts are where all the real work and all the real mistakes live.

**Also notice:** the labels came from a rule we wrote ourselves. The model is learning to copy our rule. That is a useful teaching setup, but be clear that it is circular. With real data the labels come from analysts, and analysts disagree with each other more than anyone likes to admit.

**Break it:** remove `fail_rate` from the feature list and re-run. Performance drops hard, because that one column was carrying most of the signal. That is your first taste of why feature engineering matters more than model choice.

---

## 7. The most important section in this file

Here is where most security ML goes wrong, and it has nothing to do with algorithms.

### Accuracy is a liar

Imagine 1,000,000 network events a day, of which 100 are genuinely malicious. Build a model that says "benign" to everything.

Accuracy: 99.99%.

It is useless. It caught nothing. But it will look excellent on a slide, and you have probably sat through that slide.

This is the **base rate problem**, and security is the worst field for it because attacks are rare. Any time someone shows you an accuracy figure for a security model, your first question is "what is the base rate in your test set?" A surprising number of people cannot answer.

### The four boxes

Everything meaningful comes from the confusion matrix:

```
                    Model says MALICIOUS    Model says BENIGN
Actually malicious    True Positive  (TP)    False Negative (FN)   <- the breach you missed
Actually benign       False Positive (FP)    True Negative  (TN)
                      ^ the alert that wasted an analyst's night
```

### The two numbers that matter

**Precision** = TP / (TP + FP)
*Of everything the model flagged, how much was real?*
Low precision means alert fatigue. This is what burns out your SOC.

**Recall** (also called detection rate or sensitivity) = TP / (TP + FN)
*Of everything that was real, how much did the model catch?*
Low recall means breaches walk past you.

**You cannot maximise both.** Pushing the threshold down catches more attacks and generates more noise. Pushing it up cuts noise and lets attacks through. Every detection engineering decision you have ever made is a point on that curve, whether or not anyone wrote it down.

**F1 score** is their harmonic mean, a single number for when you want one. It hides the tradeoff, so use it to compare models, never to make an operational decision.

### Do the arithmetic that makes it real

A model with 99% precision sounds superb. On 1,000,000 events a day with 100 true attacks:

- At 99% recall it catches 99 attacks.
- At 99% precision, 1% of its alerts are false. If it fires on 100 true plus 1 false per hundred flagged, work it through: to get 99 true positives with 99% precision, it raises exactly 100 alerts, 1 of which is noise.

Now take a more realistic 95% precision at the same recall. It raises about 104 alerts, 5 of which are noise. Still fine.

Now take 50% precision, which is a *good* day for a real detection rule. It raises 198 alerts to find 99. Your team handles 198 investigations a day. That is roughly one analyst's entire shift, every day, for one rule.

Now take 10% precision, which is where a lot of out-of-the-box UEBA lands. 990 alerts a day. Nobody looks at them by week two.

**That arithmetic is the reason detection engineering is hard and it has nothing to do with machine learning.** Write it in your notebook.

---

## 8. Lab 1.3: Measure it properly

```python
from sklearn.metrics import (confusion_matrix, classification_report,
                             precision_recall_curve, roc_auc_score)
import matplotlib.pyplot as plt

probs = model.predict_proba(X_test)[:, 1]   # probability, not just the label

print(confusion_matrix(y_test, preds))
print(classification_report(y_test, preds, target_names=["benign", "bruteforce"]))
print("ROC AUC:", roc_auc_score(y_test, probs))

# The curve that actually matters for rare events
prec, rec, thresholds = precision_recall_curve(y_test, probs)
plt.plot(rec, prec, marker=".")
plt.xlabel("Recall (attacks caught)")
plt.ylabel("Precision (alerts that were real)")
plt.title("Your actual operating choices")
plt.grid(True)
plt.show()

# Pick a threshold on purpose instead of accepting the default 0.5
for t in [0.2, 0.3, 0.5, 0.7, 0.9]:
    p = (probs >= t).astype(int)
    tn, fp, fn, tp = confusion_matrix(y_test, p).ravel()
    print(f"threshold {t}: caught {tp}, missed {fn}, false alarms {fp}")
```

**This is the lab that changes how you think.** The model did not change. Only the threshold changed. The same model can be a noise machine or a blind spot depending on one number that most people leave at the default of 0.5 without thinking about it.

**Use PR curves, not ROC curves, for rare events.** ROC AUC looks flattering when negatives vastly outnumber positives, because the huge number of true negatives props it up. PR curves tell you the truth. Vendors show you ROC. Now you know why.

---

## 9. Overfitting, in one picture

**Overfitting** is memorising instead of learning. The model nails the training data and falls apart on anything new. It is the student who memorised last year's exam paper.

In security this is savage, because attackers move. A model that memorised the exact C2 domains in your training data detects nothing next month.

**How you spot it:** training accuracy high, test accuracy much lower. If you see 99% on training and 72% on test, you are overfitting.

**Underfitting** is the opposite: the model is too simple to capture the pattern. Both numbers are bad.

**What to do about overfitting:** more data, fewer features, a simpler model, regularization, early stopping. You will meet each of these properly in Phase 3.

**Cross validation** is how you check without burning your test set. Split the training data into 5 parts, train on 4 and test on 1, rotate, average the scores. One line:

```python
from sklearn.model_selection import cross_val_score
scores = cross_val_score(model, X_train, y_train, cv=5, scoring="f1")
print(scores, "mean:", scores.mean(), "std:", scores.std())
```

If the standard deviation is large, your model's performance depends heavily on which rows it happened to see. That is an unstable model, and reporting its best fold is dishonest.

---

## 10. Data leakage, the silent killer

Leakage is when information from the future, or from the answer, sneaks into your features. The model scores beautifully in testing and fails completely in production.

Classic security examples:

- A feature called `alert_closed_by_analyst`. Of course it predicts true positives. It was filled in afterwards.
- Splitting randomly across time. Your model trains on Thursday and tests on Wednesday. Real deployment only ever goes forward, so **always split time series by time**, not randomly.
- Normalising the whole dataset before splitting. The test set's statistics leaked into the training.
- Duplicate rows spread across train and test. The model is just recalling rows it already saw.

**If a model's performance looks too good, it is leakage until proven otherwise.** This is a rule, not a guideline. Ninety percent of "our model gets 99.8% on intrusion detection" claims are this.

---

## 11. Break it on purpose

Do all three. Write down what happened.

1. **Make the classes extreme.** Change the labelling rule so only 1% of rows are brute force. Re-run. Watch accuracy go up and recall collapse.
2. **Create leakage.** Add a feature `was_blocked_by_firewall` that is perfectly correlated with the label. Watch the model hit 100%. Feel how convincing a broken model looks.
3. **Shuffle the labels.** `y = y.sample(frac=1).reset_index(drop=True)`. There is now no pattern at all. Notice the model still reports non-zero accuracy, because of the class balance. This is your baseline for "learned nothing", and every result you ever get should be compared against it.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Accuracy is 99%+ on the first try | Class imbalance, not skill | Compute the base rate. Then look at recall for the positive class only |
| Model predicts one class for everything | Imbalance, or a feature that dominates | Check `value_counts()` on the label. Try `class_weight="balanced"` |
| Results are excellent and you are pleased | Leakage, until proven otherwise | Look for any feature recorded after the event. Check for duplicate rows across the split |
| Scores swing wildly between runs | Small test set, or an unstable model | Cross-validate and look at the standard deviation, not the best fold |
| Precision and recall both look fine but the SOC hates it | You optimised F1 and ignored volume | Compute alerts per day at your threshold. That is the number operations cares about |
| Performance drops the moment it goes live | Random split on time series data | Re-split by time. The temporal number is the real one |

## What went wrong in the real world

**Amazon Rekognition and the US Congress, 2018.** The ACLU ran photographs of every member of Congress against a database of arrest photos using default settings. The system returned 28 false matches, and the false matches were not evenly distributed across people.

Amazon's response was that the test used an 80% confidence threshold and that law enforcement should use 95%.

**Both things are true, and that is the lesson.** The model was not broken. The threshold was a choice, the default was wrong for the consequence, and nobody in the deployment path had worked out what a false positive costs. You will make that exact decision in Lab 1.3, when you move the threshold and watch the same model become a different system.

## Interview angle

**"A vendor says their model is 99.7% accurate at detecting ransomware."**
What is the base rate in the test set? What are precision and recall separately? Show me the confusion matrix. Was the split temporal or random? On a rare-event problem, accuracy is a number chosen to impress.

**"Explain precision and recall to our CFO."**
Precision is how much of what we flagged was real; low precision burns out analysts. Recall is how much of the real activity we caught; low recall means breaches walk past. You cannot maximise both, and where you sit on that curve is a business decision about risk appetite, not a technical one.

**"Why not just use accuracy?"**
One million events a day, one hundred malicious. A model that says benign to everything scores 99.99% and catches nothing.

**"What is data leakage and how does it get into security data?"**
A feature filled in after the fact, such as whether an analyst closed the alert. A random split on time series. Normalising before splitting. Duplicate rows across both sides. If a result looks too good, it is leakage until proven otherwise.

**"When would you use a PR curve instead of ROC?"**
Rare positives. The huge true-negative count props up ROC AUC and makes a weak model look strong. Vendors show ROC for exactly that reason.

## 12. Checkpoint

Answer out loud, in your own words, without looking:

1. What is the difference between training and inference, and why does it matter for cost?
2. Give a security example of supervised, unsupervised, and reinforcement learning.
3. A vendor says their model is 99.7% accurate at detecting ransomware. What are your next two questions?
4. Define precision and recall using a SOC example. Which one does alert fatigue come from?
5. Why is a PR curve more honest than a ROC curve for rare events?
6. You get 99% on training and 68% on test. What is happening and name three fixes.
7. What is data leakage? Give two ways it creeps into a security dataset.
8. Why should time series data never be split randomly?

If any of those are shaky, go back. Phase 2 builds directly on all of it.

Next: `02-classical-ml.md`
