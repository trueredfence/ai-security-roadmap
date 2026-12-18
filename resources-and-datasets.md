# Resources and Datasets

A short, opinionated list. Long link collections do not get used. These do.

**A note on currency:** model names, library versions and tool names move fast. The method in this roadmap does not. Where a specific model is named anywhere in these files, check the live source before you start rather than assuming the name is still current.

---

## 1. Security datasets

### Network and intrusion

| Dataset | What it is | Good for |
|---|---|---|
| **CIC-IDS2017 / CSE-CIC-IDS2018** | Labelled network flows with realistic attacks. `unb.ca/cic/datasets` | Phase 2 supervised detection |
| **UNSW-NB15** | 49 features, nine attack families. `research.unsw.edu.au` | Classification, feature engineering |
| **CTU-13** | Real botnet traffic captures. `stratosphereips.org` | C2 and beaconing detection |
| **Malware Capture Facility** | Ongoing real malware captures, Stratosphere IPS | Realistic, messy, current |

**Warning about CIC-IDS2017:** it has well documented label errors and duplicate rows. Published models reporting 99.9% on it are usually reporting leakage. Use it to learn, never as evidence of a method working.

### Logs

| Dataset | What it is |
|---|---|
| **LogHub** | 17 log datasets: HDFS, BGL, Thunderbird, Windows, Linux, Apache. `github.com/logpai/loghub` |
| **Security Datasets (OTRF)** | Mordor project successor. Pre-recorded telemetry mapped to ATT&CK techniques. `securitydatasets.com` |
| **EVTX Attack Samples** | Windows event logs from real attack techniques. `github.com/sbousseaden/EVTX-ATTACK-SAMPLES` |

**Security Datasets is the best single source for Project 1**, because the events are already mapped to ATT&CK techniques, which saves you a large amount of labelling work.

### Malware and phishing

- **EMBER** Static PE features, labelled. `github.com/elastic/ember`
- **SoReL-20M** 20 million PE samples with features and labels, Sophos and ReversingLabs
- **PhishTank** and **OpenPhish** Live phishing URLs
- **Nazario Phishing Corpus** Phishing emails, widely used

### Threat intelligence for RAG

- **MITRE ATT&CK** Available as STIX JSON from `github.com/mitre/cti`. The ideal corpus for your Phase 6 lab
- **MITRE ATLAS** The AI equivalent. `atlas.mitre.org`
- **NVD / CVE** JSON feeds from `nvd.nist.gov`
- **Sigma rules** `github.com/SigmaHQ/sigma`. Detection logic as a corpus
- **Atomic Red Team** `github.com/redcanaryco/atomic-red-team`. Technique tests with descriptions

---

## 2. Learning resources

### Worth your time

| Resource | Why |
|---|---|
| **3Blue1Brown, Neural Networks series** (YouTube) | The best visual explanation of backpropagation that exists. Watch before Phase 3 |
| **Andrej Karpathy, "Let's build GPT from scratch"** (YouTube) | Builds a transformer line by line. Watch during Phase 4. Long, worth every minute |
| **Karpathy, "Intro to LLMs"** (YouTube) | One hour, non-technical, excellent for the mental model |
| **Hugging Face NLP Course** `huggingface.co/learn` | Free, practical, matches the libraries you use |
| **fast.ai Practical Deep Learning** | Top-down teaching, built for people who want to build first |
| **Unsloth docs and notebooks** `unsloth.ai/docs` | The most current, practical fine-tuning guides. Check here for which base model is current |
| **Spinning Up in Deep RL** (OpenAI) | The clearest RL introduction. Optional background for Phase 16 section 6 |

### Reference, not reading

- **Stable-Baselines3 docs** `stable-baselines3.readthedocs.io`
- **Gymnasium docs** `gymnasium.farama.org`
- **scikit-learn user guide** Genuinely excellent, better than most textbooks
- **PyTorch tutorials** `pytorch.org/tutorials`

### Papers worth reading, in order

1. **Attention Is All You Need** (2017) Read sections 1 to 3. Skip the maths first time
2. **LoRA** (2021) Short, readable, and you will use it directly
3. **QLoRA** (2023) Explains why you can fine-tune on free hardware
4. **Training language models to follow instructions with human feedback** (2022) The InstructGPT paper. How RLHF works
5. **Lost in the Middle** (2023) Short, and it changes how you design RAG
6. **Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection** (2023) The foundational indirect injection paper

Find them on arXiv. Do not read all six before starting. Read each one when the relevant phase makes it interesting.

---

## 3. AI security

### Frameworks, which you should read properly

- **OWASP Top 10 for LLM Applications 2026** `genai.owasp.org/resource/owasp-genai-llm-top-10-2026/`
- **OWASP Top 10 for Agentic Applications** From the same project. Essential once your system has tools
- **OWASP MCP Top 10** `owasp.org/www-project-mcp-top-10/`
- **MITRE ATLAS** `atlas.mitre.org`. Use the technique IDs in your Project 3 report
- **NIST AI RMF** `nist.gov/itl/ai-risk-management-framework`. Plus the Generative AI Profile
- **ISO/IEC 42001** AI management system standard. The certification conversation

### Tools

| Tool | Use |
|---|---|
| **garak** `github.com/NVIDIA/garak` | LLM vulnerability scanner. First automated pass in Project 3 |
| **promptfoo** `promptfoo.dev` | Prompt testing and red teaming in CI. Use in Phase 10 |
| **PyRIT** Microsoft | Risk identification toolkit for generative AI |
| **Giskard** | ML and LLM testing |
| **ModelScan** Protect AI | Scans model files for unsafe serialisation |

### Reading

- **Simon Willison's blog** `simonwillison.net`. The best running commentary on prompt injection, and the clearest explanations of why it is hard
- **Embrace the Red** `embracethered.com`. Practical LLM attack research
- **Anthropic and OpenAI safety research blogs** Primary sources on alignment and model behaviour

---

## 4. Tools you will actually install

```bash
# Core
pip install numpy pandas scikit-learn matplotlib seaborn jupyterlab

# Deep learning
pip install torch transformers datasets accelerate

# Fine-tuning
pip install unsloth peft trl bitsandbytes

# RAG
pip install sentence-transformers chromadb rank-bm25

# RL
pip install "stable-baselines3[extra]>=2.8" gymnasium tensorboard

# Explainability
pip install shap

# AI security testing
pip install garak
npm install -g promptfoo
```

Plus **Ollama** (`ollama.com`) for local serving, and **Docker** for sandboxing anything in Project 3.

---

## 5. Communities

- **r/LocalLLaMA** The best signal-to-noise on open models and practical fine-tuning. Where you find out what actually works this month
- **Hugging Face forums and Discord** Library-specific help
- **OWASP GenAI Security Project** Active working groups, and they take contributions
- **MLSecOps community** AI security practice specifically

---

## 6. Staying current without drowning

The field moves faster than you can follow, and trying to follow all of it is how people end up reading about AI instead of building with it.

**A sustainable approach:**

- **Weekly, 30 minutes:** skim r/LocalLLaMA and one AI security blog. You are looking for things that change your work, not for everything that happened
- **Monthly, 2 hours:** check whether the base model you use has been superseded, and whether your libraries have security advisories
- **Quarterly:** re-read the OWASP LLM Top 10. It changes, and the changes tell you what the industry learned
- **Ignore:** benchmark announcements, funding rounds, and anything described as a breakthrough by someone selling it

**The principle:** fundamentals change slowly, tools change fast. You have spent this roadmap learning fundamentals. Those will still be true in three years. Re-learning a library API takes an afternoon.
