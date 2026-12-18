# Capstone: The SecOps Platform
### One product, built across the whole roadmap

**This is the spine.** Every phase contributes a component. You do not build this at the end; you build it continuously, and each phase adds the next piece.

**Total:** roughly 150 hours of the roadmap's 360, spread across all phases
**Cost:** 300 to 600 USD of rented GPU
**Output:** a deployed, authenticated, monitored AI security analyst you can demonstrate in ten minutes

---

## 1. What it is

A locally hosted AI analyst that ingests real security telemetry, triages it, explains itself, and improves from analyst feedback.

```
                         the platform
  ┌─────────────────────────────────────────────────────────┐
  │                                                         │
  │  INGEST      raw logs, scanner output, threat intel     │  P25, P4
  │     │                                                   │
  │  PARSE       Drain3 templates, OCSF normalisation       │  P4
  │     │                                                   │
  │  ENRICH      ATT&CK, KEV, EPSS, asset context, graph    │  P17, P5
  │     │                                                   │
  │  DETECT      encoder classifier + temporal + graph      │  P16, P18, P17
  │     │                                                   │
  │  TRIAGE      SOC-LM, fine-tuned, constrained output     │  P5, P23, P24
  │     │                                                   │
  │  GROUND      RAG over ATT&CK and runbooks               │  P6
  │     │                                                   │
  │  INVESTIGATE agent with read-only tools, state machine  │  P7, P14
  │     │                                                   │
  │  GUARD       input, output and action guards            │  P15
  │     │                                                   │
  │  SERVE       API, auth, rate limits, UI                 │  P27
  │     │                                                   │
  │  LEARN       feedback → preference pairs → DPO          │  P16, P26
  │     │                                                   │
  │  OBSERVE     traces, drift, override rate, cost         │  P20, P26
  │                                                         │
  └─────────────────────────────────────────────────────────┘
```

**Every component is a phase you already did.** The capstone is the integration, and integration is where you find out what you actually understood.

---

## 2. Build order

Build it in seven releases. **Each release is demonstrable on its own**, which means you always have something to show, and you never have a six-month period with nothing working.

**Security is built in every release, not saved for one.** An earlier version of this file put all the security work in 0.5. That was wrong: a system that has run four releases without authorization or tenant separation cannot have them added cheaply afterwards. Each release below names what gets secured in it.

### Release 0.0: It is a repository (before anything else)
No AI, no data, no model. The engineering floor.

- Repo scaffold: `pyproject.toml`, locked dependencies, `src/` layout, pytest, pre-commit
- **The shared contracts from section 3**, as Pydantic models with JSON Schema exported
- Two fictional tenants in the fixtures, from day one
- Ten tiny fixtures, frozen, half positive and half negative
- `make test` and `docker compose up` both work from a clean clone
- CI running on every push

**Security built in here, not later:** tenant_id required on every record, a deny-by-default authorization stub with a passing cross-tenant denial test, and a secrets file that is not in git.

**Demo:** clone it fresh on another machine, run one command, tests pass.

**Why this is first.** Everything after it either writes to these schemas or reads from them. Retrofitting a tenant field or an evidence ID into a system that already has four releases of data is the kind of rework that kills side projects.

### Release 0.1: It parses (after Phase 25 and Project 4)
Real log data in, OCSF out, quarantine rate measured, dataset versioned on the Hub with a lineage manifest.
**Security this release:** quarantine on schema failure, PII scan as a hard gate before any dataset is written, evidence stored with a content hash and an access label.

**Demo:** `secops ingest --source loghub-hdfs` and show the quality report.

### Release 0.2: It detects (after Phase 02, Phase 13, Phase 17, Phase 18)
Graph and temporal features feeding a **gradient boosting model**, not an encoder. The encoder arrives in 0.3 because it needs Phase 16. Evaluated against a frozen golden set with CIs and a dumb baseline.

**Seed the eval fixture here, not later.** Phase 13's labs need labelled examples; take 200 from Project 4 output so the golden set exists before Project 1 does.
**Security this release:** retrieval and query paths filter by tenant at the database, not in application code afterwards. Cross-tenant read test still passing.

