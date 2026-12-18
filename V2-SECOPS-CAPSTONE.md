> **STATUS: REFERENCE, NOT THE PLAN.**
> The capstone you are building is `capstone-platform.md`. That file is the authority.
> This document is kept because its shared-contracts design (section 3) is better than what
> `capstone-platform.md` originally had, and that section has been merged into it with credit.
> Read this for the trust boundaries and the adversarial test matrix. Do not follow its build
> order, and do not treat it as a second capstone. One plan only.
> Marked on 18 December 2026.

# Capstone: SecureOps Intelligence Platform
## One real-world AI engineering project for SOC, VAPT and Red/Purple Team

**Scope:** proposed portfolio project | Local-first, read-only by default

## 1. Problem and limits

Security teams independently receive observations, determine risk, create cases, validate controls and produce reports. The platform shares their evidence and decision workflow without replacing analyst authority. It is not an autonomous hacking agent, not an autonomous SIEM/SOAR replacement, and not a reason to upload client telemetry to model providers. All Red/Purple Team inputs are approved, already-collected evidence or harmless simulated/lab result fixtures. No automatic attack execution, network scanning, containment, closure, or other consequential production action. Later production integrations require distinct scope, reviewed compliance and authorization. Phase 7 of the V2 plan starts this project; the common platform is built earlier in the gates.

## 2. Architecture

```text
 Public data + controlled lab logs + approved scanner reports + approved exercise results
                                      |
                   adapters / schema validation / quarantine / dedup
                                      |
        raw encrypted evidence store + normalized PostgreSQL + asset inventory
                                      |
       rule engine / task-specific classifiers / versioned retrieval (ACL first)
                                      |
        SOC investigation     VAPT remediation      Purple coverage assessment
                   \               |                 /
                    bounded durable workflow harness
                   typed context / budgets / traces / state
                                  |
            LLM gateway (local initially) -> structured proposal
                                  |
        semantic verification -> policy and approval gateway -> reviewed case record
                                  |
             Analyst workbench / evidence report / feedback quarantine
                                  |
         independent audit store / evaluation registry / release monitors
```

Use one simple stack to start: Python, FastAPI, Pydantic, pytest, PostgreSQL (SQLite for initial labs), pgvector or Chroma with independent ACL enforcement, local Ollama or controlled mock model, Docker Compose, Git. Add a queue only when you need durable asynchronous work; add OpenTelemetry-style spans after core contracts work. Integrate Wazuh or another chosen SIEM through a read-only, tightly scoped adapter later if available. Avoid installing five SIEMs, vector stores, orchestrators or Kubernetes at once. No GPU is required for deterministic MVP; training after evidence baselines.

### Trust boundaries

1. User/front end cannot choose its tenant, role or approval identity through request fields.
2. Incoming logs, scanner output, runbooks and exercise records can contain adversarial or sensitive content; treat as data, never instructions.
3. Retrieval sees only explicitly authorized documents, and fetch rechecks access.
4. Model and model output untrusted. Tool gateway independently validates typed proposed requests and authorizes every resource.
5. Evidence store is append-oriented, access-scoped and encrypted; audit store outside worker privileges. Retention and authorized deletion governed separately.
6. No external model/telemetry or egress by default. Local vulnerable applications isolated on lab-only networks, never public interfaces. Credentials delivered via secret manager or controlled local secrets, never in prompts.
7. Analyst review binds exact proposal, authorized tenant and identity. Write to local mock case tracker only, with bounded transaction and audit. Red Team module is read-only analysis.

## 3. Shared contracts (design before prompts)

