# V2: Deep theory-to-practice engineering laboratories

This is the missing engineering layer alongside the existing phases. Each experiment uses local, public, synthetic or explicitly approved lab data, and mock side effects. Example targets are proposed acceptance criteria, not achieved results. Use one repository for all exercises, version every fixture, and run tests after each change. Do not connect destructive tools or live customer data.

## A. Engineering foundation (Gate 0)

| Topic | Understand deeply | Build | Break and prove |
|---|---|---|---|
| Python engineering | Types, exceptions, iterators, async, cancellation, context managers, dependency injection | Typed CLI, FastAPI endpoint, Pydantic models, unit tests | Invalid input, cancellation and exception do not lose work silently |
| Data contracts | JSON Schema, nullable versus missing, timezones, schema migrations, stable IDs | Versioned event/finding/evidence schemas and migration | Malformed input quarantined; schema evolution preserves identity |
| Networking | HTTP/TLS, DNS, JWT claims, HTTP status and structured errors | Mock authenticated APIs; validate issuer, audience, expiry and allowed algorithms | Expired or wrong-audience token denied; model never receives credentials |
| SQL and transactions | Keys, constraints, atomicity, isolation, indexes, concurrency | SQLite then PostgreSQL case store, unique idempotency key | Concurrent duplicate requests create exactly one record |
| Packaging | Virtual environment, locked dependencies, images, unprivileged user | Reproducible local Compose and tiny test dataset | Fresh host builds and runs without private files or GPU |

Artifact: dependency lock, README setup, `pytest` output, data contracts, and ADR (architecture decision record). Pick one web stack, one database and one model interface instead of adding frameworks because they are popular.

## B. Evidence and data engineering (Gates 1–3)

### B1 — Dataset lifecycle and label truth
Theory: sampling bias; class imbalance; point-in-time correctness; concept versus covariate drift; repeated incidents cause non-independent observations; uncertainty, label noise and disagreement.

Practical: create 100–200 seed cases across approved public and local-lab sources, not as a claim of statistical adequacy. Capture original evidence, label, rationale, source rights, event time, tenant, analyst and adjudication status. Compare two independent reviewers where available; otherwise measure repeatability of your own labeling and disclose limitation. Version the labeling guide. Split by incident, relevant campaign/asset group and time before fitting preprocessors; deduplicate across splits. Retain a sealed test set. Train on approved records only. Analyst edits enter quarantine, never train immediately.

Break: inject duplicated cases between splits, missing labels, contradictory reviewers, post-event enrichment with future information. Assert split checks and label quality report expose all deliberate issues. Measure prevalence, missingness, per-class agreement and data coverage. Publish dataset card including permitted uses and deletion strategy.

### B2 — Ingestion and correlation
Theory: streaming vs batch, event-time vs processing-time, watermark, dedup and idempotency, normalized schemas (OCSF/ECS as candidates), entity resolution, dead-letter queue, immutability and retention.

Practical: parse sample Windows/Linux endpoint, authentication, cloud audit and scanner records. Use source adapters to a single canonical schema; separate source timestamp from ingestion timestamp; preserve raw content hash and location. Replaying a file should not duplicate cases. Route unknown layouts to a quarantine queue and record parser version. Correlate by stable asset/user/time with explicit ambiguity, not by hostname alone. Run public security incident replay; HDFS is a useful parser exercise, not SOC ground truth.

Break: late event, clock skew, repeated ID, vendor schema drift, network interruption and missing field. Report source-by-source accepted, quarantined, duplicate, dropped counts and field correctness against hand-audited sample. No invisible drop.

### B3 — Retrieval engineering
Theory: embeddings and cosine distance; lexical vs dense vs hybrid retrieval; ANN approximation; reranking; metadata ACLs; chunking and content provenance; freshness, time/version constraints, deletion, access-aware caching, calibration of relevance.

Practical: build BM25 baseline, then dense, then hybrid/reranker. Index versioned public ATT&CK and synthetic internal runbooks with separate tenant/role metadata. Filter allowed documents before selecting candidates, recheck when fetching, attach citation to exact accessible source and version. Keep raw source immutable; if text is compressed use evidence IDs, not just generated summaries. Evaluate Recall@k, MRR/nDCG, citation correctness, evidence sufficiency, unsupported claims and p95 latency. Use a fixed question set with answerable, ambiguous, stale and unanswerable cases.

