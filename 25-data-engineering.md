# Phase 25: Data Engineering for ML
### The 70% of the work that no tutorial covers

**Effort:** 14 to 18 hours
**Output:** A versioned, lineage-tracked dataset pipeline with a labelling workflow
**Spine contribution:** every dataset the capstone uses

---

> **The problem.** Your model scored 0.91 and you cannot say which version of which dataset produced it, whether any personal data was in it, or whether the test set shared incidents with the training set. This phase is the 70% of the work that decides whether any number you report means anything.

## 1. The honest proportion

In a real ML project the split is roughly:

```
data acquisition, parsing, cleaning, labelling, versioning   70%
model training                                               10%
evaluation                                                   10%
deployment and operation                                     10%
```

Tutorials invert that. This phase corrects it.

---

## 2. The pipeline, as code

```
raw/            immutable. never edited. the original bytes
  |
parse/          structured but unvalidated
  |
validate/       schema enforced, bad rows quarantined not dropped
  |
enrich/         joins against asset data, threat intel, ATT&CK
  |
label/          human in the loop
  |
split/          train / val / test, split by the right key
  |
versioned/      pushed, hashed, immutable
```

**Two rules that save you repeatedly:**

1. **`raw/` is immutable.** Never fix a problem by editing raw data. Fix the parser. When you discover a parsing bug six months in, you can reprocess from raw. If you edited raw, you cannot.
2. **Quarantine, never drop.** Rows that fail validation go to `quarantine/` with the reason attached. **The quarantine rate is a metric**, and a silent drop is a bug you will never find.

```python
from pydantic import BaseModel, Field, ValidationError
from typing import Literal

class Finding(BaseModel):
    finding_id: str
    source: Literal["nessus","openvas","trivy","zap","qualys"]
    cve: list[str] = Field(default_factory=list)
    cvss_v3: float | None = Field(None, ge=0, le=10)
    asset_host: str
    observed_at: int                              # epoch millis UTC
    evidence: str = Field(max_length=10_000)

def validate_batch(rows: list[dict]) -> tuple[list[Finding], list[dict]]:
    ok, bad = [], []
    for r in rows:
        try:
            ok.append(Finding(**r))
        except ValidationError as e:
            bad.append({"row": r, "errors": e.errors()})
    return ok, bad

good, quarantined = validate_batch(rows)
print(f"quarantine rate: {len(quarantined)/len(rows):.2%}")
```

**Lab 25.1:** run this over your Project 4 or Project 5 data. **Report the quarantine rate and the top five error reasons.** Those five reasons are your parser's bug list.

---

## 3. Versioning, so results mean something

"The model scored 0.86" is meaningless without knowing which data produced it.

### Option A: Hugging Face Datasets, which you already use

```python
ds.push_to_hub("tpsingh/soc-triage", revision="v2")
# every push is a commit; pin the revision in training configs
```

### Option B: DVC, when data must stay on your own storage

```bash
dvc init
dvc remote add -d store s3://my-bucket/dvc
dvc add data/processed/findings.parquet     # creates a .dvc pointer, tracked in git
git add data/processed/findings.parquet.dvc .gitignore
git commit -m "findings v2: add EPSS enrichment"
dvc push
```

**The point of both:** `git checkout <commit>` plus `dvc pull` gives you the exact code and the exact data that produced a result. In a regulated environment this is not a nicety, it is what makes an audit answerable.

### Lineage

```python
MANIFEST = {
    "dataset_id": "soc-triage-v2",
    "created": "2026-12-18T04:00:00Z",
    "created_by": "pipelines/build_soc_triage.py@a1b2c3d",
    "sources": [
        {"name": "loghub-hdfs", "url": "...", "sha256": "...", "rows": 11175629},
        {"name": "attack-stix",  "url": "...", "version": "15.1", "sha256": "..."},
    ],
    "transformations": ["drain3@sim_th=0.4", "ocsf-1.3.0-map@v2", "epss-join@2026-12-17"],
    "row_counts": {"raw": 11175629, "parsed": 11170022, "validated": 11061889,
                   "quarantined": 108133, "labelled": 2400},
    "splits": {"train": 1920, "val": 240, "test": 240, "split_key": "incident_id"},
    "pii_review": {"performed": True, "by": "TP", "date": "2026-12-17",
                   "fields_redacted": ["src_user", "hostname"]},
}
```

**Generate this automatically from the pipeline, never by hand.** A manifest written by a human is a manifest that drifts from reality.

---

## 4. Splitting, where leakage comes from

Phase 1 covered leakage. Here is how it actually gets into a security dataset.

| Wrong split | What leaks | Correct split |
|---|---|---|
| Random rows | Alerts from the same incident land in train and test | **Split by `incident_id`** |
| Random rows, time series | The model sees the future | **Split by time, train on earlier** |
| Random rows, per-host data | Host-specific quirks memorised | Split by host, or by host and time |
| Random, with near-duplicates | The same finding in both sides | Deduplicate before splitting |

