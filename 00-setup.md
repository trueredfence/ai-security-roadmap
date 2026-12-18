# Phase 0: Setup
### Get a working lab, and agree the rules with yourself

**Effort:** 3 to 4 hours
**Output:** A machine that can train models, four accounts, and your first model running

---

## 1. The hardware question, answered honestly

You do not need a GPU to start. From Phase 22 you rent one. Free cloud GPUs cover Parts 1 to 3 and smoke tests only.

| What you want to do | What you need |
|---|---|
| Phases 1 to 3 (classical ML, small neural nets) | Any laptop, 8 GB RAM |
| Phase 4 (run a small LLM locally) | 16 GB RAM, any laptop. Slow but fine |
| Phase 5 and Project 1 (fine-tuning) | Free Google Colab T4 (16 GB GPU) or Kaggle (2x T4, 30 hours a week free) |
| Faster fine-tuning, bigger models | rent an A100 or H100 by the hour (Phase 22) |

**Rent, do not buy.** Free Colab is for smoke tests only in this roadmap. From Phase 22 you rent properly: RunPod, Vast.ai, Lambda or Modal, at roughly 0.35 to 2.50 USD per hour depending on the card. Budget 300 to 600 USD for the whole roadmap including the capstone, if you are disciplined about shutdowns.

**Do not buy a GPU.** By the time you finish Phase 24 you will know exactly what your workload needs, and the answer is usually that renting for the few weeks a year you train is cheaper than owning.

**Rule of thumb for VRAM:** a model needs roughly 2 GB of GPU memory per billion parameters at 4-bit quantization, plus a couple of GB of overhead. So a 7 billion parameter model needs about 16 GB to fine-tune with QLoRA, which is exactly what a free Colab T4 gives you. A 3 billion parameter model fits comfortably with room to breathe, which is why most of your labs will use one.

---

## 2. Accounts to create

All free. Do these now, in this order.

1. **Google account** for Colab (`colab.research.google.com`). This is your main GPU. Free tier gives you a T4 for a few hours at a time.
2. **Kaggle** (`kaggle.com`). Free 30 hours a week of GPU, plus the biggest public collection of security datasets. Verify your phone number or you do not get the GPU.
3. **Hugging Face** (`huggingface.co`). This is the place models and datasets live. Create a read token under Settings, Access Tokens. You will need it in Phase 5.
4. **GitHub** (`github.com`). Where your work lives. If you already have one, use it.

Experiment tracking comes later and is self-hosted MLflow, not a SaaS account. Nothing to sign up for.

---

## 3. Local installs

### Python

Install **Miniconda** (`docs.conda.io/en/latest/miniconda.html`). Do not use the Python from the Microsoft Store, and do not use whatever Python came with some other tool. Conda keeps each project's libraries separate, which saves you from an entire category of problems that will otherwise eat your weekends.

After installing, open the Anaconda Prompt and run:

```bash
conda create -n ai python=3.11 -y
conda activate ai
pip install numpy pandas scikit-learn matplotlib seaborn jupyterlab
```

Then test it:

```bash
python -c "import pandas, sklearn; print('ok', sklearn.__version__)"
```

If it prints `ok` and a version number, you are set.

**Always run `conda activate ai` before you start work.** When something mysteriously cannot find a library, this is the first thing to check. It is the cause about half the time.

### VS Code

Install VS Code (`code.visualstudio.com`), then add two extensions: **Python** and **Jupyter**, both from Microsoft. This gives you a notebook environment inside a proper editor.

### Ollama

Install Ollama (`ollama.com`). This runs language models on your own machine with one command. You will use it from Phase 4 onwards, and it is the single easiest way to get a feel for how these models behave.

```bash
ollama pull qwen2.5:3b
ollama run qwen2.5:3b
```

Type a question. You now have a language model running locally with no internet and no API key. Type `/bye` to exit.

---

## 4. Your first fifteen minutes

Do this now, before reading anything else. It is important that your first contact with AI is you making something work, not you reading about someone else making something work.

