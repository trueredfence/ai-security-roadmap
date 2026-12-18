# Phase 24: Small Language Model Efficiency
### Measuring the quality, latency and cost frontier instead of guessing at it

**Effort:** 14 to 18 hours
**Output:** A Pareto frontier for your own task, and a defensible answer to "why this model size"
**Spine contribution:** the model selection decision for the capstone, with evidence

---

> **The problem.** Someone asks why you chose a 3B model. "It felt about right" is the honest answer most teams have. This phase replaces it with a measured curve showing where quality plateaus on your task, what the next size up actually costs, and which operating point you would defend in an architecture review.

## 1. The question this phase answers

"Why are you using a 3B model and not a 7B, or a 0.5B?"

Most people answer with a feeling. **You are going to answer with a curve you measured on your own task.** That curve is the single most useful artifact in an architecture review, and producing one is a skill almost nobody in security has.

---

## 2. The four axes

Every deployment decision trades these off. You cannot optimise all four.

```
          QUALITY
             |
             |
 COST -------+------- LATENCY
             |
             |
          MEMORY
```

| Axis | Measure as | Why it binds |
|---|---|---|
| **Quality** | Your golden set score, with a CI (Phase 13) | The only one people measure |
| **Latency** | p50 and p99 time to first token, and tokens per second | Decides whether it can sit inline |
| **Throughput** | Requests per second at a fixed p99 | Decides how many GPUs you buy |
| **Memory** | Peak VRAM at your batch size and context length | Decides which GPU |
| **Cost** | Rupees per 1,000 alerts, fully loaded | The only one the business cares about |

**Measure p99, not average.** An average latency of 400ms with a p99 of 9 seconds is a system that feels broken, and the average hides it completely.

---

> **On the code in this phase.** The snippets show the shape of the thing, not a runnable
> module. Helper calls such as `approvals.consume`, `assemble_context`, `generate_streaming`
> and `estimate_cost_usd` are yours to implement against the contracts in
> `capstone-platform.md` section 3. **Treat any block here as a specification to implement
> and test, never as code to paste.** If you paste it, it will not run, and that is deliberate.

## 3. The study design

This is a proper experiment. Set it up once and it answers every model question you will get for the next year.

### The grid

| Dimension | Values |
|---|---|
| Base model size | 0.5B, 1.5B, 3B, 7B, 14B |
| Quantization | bf16, int8, Q5_K_M, Q4_K_M, Q3_K_M |
| Fine-tuned | base vs your LoRA |
| Batch size | 1, 4, 16, 64 |
| Context length | 512, 2048, 8192 |

**Do not run the full cross product.** That is 5 x 5 x 2 x 4 x 3 = 600 runs. Run the diagonal: fix everything else at a sensible default and vary one axis at a time, then fill in the interesting corners.

### The harness

```python
import time, statistics, json, torch
from dataclasses import dataclass, asdict

@dataclass
class BenchResult:
    model: str; quant: str; batch: int; ctx: int
    ttft_p50_ms: float; ttft_p99_ms: float
    tok_per_sec: float; req_per_sec: float
    peak_vram_gb: float
    golden_f1: float; golden_f1_lo: float; golden_f1_hi: float
    format_compliance: float
    usd_per_1k_requests: float

def bench(model, tokenizer, prompts, batch_size, n_warmup=5, n_runs=50):
    for p in prompts[:n_warmup]:                     # warm the cache and the kernels
        _ = generate(model, p, max_new_tokens=8)
    torch.cuda.reset_peak_memory_stats()

    ttfts, totals, out_tokens = [], [], 0
    # ONE streamed request per batch. Measuring TTFT and then regenerating
    # the full output separately double-counts prefill and corrupts throughput.
    for i in range(0, n_runs, batch_size):
        batch = prompts[i:i+batch_size]
        t0 = time.perf_counter()
        first_seen, out = None, None
        for event in generate_streaming(model, batch, max_new_tokens=256):
            if first_seen is None:
                first_seen = time.perf_counter()
            out = event
        t_end = time.perf_counter()

        ttfts.append((first_seen - t0) * 1000)
        totals.append(t_end - t0)
        out_tokens += sum(len(tokenizer.encode(o)) for o in out)

    return dict(
        ttft_p50_ms=statistics.median(ttfts),
        ttft_p99_ms=sorted(ttfts)[int(0.99 * len(ttfts))],
        tok_per_sec=out_tokens / sum(totals),
        req_per_sec=n_runs / sum(totals),
        peak_vram_gb=torch.cuda.max_memory_allocated() / 1e9,
    )
```