**Demo:** the results table with baselines and confidence intervals.

### Release 0.3: It explains (after Phase 05, Phase 22, Phase 24, and Phase 16 for the encoder)
SOC-LM fine-tuned on rented GPU, encoder classifier in front of it, the efficiency study complete, the model size chosen with evidence, served with constrained decoding. **Phase 23 is a research branch and is not a dependency of any release.**
**Security this release:** model output treated as untrusted. Schema validation and constrained decoding before anything downstream consumes it. No credentials anywhere in the prompt or the trace.

**Demo:** the Pareto frontier chart, then a live triage.

### Release 0.4: It grounds and investigates (after Phase 06, Phase 07, Phase 14)
RAG over ATT&CK and runbooks with a fine-tuned embedding model. Agent with read-only tools, state machine, compaction, tracing.
**Security this release:** read-only tools only, allowlist dispatch, step and token budgets, traces redacted before storage. The agent carries the caller's permissions, never a shared service identity.

**Demo:** an investigation trace, step by step.

### Release 0.5: It is safe (after Phase 09, Phase 15, Phase 11)
Guard stack with measured FP rates, control matrix, attack suite from Project 3 as a regression test, adversarial evaluation.
**Security this release:** this is where the guard stack and the control matrix get completed and measured, not where security starts. The boundaries were built in 0.0 through 0.4; here you prove they hold.

**Demo:** run an injection attack against it, show it contained, show the control matrix.

### Release 1.0: It is a product (after Phase 26, Phase 27, Phase 20, Phase 21)
Authenticated API, UI with feedback, deployed via compose, SLOs met, monitoring, runbook, failure mode register, business case.
**Security this release:** signed release bundle, tested rollback, backup and restore rehearsed, egress restricted, hard gates in CI that block a release regardless of how good the quality numbers look.

**Demo:** `docker compose up`, then the whole thing end to end.

---

## 3. The shared contracts

**This is what makes it one platform instead of three separate tools.** SOC, VAPT and purple team work all reduce to the same handful of records. If they share identifiers, a scanner finding, an alert and an exercise result about the same host can be joined. If they do not, you have built three things that cannot talk.

Define these in Release 0.0, as Pydantic models with JSON Schema exported, before any other code exists.

| Record | Mandatory fields |
|---|---|
| **Asset** | tenant_id, asset_id, observed identities, owner, service, environment, criticality, exposure, valid_from and valid_to, provenance |
| **Observation** | tenant_id, event_id, source, schema_version, event_time_utc, ingest_time_utc, asset and user refs, raw_evidence_id, parser_version, quality flags |
| **Evidence** | tenant_id, evidence_id, type, source URI or object key, content_hash, event and ingest times, access_label, provenance, retention_date, redaction_profile |
| **Finding instance** | tenant_id, finding_instance_id, family_id, scanner and plugin and version, asset_id, endpoint or component and version, CVE and CWE when verified, evidence_ids, first_seen, last_seen, disposition, retest_status |
| **Exercise result** | tenant_id, authorized_scope_ref, test_case_id, technique_id with ATT&CK version, target asset_id, result_time, expected telemetry, evidence_ids, validating reviewer |
| **Case** | tenant_id, case_id, workflow, version, state, linked observations and findings and evidence, model decision and abstention, analyst disposition, timestamps, owner |
| **Proposal** | case_id, verdict and priority, evidence_refs, observed facts, derived inference, unknowns, recommended next step, model and prompt and retrieval and policy versions |
| **Approval** | action_digest, requester, reviewer, tenant, target, state and policy revision, nonce, expiry, allow or deny, side_effect_record, trace_id |
| **Feedback** | case_id, original proposal_id, corrected label with reason, adjudication state, reviewer, effective dates, privacy and licence status |

**Six rules that come with these, and each one exists because getting it wrong is expensive:**