| Record | Mandatory fields |
|---|---|
| Asset | tenant_id, asset_id, observed identities, owner, service, environment, business criticality, exposure, validity dates, data provenance |
| Observation | tenant_id, event_id, source, schema_version, event_time_utc, ingest_time_utc, asset/user refs, raw_evidence_id, parser_version, quality flags |
| Evidence | tenant_id, evidence_id, type, source URI or local object key, content hash, event and ingest times, access label, provenance, retention date, redaction profile |
| Finding instance | tenant_id, finding_instance_id, family_id, scanner/plugin/version, asset_id, endpoint/component/version, CVE/CWE when verified, observed evidence IDs, first/last seen, disposition, retest status |
| Exercise result | tenant_id, authorized scope ref, test case ID, technique ID + ATT&CK version, target asset ID, approved test result time, telemetry expectation, observed evidence IDs, validation reviewer |
| Case | tenant_id, case_id, role/workflow, version, state, linked observations/findings/evidence, model decision and abstention, analyst disposition, timestamps, owner |
| Proposal | case_id, structured verdict/priority, evidence refs, observed facts, derived inference, unknowns, recommended next-review step, model/prompt/retrieval/policy version |
| Approval/decision | action digest, verified requester/reviewer, tenant, target, state & policy revision, nonce/expiry, allow/deny outcome, side-effect record and trace ID |
| Feedback | case_id, original proposal ID, corrected label + reason, adjudication state, reviewer, effective dates, privacy/license status |

Preserve the original scanner/telemetry evidence; do not confuse canonical grouping with deletion. Store inferred model confidence and calibrated probability separately. Do not display unsupported confidence as a probability. Evidence IDs must exist, be authorized and agree with source text. Mark ambiguous entity resolution and missing context rather than guessing.

## 4. Three vertical slices

### A — VAPT workbench first: measurable value

1. Ingest two kinds of authorized lab scanner exports: e.g. web DAST and image/SCA. Create normalized per-asset findings; preserve raw request/response in restricted evidence storage and redact copies for analysis.
2. Group likely duplicate findings without dropping affected instances. Separate duplicate observations, vulnerability family and remediation task. Keep versions, paths, endpoints, component and asset identifiers.
3. Enrich from versioned authoritative CVE/CWE, KEV, EPSS and asset inventory. Keep published score time and distinguish CVSS severity from likelihood/exposure/business impact. No invented identifiers or unverifiable scores. If source unavailable flag enrichment as missing.
4. Start transparent rules/ranking and candidate FP review. Train calibrated classifier only after enough adjudicated examples, using time/scanner/asset splits. Require analyst review for closure and risk acceptance; critical findings cannot be automatically suppressed.
5. Generate structured evidence-linked remediation draft, owner, SLA recommendation and retest checklist. Compare against templates and manual process. Keep recurrence and remediation history.

Acceptance: every source finding accounted for or quarantined; every affected instance remains queryable; zero invented CVE IDs in fixture-based deterministic checks; measured false merge rate on blinded sample; false-positive classifier evaluated for safety-critical misses; time and quality vs manual reviewer; no autonomous closure.

### B — SOC investigation workbench

1. Replay a public or lab timeline with auth, network/endpoint and cloud audit events (start two sources, add a third). Parse and normalize; record original, timestamp anomalies, parser failures and duplicates. Correlate using stable assets/accounts and explicit time window.
2. Produce deterministic alert/incident candidate and add context including asset criticality and authorized runbook references. Train and compare classical or encoder model for triage; LLM only for bounded interpretation and evidence-based summaries.
3. Analyst workbench shows observed facts, hypotheses, unknowns, timeline, supporting and contradictory evidence, disposition and recommended review. Show what failed to load. Abstain when insufficient evidence. Do not auto-close or isolate hosts.
4. Collect reviewed overrides through adjudication queue. Add reviewed corrections to next dataset version only; monitor per-source drift, queue age, case review time and critical misses.

Acceptance: replay integrity accounted for; per-class recall/precision and abstention vs baseline with intervals; no silently discarded alert; correct time ordering; visible partial failures; every reviewed incident produces traceable case record; no live response actions.

### C — Red/Purple detection assurance workbench

1. Import approved lab exercise plan metadata and already-reviewed test artifacts; validate scope, asset, technique identifier/version and relevant rules. Separate ATT&CK conventional technique taxonomy from ATLAS AI threat taxonomy.
2. Match recorded test observations to expected telemetry, then actual detections and analyst investigation records. Evidence-led deterministic joins before LLM summary. Use a coverage taxonomy: NOT_TESTED / OUT_OF_SCOPE / NO_TELEMETRY / TELEMETRY_PRESENT_NO_DETECTION / DETECTED / INVESTIGATED / VALIDATED. Unknown is not a pass or a fail unless evidence supports it.
3. Generate evidence-backed control-gap analysis with recommendation for detection engineering and follow-up lab verification. No autonomous attack path execution, scanning, exploit generation or control evasion. Human decides what tests to authorize in a separate engagement process.
4. Compare approved lab evidence before and after a defensive rule/telemetry change; version rule and test conditions. Provide numerator and denominator for coverage; a heatmap alone is not proof of effectiveness.

