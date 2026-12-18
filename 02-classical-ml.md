# Phase 2: Classical Machine Learning
### The methods that still beat deep learning on your log data

**Effort:** 12 to 16 hours
**Output:** A DNS exfiltration detector that explains its own decisions

---

> **The problem.** You have a month of DNS logs and a suspicion that something is tunnelling data out. There is no label, no signature, and 400 million queries. This phase is about building something that finds it, understanding why a decision tree beats a neural network on this data, and accepting that whatever you build will be evaded.

## 1. Why this phase is not a warm-up

There is a strong temptation to skip straight to language models. Resist it for two weeks, for a reason that is practical rather than academic:

**On tabular data, gradient boosted trees usually beat neural networks.** Firewall logs, NetFlow, auth records, EDR telemetry, Windows events: all tabular. The things that go into a SIEM are almost entirely tabular. So the methods in this phase are not the old way of doing things, they are the correct way for most of the data you actually have.

They also have three properties that matter in a regulated enterprise:

- They train in seconds on a laptop, so you can iterate fast
- They explain themselves, so an analyst can see why an alert fired
- They work with a few thousand examples, not a few million

When someone proposes a deep learning model for firewall log classification, the right question is "did you try XGBoost first, and what did it score?" Usually the answer is no.

---

## 2. Decision trees in plain words

A decision tree is a flowchart the machine writes for itself.

```
Is failed_logins > 20?
├── Yes: Is unique_users > 5?
│   ├── Yes: BRUTE FORCE (confidence 0.94)
│   └── No:  Is hour between 1am and 5am?
│       ├── Yes: SUSPICIOUS (0.71)
│       └── No:  BENIGN (0.82)
└── No: BENIGN (0.98)
```

Training means choosing which question to ask at each node, and the rule is simple: pick the question that best separates the classes. The maths behind "best separates" is called Gini impurity or entropy, and you do not need to compute it by hand, but you should know what it is doing: measuring how mixed a group is, and preferring splits that leave purer groups.

**The appeal is obvious.** You can print the tree and read it. A SOC analyst can look at it and say "that branch is wrong, nobody logs in from that subnet at 3am legitimately". Try doing that with a neural network.

**The problem:** a single tree overfits badly. Let it grow deep enough and it builds one branch per training row. Perfect on training, useless on anything new.

---

## 3. From one tree to a forest

**Random Forest** fixes overfitting by building hundreds of trees, each on a random subset of the rows and a random subset of the columns, then taking a vote.

Why randomness helps: each tree overfits in a different direction, and the errors cancel out. One analyst with a strong bias is dangerous. A hundred analysts with different biases, voting, is reliable. Same principle.

**Gradient Boosting** (XGBoost, LightGBM, CatBoost) does something cleverer. It builds trees one at a time, and each new tree is trained specifically on the mistakes the previous trees made. Tree 1 gets most things right. Tree 2 focuses only on what tree 1 got wrong. Tree 3 on what 1 and 2 together still got wrong. And so on.

**This is the workhorse.** If you have a tabular security problem and you only get one model, use gradient boosting. It wins most tabular competitions and it will probably win on your data.

| Method | Speed | Accuracy | Explains itself | Use when |
|---|---|---|---|---|
| Single tree | Instant | Low | Perfectly | You need a rule a human will read and approve |
| Random Forest | Fast | Good | Fairly well | Good default, hard to break |
| Gradient Boosting | Medium | Best | With SHAP | You want the best tabular result |
| Logistic Regression | Instant | Low to fair | Perfectly | Baseline, or when you need calibrated probabilities |

**Always build the simple baseline first.** Logistic regression takes two minutes. If your fancy model only beats it by 2%, the fancy model is not worth the operational complexity, and you have just saved yourself a project.

---

## 4. Feature engineering: where the real skill is

This is the part where domain knowledge beats algorithm knowledge. If you have spent years looking at this data, that is worth more here than any model choice.

A model can only see what you show it. A raw log line is almost useless as input. The craft is turning raw telemetry into columns that carry signal.

