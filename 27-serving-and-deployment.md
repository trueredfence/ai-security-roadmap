# Phase 27: Serving and Deployment
### Turning a model into a thing other people can use

**Effort:** 14 to 18 hours
**Output:** A deployed, authenticated, monitored API with a UI, a rollback path, and an SLO you meet
**Spine contribution:** the capstone becomes a product here

---

> **The problem.** Everything works when you run it. Now it needs to answer other people's requests, with their permissions, under load, without one user exhausting the budget, and with a path back to the previous version when something goes wrong at 2am. This is the difference between a demo and a product.

## 1. What "production" means

The word gets used loosely. Here is the checklist. A system is in production when all of these are true.

```
[ ] It has an SLO, and you measure against it
[ ] It authenticates callers and authorises actions
[ ] It is rate limited and cost capped
[ ] It is versioned and you can roll back in minutes
[ ] It emits structured telemetry to somewhere durable
[ ] It alerts a human when it degrades
[ ] It has a documented failure mode and a runbook
[ ] Someone owns it and that person is named
```

**A model behind a Gradio demo is a prototype.** That distinction is worth being precise about in interviews, because a lot of people describe the first thing as the second.

---

## 2. The serving layer

```python
# vLLM: OpenAI-compatible server, continuous batching, paged attention
# docker run --gpus all -p 8000:8000 vllm/vllm-openai:latest \
#   --model /models/soc-lm-merged --max-model-len 4096 \
#   --gpu-memory-utilization 0.90 --enable-prefix-caching
```

**`--enable-prefix-caching` matters for your workload.** Your system prompt and tool definitions are identical on every call. Prefix caching means they are processed once instead of on every request, which on a long fixed prefix is a large saving. It only works if the prefix is byte-identical, which is the Phase 14 point about not putting a timestamp in the system prompt.

**Choosing the stack:**

| Stack | Use when |
|---|---|
| **vLLM** | GPU available, concurrency matters. The default for production |
| **Ollama** | Single user, development, air-gapped demo |
| **llama.cpp server** | CPU only, edge, very constrained hardware |
| **TGI** | You want the HF ecosystem end to end |

---

> **On the code in this phase.** The snippets show the shape of the thing, not a runnable
> module. Helper calls such as `approvals.consume`, `assemble_context`, `generate_streaming`
> and `estimate_cost_usd` are yours to implement against the contracts in
> `capstone-platform.md` section 3. **Treat any block here as a specification to implement
> and test, never as code to paste.** If you paste it, it will not run, and that is deliberate.

## 3. The application layer

The model server is not your API. Put a service in front of it that owns the policy.

```python
from fastapi import FastAPI, Depends, HTTPException, Request
from pydantic import BaseModel, Field
import structlog, time, uuid

app = FastAPI(title="SOC Triage API", version="1.4.0")
log = structlog.get_logger()

class TriageRequest(BaseModel):
    alert_text: str = Field(max_length=20_000)
    asset_hint: str | None = None
    trace_id: str | None = None

class TriageResponse(BaseModel):
    verdict: str
    confidence: float
    severity: str
    attack_technique: str
    reasoning: str
    next_actions: list[str]
    model_version: str
    latency_ms: int
    request_id: str

@app.post("/v1/triage", response_model=TriageResponse)
async def triage(req: TriageRequest,
                 principal = Depends(authenticate),
                 _ = Depends(rate_limit)):
    rid, t0 = str(uuid.uuid4()), time.perf_counter()

    findings = input_guard(req.alert_text)                 # Phase 15
    if blocking(findings):
        log.warning("input_blocked", request_id=rid, findings=findings,
                    principal=principal.id)
        raise HTTPException(422, "input rejected by guard")

    ctx = await assemble_context(req, principal)            # Phase 14, scoped to principal
    raw = await model_client.generate(ctx, schema=TRIAGE_SCHEMA)   # constrained decoding
    out = output_guard(raw)                                 # Phase 15

    latency = int((time.perf_counter() - t0) * 1000)
    log.info("triage", request_id=rid, principal=principal.id,
             model_version=MODEL_VERSION, latency_ms=latency,
             verdict=out["verdict"], tokens=raw.usage, guard_hits=findings)

    return TriageResponse(**out, model_version=MODEL_VERSION,
                          latency_ms=latency, request_id=rid)
```

**Everything that is a control lives here, not in the prompt:** authentication, rate limiting, input guard, context scoping by principal, constrained decoding, output guard, structured logging. The model server just does inference.