Open Colab, create a new notebook, and run this in a cell:

```python
!pip install -q transformers torch

from transformers import pipeline

classifier = pipeline("sentiment-analysis")

samples = [
    "Your account has been suspended. Click here immediately to restore access.",
    "Hi Raj, attaching the Q3 report we discussed in the standup.",
    "URGENT: wire transfer required today, CEO approval attached, do not call."
]

for s in samples:
    print(classifier(s), s[:50])
```

It downloads a model and classifies each line. Two things to notice:

1. You just ran a neural network with 110 million parameters in three lines of code.
2. It was trained on movie reviews, so it is confidently wrong about phishing. The third line is a textbook BEC lure, and the model has no idea. **That gap between fluent output and actual correctness is the single most important thing in this entire roadmap.** Remember how this felt.

---

## 5. Engineering practice

You write code here. These are the habits that stop a roadmap of this size turning into 40 untitled notebooks.

### Notebooks are for exploration, not for runs that matter

A notebook is where you poke at data for twenty minutes. **Anything you will want to reproduce is a module with a config file in git.** From Phase 22 onward, a training run that costs money is a script, containerised, with the config committed. This is not ceremony; it is the only way to answer "what produced this number" six months later.

### Project structure, from day one

```
labs/phase-02/
├── pyproject.toml
├── src/phase02/
│   ├── features.py
│   └── model.py
├── tests/
│   └── test_features.py
└── configs/
    └── baseline.yaml
```

```bash
pip install uv
uv init && uv add pandas scikit-learn pytest
uv run pytest
```

### Tests, even in labs

Three that pay for themselves repeatedly:

```python
def test_no_leakage(train_df, test_df):
    assert not set(train_df.incident_id) & set(test_df.incident_id)

def test_feature_shape(df):
    f = build_features(df)
    assert f.notna().all().all(), f.isna().sum()[lambda s: s > 0]

def test_pipeline_smoke():
    # End to end on 10 rows. Catches format bugs before a 4-hour run.
    assert run_pipeline(sample_10_rows()) is not None
```

**The smoke test is the one that saves the most time.** Run it before every real training job.

### Using AI agents as a pair, without outsourcing the thinking

You supervise coding agents already. Three rules keep that productive here:

1. **Predict before you run.** Say out loud what you expect. Being wrong is the signal that you found a gap worth closing.
2. **Review the code, not just the output.** An agent that produces a working result with a subtle leakage bug has cost you a week, and you will not find that from the output alone.
3. **Write the test yourself.** Let the agent write the implementation. If you define what correct means, you stay in control of the result.

### The teach-back test

At the end of each session, write three sentences explaining what you learned, with no code and no jargon. If you cannot, you watched it happen rather than learned it.

## 6. The tool stack, fixed here, open source only

**The rule for this roadmap: every tool is open source and self-hosted. The only thing you pay for is rented GPU time.** No commercial licences, no free tiers that expire, no SaaS that holds your data. This section defines the whole stack up front so you never hit a paywall mid-project.

### Why this constraint is the right one anyway

It is not only about cost. A security engineer who can only work inside a vendor's console is dependent on that vendor. Every tool below runs on your own hardware, which means it also runs in an air-gapped client environment, and that is the situation where your skills are worth the most.

### The stack

