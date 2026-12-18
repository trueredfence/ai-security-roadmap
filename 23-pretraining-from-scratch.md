# Phase 23: Pretraining From Scratch
### Build a language model from nothing, so fine-tuning stops being magic

**Effort:** 16 to 20 hours
**Output:** A tokenizer you trained, a 30M parameter security language model you pretrained, and a scaling curve you measured
**Cost:** 15 to 40 USD of GPU time
**Spine contribution:** the tokenizer, and the understanding that makes every later phase legible

---

> **The problem.** You have fine-tuned a model without ever seeing what it knew beforehand or where that knowledge came from. This phase builds one from nothing, so that every later conversation about capability, cost and hallucination rests on something you watched happen rather than something you read.

## 1. Why do this

You can fine-tune without this. You cannot *understand* fine-tuning without it.

After this phase you will know, from having watched it happen, what a model has absorbed by the time you start fine-tuning, why the tokenizer matters for your log data, what a loss curve looks like when learning works and when it does not, and why pretraining costs millions while fine-tuning costs twenty dollars.

**It is also the single best interview story in this roadmap.** "I pretrained a small language model on security text" puts you in a very small group of candidates.

---

## 2. Train your own tokenizer, and find out why it matters

General-purpose tokenizers were fit to web text. Your data is log lines, hashes, CVE IDs and base64. From Phase 4 you know they tokenize badly. Now fix it.

```python
from tokenizers import Tokenizer, models, trainers, pre_tokenizers, decoders
from tokenizers.processors import TemplateProcessing

tok = Tokenizer(models.BPE(unk_token=None))
tok.pre_tokenizer = pre_tokenizers.ByteLevel(add_prefix_space=False)
tok.decoder = decoders.ByteLevel()

trainer = trainers.BpeTrainer(
    vocab_size=16000,
    special_tokens=["<|pad|>", "<|endoftext|>", "<|user|>", "<|assistant|>"],
    initial_alphabet=pre_tokenizers.ByteLevel.alphabet(),
    min_frequency=2,
)

tok.train(files=["data/corpus/security_corpus.txt"], trainer=trainer)
tok.save("tokenizers/sectok-16k.json")
```

### Lab 23.1: the comparison that makes the point

```python
samples = [
    "Failed password for root from 185.220.101.5 port 22 ssh2",
    "d41d8cd98f00b204e9800998ecf8427e",
    "CVE-2024-3400 CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H",
    "powershell.exe -enc SQBFAFgAIAAoAE4AZQB3AC0ATwBi",
    "T1110.001 Brute Force: Password Guessing",
]

for s in samples:
    a = len(general_tokenizer.encode(s))
    b = len(your_tokenizer.encode(s).ids)
    print(f"{a:3d} -> {b:3d}  ({100*(a-b)/a:+.0f}%)  {s[:45]}")
```

**Expect 20 to 40% fewer tokens on security text.** Now convert that into money: 20% fewer tokens is 20% off every inference call forever, and 20% more content fitting in the same context window.

**The tradeoff, which you must be able to state:** a domain tokenizer is worse on general English, and it means you cannot start from an existing pretrained model, because the embedding table is tied to the vocabulary. **That is why almost everyone keeps the base tokenizer and accepts the inefficiency.** Knowing why that tradeoff exists is the point of this lab.

**Vocabulary size:** smaller means more tokens per text but a smaller embedding table. For a 30M model, 16k is reasonable. Production models run 32k to 256k.

---

## 3. Build the corpus

Target 200M to 500M tokens. All public.

| Source | Approx tokens | Get it from |
|---|---|---|
| MITRE ATT&CK full descriptions | 2M | `github.com/mitre/cti` |
| NVD CVE descriptions, all years | 60M | NVD JSON feeds |
| Sigma rules plus descriptions | 5M | `github.com/SigmaHQ/sigma` |
| Public security advisories and bulletins | 40M | Vendor RSS and archives |
| LogHub raw logs | 100M | `github.com/logpai/loghub` |
| Atomic Red Team | 3M | GitHub |
| Public pentest reports and writeups | 20M | GitHub collections |
| Security RFCs and standards | 30M | IETF |
| General English to avoid total collapse | 100M | A slice of FineWeb or Wikipedia |

**That last row matters.** A model trained only on log lines learns to produce log lines and nothing else. Mix in 20 to 30% general text so it retains the ability to form sentences.

### Deduplication is not optional

```python
from datasketch import MinHash, MinHashLSH

lsh = MinHashLSH(threshold=0.8, num_perm=128)
# shingle, hash, insert, drop near-duplicates
```

**Why it matters:** duplicated documents get memorised rather than learned, they inflate your validation score through train/test contamination, and they waste compute. In web-scraped security corpora, near-duplicate rates of 30%+ are normal, because advisories get republished everywhere.

**Lab 23.2:** measure your corpus duplicate rate before and after. Report it. It will be higher than you expect.

---

## 4. The model

Write it yourself. It is roughly 150 lines and it is the most valuable 150 lines in this roadmap.