### Versioned endpoints

`/v1/triage` and `/v2/triage` run side by side. **Never change the response shape of a live version.** Consumers break and you find out from them.

---

## 4. Auth, rate limiting, cost control

```python
async def authenticate(request: Request) -> Principal:
    token = request.headers.get("authorization", "").removeprefix("Bearer ").strip()
    if not token:
        raise HTTPException(401)
    principal = await verify_token(token)      # OIDC introspection, or signed JWT
    if not principal:
        raise HTTPException(401)
    return principal

async def rate_limit(principal = Depends(authenticate)):
    key = f"rl:{principal.id}:{int(time.time() // 60)}"
    n = await redis.incr(key)
    await redis.expire(key, 120)
    if n > principal.rpm_limit:
        raise HTTPException(429, "rate limit exceeded")

    # Read-then-compare is a race: N concurrent requests all read the same
    # spend and all pass. RESERVE first, reconcile after, release on failure.
    est = estimate_cost_usd(request)
    reserved = await redis.incrbyfloat(f"spend:{principal.id}:{today()}", est)
    if reserved > principal.daily_budget_usd:
        await redis.incrbyfloat(f"spend:{principal.id}:{today()}", -est)
        raise HTTPException(402, "daily budget exceeded")
    # after the call: reconcile reserved -> actual, and release on exception

    # Per-principal limits do not protect shared backend capacity. A global
    # and per-tenant concurrency cap with a bounded queue is what stops one
    # tenant saturating the GPU for everyone.
    if not await concurrency.acquire(principal.tenant_id, timeout=0.5):
        raise HTTPException(503, "capacity exhausted, retry")
```

**Rate limit and budget per principal, not globally.** A global limit means one noisy consumer denies service to everyone, which is a self-inflicted availability incident.

**The context must be scoped to the principal.** This is the Phase 9 confused deputy point, enforced in code: a caller's retrieval and tool access run with that caller's permissions, not a shared service identity.

---

## 5. The UI

A deployed API with no interface is hard to show people. Build a thin one.

```python
# Streamlit is enough for an internal tool and a portfolio piece
import streamlit as st, requests

st.title("SOC Triage")
alert = st.text_area("Alert", height=200)

if st.button("Triage"):
    with st.spinner("Analysing"):
        r = requests.post(f"{API}/v1/triage", json={"alert_text": alert},
                          headers={"Authorization": f"Bearer {st.session_state.token}"},
                          timeout=30).json()

    # Evidence first, verdict second. Phase 20: showing the verdict first
    # anchors the analyst and is how automation bias gets designed in.
    st.subheader("Evidence")
    st.write(r["reasoning"])
    for item in r.get("evidence", []):
        st.code(item)
    if r.get("unknowns"):
        st.warning("Not established: " + "; ".join(r["unknowns"]))

    with st.expander("Show model verdict"):
        c1, c2, c3 = st.columns(3)
        c1.metric("Verdict", r["verdict"])
        c2.metric("Severity", r["severity"])
        c3.metric("Confidence", f"{r['confidence']:.0%}")
    st.write("**Next actions**")
    for a in r["next_actions"]:
        st.write(f"- {a}")

    st.divider()
    col_a, col_b = st.columns(2)
    if col_a.button("Agree"):
        requests.post(f"{API}/v1/feedback",
                      json={"request_id": r["request_id"], "agree": True})
    if col_b.button("Disagree"):
        st.session_state.show_correction = True   # capture the corrected verdict
```

**The agree/disagree buttons are the most important part of this UI.** They are the override signal from Phase 26 and the DPO preference pairs from Phase 16. **Build the feedback path on day one.** Retrofitting it into a live system is much harder, and without it your model never improves.

---

## 6. Packaging and deploy