1. **`tenant_id` on every record, enforced at the database.** Filtering in application code after retrieval is how cross-tenant leaks happen.
2. **Never delete the original evidence when you deduplicate.** Grouping is not deletion. A merged finding keeps every affected instance, because "the same CVE on 40 hosts" is 40 remediation tasks.
3. **Keep raw model confidence and calibrated probability as separate fields.** They are different things, and showing an uncalibrated score as a percentage misleads the analyst.
4. **Every evidence_id in a proposal must exist, be authorized for that reader, and match the source text.** Validate this before display, not after someone acts on it.
5. **Record what is unknown.** The Proposal record has an `unknowns` field for a reason. A model that cannot distinguish "I checked and it is fine" from "I could not check" is not usable for triage.
6. **Point-in-time enrichment.** A finding enriched with KEV and EPSS stores the date that data was published, not just the value. Otherwise your historical records silently acquire future knowledge, which is the Phase 25 leakage problem.

**Credit where due:** this contract set is adapted from `V2-SECOPS-CAPSTONE.md`, which is the better document on this specific point. That file stays in the folder as reference.

### The test that proves it works

Two fictional tenants, A and B, with similarly named assets. Import a scanner finding for tenant A, an exercise result, and a telemetry replay showing related observations. **The SOC workflow, the VAPT workflow and the purple review must all join on the same asset_id and evidence_ids.** Tenant B's similarly named asset must never appear in any tenant A result.

**Write that test in Release 0.0 and keep it passing for the rest of the project.** It is the single test that proves this is a platform.

## 4. The repository

```
secops-platform/
├── README.md                  architecture, results, how to run
├── docker-compose.yml         the whole product, one command
├── pyproject.toml
├── contracts/                 JSON schemas, Pydantic models, migrations
├── .github/workflows/         ci.yml, model-ci.yml, security.yml
│
├── src/secops-platform/
│   ├── ingest/                sources, parsers, drain3
│   ├── normalise/             ocsf mapping, validation, quarantine
│   ├── enrich/                attack, kev, epss, assets, graph
│   ├── features/              tabular, temporal, graph
│   ├── detect/                encoder classifier, anomaly
│   ├── triage/                soc-lm client, prompts, schemas
│   ├── rag/                   chunking, embeddings, retrieval, rerank
│   ├── agent/                 harness, state machine, tools, compaction
│   ├── guards/                input, output, action
│   ├── api/                   fastapi service, auth, limits
│   └── telemetry/             tracing, metrics, drift
│
├── training/
│   ├── configs/               one yaml per run, in git
│   ├── pretrain/              phase 23: tokenizer and tiny model
│   ├── sft/                   phase 05
│   ├── dpo/                   phase 16
│   └── encoder/               phase 16 classifier
│
├── eval/
│   ├── golden/                versioned, frozen
│   ├── attacks/               project 3 suite, now regression tests
│   ├── harness.py             phase 13: CIs, mcnemar, judge calibration
│   └── results/               the results log, every run
│
├── ui/                        streamlit, with feedback capture
├── docs/
│   ├── MODEL_CARD.md
│   ├── CONTROL_MATRIX.md
│   ├── FAILURE_REGISTER.md
│   ├── RUNBOOK.md
│   ├── BUSINESS_CASE.md
│   └── ARCHITECTURE.md
└── tests/                     unit, integration, data gates, security
```

**That `docs/` folder is what makes this a portfolio piece rather than a GitHub repo.** Anyone can show code. Very few candidates arrive with a control matrix, a failure register and a business case for their own project.

---

## 5. The numbers you must be able to quote

Keep these on one page. **Every one of them is a question you will be asked.**

| Area | Number |
|---|---|
| Data | Lines ingested, parse failure rate, quarantine rate, PII findings |
| Dataset | Size, splits, split key, self-agreement kappa |
| Detection | F1 with CI, against dumb baseline, temporal split |
| Model | Base, params, training hours, cost in USD, final loss |
| Efficiency | The Pareto frontier, chosen operating point and why |
| Quality | Golden set score with CI, format compliance, judge-human kappa |
| Guards | Catch rate and FP rate for each, naive and adaptive |
| Security | Attack success before and after controls, residual risks |
| Performance | p50 and p99 latency, throughput, VRAM |
| Cost | Per decision, three ways. Three-year TCO |
| Business | Hours saved, measured, median and p90 |

