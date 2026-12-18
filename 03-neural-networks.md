# Phase 3: Neural Networks
### Build one by hand, then watch a framework do it for you

**Effort:** 12 to 16 hours
**Output:** A neural network written from scratch in 30 lines of NumPy, then the same thing in PyTorch

---

> **The problem.** You have a million log lines, no useful labels, and a suspicion that similar events should group together. Hand-engineering features for unstructured text does not scale. This phase builds the machinery that learns its own features, and more importantly gives you the mental model to debug it when it will not learn.

## 1. Why build one by hand

You could skip this and go straight to PyTorch. Most people do, and most people end up with a permanent fuzzy spot where backpropagation should be. Then in Phase 5 they cannot tell the difference between a learning rate problem and a data problem, and they fix training issues by guessing.

Two hours building a network in raw NumPy fixes that permanently. Do it.

---

## 2. One neuron, in plain words

A neuron does two things:

1. **Weighted sum.** Take the inputs, multiply each by a weight, add them up, add a bias.
2. **Squash.** Pass that number through a function that bends it into a useful range.

```
inputs:  [failed_logins=20, unique_users=6, is_night=1]
weights: [0.8,               0.5,            0.3      ]
bias:    -12

sum = (20 * 0.8) + (6 * 0.5) + (1 * 0.3) + (-12) = 7.3
output = squash(7.3) = 0.9993
```

That is the whole thing. A weighted vote with a threshold. Exactly what a detection rule does, except the weights are learned rather than written by you.

**The squash function (activation)** is what makes the network able to learn non-straight-line patterns. Without it, stacking layers is pointless, because a stack of linear operations collapses into one linear operation. The activation is what gives depth its power.

| Activation | Shape | Use |
|---|---|---|
| **ReLU** `max(0, x)` | Flat below zero, straight line above | The default for hidden layers. Fast, works |
| **Sigmoid** | S-curve, squashes to 0 to 1 | Output layer for yes/no |
| **Softmax** | Turns a list of numbers into probabilities summing to 1 | Output layer for "which of these classes" |
| **GELU** | Smoother ReLU | What transformers use |

---

## 3. Layers, and what depth buys you

Stack neurons side by side and you have a **layer**. Stack layers and you have a network.

```
Input layer      Hidden layer 1     Hidden layer 2     Output
(7 features) --> (16 neurons)  -->  (8 neurons)   -->  (1 number)
```

Each layer learns features built from the previous layer's features. In an image network this is famously visible: layer 1 finds edges, layer 2 finds corners and curves, layer 3 finds eyes and wheels. For log data it is less photogenic but the same thing happens: layer 1 might combine failed count and time of day, layer 2 combines that with peer behaviour.

**This is the real difference from classical ML.** In Phase 2 you hand-engineered features. Here, the network engineers its own. That is why deep learning took over for images, audio, and text, where hand-engineering features is close to impossible. It is also why it does not reliably win on tabular data: your hand-engineered features are already good.

---

## 4. How learning actually happens

Four steps, repeated thousands of times.

### Step 1: Forward pass
Push the input through the network, get a prediction. At the start, the weights are random, so the prediction is nonsense.

### Step 2: Loss
Measure how wrong it was. The **loss function** turns "wrong" into a single number.

- **Binary cross-entropy** for yes/no problems. Punishes confident wrong answers extremely hard, which is exactly what you want from a security model.
- **Mean squared error** for predicting a number.

### Step 3: Backpropagation
Work out how much each weight contributed to the error. This is blame assignment. The error at the output gets passed backwards through the network, and each weight gets told "you were responsible for this much of it".

The maths is the chain rule from calculus. The intuition: if changing this weight slightly up makes the error go down, nudge it up.

### Step 4: Gradient descent
Nudge every weight slightly in the direction that reduces error. Repeat.

> **The hill in fog.** You are standing on a hillside in thick fog and want to reach the valley. You cannot see the bottom. But you can feel which way the ground slopes under your feet. So you take a step downhill. Then feel again. Then step again. Gradient descent is that, with a million dimensions instead of two.

**Learning rate** is the size of your step.
- Too big: you leap across the valley and back, bouncing forever. The loss goes up and down and never settles.
- Too small: you creep, and training takes a week.
- Typical: 0.001 for Adam, the optimizer you will use almost always.

**The learning rate is the single most important number you will tune.** When training goes wrong, check it first.

### The vocabulary

| Term | Meaning |
|---|---|
| **Epoch** | One full pass through the training data |
| **Batch** | How many samples you process before updating weights. 32 or 64 is typical |
| **Step / iteration** | One weight update, after one batch |
| **Optimizer** | The rule for how to apply the update. Adam is the default and it is good |
| **Gradient** | The slope. Which way, and how steeply, the error changes |