| Job | Tool | Licence | Notes |
|---|---|---|---|
| Language, env | Python 3.11, uv | PSF, MIT | |
| Classical ML | scikit-learn, XGBoost, LightGBM | BSD, Apache 2.0 | |
| Deep learning | PyTorch | BSD | |
| Models and datasets | Hugging Face `transformers`, `datasets`, `peft`, `trl`, `accelerate` | Apache 2.0 | Hub private repos are free for individuals |
| Fast fine-tuning | Unsloth | Apache 2.0 | |
| Experiment tracking | **MLflow** or **Aim** | Apache 2.0, Apache 2.0 | **Self-hosted. Not Weights and Biases, which is commercial SaaS** |
| Dataset versioning | HF Hub, or DVC | Apache 2.0 | |
| Orchestration | Prefect or Dagster | Apache 2.0 | Airflow if your org already runs it |
| Labelling | **Argilla** or **Doccano** | Apache 2.0, MIT | **Not Label Studio, which is open core with a licensed enterprise edition** |
| Vector store | Chroma or Qdrant | Apache 2.0 | |
| Embeddings | sentence-transformers, BGE models | Apache 2.0, MIT | |
| Serving | vLLM, llama.cpp, Ollama | Apache 2.0, MIT, MIT | |
| API | FastAPI, Pydantic | MIT | |
| UI | Streamlit or Gradio | Apache 2.0 | |
| Tracing | **Langfuse** or **Arize Phoenix** | MIT, Apache 2.0 | **Not LangSmith, which is commercial** |
| Graph | NetworkX, PyTorch Geometric | BSD, MIT | Neo4j Community is GPLv3; **Memgraph CE or NetworkX avoid the copyleft question entirely** |
| Adversarial ML | ART, Foolbox | MIT | |
| LLM security testing | garak, promptfoo, PyRIT | Apache 2.0, MIT, MIT | |
| Guardrails | Presidio, Outlines, llama.cpp grammars | MIT, Apache 2.0 | |
| SAST, SCA, secrets, IaC | Semgrep CE, Grype, Syft, gitleaks, Checkov, Trivy | LGPL, Apache 2.0, MIT | Semgrep CE rules only, not the Pro ruleset |
| Vulnerability scanning | **OpenVAS / Greenbone Community Edition**, ZAP, Trivy | GPL, Apache 2.0 | **Not Nessus, even the free tier** |
| Model file scanning | ModelScan | Apache 2.0 | |
| Containers | Docker Engine, Compose | Apache 2.0 | |
| Databases | PostgreSQL, Redis, SQLite | PostgreSQL, BSD, public domain | |

### Models: licence matters as much as capability

| Family | Licence | Use |
|---|---|---|
| **Qwen 2.5 and later** | **Apache 2.0** | **Default choice throughout. No restrictions** |
| Mistral base models | Apache 2.0 | Fine |
| Gemma | Google custom terms | Read them. Use restrictions apply |
| Llama 3.x and 4 | Meta Community Licence | Acceptable use policy plus a user threshold. Fine for you, awkward for a product |
| DeepSeek, Phi | MIT, MIT | Fine |

**Default to Apache 2.0 or MIT models for anything you might show a client or put in a portfolio.** If you fine-tune a model with a restrictive base licence, the adapter inherits the restriction and you will have to explain that to someone eventually.

### The judge and teacher problem, solved without an API

Three places in this roadmap originally assumed a commercial frontier model: LLM-as-judge in Phase 13, the distillation teacher in Phase 16, and the ceiling baseline in Project 1.

**Replace all three with a large open model you rent GPU for.** Run a 30B to 70B open-weight model on a rented A100 or H100 for the few hours you need it. It costs 5 to 15 USD per exercise, it is Apache or MIT licensed, your data never leaves the machine, and **the output is yours to train on with no terms-of-service question**, which is not true of commercial API output.

That last point matters more than the money. Most commercial providers restrict using their output to train models. Your distillation experiment in Phase 16 is legally clean with an open teacher and legally murky with a closed one.

### Datasets: check the terms

| Source | Terms |
|---|---|
| LogHub | Open, research use, check per-dataset |
| MITRE ATT&CK, ATLAS | Apache 2.0 |
| NVD, CISA KEV, EPSS | US Government, public domain, free API |
| Sigma rules | DRL 1.1 |
| Atomic Red Team | MIT |
| CIC-IDS, UNSW-NB15 | Academic use, citation required. **Read the terms before any commercial use** |

**Never put client data in a public Hub repo.** Private repos are free; use them, and even then prefer keeping client-derived data entirely local.

### What you actually pay for

| Item | Cost |
|---|---|
| Rented GPU, whole roadmap | 300 to 600 USD realistically |
| Everything else | 0 |

Phase 22 covers rental providers, spot pricing and budget caps. Set a hard cap before you launch anything.