**Three mistakes that invalidate benchmarks, all common:**

1. **Not warming up.** The first call includes kernel compilation and cache allocation. Throw away the first five.
2. **Measuring on one prompt.** Use your real prompt distribution, with the real length spread. A benchmark on 20-token prompts tells you nothing about 2,000-token ones.
3. **Not pinning the GPU.** A shared or thermally throttled GPU produces noise you will mistake for signal.
4. **Too few samples for p99.** At batch 64 and `n_runs=50` you get one batch, so there is no p99 to report. **You need at least 200 completed requests per configuration**, and more if you want a stable tail.
5. **Measuring batch size instead of concurrency.** Real load is an arrival process, not a fixed batch. Drive the server with a concurrency level and an arrival schedule, record per-request queue time, and separate cold from warm.

---

## 4. Quantization, measured rather than assumed

Phase 10 said Q4_K_M is the practical default. **Now prove it on your task**, because the honest answer varies by task.

| Format | Size (7B) | Typical quality | What to actually check |
|---|---|---|---|
| bf16 | 14 GB | Reference | |
| int8 | 7 GB | Near identical | |
| Q5_K_M | 4.8 GB | Very close | |
| Q4_K_M | 4.1 GB | Slight loss | **Format compliance, not just accuracy** |
| Q3_K_M | 3.3 GB | Noticeable | |
| Q2_K | 2.6 GB | Degraded | |

**Lab 24.1:** evaluate every quantization on your golden set with bootstrap CIs.

**The specific thing to look for, which the general benchmarks miss:** on narrow structured tasks, quantization often degrades **format adherence and instruction following before it degrades reasoning**. Your verdict accuracy may hold at Q3 while valid JSON drops from 98% to 91%. That is the failure that breaks your pipeline, and a standard benchmark would not show it.

**Report the quality drop against the memory saving.** If Q4 costs you 0.4 points of F1 and halves your VRAM, that is a trade worth making, and now you can say so with numbers.

---

## 5. Latency and the serving stack

```python
# Three serving paths, benchmark all three
# 1. transformers, naive         -> the baseline, do not deploy this
# 2. llama.cpp / Ollama (GGUF)   -> CPU friendly, simple, single user
# 3. vLLM                        -> paged attention, continuous batching
```

**Lab 24.2:** same model, same prompts, three stacks. Measure throughput at batch 1, 8, 32, 64.

**What you will see:** vLLM barely wins at batch 1 and wins enormously at batch 32 and above, because of continuous batching and paged attention. **That gap is the entire argument for vLLM, and it only appears under concurrency.** Most people benchmark at batch 1 and conclude the serving stack does not matter.

### Speculative decoding

A small draft model proposes several tokens, the large model verifies them in one pass. When the draft is right, you got several tokens for the price of one.

```python
from vllm import LLM
llm = LLM(model="Qwen/Qwen2.5-7B-Instruct",
          speculative_model="Qwen/Qwen2.5-0.5B-Instruct",
          num_speculative_tokens=5)
```

**Lab 24.3:** measure the speedup on your task. **It depends entirely on acceptance rate**, which is high for structured, predictable output like your JSON verdicts and low for open-ended text. **Your task is the good case.** Measure it and report the acceptance rate alongside the speedup.

### KV cache arithmetic

```
kv_cache_bytes = 2 (K and V)
               x n_layers
               x n_kv_heads x head_dim
               x seq_len
               x batch_size
               x dtype_bytes

7B model, 32 layers, 32 heads, head_dim 128, 4096 context, batch 16, fp16:
  2 x 32 x 32 x 128 x 4096 x 16 x 2  ≈  34 GB
```

**That is more than the model weights.** It is why long contexts and high concurrency are expensive, why GQA and MQA exist, and why paged attention was a significant result. **Be able to do this arithmetic on a whiteboard.**

---

## 6. The size-versus-task curve

**Lab 24.4, the headline experiment.** Fine-tune the same data on 0.5B, 1.5B, 3B, 7B and 14B. Evaluate all five on the same golden set.

**What usually happens on a narrow structured task:**

```
golden F1
 0.90 |                    *-------*      <- plateau
      |              *
 0.80 |        *
      |    *
 0.65 | *
      +---------------------------------
        0.5B 1.5B  3B      7B     14B
```