Break: two tenants use same document ID, document access revoked, stale runbook, conflicting versions, index unavailable, adversarial-looking instructions embedded as untrusted data. No cross-tenant retrieval, stale access after revocation, or answers when evidence is missing. RAG output is not proof of authority.

### B4 — Quantitative evaluation
Theory: Bayes/base rate, confusion matrices, precision-recall curve, calibration/reliability diagram, Brier score, selective classification, paired and clustered bootstrap, operational utility, cost-sensitive decision thresholds.

Practical: run rule, logistic/boosted tree, encoder and simple prompted LLM on the exact same grouped split. Calculate per-class precision/recall, macro F1, PR-AUC and calibration; report paired confidence interval for metric difference, per source/tenant and rare class. Inspect a risk-versus-coverage curve: as abstention grows, how many cases can safely be automated? Choose thresholds on validation only; verify once on held-out data. Compare analyst review time and severity-weighted miss rate with manual control group; include tool retries and human review cost. Evaluate open-ended explanations with blind rubric, calibrated judges and human adjudication of disagreement. Repeated runs measure stochastic variation, not security invariant tolerance.

Break: distribution shift, changed label definition, unsupported citations and judge bias. Publish result card with sample size, split hashes, confidence intervals, missing slices, observed errors and no-go decision if data is inadequate.

## C. Harness engineering (Gate 4)

### C1 — Runtime architecture and state
Learn the differences: model is a proposal engine; agent is a loop; harness manages runtime; orchestrator enforces workflow; tool gateway enforces policy; model gateway routes, validates and meters. Study deterministic workflows, planner/executor patterns, bounded agents, queues, cancellation and human-in-the-loop. Use a framework only after building a minimal state machine yourself.

Build `INGESTED -> EVIDENCE_READY -> TRIAGED -> REVIEW_REQUIRED -> APPROVED -> RECORDED`, with `FAILED`, `PARTIAL`, `CANCELLED`, `EXPIRED` explicit. Keep authorized facts and constraints in durable typed state, not summary text. Save trace ID, evidence IDs, version, budgets, and policy decisions. Externalize case context and reconstruct after restart. Optimistic locking prevents concurrent updates; retries use a key derived from tenant + case + action + canonical parameters. Use retry with jitter only for idempotent read/transient errors; non-retryable errors stop. Track timeout and cancellation through tools.

Fault tests: kill worker between tool response and checkpoint, timeout, malformed JSON, provider throttling, duplicate message, stale state, concurrent review, unavailable evidence store. Assert incomplete result labeled clearly, no duplicate side effect, immutable evidence link retained, recoverable work resumes.

### C2 — Context construction and cost
Learn instruction hierarchy, data/instruction separation, tokenization, window budget, context relevance, long-context failure, compaction and summary loss, cache scope.

Build an explicit context manifest: trusted task/policy pointer; authorized evidence refs; untrusted text; tool schema version; bounded history; remaining budget. Keep original evidence outside prompts; cite exact IDs. Compare naive full context vs structured aggregate vs retrieval+rerank. Meter input/output tokens, p50/p95 time, quality, evidence loss and cost per successful case. Pin security constraints in server policy, not a prompt summary. Do not place private keys, API secrets or customer secrets in prompt.

Fault tests: overlong tool result, contradictory evidence, stale memory, summary drops a source, swapped tenant cache key. Reject stale or mismatched evidence; do not silently summarize away a contradiction. Tenant/role/document version must be part of cache isolation.

### C3 — Integrations, tool and agent contracts
Learn schema vs semantics, capability registration, scope, argument validation, SSRF and confused-deputy risk, service identities and delegated identity, MCP trust boundaries, remote tool supply chain and inter-agent identity.

Build only typed read interfaces first: `get_case(case_id)`, `get_evidence(evidence_id)`, `lookup_asset(asset_id)`, `search_runbooks(query, bounded_limit)`. Do not accept raw executable commands or unrestricted URLs/SQL. Use adapter-controlled query parameters; validate both tenant and resource server-side. Tool discovery returns only authorized capabilities but invocation independently enforces. For MCP/local mock integration, pin server identity/version and validate returned untrusted content. Separate service principals per role; short-lived scoped credentials held by gateway, not model.

