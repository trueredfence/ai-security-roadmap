# Phase 22: Cloud GPU and Training Infrastructure
### Leaving the toy behind

**Effort:** 14 to 18 hours
**Output:** A reproducible training run on rented hardware, tracked, checkpointed, and costed to the rupee
**Spine contribution:** the training infrastructure every later model run uses

---

> **The problem.** Your training run needs eleven hours. The free notebook disconnects after two, loses everything, and cannot tell you afterwards what configuration produced the result. This phase is about running jobs that survive, cost what you predicted, and can be reproduced three weeks later.

## 1. Why free Colab was a lie I told you

A free T4 disconnects after a couple of hours, gives you 16 GB, no persistent disk, and no reproducibility. It is fine for a smoke test. It is not training infrastructure, and if your longest run is 90 minutes on a notebook that dies, you have not trained a model, you have run a demo.

**What changes when you rent properly:**
- Runs that take 8 to 40 hours and survive
- Models above 7B
- Multi-GPU, so you learn what sharding actually is
- Real cost numbers, which is what makes you credible in a budget conversation
- Reproducible environments

---

## 2. Where to rent, and what it costs

Prices move. Check before you commit. These are the order-of-magnitude figures to reason with.

| Provider | Good for | Notes |
|---|---|---|
| **RunPod** | Best starting point | Per-second billing, community cloud is cheapest, templates for HF stack |
| **Vast.ai** | Cheapest | Marketplace, variable reliability, good for non-critical runs |
| **Lambda Labs** | Clean multi-GPU | Simple, reliable, less spot capacity |
| **Modal** | Serverless training | Pay per second of execution, good developer experience, no idle cost |
| **AWS SageMaker** | Enterprise | You know AWS. Expensive, but it is the one your clients run |
| **Hugging Face Jobs** | Simplest path from the Hub | Runs directly against Hub datasets and models |

**Rough hourly, on-demand, late 2026, India-relevant regions:**

| GPU | VRAM | Approx USD/hr | Trains |
|---|---|---|---|
| RTX 4090 | 24 GB | 0.35 to 0.70 | 7B QLoRA comfortably, 13B tight |
| A100 40GB | 40 GB | 1.00 to 1.80 | 13B QLoRA, 7B full fine-tune |
| A100 80GB | 80 GB | 1.60 to 2.50 | 34B QLoRA, 13B full |
| H100 80GB | 80 GB | 2.50 to 4.00 | Everything above, 2 to 3x faster |
| 8x A100 80GB | 640 GB | 12 to 20 | 70B QLoRA, real pretraining |

**Spot and interruptible instances are 50 to 80% cheaper.** They can be killed with 30 seconds notice, which is exactly why section 5 exists.

### The budget discipline

**Set a hard cap before you start, and write it on a sticky note.** The classic failure is leaving an 8xA100 idle overnight because you forgot. That is 150 USD for nothing.

```bash
# On every box, first command, no exceptions
echo "sudo shutdown -h +480" | at now    # hard stop in 8 hours
```

**Budget for this roadmap:** 300 to 600 USD covers everything including the capstone, if you are disciplined. It is 2,000 USD if you are not. The pretraining runs in Phase 23, the five-size fine-tune grid in Phase 24, and the teacher labelling in Phase 16 are the three items that dominate it; cut any of those and the number drops sharply.

---

## 3. The Hugging Face stack, end to end

Stop treating the Hub as a download site. It is your registry, dataset store, and artifact repository.

```bash
pip install -U "huggingface_hub[cli]" transformers datasets accelerate peft trl
hf auth login
```

### Datasets, versioned

```python
from datasets import Dataset, DatasetDict, load_dataset

ds = DatasetDict({
    "train": Dataset.from_json("data/soc_train.jsonl"),
    "validation": Dataset.from_json("data/soc_val.jsonl"),
    "test": Dataset.from_json("data/soc_test.jsonl"),
})

ds.push_to_hub("tpsingh/soc-triage-v1", private=True)

# Every push is a git commit. Pin a revision for reproducibility.
ds = load_dataset("tpsingh/soc-triage-v1", revision="a1b2c3d")
```

**Pin the revision in your training script.** "Trained on soc-triage-v1" is meaningless if you pushed three times that week.

### Models, versioned

```python
model.push_to_hub("tpsingh/soc-lm-qwen3b-lora-v3", private=True)
tokenizer.push_to_hub("tpsingh/soc-lm-qwen3b-lora-v3", private=True)
```

**Naming convention, pick one and hold it:** `{task}-{base}-{method}-v{n}`. In six months you will have 20 adapters and no memory of which was which.

### The model card is not optional

```python
from huggingface_hub import ModelCard, ModelCardData
card = ModelCard.from_template(
    card_data=ModelCardData(language="en", license="apache-2.0",
                            base_model="Qwen/Qwen2.5-3B-Instruct",
                            datasets=["tpsingh/soc-triage-v1"]),
    model_description="...", intended_use="...", limitations="...",
    eval_results="...", training_config="...")
card.push_to_hub("tpsingh/soc-lm-qwen3b-lora-v3")
```

