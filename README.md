# AI From Zero To Production
### A security engineer's path from first principles to a deployed system


---

## Read this first

**One product runs through the whole roadmap.** It has no brand name on purpose; it is the SecOps Platform, specified in `capstone-platform.md`. Every phase builds a piece of it. You are not studying 30 topics; you are building one system and learning what you need at each step.

**The order below is the order.** File numbers are IDs assigned as the roadmap grew, not a sequence. Follow the parts.

**Effort:**

| | Hours |
|---|---:|
| Parts 1 to 7 as listed | 360 |
| less Phase 23, optional research branch | -18 |
| **Core** | **342** |
| plus Part 8, the VAPT and red/purple modules | +65 |
| **Full path, all three disciplines** | **407** |

Plus 300 to 600 USD of rented GPU across the whole path.

**There is no schedule here on purpose.** Hours are a rough measure of size so you can judge what you are taking on, not a plan. Some people will spend triple the stated hours on the phase that matters most to them and skim another, and that is the correct way to use this. **Move on when the checkpoint questions are answerable, not when the hours are spent.**

**These are estimates of lab time, not measured.** Log your actual hours per phase from the start and rebaseline after Part 1. Learning and building overlap, labelling always takes longer than planned, and GPU wall time is not the same as your time.

---

## 1. What you end up with

- A deployed, authenticated, monitored AI security analyst, running on your own hardware, that you can demo in ten minutes
- A tokenizer and a small language model you pretrained from scratch
- A fine-tuned SLM with a measured quality-cost-latency frontier that justifies its size
- A repository with a model card, control matrix, failure register, runbook and business case
- Honest numbers for every claim, with confidence intervals
- The ability to answer the question bank in `interview-question-bank.md` without preparation

---

## 2. The contract

**You write code here.** Modules, tests, configs, containers. Not notebook snippets. Every phase from Part 2 onward assumes you can read a stack trace and structure a package.

**You rent GPUs.** Free Colab is used for smoke tests only. Phase 22 covers provisioning, spot instances, checkpointing and cost control, and from there you train on real hardware.

**You use real data.** Public, but real. Parse failures, malformed timestamps, missing fields and all. The synthetic shortcuts are gone except where a lab needs a controlled example.

**Every number gets a baseline and an error bar.** Phase 13 is early for that reason, and nothing after it accepts a bare number.

---

## 3. The sequence

### Part 1: Ground floor (50 hours)
| Order | File | What it gives the capstone |
|---|---|---|
| 1 | `00-setup.md` | Environment, accounts, engineering practice |
| 2 | `01-foundations.md` | Metrics discipline. **Section 7 is the most important page here** |
| 3 | `02-classical-ml.md` | The detection models that still win on tabular data |
| 4 | `03-neural-networks.md` | Build a network in NumPy, then PyTorch |
| 5 | `13-evaluation.md` | Golden sets, kappa, CIs, significance. **Everything after depends on this** |

### Part 2: Data (35 hours)
| Order | File | |
|---|---|---|
| 6 | `25-data-engineering.md` | Pipelines, versioning, lineage, PII gates, labelling |
| 7 | `project-4-soc-log-pipeline.md` | **Real data.** Drain3, OCSF, the parse failure rate |

### Part 3: Feature depth (25 hours)
| Order | File | |
|---|---|---|
| 8 | `17-graph-ml.md` | Attack paths, centrality, lateral movement features |
| 9 | `18-time-series.md` | Beaconing, seasonality, change points |

### Part 4: Language models (85 hours, of which Phase 23 is 18 and optional, so 67 mandatory)
| Order | File | |
|---|---|---|
| 10 | `04-transformers-llms.md` | Tokens, attention, generation, hallucination |
| 11 | `22-cloud-gpu-and-training-infra.md` | Renting, FSDP, spot, reproducibility, cost |
| 12 | `23-pretraining-from-scratch.md` | **Your own tokenizer and 30M model.** Scaling curve. **Research branch: deepest learning in the roadmap, but no release depends on it. Skip it and nothing downstream breaks** |
| 13 | `05-finetuning.md` | LoRA, QLoRA, dataset building |
| 14 | `project-1-soc-analyst-model.md` | SOC-LM |
| 15 | `16-specialised-training.md` | Encoders, embeddings, rerankers, DPO |
| 16 | `24-slm-efficiency.md` | Quantization, serving, the Pareto frontier |