```yaml
# docker-compose.yml: the whole system, runnable on one box
services:
  vllm:
    # Digest-pinned. ':latest' means your stack changes without you.
    image: vllm/vllm-openai@sha256:<digest>
    command: ["--model","/models/soc-lm","--max-model-len","4096","--enable-prefix-caching"]
    volumes: ["./models:/models:ro"]          # read-only model mount
    networks: [internal]                       # no published port at all
    healthcheck:
      test: ["CMD","curl","-fsS","http://localhost:8000/health"]
      interval: 10s
      timeout: 3s
      retries: 30
      start_period: 120s                       # model load takes time
    deploy: {resources: {reservations: {devices: [{capabilities: [gpu]}]}}}

  api:
    build: ./api
    environment:
      MODEL_URL: http://vllm:8000/v1
      RELEASE_BUNDLE: /bundles/soc-lm-v7       # see rollback below
    secrets: [oidc_client_secret]              # not environment variables
    depends_on:
      vllm:   {condition: service_healthy}     # readiness, not just ordering
      redis:  {condition: service_healthy}
      qdrant: {condition: service_healthy}
    ports: ["127.0.0.1:8080:8080"]             # localhost only during labs
    read_only: true
    user: "10001:10001"                        # non-root
    networks: [internal, edge]
    healthcheck:
      test: ["CMD","curl","-fsS","http://localhost:8080/healthz"]
      interval: 10s
      start_period: 30s

  redis:
    image: redis@sha256:<digest>
    networks: [internal]
    volumes: ["redis-data:/data"]
    healthcheck: {test: ["CMD","redis-cli","ping"], interval: 10s}

  qdrant:
    image: qdrant/qdrant@sha256:<digest>
    networks: [internal]
    volumes: ["qdrant-data:/qdrant/storage"]

  ui:
    build: ./ui
    environment: {API_URL: http://api:8080}
    ports: ["127.0.0.1:8501:8501"]
    networks: [edge]

networks:
  internal: {internal: true}                   # no egress from this network
  edge: {}

volumes: {redis-data: {}, qdrant-data: {}}
secrets:
  oidc_client_secret: {file: ./secrets/oidc_client_secret}
```

**Six things that version fixes, each of which was wrong in the obvious one:**

1. **`depends_on` alone is ordering, not readiness.** The API started before the model finished loading and the first requests failed. `condition: service_healthy` with a `start_period` long enough for model load is the fix.
2. **`:latest` is not a version.** Pin by digest or your stack changes under you between `docker compose pull` runs.
3. **Published ports bind to all interfaces by default.** `127.0.0.1:` prefix during labs. If this box is on a client network, the unqualified form exposed your API to it.
4. **The model mount was writable.** Read-only, so a compromised container cannot alter the weights it serves.
5. **No network segmentation.** The model server does not need to reach the internet or be reachable from outside. An `internal: true` network removes both.
6. **Secrets in environment variables.** They leak into `docker inspect`, logs and crash dumps. Use file-based secrets.

**Then test the parts nobody tests:** a `docker compose down && up` cold start, a volume restore from backup, and a `grype` scan of the built images in CI.

**One `docker compose up` brings up the whole product.** That is what makes it demonstrable, and in an interview "let me show you, it runs locally" is worth more than any slide.

For Kubernetes, the additions that matter are an HPA on queue depth rather than CPU, a PodDisruptionBudget, readiness probes that actually check the model is loaded rather than that the process is running, and a GPU node pool with taints.

---

## 7. SLOs

Pick numbers before you deploy, not after someone complains.

| SLI | SLO | Measured how |
|---|---|---|
| Availability | 99.5% monthly | **Good events / valid events.** A good event is a request that returned a usable triage result. **429, 402, 503 and timeouts are failures, not successes**, even though they are not 5xx |
| Latency | p99 under 3s **at 10 concurrent requests on one A100, for alerts under 4k tokens** | Histogram per endpoint, **including queue time**, split cold and warm |
| Format validity | 99.9% | Output guard pass rate |
| Decision quality | **Adjudicated error rate under X% on a stratified sample** | Blind adjudication (Phase 20), not override rate |
| Analyst load | Override rate, tracked not targeted | Feedback endpoint |
| Cost | Under budget per **successful reviewed case** | Spend counter divided by completed cases |

**Three things wrong with the obvious version of this table, which an earlier draft of this file had:**

1. **"Non-5xx" counts your own rate limiting as success.** A user who got a 429 did not get what they came for. Define a good event by outcome, not status class.
2. **"Correctness = override rate" is a proxy, not correctness.** Override rate moves when analysts get tired or start trusting the model (Phase 20). Quality needs adjudicated outcomes on a stratified sample. Keep override rate as a signal, not as the quality SLI.
3. **A latency SLO with no workload attached is meaningless.** p99 under 3s at what concurrency, on what hardware, for what input size? State all three or the number cannot be tested.

**Label these as proposals until measured.** You have not met an SLO you have never run under load.

**The error budget conversation:** 99.5% monthly is about 3.6 hours of downtime. When you have spent the budget, you stop shipping model changes and fix reliability. Having that rule written down before you need it is what stops the argument happening during an incident.

---

## 8. Observability