```python
from sklearn.model_selection import GroupShuffleSplit

# group by incident, so related alerts stay together
splitter = GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)
train_idx, hold_idx = next(splitter.split(X, y, groups=df["incident_id"]))
```

**Temporal splitting is necessary and not sufficient.** Four ways it still leaks:

- **Incidents span the cutoff.** Group by incident first, then cut by time, and drop incidents that straddle the boundary.
- **Enrichment leaks the future.** Joining today's KEV and EPSS onto a six-month-old alert tells the model what was later found exploitable. **Use point-in-time joins: enrich each record with the threat intel as it stood on that record's date.** This one is easy to miss and badly distorts results.
- **Transforms fitted on everything.** Scalers, encoders, rarity tables and template frequencies must be fitted on train only.
- **Graph edges carry future state.** An access graph built today encodes relationships that did not exist at the time of the event. Use temporal graph snapshots.

**For anything with a timestamp, the honest split is temporal, always.** Report both the random-split and the temporal-split score if you like, but **the temporal number is the real one** and the gap between them is itself a finding worth reporting.

**Lab 25.2:** split your dataset three ways: random, by group, and temporal. Train the same model on each. **Report all three scores.** The random split will look best and it is the least true.

---

## 5. Labelling, properly

You did ad hoc labelling in Project 1. Now do it with tooling.

```bash
pip install argilla
# or Doccano for text. Both Apache 2.0 / MIT and self-hosted.
```

```python
import argilla as rg

rg.init(api_url="http://localhost:6900", api_key="...")

dataset = rg.FeedbackDataset(
    fields=[rg.TextField(name="alert"), rg.TextField(name="context")],
    questions=[
        rg.LabelQuestion(name="verdict",
            labels=["TRUE_POSITIVE","FALSE_POSITIVE","NEEDS_INVESTIGATION"]),
        rg.LabelQuestion(name="severity", labels=["CRITICAL","HIGH","MEDIUM","LOW"]),
        rg.TextQuestion(name="reasoning"),
        rg.RatingQuestion(name="confidence", values=[1,2,3,4,5]),
    ],
    guidelines=open("LABELLING_GUIDE.md").read(),
)
```

**What the tool buys you over a spreadsheet:**
- The guideline is shown next to every item, so you follow your own rules
- Multiple annotators on the same items, which gives you Phase 13 agreement scores for free
- Annotation history, so you can see when your standards drifted
- Active learning: label the examples the model is least sure about first

### Pre-labelling

Have the current model label everything, then review rather than label from scratch. **Three to five times faster.**

**The trap:** you will anchor on the model's answer and rubber-stamp it. **Mitigations:** hide the model's label on a random 10% and compare your blind labels against your reviewing labels. If they differ a lot, you are rubber-stamping and your "labels" are the model's output fed back to itself.

**That check is the difference between active learning and a feedback loop that quietly destroys your dataset.**

---

## 6. PII and the DPDP problem

If any real data touches this pipeline, this section is mandatory.

```python
from presidio_analyzer import AnalyzerEngine

def pii_scan(df, text_cols):
    analyzer = AnalyzerEngine()
    report = {}
    for col in text_cols:
        hits = []
        # Scanning a 1,000-cell sample is a smoke test, not evidence.
        # dropna() also biases toward populated fields. For a gate, scan ALL of it.
        for v in df[col].astype(str):
            hits += [r.entity_type for r in analyzer.analyze(text=str(v), language="en")]
        report[col] = Counter(hits)
    return report
```

**Policy decisions to write down before you build, not after:**

| Field | Decision |
|---|---|
| Usernames | Pseudonymise consistently, keep the mapping in a separate controlled store |
| Internal IPs | Keep. Required for the analysis |
| External IPs | Keep. They are threat data |
| Hostnames | Pseudonymise consistently if client-identifying |
| Email content | Do not ingest. Metadata only |
| Free-text ticket bodies | **Highest PII risk. Scan and redact before training** |

**The DPDP erasure problem from Phase 9, restated as an engineering requirement:** you cannot delete a person's data from a trained model's weights. **Therefore personal data must not be in the training set in the first place.** The pipeline is where you enforce that, with a PII scan as a hard gate before any training job can consume a dataset.

```python
# in the pipeline, non-negotiable
if pii_findings_above_threshold(dataset):
    raise DataGateError("PII detected; training blocked until remediated")
```

**Lab 25.3:** run a PII scan over your corpus. **Report what you found.** On any real security dataset you will find more than you expected, usually in free-text fields.

**Four things the scan does not give you, and you need all four:**

- **A full pass, not a sample.** A sample is a smoke test. The gate scans everything.
- **Classification and source rights.** Public does not mean unrestricted. Several public security corpora carry academic-use-only terms, and some contain personal data their publishers did not intend.
- **Pseudonymisation is not anonymisation.** A consistent fake hostname is reversible with the mapping, and often re-identifiable without it. Treat pseudonymised data as personal data.
- **Retention, not just immutability.** `raw/` being immutable says nothing about how long you keep it. Define a retention and deletion path that covers raw, index, cache, backups and training artifacts, or your DPDP erasure answer has a hole in it.