### Part 5: Systems (50 hours)
| Order | File | |
|---|---|---|
| 17 | `06-rag.md` | Chunking, hybrid search, reranking, poisoning |
| 18 | `07-agents.md` | Tools, loops, memory, MCP |
| 19 | `14-harness-and-context-engineering.md` | Context budgets, state machines, retries, tracing |
| 20 | `19-multimodal.md` | Screenshots, PDFs, diagrams, provenance |

### Part 6: Security (55 hours)
| Order | File | |
|---|---|---|
| 21 | `09-ai-security.md` | OWASP LLM 2026, ASI, MCP, ATLAS, NIST |
| 22 | `11-adversarial-ml.md` | Evasion, poisoning, extraction, inference |
| 23 | `15-guardrails-and-controls.md` | Build them, measure FP rates, control matrix |
| 24 | `project-3-agent-security-lab.md` | Ten attacks, ten fixes, one report |

### Part 7: Production (60 hours)
| Order | File | |
|---|---|---|
| 25 | `26-mlops.md` | Registry, promotion gates, CI for models |
| 26 | `27-serving-and-deployment.md` | API, auth, limits, UI, SLOs, runbook |
| 27 | `20-production-failure-modes.md` | Feedback loops, automation bias, drift |
| 28 | `12-devsecops-and-ai-pipeline-security.md` | Pipeline gates, ML supply chain, cloud AI |
| 29 | `10-production-and-governance.md` | Model cards, DPDP, EU AI Act |
| 30 | `21-cost-and-business-case.md` | Unit economics, TCO, vendor evaluation |

### Part 8: The other two disciplines (65 hours)

Your goal covers SOC, VAPT and red/purple. Parts 1 to 7 build the SOC capability. These two build the others **on the same platform**, reusing the contracts from the capstone section 3. They are not variants and not optional.

| Order | File | |
|---|---|---|
| 31 | `project-5-vapt-triage.md` | VAPT module. Scanner triage, FP classifier, findings engine, business case |
| 32 | `project-6-redteam-ai.md` | Red and purple module. Attack paths, emulation planning, coverage analysis |

---

## 4. The capstone runs throughout

`capstone-platform.md` has seven releases, each demonstrable on its own. **Security is built in every one of them, not saved for 0.5:**

| Release | After | Demo |
|---|---|---|
| **0.0 It is a repository** | **Part 1** | **Clone fresh, one command, tests pass. Schemas and two tenants defined before any AI** |
| 0.1 It parses | Part 2 | Quality report with the parse failure rate |
| 0.2 It detects | Part 3 | Results table with baselines and CIs |
| 0.3 It explains | Part 4 | The Pareto chart, then a live triage |
| 0.4 It investigates | Part 5 | A full investigation trace |
| 0.5 It is safe | Part 6 | Injection attack contained, control matrix |
| 1.0 It is a product | Part 7 | `docker compose up`, end to end |
| 1.1 to 1.3 | Part 8, Project 3 | VAPT, red/purple and AI assurance modules on the same contracts |

**You always have something that works.** That is the point of releasing in slices rather than integrating at the end.

---

## 5. Interview alignment

Phases 11 onward each end with an **Interview angle** section. Phases 00 to 10 were written before that convention and do not have one; their questions are in the bank instead. `interview-question-bank.md` is the consolidated list and is the authority.

**After finishing each phase, answer its questions out loud.** The gap between knowing something and being able to say it in 90 seconds is always wider than you expect.

`interview-preparation.md` covers the method around the questions: role types, evidence maps, behavioural stories and gap answers.

---

## 6. How each phase works

| Part | What it does |
|---|---|
| **Plain words** | The concept, no notation |
| **Why it matters to you** | The security angle |
| **Labs** | Runnable, with expected output stated |
| **Break it** | A deliberate failure |
| **Problems you will hit** | The failures that occur during implementation, and how to diagnose each |
| **What went wrong in the real world** | A documented incident, where one exists, so the concept attaches to something that happened |
| **Interview angle** | The questions it answers |
| **Checkpoint** | Answer out loud or go back |

---

## 6b. How to split your time

| Activity | Share |
|---|---:|
| Theory and reading | 30% |
| Building | 40% |
| Testing, debugging, writing it up | 15% |
| Interview practice | 15% |

