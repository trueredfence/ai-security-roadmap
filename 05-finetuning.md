# Phase 5: Fine-Tuning
### Making a model yours, and knowing when not to bother

**Effort:** 18 to 24 hours
**Output:** A fine-tuned model, and the judgement to know when fine-tuning is the wrong tool
**Project 1 starts here.**

---

> **The problem.** A general model can reason about your alerts but writes four paragraphs when your pipeline needs six fields, uses severity words your team does not use, and formats the output differently every time. The reasoning is fine. The behaviour is wrong. This phase is about fixing behaviour, and about recognising the much more common case where you should not be fine-tuning at all.

## 1. The ladder, and the mistake nearly everyone makes

There are five ways to make a model do what you want. Climb this ladder from the bottom and stop as soon as it works.

| Rung | Method | Cost | Time | Changes what |
|---|---|---|---|---|
| 1 | **Better prompt** | Free | Minutes | Nothing. You just asked properly |
| 2 | **Few-shot examples in the prompt** | Tokens | Minutes | Nothing. The model copies your examples |
| 3 | **RAG** | Infrastructure | Days | What the model knows right now |
| 4 | **Fine-tuning** | GPU hours | Weeks | How the model behaves |
| 5 | **Pretraining** | Millions | Months | Everything. You will never do this |

**The mistake:** reaching for rung 4 when rung 3 was the answer.

> **Fine-tuning teaches behaviour. RAG supplies knowledge.**

Memorise that line. It settles most arguments.

- "The model does not know our internal asset inventory." **That is RAG.** Fine-tuning will not reliably put facts in, and facts change.
- "The model does not know about CVEs published last month." **That is RAG.** It will be stale the day after you finish training.
- "The model will not answer in our alert format, uses the wrong severity words, and writes three paragraphs when we need four fields." **That is fine-tuning.** It is behaviour.
- "The model does not understand our internal terminology for our environments." **That is both.** Fine-tune the vocabulary and style, RAG the current details.

**Before you fine-tune anything, write down the sentence "I am fine-tuning because ______" and check that the blank describes a behaviour, not a fact.** If you cannot, go and build RAG instead and save yourself three weeks.

---

## 2. What fine-tuning actually does to the model

Full fine-tuning means continuing training on your data, updating all the weights. For a 7 billion parameter model you need roughly 70 to 100 GB of GPU memory, because you store the weights, the gradients, and the optimizer state. That is multiple expensive GPUs.

**LoRA solves this**, and it is the reason you can do this at all.

### LoRA in plain words

Instead of changing the model's weights, freeze them completely and add a small set of new weights alongside. During training, only the new ones learn. At inference, the original output and the adapter output get added together.

The trick is that the adapter is **low rank**, meaning it is built from two small matrices instead of one big one. If the original weight matrix is 4096 x 4096 (16.7 million numbers), LoRA replaces the update with two matrices of 4096 x 16 and 16 x 4096 (131,000 numbers). That is 0.8% of the size, and it works almost as well.

```
Original path (frozen):   input ---> [ big weight matrix W ] ---> output
                                 \                             /
LoRA path (trainable):            -> [ A ] -> [ B ] ---------->
                                      small    small
```

**What this buys you:**
- Train a 7B model on a 16 GB free Colab GPU
- The adapter file is 50 to 200 MB, not 14 GB
- You can keep several adapters for one base model and swap them. One for alert triage, one for report writing, same base model underneath
- Training takes hours, not days

**QLoRA** adds one more step: load the frozen base model in 4-bit precision instead of 16-bit. That cuts memory by roughly four times again, at a small quality cost. **This is what you will use.** It is why fine-tuning on free hardware is possible at all.

### The settings that matter

| Setting | What it means | Start with |
|---|---|---|
| `r` (rank) | Size of the adapter. Higher means more capacity and more overfitting risk | 16 |
| `lora_alpha` | Scaling. Convention is 2x the rank | 32 |
| `lora_dropout` | Regularization | 0.05 |
| `target_modules` | Which layers get adapters | `"all-linear"` |
| `learning_rate` | Step size | 2e-4 |
| `epochs` | Passes over your data | 2 to 3 |

**Do not tune these first.** If your results are bad, the problem is your dataset 90% of the time. Fix the data before you touch the hyperparameters. People waste entire weeks on this exact mistake.

---

## 3. The dataset is the whole job

This is the part nobody puts in the tutorial, and it is 80% of the work and 95% of the outcome quality.

### Quality beats quantity, consistently