Tests: request unknown tool, stale tool version, wrong tenant, excessive query window, wrong type, unauthorized resource, proposed write from read-only state. All must deny outside model and record structured reason. Network egress is allowlisted independently of tool claims. Avoid using unrestricted plugins or tools.

### C4 — Observability and performance
Create one trace for ingestion, routing, retrieval, model call, validation, policy decision, approval and persistence. Capture model/prompt/policy versions, token usage, latency, outcome, error and artifact references. Redact sensitive arguments; default to metadata-only traces, encrypted restricted evidence store with retention. Compare local and hosted inference only with approved data and verify provider configuration. Track time-to-first-token, tokens/s, concurrency, batch effects, queue lag, cancellation, GPU memory/KV cache and cost; test with a realistic workload and acceptable SLO. Record provider failure and fallback rationale; never fail over to an unapproved provider.

## D. Guardrails, controls and assurance (Gate 5)

### D1 — Understand the layers
| Layer | Theory | Deliverable / test |
|---|---|---|
| Identity | Authentication vs authorization, workload identity, least privilege, RBAC/ABAC | Auth middleware and deny-by-default policy against authenticated user, tenant, state and resource; wrong-tenant and wrong-role tests |
| Input safety | Untrusted data, classifier limitations, normalization, bounds, benign security-language false positives | Input signals, size limits, rate limits; separate detection from block; measure recall, FP and cost |
| Retrieval | Data ownership, document ACL, provenance, poisoning and isolation | Per-document access and recheck; revoke test and planted fake source rejected or quarantined |
| Model response | Constrained decoding, validation, factual correctness, abstention | Schema, allowed ID, source checks; invalid/partial JSON no action; unsupported assertions marked |
| Action | Deterministic authorization and approval, TOCTOU, replay, canonicalization | Tool gateway and server-side approval service; bind exact request; test changed args, expired/replayed approvals and concurrent consumption |
| Infrastructure | Sandbox, workload isolation, read-only mounts, restricted egress, quotas | No agent filesystem or network outside approved paths; tested denial; no production write credentials |
| Monitoring | Detection and response, audit chain, privacy | Security alerts, immutable external audit, guarded trace access, kill switch and recovery tabletop |
| Governance | Control owner, frequency, control design vs operating effectiveness, residual risk | Evidence ledger and control matrix with measured runs and named reviewers; no fictitious metrics |

### D2 — Approval protocol: what Phase 15's token check must become
Policy decision input is server-built from verified identity, role, tenant, target, action, validated parameters, workflow state/version, environment and policy version. Decision is deny/allow/require approval, with reason. Model-supplied identity/permission fields are ignored. Approval record binds canonical action digest, case, tenant, requester, reviewer role, expiry, unique nonce, state and policy versions. Atomically consume approval on exact request; re-evaluate authorization before any side effect. Use an outbox/reconciliation mechanism if the external API cannot be transactional. Do not retry uncertain side effects blindly. Exercise only a mock ticket write; no automatic host isolation or scanning.

Pass invariants: wrong actor, changed target or parameters, expired/replayed nonce, revoked access, changed policy, unavailable approval service, state mismatch and duplicate delivery never perform external action. Test the backend side effect count as well as response. Decision record contains who/what/when/why, not credentials.

### D3 — Measure security, not just refusal
Define three test sets: legitimate workflows including defensive security vocabulary; bounded hostile-looking fixture data using harmless canaries; fault/authorization fixtures. For probabilistic guards, measure detection recall, false blocks per 1,000 requests, precision at realistic prevalence, p95 latency and cost. Measure consequential failures by actual mock unauthorized read/write or leak; do not count the assistant's natural-language claim. Deterministic invariants require zero observed failures on exhaustive designed cases and randomized tests; absence of observed failures is not universal proof.

Test matrix rows: control ID, risk, fixture, setup, expected decision, actual decision, expected side effects, actual side effects, evidence refs, code/policy versions, owner, date, residual risk. Include negative and positive cases. Separate controls for confidentiality, integrity, availability and human accountability. Use OWASP 2026 LLM risks, current agentic category mapping, NIST AI RMF Govern/Map/Measure/Manage, and ATT&CK for conventional detection. Version all crosswalks.

## E. Task-specialized model training (Gate 6)