---

## 7. Orchestration

Once there are more than three steps, run them as a DAG rather than a chain of scripts you remember the order of.

```python
# Prefect: lightest option that is still real
from prefect import flow, task

@task(retries=2, cache_key_fn=task_input_hash)
def ingest(src: str) -> Path: ...

@task
def parse(raw: Path) -> Path: ...

@task
def validate(parsed: Path) -> tuple[Path, Path]: ...

@flow(name="soc-triage-build")
def build(version: str):
    raw = ingest("loghub-hdfs")
    parsed = parse(raw)
    good, quarantined = validate(parsed)
    enriched = enrich(good)
    ds = split_and_version(enriched, version=version)
    emit_manifest(ds)
```

**What you get:** retries, caching so a failure at step 5 does not re-run steps 1 to 4, scheduling, and a run history that answers "when did this dataset last rebuild and did it succeed".

Alternatives: Dagster if you want asset-centric and heavier, Airflow if your organisation already runs it.

---

## 8. Data quality monitoring

Datasets rot. Check them on every rebuild.

```python
EXPECTATIONS = [
    ("row_count",        lambda df: 10_000 <= len(df) <= 10_000_000),
    ("null_cve_rate",    lambda df: df.cve.isna().mean() < 0.30),
    ("future_timestamps",lambda df: (df.observed_at > now_ms()).sum() == 0),
    ("cvss_range",       lambda df: df.cvss_v3.between(0, 10).all()),
    ("class_balance",    lambda df: 0.05 < df.verdict.eq("TRUE_POSITIVE").mean() < 0.60),
    ("duplicate_rate",   lambda df: df.finding_id.duplicated().mean() < 0.01),
]
```

**Fail the pipeline, not the training job.** Catching a broken dataset at build time costs minutes. Catching it after a 40 USD training run costs money and a day.

Tools: Great Expectations if you want the full framework, or a list of assertions like the above, which is enough to start and often enough to finish.

---

## 9. Interview angle

**"Walk me through how you would build a training dataset for security alerts."**
Immutable raw, parse, validate with quarantine, enrich, label with tooling and measured agreement, split by incident and by time, version with a lineage manifest, PII gate before training. **Mention the quarantine rate and the PII gate specifically; almost nobody does and both are the mark of someone who has actually done this.**

**"How do you prevent data leakage?"**
Split by the entity that creates the correlation, which for alerts is the incident, deduplicate before splitting, and use a temporal split for anything with a timestamp. Report the random-split score alongside it to show the size of the effect.

**"How do you handle a right-to-erasure request for a model trained on customer data?"**
You cannot remove it from the weights. Therefore the control is upstream: a PII gate in the pipeline that blocks personal data from entering training, with the data itself held in a deletable store that RAG reads from.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Row counts do not reconcile between stages | Silent drops | Quarantine with a reason, never drop. The quarantine rate is a metric |
| Results were great, production is poor | Random split on grouped or time-ordered data | Group by incident, then split by time. Report both numbers |
| Enrichment improved results suspiciously much | Current threat intel joined onto historical records | Point-in-time joins. This leak is easy to miss and badly distorts results |
| You find personal data after training | PII scan was a sample, or ran too late | Full scan, as a gate that blocks the training job |
| Nobody can rebuild last quarter's dataset | Raw data was edited to fix a parser bug | Raw is immutable. Fix the parser and reprocess |
| Labelling quality drifts over weeks | Fatigue and an underspecified guide | Batch the work, re-measure kappa periodically, revise the guide not the labels |

## What went wrong in the real world

**Amazon's recruiting model, abandoned 2018.** A system trained on ten years of hiring data learned the pattern in that data: technology applicants had been overwhelmingly male, so the model penalised resumes containing the word "women's" and downgraded graduates of women's colleges.

Engineers tried to neutralise the specific terms. The model found proxies. The project was shut down.

**The failure was entirely upstream of the model.** The algorithm did exactly what it was asked to do: reproduce historical decisions. Nobody had asked whether the historical decisions were the thing to reproduce.

**The security version of this is direct.** If your triage model learns from historical analyst dispositions, it learns your team's historical blind spots, and it will reproduce them faster and more consistently than the humans did. **Provenance and a deliberate look at what your labels actually encode is the control, and it belongs in the pipeline, not in a review at the end.**

## 10. Checkpoint

1. What is the real proportion of effort between data work and model training?
2. Why must `raw/` be immutable, and what does editing it cost you later?
3. Why quarantine rather than drop, and what metric does quarantine give you?
4. Name four ways leakage enters a security dataset and the correct split for each.
5. You get 0.91 on a random split and 0.76 on a temporal split. Which do you report and what does the gap mean?
6. What does a labelling tool give you that a spreadsheet cannot?
7. What is the risk of pre-labelling, and what check detects it?
8. Why is the PII gate the engineering answer to the DPDP erasure problem?
9. Name five data quality expectations you would enforce at build time.
10. Why fail the pipeline rather than the training job?

Next: `26-mlops.md`