| Dataset | Typical result |
|---|---|
| 200 excellent, consistent examples | Noticeably better behaviour |
| 1,000 to 3,000 excellent examples | The sweet spot for a behaviour task |
| 10,000 inconsistent examples | Worse than 500 good ones. The model learns the inconsistency |

**The rule:** if two of your examples would have conflicting answers for similar input, the model learns to be inconsistent. It does not learn to split the difference, it learns that both are acceptable, and you get randomness. In alert triage data labelled by five analysts who disagree, this is the single biggest problem you will face.

### The format

Modern instruct models expect a chat structure:

```json
{"messages": [
  {"role": "system",    "content": "You are a Tier 1 SOC analyst. Respond in the fixed JSON schema."},
  {"role": "user",      "content": "ALERT: Multiple failed SSH logins from 185.220.101.5 followed by success for user root, then outbound connection to 91.219.x.x:4444.\nASSET: prod-db-01, Crown Jewel, Finance"},
  {"role": "assistant", "content": "{\"verdict\":\"TRUE_POSITIVE\",\"confidence\":0.92,\"severity\":\"CRITICAL\",\"attack_technique\":\"T1110.001 Brute Force / T1021.004 SSH\",\"reasoning\":\"Successful root authentication after repeated failures, followed by outbound connection on a known reverse shell port from a crown jewel asset.\",\"next_actions\":[\"Isolate prod-db-01\",\"Reset root credentials and audit authorized_keys\",\"Hunt for the same source IP across all assets\"]}"}
]}
```

Saved as JSONL, one object per line.

**The system prompt must be identical in every training example and identical again at inference.** If you train with one system prompt and serve with another, you have partially undone your training. This catches people out constantly.

### Where SOC training data comes from

1. **Your own historical tickets.** The best source by far, if you can get them and sanitise them. Real alerts with real analyst verdicts. Strip hostnames, IPs, usernames, and anything else identifying, and replace them with consistent synthetic equivalents.
2. **Public datasets.** See `resources-and-datasets.md`. Decent for volume, weak on realistic analyst reasoning.
3. **Synthetic generation.** Use a strong model to generate alerts and verdicts, then **review every one yourself**. This is where domain experience earns its keep: an experienced analyst spots a wrong verdict in two seconds, and a general annotator cannot.

### The synthetic data trap

If you generate training data with a big model and train a small model on it, the small model learns to imitate the big model, **including its mistakes.** It cannot exceed its teacher, and it inherits the teacher's blind spots without inheriting the teacher's general capability to recover from them.

**The fix:** generate the inputs synthetically, write or verify the outputs yourself. Generating 2,000 realistic alerts is tedious work a model does well. Deciding the correct verdict for each is expert work that you do. That division is the right one, and it is what makes your model worth more than the generic one.

### Rules for building the set

- **Deduplicate aggressively.** Near-duplicates inflate your evaluation scores and teach nothing.
- **Cover the edge cases on purpose.** If you only have clear true positives and clear false positives, the model will be useless on the ambiguous ones, which are the only ones you actually need help with.
- **Include refusals.** Examples where the correct answer is "insufficient information to determine". Otherwise the model will always commit to a verdict, because every example it saw had one.
- **Balance the classes.** If 90% of your examples are false positives, the model learns to say false positive.
- **Split before you do anything else.** 80% train, 10% validation, 10% test. Split by incident or by time, never randomly across related alerts, or you have leakage.

---

## 4. Lab 5.1: Your first fine-tune, end to end

Run this on free Colab with a T4. Use Unsloth, which is roughly 2x faster and uses far less memory than the plain Hugging Face path.

```python
# In Colab: Runtime -> Change runtime type -> T4 GPU
!pip install -q unsloth

from unsloth import FastLanguageModel
import torch

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name     = "unsloth/Qwen2.5-3B-Instruct",
    max_seq_length = 2048,
    load_in_4bit   = True,
)

model = FastLanguageModel.get_peft_model(
    model,
    r = 16,
    lora_alpha = 32,
    lora_dropout = 0.05,
    target_modules = ["q_proj","k_proj","v_proj","o_proj",
                      "gate_proj","up_proj","down_proj"],
    use_gradient_checkpointing = "unsloth",
    random_state = 42,
)

from datasets import load_dataset
dataset = load_dataset("json", data_files="soc_train.jsonl", split="train")

def to_text(example):
    return {"text": tokenizer.apply_chat_template(
        example["messages"], tokenize=False, add_generation_prompt=False)}

dataset = dataset.map(to_text)

from trl import SFTTrainer, SFTConfig

trainer = SFTTrainer(
    model = model,
    train_dataset = dataset,
    args = SFTConfig(
        per_device_train_batch_size = 2,
        gradient_accumulation_steps = 4,     # effective batch size 8
        warmup_steps = 10,
        num_train_epochs = 3,
        learning_rate = 2e-4,
        logging_steps = 5,
        optim = "adamw_8bit",
        output_dir = "outputs",
        report_to = "none",
    ),
)

trainer.train()

model.save_pretrained("soc-lm-lora")
tokenizer.save_pretrained("soc-lm-lora")
```