```python
import torch, torch.nn as nn, torch.nn.functional as F
from dataclasses import dataclass

@dataclass
class Config:
    vocab_size: int = 16000
    n_layer: int = 8
    n_head: int = 8
    n_embd: int = 512
    block_size: int = 1024
    dropout: float = 0.0
    bias: bool = False

class CausalSelfAttention(nn.Module):
    def __init__(self, c: Config):
        super().__init__()
        assert c.n_embd % c.n_head == 0
        self.n_head, self.n_embd = c.n_head, c.n_embd
        self.c_attn = nn.Linear(c.n_embd, 3 * c.n_embd, bias=c.bias)
        self.c_proj = nn.Linear(c.n_embd, c.n_embd, bias=c.bias)
        self.dropout = c.dropout

    def forward(self, x):
        B, T, C = x.shape
        q, k, v = self.c_attn(x).split(C, dim=2)
        # (B, n_head, T, head_dim)
        q = q.view(B, T, self.n_head, C // self.n_head).transpose(1, 2)
        k = k.view(B, T, self.n_head, C // self.n_head).transpose(1, 2)
        v = v.view(B, T, self.n_head, C // self.n_head).transpose(1, 2)
        y = F.scaled_dot_product_attention(            # flash attention when available
            q, k, v, dropout_p=self.dropout if self.training else 0.0, is_causal=True)
        y = y.transpose(1, 2).contiguous().view(B, T, C)
        return self.c_proj(y)

class MLP(nn.Module):
    def __init__(self, c: Config):
        super().__init__()
        self.c_fc   = nn.Linear(c.n_embd, 4 * c.n_embd, bias=c.bias)
        self.c_proj = nn.Linear(4 * c.n_embd, c.n_embd, bias=c.bias)
    def forward(self, x):
        return self.c_proj(F.gelu(self.c_fc(x)))

class Block(nn.Module):
    def __init__(self, c: Config):
        super().__init__()
        self.ln_1, self.attn = nn.LayerNorm(c.n_embd, bias=c.bias), CausalSelfAttention(c)
        self.ln_2, self.mlp  = nn.LayerNorm(c.n_embd, bias=c.bias), MLP(c)
    def forward(self, x):
        x = x + self.attn(self.ln_1(x))      # residual, pre-norm
        x = x + self.mlp(self.ln_2(x))
        return x

class GPT(nn.Module):
    def __init__(self, c: Config):
        super().__init__()
        self.cfg = c
        self.wte = nn.Embedding(c.vocab_size, c.n_embd)
        self.wpe = nn.Embedding(c.block_size, c.n_embd)
        self.blocks = nn.ModuleList([Block(c) for _ in range(c.n_layer)])
        self.ln_f = nn.LayerNorm(c.n_embd, bias=c.bias)
        self.head = nn.Linear(c.n_embd, c.vocab_size, bias=False)
        self.wte.weight = self.head.weight            # weight tying

    def forward(self, idx, targets=None):
        B, T = idx.shape
        pos = torch.arange(T, device=idx.device)
        x = self.wte(idx) + self.wpe(pos)
        for b in self.blocks:
            x = b(x)
        logits = self.head(self.ln_f(x))
        loss = None
        if targets is not None:
            loss = F.cross_entropy(logits.view(-1, logits.size(-1)),
                                   targets.view(-1), ignore_index=-1)
        return logits, loss
```

**Read that against Phase 4 section 4.** Embedding, positional information, N blocks of attention plus MLP with residuals and normalisation, output layer. **The diagram you read is now code you wrote.** That connection is the point of this phase.

**Parameter count:** 8 layers, 512 embedding, 16k vocab lands near 30M parameters. Trainable on one 4090 in a few hours.

---

## 5. The training loop

```python
# key details that are easy to get wrong
optimizer = torch.optim.AdamW(
    [{"params": decay_params,   "weight_decay": 0.1},
     {"params": nodecay_params, "weight_decay": 0.0}],   # no decay on biases and norms
    lr=6e-4, betas=(0.9, 0.95), eps=1e-8)

def lr_at(step, warmup=2000, total=100_000, max_lr=6e-4, min_lr=6e-5):
    if step < warmup:
        return max_lr * step / warmup                      # linear warmup
    r = (step - warmup) / (total - warmup)
    return min_lr + 0.5 * (max_lr - min_lr) * (1 + math.cos(math.pi * r))   # cosine decay

scaler = torch.amp.GradScaler()
for step in range(total_steps):
    for g in optimizer.param_groups: g["lr"] = lr_at(step)

    for micro in range(grad_accum):
        x, y = next_batch()
        with torch.autocast("cuda", dtype=torch.bfloat16):
            _, loss = model(x, y)
        scaler.scale(loss / grad_accum).backward()

    scaler.unscale_(optimizer)
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)   # stops loss spikes
    scaler.step(optimizer); scaler.update(); optimizer.zero_grad(set_to_none=True)
```

**Four details that decide whether this works:**