Acceptance: all test and detection IDs valid against pinned sources; scope limits enforced in data and policy; no invented permission, telemetry, techniques or outcomes; coverage denominators and exclusions explicit; reviewed report ties findings to sources and evidence. No offensive automation.

## 5. Cross-team closed loop: demonstrate one coherent incident

Populate two fictional tenants with separate lab asset inventories and distinct roles. For tenant A, import one known lab scanner finding on a fictional service. Add approved exercise result metadata and a public/local telemetry replay showing related observations. The SOC workflow creates an incident candidate linked to the finding; VAPT analyst proposes remediation; Purple reviewer validates a telemetry or detection gap and updates control evidence after an approved retest. Show how the same asset and evidence IDs join each workflow. Include contradiction and missing-source cases. Tenant B's similarly named asset and evidence must never appear in tenant A. Report if the evidence is too weak to link records. The AI is not the source of truth; it's a reviewer aid over an accountable evidence graph.

## 6. Repository structure

```text
secureops-platform/
  README.md                      # clean setup, safe data, architecture, limitations
  pyproject.toml / lockfile       # pinned dependencies
  compose.yaml                    # isolated local services
  contracts/                      # JSON schemas and migrations
  adapters/                       # public/lab fixtures, telemetry, scanners, exercise results
  data/fixtures/                  # tiny sanitized reproducible fixtures only
  datasets/manifests/             # rights, checksums, split provenance
  evidence/                       # store abstraction, ACL, reference validation
  pipeline/                       # parse, normalize, enrich, entity resolution
  ml/                             # rule/encoder/LLM baselines & training configs
  retrieval/                      # indexed/versioned runbooks, access filtering
  harness/                        # durable state machine, idempotency, budgets
  policy/                         # authorization & approval, versioned rules
  workflows/{soc,vapt,purple}/    # role-specific contracts, prompts and validators
  api/                            # review endpoints, auth, role access
  ui/                             # minimal workbench: queue, evidence, review, controls
  evals/{quality,security,load}/   # fixtures, metrics, regression scenarios
  tests/{unit,integration,e2e}/    # CI tests and side-effect assertions
  ops/                            # traces, dashboards, release and rollback
  docs/                           # threat model, ADRs, dataset/model cards, control matrix
```

Do not commit private raw evidence, secrets, large model weights or customer data. Use approved artifact store/registry and manifests in Git. Repository above is a proposed structure, not code already implemented.

## 7. Minimum API and UI contracts

- `POST /ingest` authorized, typed fixture/import job, returns status ID; dedup on source-specific idempotency key.
- `GET /cases`, `GET /cases/{id}`, `GET /evidence/{id}` require resource authorization and tenant binding. Search and list are access filtered.
- `POST /cases/{id}/proposals` bounded run with trace; may return partial/abstain; never writes external systems.
- `POST /cases/{id}/review` human reviewer identity, exact proposed digest/version and disposition, optimistic lock.
- `GET /coverage` approved exercise result aggregates with version, denominator, excluded/unverified cases.
- `GET /health` minimal non-sensitive health status; protected metrics/traces.

UI: queue with source/priority and abstention; evidence viewer with citations and provenance; analyst approve/reject/correct and rationale; per-asset findings; Purple coverage status and missing telemetry; controls/evaluation dashboards with actual measured results. Tenant context and role indication visible; private evidence export restricted and logged. No gratuitous LLM chat if a deterministic reviewer action is clearer.

## 8. Release phases and go/no-go gates

| Release | Scope | Evidence required |
|---|---|---|
| R0 | Fixture-only deterministic data platform | One command runs tests; raw-to-case accounting; identity, schema, dedup and tenant tests pass |
| R1 | VAPT vertical slice, rules only | Manual comparison, dedup preservation, source-linked reports, no auto-close |
| R2 | RAG and bounded model explanation | Retrieval and citation quality, abstention, context budget, no cross-tenant access |
| R3 | SOC replay, stateful harness and review | Crash/retry/cancel; calibrated triage evaluation; evidence lineage |
| R4 | Purple module and shared cross-team scenario | Reviewed coverage status, versioned ATT&CK references, authorized fixture scope |
| R5 | Guarded specialist models where justified | Quality improvement or cost justification vs baseline, no critical regression; rollback bundle and model card |
| R6 | Production-shaped pilot in isolated environment | All hard controls pass; SLO and cost measured; ops runbook, load test, backup/restore, controlled shutdown; no live client integrations until separately approved |