```python
from opentelemetry import trace
tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("triage") as span:
    span.set_attribute("model.version", MODEL_VERSION)
    span.set_attribute("principal.id", principal.id)
    with tracer.start_as_current_span("retrieve"):
        ctx = await retrieve(...)
    with tracer.start_as_current_span("generate") as gen:
        out = await model_client.generate(ctx)
        gen.set_attribute("tokens.input", out.usage.prompt_tokens)
        gen.set_attribute("tokens.output", out.usage.completion_tokens)
```

**Trace the whole request, not just the model call.** When p99 goes bad, the answer is usually retrieval or context assembly, not generation, and without spans you will spend a day guessing.

Dashboard panels worth having: latency histogram split by stage, token counts, cost per hour, format validity, override rate, guardrail hits by type, model version in use.

---

## 9. The runbook

Write it before you need it. One page.

```markdown
# SOC Triage API runbook
Owner: [name]. Escalation: [name].

## Rollback
    # A model is not rolled back by changing a variable. `docker compose exec`
    # sets the variable in a NEW process, not in PID 1, and HUP does not make
    # a server reload weights. Swap the whole release bundle and restart.
    #
    # A release bundle is ALL of these, versioned together, because they are
    # only valid as a set:
    #   model weights + tokenizer + prompt templates + tool schemas
    #   + retrieval index + guard policy + output schema + image digest

    ./scripts/fetch_bundle.sh soc-lm-v6          # verifies signature + hashes
    RELEASE_BUNDLE=/bundles/soc-lm-v6 docker compose up -d --force-recreate api
    curl -fsS localhost:8080/healthz             # must report bundle hash of v6
    ./scripts/smoke.sh                           # 5 known alerts, expected verdicts

    # Rehearse this on a fixture BEFORE you need it. An untested rollback
    # is a hope, and you find out it was a hope during an incident.

## Symptom: format validity dropped
Likely: serving config changed, or a model promoted without the eval gate.
Check: model version in use, diff the system prompt against training config.
Action: roll back. Then find out how it passed CI.

## Symptom: p99 latency up
Check the trace breakdown by stage first. Retrieval is the usual cause.
If generation: check batch size, concurrent requests, GPU memory pressure.

## Symptom: override rate up
Not an outage. Open an investigation. Check input drift (PSI) against training.
Do not roll back automatically; the model may be right and the world changed.

## Symptom: guardrail hit spike
Possible attack campaign. Pull the blocked payloads, check for a common source,
add to the regression suite regardless of outcome.
```

---

## 10. Interview angle

**"What does production mean to you?"** Give the eight-item checklist from section 1. **This answer alone separates you from most candidates**, who describe a demo.

**"How do you deploy a model update safely?"** Phase 26 promotion path, plus the rollback procedure from the runbook, tested in advance.

**"Your p99 latency doubled. Walk me through it."** Check traces by stage, not the model first. Retrieval and context assembly are the usual causes. Then batch pressure, then GPU memory.

**"How do you stop one consumer from affecting others?"** Per-principal rate limits and budgets, not global.

**"How does the model improve after launch?"** The feedback buttons, collected as overrides, reviewed, into dataset v+1, with the poisoning control on the review step.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| First requests after startup fail | API started before the model finished loading | Healthcheck with a long start period, and `condition: service_healthy` |
| One user's load degrades everyone | Global rate limit instead of per-principal | Per-principal and per-tenant limits with a bounded queue |
| Budget exceeded despite the check | Read-then-compare race under concurrency | Reserve, then reconcile. Section 4 |
| p99 is bad and the model looks fine | Retrieval or context assembly, usually | Trace by stage. Do not start with the model |
| Costs climb and nothing changed | Prefix caching stopped hitting | Something dynamic entered the system prompt |
| Rollback did not take effect | Changed an environment variable in a new process | Swap the bundle and restart. `kill -HUP` does not reload weights |

## 11. Checkpoint

1. Give the eight-item checklist that distinguishes production from a prototype.
2. Why does prefix caching help your workload, and what breaks it?
3. Name six controls that belong in the API layer rather than the model server.
4. Why per-principal rate limits rather than global?
5. Why is the feedback button the most important part of the UI?
6. Why must a readiness probe check model load rather than process liveness?
7. Name five SLIs and a reasonable SLO for each.
8. p99 latency doubled. What do you check first and why not the model?
9. Override rate jumped 60%. Why is rolling back possibly the wrong response?
10. What goes in the runbook that you cannot write during an incident?

Next: `capstone-platform.md`