Phase 10 says what goes in it. Write it at training time, not six months later when you cannot remember.

---

## 4. The reproducible training job

**Stop using notebooks for real runs.** A notebook is for exploration. A run that costs 40 USD is a script in version control.

```
training/
├── pyproject.toml
├── Dockerfile
├── configs/
│   ├── base.yaml
│   └── soc_lm_v3.yaml
├── src/soclm/
│   ├── data.py          loading, formatting, validation
│   ├── model.py         model and adapter construction
│   ├── train.py         the entry point
│   └── eval.py          Phase 13 harness
└── tests/
    ├── test_data.py     schema, no leakage between splits, chat template correctness
    └── test_smoke.py    2-step training run on 10 examples
```

```yaml
# configs/soc_lm_v3.yaml
run_name: soc-lm-qwen3b-v3
seed: 42

data:
  repo: tpsingh/soc-triage-v1
  revision: a1b2c3d
  max_seq_len: 2048

model:
  base: Qwen/Qwen2.5-3B-Instruct
  load_in_4bit: true
  lora: {r: 16, alpha: 32, dropout: 0.05, target_modules: all-linear}

train:
  epochs: 3
  lr: 2.0e-4
  per_device_batch_size: 4
  grad_accum: 4
  warmup_ratio: 0.03
  lr_scheduler: cosine
  bf16: true
  gradient_checkpointing: true
  save_strategy: steps
  save_steps: 100
  eval_steps: 100

tracking:
  project: soc-lm
  tags: [qlora, qwen3b, v3]
```

**Every run is fully described by a config file in git.** When a result is surprising, you can answer "what exactly produced this" without guessing.

### Determinism

```python
import torch, random, numpy as np, os

def set_seed(seed: int) -> None:
    random.seed(seed); np.random.seed(seed); torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    os.environ["PYTHONHASHSEED"] = str(seed)
    torch.backends.cudnn.deterministic = True
    torch.backends.cudnn.benchmark = False      # slower, reproducible
```

**Full determinism on GPU is not achievable** because of non-deterministic kernels and floating point reduction order. Seeds get you close enough to debug. Say that accurately in an interview rather than claiming reproducible runs.

---

> **On the code in this phase.** The snippets show the shape of the thing, not a runnable
> module. Helper calls such as `approvals.consume`, `assemble_context`, `generate_streaming`
> and `estimate_cost_usd` are yours to implement against the contracts in
> `capstone-platform.md` section 3. **Treat any block here as a specification to implement
> and test, never as code to paste.** If you paste it, it will not run, and that is deliberate.

## 5. Spot instances and checkpointing

This is the skill that makes cheap compute usable.

```python
from transformers import TrainingArguments

args = TrainingArguments(
    output_dir="/workspace/ckpt",
    save_strategy="steps", save_steps=100, save_total_limit=3,
    resume_from_checkpoint=True,
    ...
)
trainer.train(resume_from_checkpoint=last_checkpoint_if_any())
```

**Checkpoint to persistent storage, not the instance disk.** On a spot box the disk dies with the instance.

```bash
# sync checkpoints to object storage every few minutes
while true; do
  rclone sync /workspace/ckpt remote:soc-lm/ckpt --exclude "*.tmp"
  sleep 300
done &
```

**Lab 22.1:** start a long run on a spot instance, kill it deliberately at 40% progress, and resume from the last checkpoint. **Verify the loss curve is continuous across the restart.** If there is a visible discontinuity, your optimizer or scheduler state is not being restored and your resume is a lie.

---

## 6. Multi-GPU: what is actually happening

Three strategies. Know which one you are using and why.

| Strategy | What it splits | Use when |
|---|---|---|
| **DDP** (Distributed Data Parallel) | The batch. Full model copy per GPU | Model fits on one GPU. The default |
| **FSDP / ZeRO-3** | Parameters, gradients and optimizer state across GPUs | Model does not fit on one GPU |
| **Tensor / pipeline parallel** | Individual layers across GPUs | Very large models. You will not need this |

```bash
accelerate config          # answer the questions once
accelerate launch --num_processes 4 src/soclm/train.py --config configs/soc_lm_v3.yaml
```

```yaml
# FSDP via accelerate config, for when the model does not fit
distributed_type: FSDP
fsdp_config:
  fsdp_sharding_strategy: FULL_SHARD
  fsdp_offload_params: false
  fsdp_auto_wrap_policy: TRANSFORMER_BASED_WRAP
  fsdp_state_dict_type: SHARDED_STATE_DICT
```

**The memory arithmetic you should be able to do on a whiteboard,** because it is a common interview question:

```
Full fine-tune, Adam, bf16, N billion parameters:
  weights            2N GB
  gradients          2N GB
  optimizer state    8N GB   (fp32 momentum and variance)
  activations        varies with batch and sequence length
  -------------------------------------------------
  roughly 12N GB plus activations

  7B model  -> ~84 GB plus activations. Will not fit on one 80GB card.

QLoRA, same model:
  base weights 4-bit   0.5N GB   = 3.5 GB
  LoRA params + grads + optimizer on ~0.2% of params  = well under 1 GB
  activations with gradient checkpointing             = 2 to 4 GB
  -------------------------------------------------
  roughly 8 GB. Fits on a 16 GB card with room.
```