---

## 5. Lab 3.1: A network from scratch, in NumPy

Thirty lines. Type them, do not paste. This is the lab that makes everything after it make sense.

```python
import numpy as np
np.random.seed(42)

# Toy problem: XOR. Deliberately impossible for a straight line.
X = np.array([[0,0],[0,1],[1,0],[1,1]], dtype=float)
y = np.array([[0],[1],[1],[0]], dtype=float)

def sigmoid(x):  return 1 / (1 + np.exp(-x))
def dsigmoid(x): return x * (1 - x)        # derivative, given the output

# Weights: 2 inputs -> 4 hidden -> 1 output
W1 = np.random.randn(2, 4); b1 = np.zeros((1, 4))
W2 = np.random.randn(4, 1); b2 = np.zeros((1, 1))

lr = 0.5

for epoch in range(10000):
    # ---- forward pass ----
    h  = sigmoid(X @ W1 + b1)
    out = sigmoid(h @ W2 + b2)

    # ---- loss ----
    loss = np.mean((y - out) ** 2)

    # ---- backward pass (blame assignment) ----
    d_out = (out - y) * dsigmoid(out)          # blame at output
    d_h   = (d_out @ W2.T) * dsigmoid(h)       # blame pushed back to hidden

    # ---- gradient descent (nudge the weights) ----
    W2 -= lr * (h.T @ d_out);  b2 -= lr * d_out.sum(axis=0, keepdims=True)
    W1 -= lr * (X.T @ d_h);    b1 -= lr * d_h.sum(axis=0, keepdims=True)

    if epoch % 2000 == 0:
        print(f"epoch {epoch:5d}  loss {loss:.5f}")

print("\nPredictions:", out.round(3).ravel())
print("Targets:    ", y.ravel())
```

**Expected output:** loss falling from roughly 0.25 to under 0.001, and predictions close to `[0, 1, 1, 0]`.

**That is a complete neural network.** Forward, loss, backward, update. Every model you will meet from here, including a 400 billion parameter language model, is this loop with more layers and far more engineering around it.

**Break it, all five ways:**

1. Set `lr = 5.0`. Watch the loss jump around and refuse to settle. That is an exploding learning rate.
2. Set `lr = 0.0001`. Watch it barely move in 10,000 epochs.
3. Remove the hidden layer (go straight from input to output). It will never solve XOR, because XOR is not linearly separable. This is why depth exists.
4. Change hidden neurons from 4 to 1. Watch it struggle. Not enough capacity.
5. Set the random seed differently a few times. Notice that sometimes it gets stuck. That is a bad initialization landing in a local minimum, and it is a real thing that happens.

---

## 6. Lab 3.2: The same thing in PyTorch

Now see what a framework does for you.

```python
import torch, torch.nn as nn

X = torch.tensor([[0.,0.],[0.,1.],[1.,0.],[1.,1.]])
y = torch.tensor([[0.],[1.],[1.],[0.]])

model = nn.Sequential(
    nn.Linear(2, 4), nn.Sigmoid(),
    nn.Linear(4, 1), nn.Sigmoid()
)

loss_fn   = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.05)

for epoch in range(3000):
    pred = model(X)                 # forward
    loss = loss_fn(pred, y)         # loss

    optimizer.zero_grad()           # clear old gradients
    loss.backward()                 # backprop, computed automatically
    optimizer.step()                # update weights

    if epoch % 500 == 0:
        print(f"epoch {epoch:4d}  loss {loss.item():.5f}")

print(model(X).detach().round().ravel())
```

**The point:** `loss.backward()` replaced every line of your manual backward pass. PyTorch tracked every operation and worked out the gradients for you. That is called automatic differentiation and it is the main reason modern deep learning is practical.

You now know what that one line is doing. Most people using PyTorch do not.

---

## 7. Lab 3.3: Something useful, on log data

```python
import torch, torch.nn as nn, numpy as np
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report

# Reuse the DNS features from Phase 2 (df, features, label)
scaler = StandardScaler()
Xs = scaler.fit_transform(df[features].values)
ys = df["label"].values.reshape(-1, 1)

X_tr, X_te, y_tr, y_te = train_test_split(Xs, ys, test_size=0.3, stratify=ys, random_state=1)

X_tr = torch.tensor(X_tr, dtype=torch.float32); y_tr = torch.tensor(y_tr, dtype=torch.float32)
X_te = torch.tensor(X_te, dtype=torch.float32)

model = nn.Sequential(
    nn.Linear(len(features), 32), nn.ReLU(), nn.Dropout(0.2),
    nn.Linear(32, 16),            nn.ReLU(),
    nn.Linear(16, 1),             nn.Sigmoid()
)

opt = torch.optim.Adam(model.parameters(), lr=0.001)
lossf = nn.BCELoss()

for epoch in range(200):
    model.train()
    opt.zero_grad()
    loss = lossf(model(X_tr), y_tr)
    loss.backward(); opt.step()
    if epoch % 40 == 0: print(epoch, round(loss.item(), 4))

model.eval()
with torch.no_grad():
    pred = (model(X_te) > 0.5).int().numpy()
print(classification_report(y_te, pred, target_names=["benign","exfil"]))
```