### The patterns that work in security

**Counts and rates over a window.** Not "this login failed" but "this account has failed 47 times in 5 minutes". Raw events are noise, rates are signal.

```python
df["fails_5min"] = df.groupby("user")["success"].transform(
    lambda s: (s == 0).rolling("5min").sum()
)
```

**Entropy.** How random a string looks. Catches DGA domains and encoded exfiltration, because `xkjdhfwiuehd.com` has much higher character entropy than `mail.google.com`.

```python
from collections import Counter
import math

def entropy(s):
    if not s: return 0
    counts = Counter(s)
    return -sum((c/len(s)) * math.log2(c/len(s)) for c in counts.values())
```

**Rarity.** How often have we seen this before? First time a host talks to a domain is far more interesting than the ten thousandth. A simple frequency table over 30 days gives you this.

**Time features.** Hour of day, day of week, is-it-a-weekend, is-this-outside-this-user's-normal-hours. Attackers work odd hours and defenders' baselines are built on business hours.

**Peer comparison.** Not "this user downloaded 4 GB" but "this user downloaded 4 GB when everyone else in their department averages 200 MB". Peer group baselining catches what absolute thresholds miss.

**Ratios.** Bytes sent divided by bytes received. A workstation that sends far more than it receives is doing something unusual. This single feature catches a lot of exfiltration.

**Sequence features.** What happened before this? A failed login followed by a success followed by a new process is a different story from any one of those alone.

### The rule

> Two hours of good feature engineering beats two weeks of model tuning.

You will feel this in the lab below. The model code is five lines. The feature code is thirty, and it is the thirty that decides whether this works.

---

## 5. Lab 2.1: DNS exfiltration detector

This is a real detection problem with a clean signal, which makes it a good first proper build.

**The idea:** data exfiltrated over DNS gets encoded into subdomain labels. So the query names are long, high-entropy, and the same domain gets queried hundreds of times in a short window.

```python
import pandas as pd, numpy as np, math, random, string
from collections import Counter
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, confusion_matrix

random.seed(1); np.random.seed(1)

def entropy(s):
    if not s: return 0.0
    c = Counter(s)
    return -sum((v/len(s)) * math.log2(v/len(s)) for v in c.values())

# --- Build a synthetic dataset -------------------------------------
normal_domains = ["mail.google.com","api.github.com","cdn.cloudflare.net",
                  "login.microsoftonline.com","update.windows.com","ntp.pool.org",
                  "docs.google.com","slack-edge.com","registry.npmjs.org"]

rows = []
for _ in range(4000):                      # benign queries
    rows.append({"query": random.choice(normal_domains), "label": 0})

for _ in range(200):                       # exfil queries
    payload = "".join(random.choices(string.ascii_lowercase + string.digits, k=random.randint(28, 55)))
    rows.append({"query": f"{payload}.exfil-c2.net", "label": 1})

df = pd.DataFrame(rows).sample(frac=1, random_state=1).reset_index(drop=True)

# --- Feature engineering: this is the important part ---------------
df["length"]        = df["query"].str.len()
df["entropy"]       = df["query"].apply(entropy)
df["num_digits"]    = df["query"].str.count(r"\d")
df["num_labels"]    = df["query"].str.count(r"\.") + 1
df["longest_label"] = df["query"].apply(lambda q: max(len(p) for p in q.split(".")))
df["digit_ratio"]   = df["num_digits"] / df["length"]
df["vowel_ratio"]   = df["query"].str.count(r"[aeiou]") / df["length"]

features = ["length","entropy","num_digits","num_labels",
            "longest_label","digit_ratio","vowel_ratio"]

X_tr, X_te, y_tr, y_te = train_test_split(
    df[features], df["label"], test_size=0.3, stratify=df["label"], random_state=1)

model = RandomForestClassifier(n_estimators=200, random_state=1, class_weight="balanced")
model.fit(X_tr, y_tr)

pred = model.predict(X_te)
print(confusion_matrix(y_te, pred))
print(classification_report(y_te, pred, target_names=["benign","exfil"]))

print("\nWhich features mattered:")
for f, i in sorted(zip(features, model.feature_importances_), key=lambda x: -x[1]):
    print(f"  {f:>14}: {i:.3f}")
```