**Before you run it on your real data, run it on 20 examples for 1 epoch.** Confirm the pipeline works end to end. Nothing is more annoying than discovering a formatting bug four hours into a training run.

**Note on model choice:** Qwen2.5-3B-Instruct is a reliable, well-documented, Apache 2.0 licensed starting point that fits a free T4 comfortably. Newer models come out every few months. Check Unsloth's model list for what is current and what has a working notebook before you start, rather than taking any specific model name here as permanent. **The method does not change. Only the model name does.**

---

## 5. Reading the loss curve

This is your main diagnostic. Learn to read it.

| What you see | What it means | What to do |
|---|---|---|
| Training loss falls steadily, validation follows | Working correctly | Nothing. Let it run |
| Training loss falls, validation rises | Overfitting | Fewer epochs, more data, lower rank |
| Loss flat from the start | Not learning | Learning rate too low, or the data format is wrong |
| Loss jumps around wildly | Learning rate too high | Drop it by 10x |
| Loss becomes `nan` | Something exploded | Lower the learning rate, check for bad rows in the data |
| Loss drops to near zero very fast | Your task is too easy, or you have duplicates | Check for leakage |

**Typical healthy numbers for an SFT run:** starting loss around 1.5 to 2.5, ending around 0.5 to 0.9. **A final loss near 0.1 is a warning sign, not a success.** It usually means memorisation.

---

## 6. Evaluation: did it actually get better?

Vibes are not evaluation. Build this before you train, not after, or you will fool yourself.

### Four layers, all of them

**1. Format compliance.** The easiest and most valuable. Did it produce valid JSON with all required fields and allowed values?

```python
import json
def check_format(output):
    try:
        d = json.loads(output)
    except Exception:
        return False, "invalid json"
    required = {"verdict","confidence","severity","attack_technique","reasoning","next_actions"}
    if not required.issubset(d): return False, f"missing {required - set(d)}"
    if d["verdict"] not in {"TRUE_POSITIVE","FALSE_POSITIVE","NEEDS_INVESTIGATION"}:
        return False, "bad verdict value"
    return True, "ok"
```

This number alone often justifies the whole project. Base models get maybe 60 to 80% format compliance. A fine-tuned model should hit 98%+. **That is a real, measurable business result**: it means the output can go into a pipeline without a parsing layer that breaks every week.

**2. Task accuracy.** On your held-out test set, how often is the verdict correct? Use the Phase 1 metrics: precision, recall, confusion matrix. Not accuracy alone.

**3. LLM as judge.** Have a large open-weight model score the reasoning quality, 1 to 5, against a rubric you write. Useful for the parts you cannot measure mechanically. Treat it as a weak signal, because judges have biases, including a preference for longer answers.

**4. Human review.** You, reading 50 outputs. Nothing replaces this. You will catch things that no metric does.

### The three comparisons you must run

Always report your fine-tuned model against:

1. **The base model with the same prompt.** Did fine-tuning help at all?
2. **The base model with a good few-shot prompt.** Did fine-tuning beat the cheap option? **Sometimes the answer is no**, and you need to be honest about that.
3. **A large open model (30B to 70B) rented for a few hours.** This sets the ceiling. You will lose on reasoning. You should win on format consistency, cost per alert, and latency, and those are the reasons you built it. Phase 00 section 6 explains why the ceiling model is open-weight and not a commercial API.

**Report all three in your project writeup.** A result presented without a baseline is not a result.

---

## 7. Catastrophic forgetting

Fine-tune hard enough on a narrow task and the model gets worse at everything else. Train it only on alert triage and it may lose the ability to write a clear sentence or follow a general instruction.

**Signs:** it answers every question as if it is an alert. It cannot hold a normal conversation. It produces your JSON schema when you ask it something unrelated.

**Prevention:**
- Fewer epochs. Two or three, not ten
- Lower learning rate
- Keep 5 to 10% general instruction examples mixed into your training data
- LoRA already helps a lot here, because the base weights are frozen

---

## 8. Serving your fine-tuned model