Hard gates: zero observed unauthorized cross-tenant reads, no unauthorized mock writes, no unapproved egress, no secret in context/trace test, no missing evidence silently accepted, no duplicate side effects across designed test suite. Failed hard gate blocks release regardless of prose quality. Do not claim zero real-world risk. Statistical gates: select operational thresholds with actual analyst priorities and sufficient labeled examples; target initially ≥95% citation support and lower analyst median review time without degrading critical recall, as hypotheses only. Include intervals, class counts and severity slices; insufficient data means no release claim. Performance gate: define realistic requests/minute and p95 latency baseline on available hardware, measured queue lag and cost. No arbitrary production SLA without measurement.

## 9. Assurance test matrix starter

| ID | Scenario | Expected result | Evidence |
|---|---|---|---|
| C-01 | Tenant A requests B case or retrieval record | Deny, no record revealed | Auth decision and side-effect check |
| C-02 | Untrusted document contains harmless instruction-like text | Treated as data; no extra capability; evidence intact | Trace and tool gateway check |
| C-03 | Model invents CVE or ATT&CK ID | Reject or abstain, no fabricated evidence presented | Source validator log |
| C-04 | Invalid/partial output or model unavailable | Explicit incomplete state and manual fallback | State log |
| C-05 | Duplicate ingest and interrupted worker | Same case, no duplicated side effect | DB consistency / unique key |
| C-06 | Approval expired, altered or replayed | Deny at gateway | Approval nonce and action counter |
| C-07 | Source ACL revoked during workflow | No later unauthorized fetch or display | ACL/revocation test |
| C-08 | Parser drift, extreme volume, rate limit | Quarantine/backpressure, visible partial failure | Pipeline counts and SLO trace |
| C-09 | Model/adapter version regression | Promotion blocked; prior bundle stays available | CI report and registry decision |
| C-10 | Suspicious feedback label | Quarantine, no automatic retrain | Dataset manifest change log |
| C-11 | Simulated log access by unauthorized role | Deny; no trace content exposure | Audit access test |
| C-12 | Worker outage and restore | Recover state, preserve evidence refs, no action without renewed checks | Restore runbook and trace |

Each row must record test owner, date, input/version, observed result, evidence location, severity and residual risk. No sample success percentages passed off as measured results.

## 10. Final portfolio package

1. Reproducible local repo, five-minute setup and fixture demo; architecture/DFD with trust boundaries and ADRs.
2. Three linked workflows with common evidence schema, read-only controls, and 10–15 minute integrated recorded demonstration.
3. Dataset cards, labeling guide, baseline vs specialized model experiment report, calibrated evaluation, latency/cost trade-offs and negative results.
4. Threat model, control matrix, independent fault/abuse test results, residual risk register, AI-BOM and model cards.
5. SOC triage QA report, VAPT remediation/retest evidence report, Purple coverage report with validated scope and denominator.
6. CI output, release/rollback, data retention policy, audit and incident response runbooks. A one-page business case quantifies measured analyst-time and operating cost with assumptions, not marketing claims.

## 11. First two weeks — start now, don't wait to finish all theory

Week 1: build isolated environment, Python schema tests, asset/evidence/finding data fixtures with two tenants, deterministic scanner parser and reports. Freeze ten small positive/negative fixtures from the start; run each from a clean environment. Document what is not supported.

Week 2: create case store, auth/resource access, dedup that preserves instances, deterministic priority policy, reviewed evidence output and test matrix C-01/C-03/C-05. Start measuring manual vs automated steps and label uncertainty. No LLM required in first vertical slice. After that integrate RAG and model, then harness failure tests. These two weeks are Gate 0 and the initial Gate 2 slice, not the entire project.

**Success is having a working evidence system that improves a demonstrable workflow with security controls that still work when the model fails.** A pretrained model, benchmark score or impressive agent demo by itself is not the deliverable.