## 7. Your lab notebook

Create a folder called `notebook` inside this one. One markdown file per phase: `01-foundations-notes.md` and so on.

Template for each session:

```markdown
## Session: [date]

### What I ran
(one line per lab)

### What happened
(the result, including numbers)

### What surprised me
(the moment something did not go as expected)

### Still don't understand
(be specific. "Attention" is useless. "Why query and key are separate matrices" is useful)

### Teach-back (3 sentences, no jargon)
```

The **Still don't understand** list is the most valuable thing you will write. Review it at the start of every session. Items should disappear from it over time. If an item has been sitting there for three weeks, that is your signal to stop and go deal with it properly.

---

## 8. Folder layout

Set this up now so your work does not turn into a pile of files called `untitled3.ipynb`.

```
Learn AI/
  README.md
  00-setup.md ... 10-production-and-governance.md
  project-1-soc-analyst-model.md
  project-3-agent-security-lab.md
  glossary.md
  resources-and-datasets.md
  notebook/           <- your notes, one file per phase
  labs/               <- your code, one folder per phase
    phase-01/
    phase-02/
  data/               <- downloaded datasets (add to .gitignore, these get large)
  projects/
    soc-lm/
    rl-containment/
    agent-security-lab/
```

---

## 9. The decision log

The lab notebook records what you learned. The decision log records **what you chose and what you rejected**, which is the thing interviews and architecture reviews actually probe.

One file per project: `projects/<name>/DECISIONS.md`. One entry per choice that could reasonably have gone the other way.

```markdown
## D-004: Base model for the triage SLM
**Date:** ____  **Status:** decided

**The decision**
Qwen2.5-3B-Instruct, 4-bit, QLoRA rank 16.

**What I considered**
| Option | Why not |
|---|---|
| 1.5B | 0.79 F1 vs 0.86. The gap was outside the confidence interval |
| 7B | 0.88 F1, inside the interval of 3B, at 2.2x p99 latency |
| Encoder classifier only | Wins on the verdict label but cannot produce the reasoning field |

**Why this one**
Quality plateaus at 3B on this task. The 7B gain is not statistically distinguishable
and costs latency that puts it outside the inline budget.

**Evidence**
`eval/results/2026-xx-xx-size-sweep.md`, bootstrap CIs, n=400.

**What would change my mind**
A larger golden set that separates 3B from 7B with non-overlapping intervals, or
a latency budget above 2s.

**What this commits me to**
Apache 2.0 licence, so no redistribution constraint. Re-check when the base is deprecated.
```

**Five fields, and the last two are the ones that matter.**

"What would change my mind" forces you to state the conditions under which you are wrong, which is the single strongest signal of judgement in a technical discussion. "What this commits me to" catches the downstream consequences people discover six months later.

**Log a decision when:**
- You picked one tool, model or approach over a named alternative
- You set a threshold, a budget or a limit to a specific number
- You accepted a risk rather than mitigating it
- You chose not to build something

**Do not log:** things with only one sensible answer. A log full of trivia stops being read.

**Why this is worth the ten minutes per entry:** at the end you have a document that answers "why did you do it that way" for every part of your system, written at the time, with the evidence attached. **That document is worth more in a senior interview than the code.** Most candidates can describe what they built. Very few can produce the reasoning, the rejected alternatives and the measurements, and the difference reads as seniority.

## 10. Checkpoint

Before moving to Phase 1, confirm:

- [ ] `conda activate ai` works and `python -c "import sklearn"` runs clean
- [ ] You ran the sentiment classifier in Colab and saw it get the BEC email wrong
- [ ] `ollama run qwen2.5:3b` gives you a local chat
- [ ] Your notebook folder exists and has one entry in it
- [ ] You have read the decision log format and know when to write an entry
- [ ] You can explain, in your own words, why a model trained on movie reviews fails on phishing email

That last one is not a formality. If your answer is anything other than some version of "it only ever learned the patterns in the data it saw", go back and think about it again.

Next: `01-foundations.md`