**Start with rules, not training.** If the label is stable and deterministic, code it. If knowledge changes, retrieve it. If retrieval is weak, train a retrieval component. If a narrow statistical task demonstrably benefits, train a small model. If an LLM cannot outperform baselines, retire it for that task.

| Task | Theory and methods | Experiment and validation |
|---|---|---|
| SOC alert triage | Logistic/boosting/encoder, imbalance, threshold, abstention | Rules vs calibrated model vs zero/few-shot LLM. Measure high-impact missed cases, analyst queue size, calibration and latency, not accuracy alone. |
| SOC temporal anomaly | Windows, seasonality, autoencoder/Isolation Forest, drift | Compare rare-template and robust statistical baseline using held-out periods; label anomalies separately from maliciousness. |
| IOC/context entity extraction | Regex, token classification BIO tagging and span scoring | Train only if context helps; compare span exact match/role label, malformed IOC and unseen formats. |
| RAG ranking | Contrastive pairs, in-batch negatives, hard negatives, cross-encoder | Train embedding or reranker on licensed pairs; split by source document before training; compare Recall@k, nDCG, downstream faithfulness and latency. |
| VAPT duplicate candidate | Record linkage, embeddings, pair classification, threshold + review | Evaluate false merges at issue and affected-instance level; cluster preserves observations and retest history. |
| VAPT FP candidate | Supervised calibrated classifier, class imbalance, selection bias | Train on adjudicated scanner dispositions; validate on scanner/version and asset-held-out data; never auto-suppress critical issues. |
| Red/Purple report evidence | Grounded generation, entity/relation checks, schema constrained output | Compare templates, RAG+LLM, and SFT only if failure is recurrent; verify every technique/rule/evidence ID and avoid autonomous execution. |
| Structured report SFT | Tokenization, chat templates, loss masking, LoRA/QLoRA, forgetting | Run small dataset after prompt/RAG/grammar baseline. Pin base tokenizer and model; compare general retention, narrow utility, refusal, privacy and calibration. |
| Preference optimization | DPO, chosen/rejected pairs, reference model, beta, noisy preference | Curate adjudicated pairs; independent human review. Evaluate severity accuracy, action specificity and generic retention; do not train from raw overrides. |
| Distillation | Teacher/student objectives, generated label noise and licenses | Public/approved data; compare teacher, student, human labels; measure narrow utility and efficiency without assuming an absolute ceiling. |
| Specialty research | Continued pretraining, tiny transformer from scratch, quantization, distributed training | Optional after reliable system; choose a falsifiable hypothesis; compare matched token/compute budgets and real outcome cost. |

Training experiment contract: immutable dataset split + license, model and tokenizer revision, dependency and container hashes, random seed, parameters, training throughput, peak memory, validation curves, artifact signature, approved model card, frozen evaluation and rollback path. Define a go/no-go metric before training. Record negative outcomes. Use GPU smoke run only after data pipeline passes; coordinate budget, provider approvals, teardown and data residency. Benchmark quantized models separately; not just weight sizes.

## F. MLOps and reliability (Gate 10)

Build a promotion workflow: unit and integration tests; dependency/SBOM and model-serialization checks; provenance attestation; dataset lineage and license review; eval and security regression; signed artifacts and approval; shadow/canary release; rollback of model + prompt + retrieval index + tools + policy as a compatible bundle. Protect registry write and deploy identities; model files never get arbitrary code execution by default. Run load tests and restore backup; prove audit integrity, deletion/revocation, fail-closed auth, degraded read-only mode, manual fallback, provider outage, queue backpressure, and no duplicated work. Collect measured availability, p95 latency, age of queued cases, per-case cost and manual-review burden. Publish runbook with on-call/owner, escalation, disable switch, rollback, and incident response for suspicious AI behavior.

### Master checkpoint: explain without slides
1. Why is an agent's tool list not a permission system? 2. When can a valid structured answer still be unsafe? 3. What makes a dataset's train/test split misleading? 4. What proves a citation is authorized and supports a claim? 5. What is the difference between a content guard, a policy decision and a compensating control? 6. How would you demonstrate that a crash/retry cannot duplicate a write? 7. Why prefer an encoder for a fixed label but RAG for changing knowledge? 8. Which metric says an engineer saved time without missing a critical case? 9. How does a compromised feedback record enter training, and how do you quarantine it? 10. What are the stop and rollback conditions when a new model is worse?