**Do the interview 15% from week one, not at the end.** After each phase, answer its Interview angle questions out loud and link the answer to something you built. An answer backed by "here is the measurement I took" is a different thing from an answer backed by a definition, and that difference is the whole point of building any of this.

## 7. Rules

1. **Lab notebook, one file per phase.** The "still don't understand" list is the most valuable page in it.
2. **Decision log, one per project.** Every choice that could have gone the other way: what you picked, what you rejected, the evidence, and what would change your mind. Format in `00-setup.md` section 9. **This is the document that reads as seniority.**
3. **Never report a number without a baseline and an error bar.**
4. **Break something in every lab.**
5. **Commit everything.** Configs in git, datasets versioned, runs tracked. From Phase 22 this is not optional, it is the phase.
6. **Write the limitations section first.** For every project. It is what makes the results believable.
7. **Set a GPU budget cap and an auto-shutdown on every box.** Before you launch anything.

---

## 8. Progress

```
PART 1  GROUND FLOOR
[ ] 00 Setup        [ ] 01 Foundations   [ ] 02 Classical ML
[ ] 03 Neural nets  [ ] 13 Evaluation  <- kappa measured and written down

PART 2  DATA
[ ] 00 Release 0.0: repo, contracts, two tenants, CI   <- before anything else
[ ] 25 Data engineering    [ ] P4 Log pipeline  <- parse metrics reported
                                                   Platform 0.1

PART 3  FEATURE DEPTH
[ ] 17 Graph ML            [ ] 18 Time series    Platform 0.2

PART 4  LANGUAGE MODELS
[ ] 04 Transformers        [ ] 22 Cloud GPU      [ ] 23 Pretraining
[ ] 05 Fine-tuning         [ ] P1 SOC-LM         [ ] 16 Specialised
[ ] 24 SLM efficiency  <- Pareto frontier produced    Platform 0.3

PART 5  SYSTEMS
[ ] 06 RAG    [ ] 07 Agents    [ ] 14 Harness    [ ] 19 Multimodal
                                                      Platform 0.4

PART 6  SECURITY
[ ] 09 AI security  [ ] 11 Adversarial ML  [ ] 15 Guardrails
[ ] P3 Agent security lab                             Platform 0.5

PART 7  PRODUCTION
[ ] 26 MLOps      [ ] 27 Serving    [ ] 20 Failure modes
[ ] 12 DevSecOps  [ ] 10 Governance [ ] 21 Business case
                                                      Platform 1.0

PART 8  THE OTHER TWO DISCIPLINES
[ ] P5 VAPT triage             [ ] P6 Red team
                                                      Platform 1.1

DELIVERABLES
[ ] the platform deployed, demo rehearsed
[ ] Model card, control matrix, failure register, runbook, business case
[ ] Every number in the capstone table produced
[ ] Interview question bank answered out loud
```

---

## 9. Every file

**Ground floor:** `00-setup`, `01-foundations`, `02-classical-ml`, `03-neural-networks`, `13-evaluation`

**Data:** `25-data-engineering`, `project-4-soc-log-pipeline`

**Features:** `17-graph-ml`, `18-time-series`

**Language models:** `04-transformers-llms`, `22-cloud-gpu-and-training-infra`, `23-pretraining-from-scratch`, `05-finetuning`, `project-1-soc-analyst-model`, `16-specialised-training`, `24-slm-efficiency`

**Systems:** `06-rag`, `07-agents`, `14-harness-and-context-engineering`, `19-multimodal`

**Security:** `09-ai-security`, `11-adversarial-ml`, `15-guardrails-and-controls`, `project-3-agent-security-lab`

**Production:** `26-mlops`, `27-serving-and-deployment`, `20-production-failure-modes`, `12-devsecops-and-ai-pipeline-security`, `10-production-and-governance`, `21-cost-and-business-case`

**The other two disciplines:** `project-5-vapt-triage`, `project-6-redteam-ai`

**Spine and reference:** `capstone-sentinel`, `interview-question-bank`, `interview-preparation`, `glossary`, `resources-and-datasets`

---

## 10. What "done" looks like

- `docker compose up` brings up a system you built, end to end
- You can state every number in the capstone table, with its confidence interval
- You can explain why your model is 3B and not 7B, with a chart
- You can attack your own system, show it contained, and show the control that did it
- You can say what it cannot do, without being asked
- You can answer the question bank cold

Start with `00-setup.md`, then `capstone-platform.md` to see where it all goes.