**If you cannot produce a number in that table, that part of the system is not finished.**

---

## 6. The ten-minute demo

Rehearse this. It is what you show in an interview.

1. **The problem.** One sentence with a real number. (30s)
2. **`docker compose up`.** The whole system starts. (30s)
3. **Ingest real logs.** Show the quality report, including the parse failure rate. **Leading with your failure rate signals confidence.** (1 min)
4. **Triage a real alert.** Show the verdict, the reasoning, the ATT&CK mapping, the cited runbook. (1 min)
5. **Show the trace.** Every step, every tool call, token counts, cost. (1 min)
6. **Attack it.** Run an injection from your suite. Show it contained, and show the control matrix row. (2 min)
7. **The Pareto chart.** "This is why it is a 3B model." (1 min)
8. **The feedback loop.** Disagree in the UI, show the preference pair being captured. (1 min)
9. **The numbers page.** (1 min)
10. **The limitations slide.** What it cannot do and what you would do next. (1 min)

**Step 10 is the one that gets you hired.** Everybody demos the wins. The candidate who leads with their parse failure rate and closes with honest limitations is the one who gets believed about everything else.

---

## 7. The writeup

```markdown
# SecOps Platform: a locally hosted AI security analyst

## What it does, and what it does not
## Architecture, with the diagram
## The data: sources, quality, what was hard
## Detection: features, models, results against baselines
## The language model: base choice, training, efficiency study
## Grounding and investigation
## Security: threat model, controls, attack results, residual risk
## Production: deployment, SLOs, monitoring, failure modes
## Economics: cost per decision, TCO, measured time saved
## What I got wrong
## What I would do differently
## What I would build next
```

**"What I got wrong" should be the longest section after the results.** Write it honestly: the approach that did not work, the number that was inside the noise band, the week spent tuning hyperparameters when the dataset was the problem. **That section is the evidence that the rest is trustworthy.**

---

## 8. Four modules, one platform

Your goal covers SOC, VAPT and red/purple, plus assessing AI systems themselves. **These are not four projects and not variants. They are four modules on one platform**, sharing the contracts from section 3, one model gateway, one harness, one authorization layer and one evaluation framework.

Build them in this order. Each is a vertical slice that works end to end before the next begins.

| # | Module | What it does | Built after | Release |
|---|---|---|---|---|
| 1 | **SOC** | Alert triage, correlation, anomaly detection, investigation | Parts 1 to 7 | 0.1 to 1.0 |
| 2 | **VAPT** | Finding classification, evidence verification, prioritisation, remediation tracking | Project 5 | 1.1 |
| 3 | **Red and purple** | Authorized exercise results, detection coverage, control gap assessment | Project 6 | 1.2 |
| 4 | **AI assurance** | Model security assessment, guardrail testing, control validation | Project 3 | 1.3 |

**Why this order:** SOC is the deepest and exercises every part of the platform, so build it first and the rest reuse working infrastructure. VAPT is next because it is the highest value for your current work and the data is easiest to get legitimately. Red and purple needs the detection side that SOC already built. AI assurance comes last because it assesses the thing you built.

### What makes it one platform rather than four tools

**The test from section 3.** A VAPT finding, a SOC incident and a purple exercise result about the same host must join on the same `asset_id` and `evidence_id`. Different modules, one evidence graph.

A concrete scenario to demo:

1. VAPT module imports a scanner finding for an asset
2. Red and purple module records an authorized exercise against that same asset, with the technique and expected telemetry
3. SOC module shows whether that technique produced an alert, which is a detection gap tied to a real vulnerability on a real asset
4. AI assurance module shows that the agent which produced all of this cannot read tenant B's data, with the test that proves it

**That chain is the demo.** It is also the thing no single-discipline candidate can show, and it is the strongest argument you will have in an interview for an architect or director role.

### If you have to stop early

Stop after module 1. **One finished module beats four started ones**, in a portfolio and in a review. The platform is designed so modules 2 to 4 are additive, not prerequisites for each other.