**Lab 22.2:** run the same job under DDP on 2 GPUs and measure throughput against 1 GPU. **It will not be 2x.** Find out where the loss is: communication overhead, batch size effects, or data loading. Report the scaling efficiency as a percentage.

---

## 7. Experiment tracking

```python
import mlflow

mlflow.set_tracking_uri(cfg.tracking.uri)          # your own MLflow server
mlflow.set_experiment(cfg.tracking.project)
mlflow.start_run(run_name=cfg.run_name)
mlflow.log_params(OmegaConf.to_container(cfg, resolve=True))

# TrainingArguments(report_to="mlflow") wires the rest
mlflow.log_metrics({"eval/golden_f1": f1, "eval/format_compliance": fc,
           "cost/usd_so_far": hours_elapsed * HOURLY_RATE})
```

**Log the cost as a metric.** It turns "that run was expensive" into a number on the same chart as the quality, and that chart is what you show a budget holder.

**Always log:** the full config, git commit hash, dataset revision, GPU type and count, tokens per second, peak memory, and total cost. Six months later this is the difference between a result and a rumour.

Aim is the lighter alternative. Both are Apache 2.0 and run on your own box. Weights and Biases is commercial SaaS and is out of scope for this roadmap (Phase 00 section 6).

---

## 8. Cost modelling

```python
def estimate_cost(n_examples, avg_tokens, epochs, tokens_per_sec, usd_per_hour):
    total_tokens = n_examples * avg_tokens * epochs
    hours = total_tokens / tokens_per_sec / 3600
    return hours, hours * usd_per_hour

# Measure tokens_per_sec from a 50-step run first. Never guess it.
h, usd = estimate_cost(3000, 900, 3, tokens_per_sec=4200, usd_per_hour=1.40)
print(f"{h:.1f} hours, ${usd:.2f}")
```

**The discipline: run 50 steps, measure throughput, extrapolate, decide, then launch.** Three minutes of measurement prevents a surprise bill and it is exactly how you would scope a client engagement.

**Lab 22.3:** build a cost table for your capstone. Three base model sizes by three dataset sizes, estimated from measured throughput. **That table is a deliverable**, and it is the sort of thing that gets quoted in an architecture review.

---

## 9. Labs

**22.1** Spot interruption and resume, with a continuous loss curve across the restart.
**22.2** DDP scaling efficiency on 2 GPUs, with the bottleneck identified.
**22.3** The cost table, from measured throughput.
**22.4** Full reproducibility test: take a config from a run three days old, re-run it, and compare final eval metrics. Document how close they land and explain any gap.
**22.5** Dockerise the training job. Run it on two different providers from the same image and confirm the results match.

---

## 10. Interview angle

**"How would you train a 7B model if it does not fit in memory?"**
QLoRA first, because it usually removes the problem entirely. If a full fine-tune is genuinely required, FSDP with full sharding, gradient checkpointing, and CPU offload for optimizer state if needed. Then do the 12N arithmetic out loud. **Doing the memory maths on a whiteboard is what separates people who have trained models from people who have read about it.**

**"How do you control training cost?"**
Measure throughput on 50 steps, extrapolate, set a hard cap, use spot with checkpoint and resume, log cost as a tracked metric, and auto-shutdown on every box.

**"How do you make a training run reproducible?"**
Config in git, pinned dataset revision, pinned base model revision, seeded, containerised, and tracked. Then the honest caveat about GPU non-determinism.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Spot instance killed, checkpoint resume looks wrong | Optimizer or scheduler state not restored | Check the loss curve is continuous across the restart. A step is a lie |
| Bill far higher than expected | An idle box nobody shut down | Auto-shutdown command on every machine, first thing, no exceptions |
| Two GPUs give 1.3x not 2x | Communication overhead or data loading | Measure and report the scaling efficiency. Find the bottleneck before buying more |
| Cannot reproduce last week's result | Dirty git, unpinned data revision, or a library update | Log the commit, the dirty flag, the dataset revision and the container digest |
| Out of memory at a batch size that worked yesterday | Sequence length, or another process on the card | Check actual free VRAM. On shared boxes you are not alone |

## 11. Checkpoint

1. Why is a free Colab T4 not training infrastructure?
2. Do the 12N memory arithmetic for a full fine-tune of a 13B model with Adam in bf16.
3. What does QLoRA change in that arithmetic, and by roughly how much?
4. Explain DDP versus FSDP in one sentence each. When do you need the second?
5. Why will 2 GPUs not give you 2x throughput, and how would you find the bottleneck?
6. What must be checkpointed for a spot resume to be genuine, and how do you verify it?
7. Name six things you log on every run and why each one matters six months later.
8. How do you estimate the cost of a training run before launching it?
9. Why is full GPU determinism not achievable, and what do you say instead?

Next: `23-pretraining-from-scratch.md`