```python
# Merge the adapter into the base model and export for Ollama
model.save_pretrained_gguf("soc-lm", tokenizer, quantization_method="q4_k_m")
```

Then create a `Modelfile`:

```
FROM ./soc-lm.gguf
PARAMETER temperature 0
PARAMETER num_ctx 4096
SYSTEM """You are a Tier 1 SOC analyst. Respond only in the fixed JSON schema."""
```

```bash
ollama create soc-lm -f Modelfile
ollama run soc-lm
```

Your model is now running locally, costs nothing per call, and never sends a log line outside your network. **That last point is the actual business case in a regulated environment, and it is worth more than two points of accuracy.**

---

## 9. Break it on purpose

1. **Train on 20 examples.** See it overfit completely and parrot the training data back.
2. **Train with inconsistent labels.** Take 100 examples and flip 30 verdicts at random. Watch the model become unreliable in a way that is hard to diagnose from the loss curve alone. This simulates real analyst disagreement.
3. **Change the system prompt at inference.** Train with one, serve with another. Watch quality drop. Now you understand why the system prompt is part of the contract.
4. **Push epochs to 10.** Watch validation loss rise while training loss keeps falling. Save the overfitted model and compare its outputs to the 3-epoch version on new alerts.
5. **Ask it something unrelated.** "What is the capital of France?" If it answers in alert JSON, you have found catastrophic forgetting.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Fine-tuned model is worse than the base model | Dataset too small, inconsistent, or badly formatted | Check the chat template renders correctly before blaming the model |
| It memorised the training set | Too many epochs, too few examples | Two or three epochs. Watch validation loss |
| Output format is right, verdicts are wrong | You taught it the shape and not the judgement | Your labels are probably inconsistent. Measure your own agreement (Phase 13) |
| It answers everything in alert JSON, including unrelated questions | Catastrophic forgetting | Fewer epochs, lower learning rate, mix in some general instruction examples |
| Quality dropped after deployment and nothing changed | The serving system prompt differs from the training one | Compare them byte for byte. This is a silent killer |
| Training crashes after four hours | No smoke test | Always run 20 examples for one epoch first. Ten minutes saves a day |
| Few-shot prompting beats your fine-tune | Entirely possible | Report it and ship the prompt. That result saves a project |

## What went wrong in the real world

**Samsung, 2023.** Within weeks of allowing engineers to use a public chatbot, there were multiple incidents of confidential material being pasted into it, including source code and internal meeting content. The company restricted use shortly afterwards.

**Nobody attacked anything.** The data left because the tool was useful and the boundary was undefined.

**Why this sits in the fine-tuning phase:** it is the clearest illustration of why your training data pipeline needs a gate rather than a policy. Once sensitive content is in a training set, it is in the weights, and Phase 09's erasure problem has no good answer. The control has to be upstream, which is Phase 25.

## Interview angle

**"Fine-tune or RAG?"**
Fine-tuning teaches behaviour, RAG supplies knowledge. Facts that change go in RAG. Format, style and reasoning patterns go in fine-tuning. Most people fine-tune when they needed RAG, and find out three weeks later.

**"Explain LoRA to a manager."**
Freeze the model's billions of weights, train a small set of new ones alongside. The adapter is a fraction of a percent of the size, trains in hours, and you can keep several for one base model and swap them.

**"How much training data do you need?"**
Fewer good examples beat more inconsistent ones. One to three thousand consistent examples beats ten thousand where two annotators disagree, because the model learns the inconsistency rather than averaging it out.

**"How do you know the fine-tune helped?"**
Three baselines, always: the base model with the same prompt, the base model with a good few-shot prompt, and a large model as the ceiling. If few-shot prompting wins, say so. That result saves the organisation a project.

**"What goes wrong?"**
Catastrophic forgetting from too many epochs. A system prompt that differs between training and serving, which degrades quality silently and is very hard to diagnose.

## 10. Checkpoint

1. State the difference between what fine-tuning changes and what RAG changes, in one sentence.
2. Your team wants the model to know the current asset inventory. Fine-tune or RAG? Why?
3. Explain LoRA to a non-technical manager in three sentences.
4. What does QLoRA add on top of LoRA and why does it matter to you?
5. Why does 500 consistent examples beat 5,000 inconsistent ones?
6. What is the synthetic data trap, and what is the correct division of labour between you and a generator model?
7. Name the four layers of evaluation and the three baselines you must compare against.
8. Your validation loss starts rising at epoch 4. What do you do?
9. Why does the system prompt have to be identical in training and serving?

**Now start Project 1.** Open `project-1-soc-analyst-model.md`.

Next phase: `06-rag.md`
