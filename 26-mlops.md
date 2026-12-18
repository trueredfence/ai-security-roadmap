# Phase 26: MLOps
### So that in six months you can tell which run produced which number

**Effort:** 10 to 14 hours
**Output:** A model registry, a reproducible promotion path, and CI that blocks a bad model
**Spine contribution:** the release process for the capstone

---

> **The problem.** Three months in you have a folder of notebooks, six model files with names ending in final and final_v2, a number in a slide nobody can reproduce, and no way to go back when the new model turns out worse. This phase is version control for the things that are not code.

## 1. The problem

Without this you end up with 40 notebooks, six adapters on disk with names like `final_v2_real_FINAL`, a number in a slide nobody can reproduce, and no way to roll back when the new model turns out to be worse.

**MLOps is version control for things that are not just code: data, models, configs and metrics, bound together so a result is reproducible.**

---

## 2. The four artifacts and where each lives

| Artifact | Where | Identified by |
|---|---|---|
| Code | git | commit hash |
| Data | HF Hub or DVC | dataset revision |
| Model | HF Hub or MLflow registry | model version |
| Metrics | W&B or MLflow | run id |

**The binding is what matters.** Every model version records the code commit, the data revision, the config, and the metrics.

**And the rest of the release bundle, which is the part people miss.** A model's behaviour is determined by its weights *plus* its tokenizer, prompt templates, tool schemas, retrieval index, guard policy and output schema. Those are only valid as a set. **If your lineage record names the weights and not the other six, you cannot reproduce a result and you cannot roll back correctly**, because you will swap the model and leave the prompt from the newer version in place.

```python
# emitted automatically at the end of every training run
LINEAGE = {
    "model_version": "soc-lm/v7",
    "git_commit": subprocess.check_output(["git","rev-parse","HEAD"]).decode().strip(),
    "git_dirty": bool(subprocess.check_output(["git","status","--porcelain"])),
    "dataset": "tpsingh/soc-triage@a1b2c3d",
    "base_model": "Qwen/Qwen2.5-3B-Instruct@e4f5g6h",
    "config_sha": hashlib.sha256(open(cfg_path,'rb').read()).hexdigest()[:12],
    # The rest of the release bundle. These are only valid as a SET, and a
    # model version that does not name them cannot be rolled back correctly.
    "tokenizer_sha":   sha256_file("tokenizer.json"),
    "prompt_templates_sha": sha256_dir("prompts/"),
    "tool_schemas_sha":     sha256_dir("tools/"),
    "retrieval_index":      "attack-kb@2026-12-01",
    "guard_policy_sha":     sha256_file("policy/guards.yaml"),
    "output_schema_sha":    sha256_file("contracts/triage.schema.json"),
    "image_digest":         "sha256:...",
    "mlflow_run": mlflow.active_run().info.run_id,
    "metrics": {"golden_f1": 0.863, "format_compliance": 0.997},
    "gpu": "A100-80GB x1", "train_hours": 3.4, "cost_usd": 4.76,
}
```

**`git_dirty` is the field people leave out and the one that catches the most lies.** A run launched from uncommitted code is not reproducible, and the flag makes that visible instead of discoverable eighteen months later.

---

## 3. The registry and the promotion path

```
    staging  ->  shadow  ->  canary  ->  production
       |           |           |            |
    evals      real traffic  5% traffic  100%
    pass       no action     monitored
```

```python
import mlflow
mlflow.set_registry_uri("http://mlflow:5000")

mlflow.register_model(model_uri="runs:/<run_id>/model", name="soc-lm")
client = mlflow.MlflowClient()
client.set_registered_model_alias("soc-lm", "staging", version=7)
```

**Promotion gates, each one a hard check, not a judgement call:**

| Gate | Requirement |
|---|---|
| staging | All evals pass. Golden F1 not worse than production minus 1 point, **and no regression on critical-class recall, which is a separate hard gate**. A mean that holds while the rare severe class degrades is the failure this gate exists to catch |
| shadow | 2 weeks real traffic, no drop in agreement with current production |
| canary | 5% traffic, 48 hours, no rise in override rate or latency |
| production | Sign-off recorded, rollback tested |

**Rollback must be tested before promotion, not after an incident.** An untested rollback is a hope.

---

## 4. CI for models

Your test suite has four layers. All four run on every pull request.

```yaml
# .github/workflows/model-ci.yml
name: model-ci
on: [pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: astral-sh/setup-uv@v5
      - name: Install (locked)
        run: uv sync --frozen

      - name: Resolve candidate
        id: cand
        run: echo "ref=$(cat MODEL_CANDIDATE)" >> "$GITHUB_OUTPUT"

      - name: Unit tests
        run: uv run pytest tests/unit -q    # data schema, chat template, parsers

      - name: Data gates
        run: uv run python -m pipelines.gates   # quarantine, PII, leakage

      - name: Smoke train (CPU, mocked backend)
        run: uv run python -m soclm.train --config configs/smoke_cpu.yaml
        # 10 examples, 2 steps, tiny model, no GPU. This checks the PIPELINE,
        # not the model. GPU training runs in a separate, manually approved
        # workflow because hosted CI runners have no GPU.

      - name: Eval against golden set
        run: |
          uv run python -m soclm.eval --model "${{ steps.cand.outputs.ref }}" \
            --golden eval/golden_v3.jsonl --fail-under-f1 0.84 --runs 3

      - name: Security regression suite
        run: promptfoo eval -c promptfooconfig.yaml --fail-on-error
```