**Expected result:** precision and recall both above 0.95, with `length` and `entropy` dominating the importance list.

**Now break it properly.** Real evasion looks like this:

```python
# Attacker uses dictionary words instead of random characters
words = ["alpha","bravo","charlie","delta","echo","foxtrot","golf","hotel"]
evasive = ".".join(random.choices(words, k=6)) + ".exfil-c2.net"
test = pd.DataFrame([{"query": evasive}])
# ... rebuild the same features and predict
```

Entropy drops, so the model misses it. **This is the central fact about security ML:** your adversary reads your features too. A model trained on today's evasion technique is a model that works until someone notices. Any detection you build needs a plan for what happens when it is evaded, and "retrain" is only an answer if you have a pipeline that can do it in days rather than quarters.

---

## 6. Lab 2.2: Finding the unknown with anomaly detection

Supervised learning needs labels, and you do not have labels for the attack nobody has seen. Anomaly detection learns what normal looks like and flags departures from it.

**Isolation Forest** works on a neat idea: anomalies are easy to separate. Split the data randomly, over and over. A weird point gets cut off from the herd in a few splits. A normal point takes many. The number of splits needed is the anomaly score.

```python
from sklearn.ensemble import IsolationForest

normal = df[df.label == 0][features]       # train on benign only
iso = IsolationForest(contamination=0.02, random_state=1).fit(normal)

df["anomaly"] = iso.predict(df[features])  # -1 = anomaly, 1 = normal
print(pd.crosstab(df.label, df.anomaly))
```

**Compare it honestly to the supervised model above.** Isolation Forest will have worse precision. It flags plenty of unusual-but-benign queries. That is the deal you make: supervised models are sharper on known attacks, anomaly detection has a chance at unknown ones. Production SOCs run both, and route anomaly output to hunting rather than to the alert queue, because its precision does not justify paging anyone.

Other methods worth knowing by name: **DBSCAN** (density clustering, finds groups and leaves outliers unassigned), **One-Class SVM** (draws a boundary around normal), **autoencoders** (a neural network that learns to reconstruct normal traffic and fails loudly on abnormal, covered in Phase 3).

---

## 7. Lab 2.3: Make it explain itself

An alert a SOC analyst cannot understand is an alert they will close as a false positive. Explainability is not a compliance checkbox here, it is what makes the thing usable.

```python
# pip install shap
import shap

explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_te)

shap.summary_plot(shap_values[1], X_te, feature_names=features)

# Explain one single alert, which is what an analyst needs
idx = 0
shap.force_plot(explainer.expected_value[1], shap_values[1][idx],
                X_te.iloc[idx], matplotlib=True)
```

SHAP tells you, for one specific prediction, how much each feature pushed the score up or down. That turns an alert from "the model said 0.91" into "flagged because the query is 58 characters, entropy is 4.6, and the label is unusually long". The second version is something an analyst can act on, and something you can defend in an audit.

**Put this in every security model you build.** Make it part of the alert payload, not a separate dashboard nobody opens.

---

## 8. Drift, or why your model rots

Every model degrades. Security models degrade faster than any other kind, for a reason unique to the field: **your data distribution has an adversary actively trying to change it.**

Three kinds of drift:

- **Data drift.** The inputs change. You moved from on-prem to cloud and all the traffic patterns shifted.
- **Concept drift.** The relationship changes. Remote work made 2am logins normal, so your "unusual hours" feature stopped meaning anything.
- **Adversarial drift.** Someone worked out your features and is deliberately avoiding them. Unique to security.

**What to do about it:**