**The plateau is the finding.** On a narrow task with good training data, quality typically saturates early, and everything past the knee buys you latency and cost with no accuracy. **The knee is your answer to "why this model size", and it is specific to your task and your data.**

**Then overlay the other axes:**

| Model | F1 (CI) | p99 ms | VRAM | INR per 10k alerts |
|---|---|---|---|---|
| 0.5B Q4 | 0.64 [.60,.68] | 180 | 0.6 GB | |
| 1.5B Q4 | 0.79 [.75,.83] | 320 | 1.3 GB | |
| 3B Q4 | 0.86 [.83,.89] | 610 | 2.4 GB | |
| 7B Q4 | 0.88 [.85,.91] | 1,340 | 4.6 GB | |
| 14B Q4 | 0.88 [.85,.91] | 2,900 | 9.1 GB | |
| **Encoder 180M** | **0.89 [.86,.92]** | **9** | **0.4 GB** | |

**Include the Phase 16 encoder row.** On verdict classification it will probably top the table at a fraction of the cost, and seeing that in your own numbers is the lesson.

**The 7B to 14B rows showing identical CIs is a result.** It says the extra 7 billion parameters bought nothing on this task.

---

## 7. The Pareto frontier

Plot quality against cost. Identify the points where no other configuration is better on both axes. Everything not on the frontier is dominated and should never be chosen.

```python
def pareto_front(results):
    front = []
    for r in results:
        if not any(o["quality"] >= r["quality"] and o["cost"] <= r["cost"]
                   and (o["quality"] > r["quality"] or o["cost"] < r["cost"])
                   for o in results):
            front.append(r)
    return sorted(front, key=lambda x: x["cost"])
```

**The deliverable is a one-page chart with the frontier marked and three recommended operating points:** cheapest acceptable, best value at the knee, and highest quality. **That chart answers every model selection question you will be asked for the next year**, and it is what an architecture review actually needs.

---

## 8. Distillation, measured

From Phase 16. Now quantify it.

**Lab 24.5:** label 10,000 examples with a large open-weight teacher model rented for a few hours. Fine-tune a 1.5B student. Measure:

```
gap closed = (student - base_1.5B) / (teacher - base_1.5B)
```

**Report the percentage of the teacher-student gap you closed, the cost of generating the labels, and the per-call cost saving at your volume.** That triple is the business case for distillation and it is a genuinely publishable result on security data, because very few people have measured it there.

---

## 9. Interview angle

**"Why did you choose a 3B model?"**
Show the curve. "Quality plateaus at 3B on this task. 7B costs 2.2x the latency for 2 points of F1 that sit inside the confidence interval. Here is the Pareto frontier and the three operating points."

**"How do you reduce inference cost?"**
Right-size the model using the curve, quantize to the measured knee, route easy cases to an encoder classifier, batch with vLLM, and use speculative decoding where the acceptance rate justifies it. **Five levers, in order of impact, each measured.**

**"Why is long context expensive?"**
Attention is quadratic in sequence length, and KV cache grows linearly with context and batch. Then do the KV arithmetic.

**"What breaks first when you quantize?"**
On structured tasks, format adherence and instruction following, usually before reasoning. Then cite your own numbers.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Throughput numbers are impossibly high | Measured TTFT and full generation as separate calls | One streamed request. Section 3 |
| p99 is meaningless | Too few completed requests | At least 200 per configuration, driven by concurrency not fixed batches |
| First run is much slower than the rest | Kernel compilation and cache allocation | Discard warmup runs, and report cold and warm separately |
| Quantized model scores the same but the pipeline breaks | Format compliance dropped, accuracy did not | Measure structure separately. This is the failure that matters |
| vLLM is no faster than Ollama | You benchmarked at batch 1 | Its advantage is continuous batching. It only appears under concurrency |

## 10. Checkpoint

1. Name the five axes of the efficiency tradeoff and the right measure for each.
2. Why p99 and not average latency?
3. Name the three mistakes that invalidate a benchmark.
4. What degrades first under quantization on a structured task, and why does a general benchmark miss it?
5. Why does vLLM win at batch 32 but not batch 1?
6. What decides whether speculative decoding helps, and why is structured output the good case?
7. Compute the KV cache for a 7B model at 8k context, batch 8, fp16.
8. What does a plateau in the size-versus-quality curve tell you, and what do you do with it?
9. What does it mean for a configuration to be dominated?
10. Give the five levers for reducing inference cost in order of impact.

Next: `25-data-engineering.md`