**The security regression suite is the Project 3 attack payloads.** Every injection you ever found becomes a permanent test. **That is how an AI security finding becomes a control rather than a PDF**, and it is a strong thing to describe in an interview.

**The `--runs 3` flag matters.** Phase 13: a single eval run has an error bar. Run it three times and fail on the mean, or you will block good models and pass bad ones at random.

### Tests worth writing

```python
def test_no_leakage_between_splits(dataset):
    train_ids = {r["incident_id"] for r in dataset["train"]}
    test_ids  = {r["incident_id"] for r in dataset["test"]}
    assert not (train_ids & test_ids), "incident appears in both splits"

def test_chat_template_roundtrip(tokenizer, sample):
    rendered = tokenizer.apply_chat_template(sample["messages"], tokenize=False)
    assert "<|assistant|>" in rendered
    assert sample["messages"][-1]["content"][:40] in rendered

def test_system_prompt_matches_serving(training_config, serving_config):
    assert training_config.system_prompt == serving_config.system_prompt
```

**That last test prevents the Phase 5 failure** where you train with one system prompt and serve with another, which degrades quality silently and is very hard to debug after the fact.

---

## 5. Reproducibility, in practice

```dockerfile
FROM nvidia/cuda:12.4.1-cudnn-runtime-ubuntu22.04
RUN apt-get update && apt-get install -y python3.11 python3-pip git && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen        # locked, not resolved at build time
COPY src/ src/
COPY configs/ configs/
ENTRYPOINT ["python","-m","soclm.train"]
```

**Pin everything.** `uv.lock` or `requirements.txt` with hashes. `transformers>=4.0` in a training image is how a run that worked in March fails in June.

**Lab 26.1:** rebuild the image from a three-week-old commit, re-run a training config from that date, and compare the final metrics. Document the gap and explain it. **If you cannot explain the gap, your pipeline is not reproducible and you have just found out cheaply.**

---

## 6. Monitoring in production

Phase 10 lists what to monitor. Here is where it comes from and what triggers action.

```python
# emitted per request
TELEMETRY = {
    "ts": ..., "model_version": "soc-lm/v7", "request_id": ...,
    "input_tokens": ..., "output_tokens": ...,
    "latency_ms": ..., "cost_usd": ...,
    "format_valid": True, "guardrail_hits": [],
    "verdict": "TRUE_POSITIVE", "confidence": 0.91,
    "analyst_override": None,          # filled in later when the human acts
}
```

| Alert | Threshold | Action |
|---|---|---|
| Format compliance drop | below 0.99 over 1 hour | Page. Usually a serving config change |
| Override rate rise | +50% over 7-day baseline | Investigate. Model or data drift |
| p99 latency | above SLO for 15 min | Scale or roll back |
| Daily cost | above 120% of budget | Throttle |
| Input drift | PSI above 0.2 against training distribution | Schedule retraining |
| Guardrail hit rate spike | +3 sigma | Possible attack campaign |

**The override rate is the one that matters most and the one that needs a human workflow to collect.** Build the thumbs-down button before you need it, because retrofitting a feedback path into a live system is much harder than designing it in.

---

## 7. The retraining loop

```
production -> overrides collected -> reviewed and labelled -> added to dataset v+1
     ^                                                               |
     |                                                               v
  promotion <- canary <- shadow <- evals <- train on v+1 -------------
```

**Decide the trigger in advance.** Scheduled monthly, or event-driven on an override rate threshold, or both. **Do not retrain because someone felt the model got worse.**

**The poisoning control from Phase 11:** overrides feed training, so the override path is an attack surface. Require review before an override enters the dataset, log who contributed what, and keep a trusted held-out set that no contributor can influence.

---

## 8. Interview angle

**"How do you know which model is in production and what produced it?"**
Registry with aliases, lineage record binding commit, data revision, config hash and metrics, including a dirty-git flag.

**"How do you safely roll out a new model?"**
Staging gates, shadow mode on real traffic, canary at 5%, promotion with a tested rollback. Each gate has a numeric criterion rather than a judgement.

**"How do you test an AI system in CI?"**
Unit tests on data and templates, data quality gates, a smoke train, an eval against a frozen golden set with multiple runs and a threshold, and a security regression suite built from previously found attacks.

**"What triggers retraining?"**
A defined threshold on override rate or input drift, or a schedule. Not a feeling.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Cannot reproduce a result from three weeks ago | Run launched from uncommitted code | Record the dirty-git flag. It catches more lies than any other field |
| Rollback did not change behaviour | You swapped the model and left the new prompt | Roll back the whole bundle. Phase 27 |
| Good model blocked by CI at random | Single eval run on a non-deterministic system | Multiple runs, gate on the mean |
| Mean score held but a severe class regressed | Gate on the average only | Critical-class recall is a separate hard gate |
| CI passes, production fails immediately | CI ran with different dependencies | Same locked container in both |

## 9. Checkpoint

1. Name the four artifacts and what identifies each.
2. Why is `git_dirty` the most important field in a lineage record?
3. Walk the four-stage promotion path and give the numeric gate for each.
4. Why must rollback be tested before promotion?
5. Why does an eval in CI need multiple runs and a threshold on the mean?
6. What does the system-prompt-match test prevent, and why is that bug hard to find?
7. Name four production alerts and the action for each.
8. Why is the override path both the most valuable feedback loop and an attack surface?
9. What are the two legitimate triggers for retraining?

Next: `27-serving-and-deployment.md`