**Now compare it to the Random Forest from Phase 2.** The neural network will probably do slightly worse, take longer, and explain itself less. **Write that result in your notebook.** It is the empirical version of the lesson in Phase 2 section 1, and having proved it yourself is worth more than being told it.

**Two things you must always do before feeding a neural network:**

- **Scale your features.** `StandardScaler` puts everything on a comparable range. Without it, a feature measured in bytes (millions) drowns out one measured as a ratio (0 to 1). Trees do not care about this. Neural networks care enormously.
- **Watch for `nan` in the loss.** It means something exploded. Usually a learning rate too high, or a divide by zero in your features.

---

## 8. Embeddings: turning things into vectors

This idea carries all the way through to Phase 7, so take it slowly.

A neural network needs numbers. How do you give it a username, a process name, or a log message?

**Bad answer:** assign each a number. `rsharma=1, admin=2, svc_backup=3`. Now the model thinks `admin` is between `rsharma` and `svc_backup`, which is meaningless, and it will learn nonsense from the ordering.

**Better answer:** one-hot encoding. A column per value, one of them set to 1. Honest, but with 50,000 usernames you get 50,000 columns and no notion that two usernames might be similar.

**The answer: embeddings.** Represent each item as a short list of numbers (say 64 of them), learned during training, where similar things end up with similar lists.

```
"powershell.exe"  ->  [0.82, -0.31, 0.55, ... ]
"cmd.exe"         ->  [0.79, -0.28, 0.61, ... ]   <- close to powershell
"chrome.exe"      ->  [-0.44, 0.91, -0.12, ... ]  <- far away
```

Nobody told the model that powershell and cmd are both shells. It worked that out from how they appear in the data, and encoded it as geometric closeness.

**Why this matters to you:** this is the foundation of every language model. A word, a sentence, a log line, a whole document can become a vector. Once things are vectors, "similar" becomes a distance you can measure, and that is what makes search, clustering, and retrieval work. Phase 6 is built entirely on this.

### Lab 3.4: See it for yourself

```python
# pip install sentence-transformers
from sentence_transformers import SentenceTransformer
import numpy as np

model = SentenceTransformer("all-MiniLM-L6-v2")

logs = [
    "Failed password for invalid user admin from 185.220.101.5",
    "Failed password for invalid user root from 185.220.101.5",
    "Accepted publickey for rsharma from 10.0.0.42",
    "Started Session 12 of user backup",
    "powershell.exe -enc SQBFAFgAIAAoAE4AZQB3AC0ATwBi",
]

vecs = model.encode(logs)
print("Each log is now", vecs.shape[1], "numbers")

def cos(a, b): return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

for i in range(len(logs)):
    for j in range(i+1, len(logs)):
        print(f"{cos(vecs[i], vecs[j]):.3f}   {logs[i][:35]} <-> {logs[j][:35]}")
```

The two failed-password lines will score around 0.9. The powershell line will be far from everything. **You just turned unstructured log text into something a machine can compare.** That is the whole trick behind log clustering, alert deduplication, and semantic search over your runbooks.

---

## 9. Seeing what the model learned: PCA and UMAP

You now have embeddings. They are 384 or 768 numbers each and you cannot look at them. These two techniques project them down to two dimensions so you can.

```python
from sklearn.decomposition import PCA
import umap

coords_pca  = PCA(n_components=2).fit_transform(vecs)
coords_umap = umap.UMAP(n_neighbors=15, min_dist=0.1).fit_transform(vecs)
```

**PCA** finds the directions of greatest variance. Linear, fast, deterministic, and the axes mean something. Use it when you want to know how much of the signal sits in how few dimensions.

**UMAP** preserves local neighbourhood structure. Non-linear, better looking clusters, but **the distances between clusters are not meaningful** and the result changes with the random seed. Use it to look, never to measure.

**Why this is worth an hour, in security specifically:**

- **Plot your log embeddings and colour by label.** If the classes do not separate at all visually, no classifier will do well on those features, and you have found that out in two minutes instead of after a training run.
- **Clusters with no label are new event types.** This is how you find the thing your taxonomy does not cover.
- **Outliers in the projection are anomaly candidates.** A cheap first pass before Isolation Forest.
- **PCA as dimensionality reduction before a classical model.** Sometimes 50 components beat 768 raw features, because you dropped noise. Measure it, do not assume it.