1. Monitor the distribution of your input features in production, not just model accuracy. Feature drift shows up before accuracy drops.
2. Track the rate at which analysts override the model. A rising override rate is your earliest warning.
3. Schedule retraining, do not wait for a crisis. Monthly is reasonable for most security models.
4. Keep a fixed golden test set that never changes, so you can tell whether the model got worse or the data got different.

---

## 9. Break it on purpose

1. **Class imbalance:** change the exfil count from 200 to 20 out of 4000. Watch recall collapse. Then add `class_weight="balanced"` and see what it recovers. Then try SMOTE (`from imblearn.over_sampling import SMOTE`) and compare.
2. **Feature removal:** drop `entropy`. See how much the other features compensate. This tells you how much redundancy you have, which matters for evasion resistance.
3. **Train on a subset of attack types:** train only on long random payloads, test only on the dictionary-word evasion. This is the honest simulation of a new attacker technique, and the result will be bad. Sit with that.
4. **Temporal split:** add a timestamp column, train on the first 70% by time and test on the last 30%. Compare with the random split. The temporal number is the real one.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| The model is excellent and you cannot say why | You never looked at feature importances | Add SHAP. If one feature carries everything, you have a rule, not a model |
| Great on training data, poor on last month's | Overfitting, or drift | Check both. Train and test on different months to tell them apart |
| Adding features makes it worse | Noise features, or correlated features confusing the importances | Remove one at a time and measure. Fewer good features usually wins |
| Isolation Forest flags everything interesting and everything boring | That is what anomaly detection does | Route it to hunting, not to alerting. Its precision does not justify paging anyone |
| It works until an attacker changes one thing | Your features were guessable | Expected. Build redundancy across feature families and plan a retraining cadence |
| Categorical features with thousands of values break the model | Naive encoding | Target encoding, frequency encoding, or an embedding. Not integer labels |

## What went wrong in the real world

**Zillow Offers, 2021.** Zillow used machine learning to price houses and then bought them automatically based on those predictions. In the third quarter of 2021 alone it bought 9,680 homes and sold 3,032, with sales producing an average gross loss of more than 80,000 USD per home. The programme was shut down, roughly 2,000 jobs went with it, and the reported loss was around 381 million USD.

**The model was not absurdly wrong. It was slightly wrong, consistently, in a direction that cost money**, in a market that had moved away from its training data.

**Three things that generalise directly to security:** a model that acts automatically needs tighter error bounds than one that advises; drift in the direction of your blind spot compounds silently; and nobody was monitoring the gap between prediction and outcome until it was large enough to appear in the accounts.

## Interview angle

**"Why would you not use deep learning for firewall log classification?"**
Tabular data, engineered features, moderate dataset size. Gradient boosted trees usually win, train in seconds, explain themselves, and work on a few thousand rows. The right question to ask anyone proposing a neural network here is what XGBoost scored first.

**"What matters more, the model or the features?"**
The features, not close. Two hours of good feature engineering beats two weeks of model tuning. For security specifically: rates over windows rather than raw events, entropy, rarity, time-of-day, peer deviation and ratios.

**"How do you make an alert an analyst will act on?"**
SHAP values in the alert payload, so the alert says which features drove the score, not just that the score was 0.91. An alert nobody can explain gets closed as a false positive.

**"Your detection worked for six months and then degraded. What happened?"**
Three kinds of drift. Data drift, concept drift, and the one unique to security, adversarial drift, where someone worked out your features and is avoiding them. Monitor input distributions, not just accuracy, because feature drift shows up first.

## 10. Checkpoint

1. Why do gradient boosted trees usually beat neural networks on firewall logs?
2. Explain the difference between random forest and gradient boosting in one sentence each.
3. Name five feature engineering patterns for security data and give an example of each.
4. Why is entropy a useful feature for DNS analysis, and what evasion defeats it?
5. When would you choose anomaly detection over supervised classification? What do you give up?
6. What does SHAP give you that feature importance does not?
7. Name the three kinds of drift. Which one is unique to security and why?
8. You built a detector with 0.97 precision in testing. It goes live and precision is 0.4. List four possible causes.

Next: `03-neural-networks.md`