1. **Warmup.** Without it the first steps blow up the model. Non-negotiable.
2. **Gradient clipping at 1.0.** Pretraining hits bad batches. Clipping is what keeps a spike from destroying the run.
3. **No weight decay on biases and LayerNorm parameters.** Common bug, degrades quality quietly.
4. **Weight tying** between the embedding and the output head. Saves parameters and usually improves quality at this scale.

### What the loss should do

```
loss
11.0 |*                     <- random init, ln(vocab_size) = ln(16000) ≈ 9.7
     | *
 7.0 |  **                  <- learning token frequencies
     |    ****
 4.5 |        ******        <- learning structure and syntax
     |              *******
 3.2 |                     ****------  <- slow grind. this is normal
     +----------------------------------
                                   steps
```

**The first checkpoint:** initial loss should be close to `ln(vocab_size)`. If it is not, your data loading or your targets are wrong. **Check this before burning GPU hours.**

**Lab 23.3:** train on 1% of the corpus for 500 steps. Confirm the loss starts near 9.7 and falls. Only then launch the real run.

---

## 6. Scaling laws, measured

The Chinchilla result says that for a compute budget, model size and training tokens should scale together, with roughly 20 tokens per parameter being compute-optimal.

**Lab 23.4, the one worth doing properly.** Train four models to the same token budget and plot:

| Model | Layers | Embed | Params | Tokens | Final val loss | GPU hours |
|---|---|---|---|---|---|---|
| tiny | 4 | 256 | ~8M | 200M | | |
| small | 8 | 512 | ~30M | 200M | | |
| medium | 12 | 768 | ~85M | 200M | | |
| small-long | 8 | 512 | ~30M | 600M | | |

**What you learn:** the loss-against-parameters curve, the loss-against-tokens curve, and the fact that the 30M model trained on 3x the data may beat the 85M model trained on less. **That is the Chinchilla insight, and you will have measured it yourself rather than cited it.**

This directly answers a common interview question: "how do you decide model size?" You answer with your own curve.

---

## 7. What you get, and what you do not

Generate from it:

```python
out = model.generate(tok.encode("Failed password for"), max_new_tokens=50)
```

**You will get plausible-looking security text with no factual grounding.** It will produce well-formed log lines with invented IPs and CVE-shaped strings that do not exist.

**That is the correct result and the most instructive moment in this phase.** You have built, with your own hands, the thing Phase 4 section 8 describes: a model that has learned the shape of the language and nothing about truth. Hallucination stops being an abstraction.

**What a 30M model cannot do:** follow instructions, reason, or be useful. That requires scale plus SFT plus preference tuning. You now know exactly which stage adds which capability.

---

## 8. Optional: continued pretraining, the practical version

The version that is actually useful in production: take an existing 1B model and continue pretraining it on your security corpus for a few billion tokens, keeping the original tokenizer.

```python
model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-0.5B")
# same loop, much lower LR (1e-5 to 5e-5), short warmup
```

**Measure:** perplexity on held-out security text before and after, and general benchmark performance before and after. **The gap between those two is the forgetting you paid for.** Report both numbers. People report only the first.

---

## 9. Interview angle

**"Have you trained a model from scratch?"** Yes, and here is the architecture, the corpus, the scaling curve and what it taught me about where capability comes from. **Very few candidates can say this.**

**"Why does hallucination happen?"** Because I built a model that does it, and I watched it emerge from next-token prediction with no grounding mechanism anywhere in the loop.

**"How do you choose model size?"** Chinchilla, roughly 20 tokens per parameter as a starting point, and then here is the curve I measured on my own data.

**"Why not train a custom tokenizer in production?"** Because the embedding table is tied to the vocabulary, so you lose the ability to start from a pretrained model. I measured the 30% token saving and it is not worth the cost in most cases.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Initial loss is not near ln(vocab_size) | Data loading or targets wrong | Fix this before spending GPU hours. It is a ten-minute check |
| Loss spikes and the run never recovers | No gradient clipping | Clip at 1.0. Pretraining hits bad batches and clipping is what survives them |
| Loss flat for the first few hundred steps | No warmup, or learning rate wrong | Warmup is not optional at this scale |
| Validation loss suspiciously low | Duplicates between train and validation | Deduplicate before splitting. Near-duplicate rates of 30% are normal in scraped corpora |
| The model produces fluent nonsense | Correct. That is the expected result | This is the point of the phase, not a failure |

## 10. Checkpoint

1. Why does a domain tokenizer save 20 to 40% of tokens on security text, and why does almost nobody use one?
2. What should the initial loss be for a 16k vocabulary, and what does it mean if it is not?
3. Name four training details that decide whether pretraining succeeds, and what each prevents.
4. Why must general English be mixed into a security corpus?
5. Why is deduplication a correctness issue and not just an efficiency one?
6. State the Chinchilla rule of thumb. What did your own curve show?
7. Your 30M model generates fluent nonsense. Explain why, mechanically.
8. What do SFT and preference tuning add that pretraining does not?
9. In continued pretraining, which two numbers must you report, and why do people report only one?

Next: `24-slm-efficiency.md`