**The trap:** people see two nice UMAP blobs and conclude the model will separate them. The projection threw away most of the information to make that picture. **It is a hypothesis generator, not evidence.** Confirm with an actual classifier and the Phase 13 metrics.

## 10. Keeping networks from memorising

Neural networks overfit far more eagerly than trees, because they have so much capacity. Four defences:

- **Dropout.** Randomly switch off some neurons during each training step. Forces the network to build redundant paths instead of relying on one. `nn.Dropout(0.2)` turns off 20%. Note that it is only active during training, which is why `model.eval()` exists.
- **Early stopping.** Watch validation loss. When it starts rising while training loss keeps falling, stop. That crossover point is the moment memorisation starts.
- **Weight decay.** Penalise large weights. `Adam(..., weight_decay=1e-4)`.
- **More data.** Always the best answer, usually the hardest to get.

**The curve you need to recognise:**

```
loss
 |  \
 |   \____  validation   <- rising again: overfitting starts HERE
 |    \   \____/
 |     \________  training
 +---------------------- epochs
          ^ stop here
```

Look at this shape in every single training run from here on, including your fine-tuning runs in Phase 5. It is the main diagnostic you have.

---

## 11. Architectures worth knowing by name

You will not build these, but you should know what they are for.

| Architecture | Designed for | Security use |
|---|---|---|
| **MLP** (what you just built) | Tabular data | Log classification |
| **CNN** (convolutional) | Grids, mainly images | Malware as images, binary analysis |
| **RNN / LSTM** | Sequences, one step at a time | Session modelling. Largely replaced by transformers |
| **Autoencoder** | Compress then rebuild | Anomaly detection: if it rebuilds badly, it is abnormal |
| **Transformer** | Sequences, all at once | Everything language. Phase 4 |

**Autoencoders deserve a note**, because they are genuinely useful in security. Train one to reconstruct normal network traffic. Feed it anything. If reconstruction error is high, the input is unlike anything it saw in training. That is unsupervised anomaly detection with a neural network, and it is one of the few places deep learning clearly earns its place on telemetry data.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Loss does not move at all | Learning rate far too low, or targets wrong shape | Print the first batch and the first loss. Compare to the expected random-guess loss |
| Loss becomes `nan` | Exploding gradients, or a divide by zero in your features | Lower the learning rate, add gradient clipping, check for infinities in the input |
| Loss bounces up and down and never settles | Learning rate too high | Divide it by 10 |
| Training is fine, predictions are all one value | Dead ReLU units, or the final activation is wrong | Check the output layer matches the task. Try LeakyReLU |
| The network is worse than the random forest | Often correct on tabular data | Report it. That is the finding, not a failure |
| Works in training, garbage at inference | You forgot `model.eval()`, so dropout is still active | Call it. This one catches everyone once |
| GPU out of memory | Batch size, or sequence length | Halve the batch and use gradient accumulation to keep the effective size |

## Interview angle

**"Explain backpropagation without maths."**
Forward pass gives a prediction, the loss says how wrong it was, backpropagation assigns blame to each weight for that error, and gradient descent nudges every weight down the slope. Blame assignment then a small correction, repeated.

**"What does the learning rate do and how do you know it is wrong?"**
Step size. Too high and the loss bounces and never settles. Too low and nothing moves. It is the first thing to check when training misbehaves.

**"Why scale features for a neural network but not a tree?"**
A tree splits on thresholds and does not care about magnitude. A network multiplies by weights, so a feature measured in millions of bytes drowns one measured as a ratio.

**"Explain embeddings to someone non-technical."**
Turn a thing into a list of numbers where similar things end up near each other. Once everything is a point in space, similarity becomes a distance you can measure, which is what makes search, clustering and retrieval work.

**"Training loss is falling and validation loss is rising."**
Overfitting. Stop at the crossover. Then more data, dropout, weight decay or a simpler model.

## 12. Checkpoint

1. Describe the four steps of training a neural network, in order, in plain words.
2. Why does a network need a non-linear activation function? What happens without one?
3. What does the learning rate control, and what does it look like when it is too high?
4. What does `loss.backward()` do in PyTorch, and what did you write by hand to replace it?
5. Why must you scale features for a neural network but not for a random forest?
6. Explain embeddings to someone non-technical in two sentences.
7. You see training loss falling and validation loss rising. What is happening and what do you do?
8. On your DNS data, which performed better: Random Forest or the neural network? Why do you think that is?

Next: `04-transformers-llms.md`
