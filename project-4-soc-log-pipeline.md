# Project 4: The Real Log Pipeline
### The project that fixes the synthetic data problem

**Track:** SOC. Do this **before** Project 1, not after.
**Start after:** Phase 02, Phase 13
**Effort:** 30 hours
**Hardware:** Laptop. No GPU.

---

## 1. Why this project exists

Every other project in this roadmap uses data I made up. This one uses real public log data, and **the misery of that data is the entire point.**

You will spend most of this project on parsing and normalisation, and that is correct. In real SOC machine learning work, 60 to 70% of the effort goes there. A model trained on clean synthetic alerts tells you nothing about whether you can do this on actual telemetry.

**The headline number you are going to produce:** what percentage of real log lines your pipeline fails to parse. Everybody who has not done this guesses too low.

---

## 2. Get real data

Pick one primary source and one secondary. Do not pick five.

| Source | What it is | Why |
|---|---|---|
| **LogHub HDFS_v1** | 11M lines of Hadoop logs, with anomaly labels | Labelled, big enough to be real, clean enough to start |
| **LogHub BGL** | 4.7M supercomputer logs, labelled alerts | Messier. Good second step |
| **LogHub Thunderbird / Linux / Windows** | Mixed system logs | Realistic mess, mostly unlabelled |
| **Security Datasets (OTRF)** | Attack telemetry already mapped to ATT&CK | **Best for the triage half** |
| **EVTX-ATTACK-SAMPLES** | Windows event logs from real techniques | Realistic Windows, XML pain included |

**Recommended combination:** LogHub HDFS for the parsing and anomaly half, Security Datasets for the triage half.

```bash
mkdir -p data/raw && cd data/raw
# LogHub: github.com/logpai/loghub  (follow their download links)
# Security Datasets: securitydatasets.com
```

**Rule for this project: no synthetic data at any stage.** When something is broken, you fix the pipeline. You do not generate cleaner input.

---

## 3. Stage 1: Parsing (10 hours, and expect it to be the hard part)

### The problem

```
081109 203615 148 INFO dfs.DataNode$PacketResponder: PacketResponder 1 for block blk_38865049064139660 terminating
081109 204005 35 INFO dfs.FSNamesystem: BLOCK* NameSystem.addStoredBlock: blockMap updated: 10.251.73.220:50010 is added to blk_7128370237687728475 size 67108864
```

Those two lines are the same *kind* of event with different parameters. A model treating every distinct string as a unique category learns nothing. You need to separate the **template** from the **parameters**.

### Drain3

The standard online log template miner. It builds templates automatically as it streams.

```python
# pip install drain3
from drain3 import TemplateMiner
from drain3.template_miner_config import TemplateMinerConfig

config = TemplateMinerConfig()
config.load("drain3.ini")          # sim_th, depth, max_children
miner = TemplateMiner(config=config)

results = []
with open("data/raw/HDFS.log") as f:
    for i, line in enumerate(f):
        r = miner.add_log_message(line.strip())
        results.append({"line_no": i, "template_id": r["cluster_id"],
                        "template": r["template_mined"],
                        "change": r["change_type"]})

print("distinct templates:", len(miner.drain.clusters))
```

**What you should see:** 11 million lines collapsing to a few dozen templates. That compression ratio is the whole value.

**Now the part that teaches you something.** Tune `sim_th` (similarity threshold):

| sim_th | Effect |
|---|---|
| 0.2 | Too few templates. Different events merged together. You lose signal |
| 0.4 | Usually about right |
| 0.8 | Template explosion. Every parameter variation becomes its own template |

**Lab 4.1:** sweep sim_th from 0.2 to 0.9 and plot template count. Find the elbow. **Then read 20 templates at each setting and judge whether the merges are correct.** The elbow in the plot and the right answer are not always the same, and a human has to look.

### Measure your failure rate

```python
UNPARSED = [r for r in results if r["template"] is None or r["change"] == "cluster_created"]
print(f"templates created late in the stream: {len(...)}")
print(f"lines matching a template of size 1: {singleton_rate:.2%}")
```

**Report three separate numbers. Do not collapse them, because they mean different things:**

| Metric | Meaning |
|---|---|
| **Novel template rate** | New clusters created per 1,000 lines, late in the stream. **A new cluster is a new event type, not a failure.** It should fall toward zero as the stream progresses; if it does not, your similarity threshold is too high |
| **Singleton rate** | Lines in a template seen once. Some are genuinely rare events, some are parse errors. **You have to read a sample to tell which** |
| **Parse correctness** | Take 200 lines, check by hand whether the template and extracted parameters are right. **This is the only real quality number** and it is the one nobody measures |

Report all three. Conflating them, which an earlier version of this file did, makes a healthy parser look broken and a broken one look fine.

---

## 4. Stage 2: Normalisation (6 hours)

Different sources, one schema. Use **OCSF** (Open Cybersecurity Schema Framework) or **ECS** (Elastic Common Schema). Pick one and be consistent.

```python
def to_ocsf(raw, template_id, parsed_params):
    return {
        "time": parse_timestamp(raw),            # epoch millis, UTC, always
        "class_uid": 1001,                       # OCSF class for this event type
        "activity_id": map_activity(template_id),
        "severity_id": 1,
        "metadata": {"version": "1.3.0",
                     "product": {"name": "HDFS"},
                     "original_time": raw_ts_string},
        "device": {"hostname": parsed_params.get("host"),
                   "ip": parsed_params.get("ip")},
        "src_endpoint": {"ip": parsed_params.get("src_ip")},
        "unmapped": {"template_id": template_id,
                     "raw": raw[:500]},          # ALWAYS keep the raw line
    }
```

**Four rules, learned the hard way by everyone:**

1. **Always keep the raw line.** Every normalisation is lossy and you will need the original when something looks wrong.
2. **Timestamps to UTC epoch immediately**, and keep the original string. Log timestamps come in a dozen formats, some without a year, some without a timezone, and some that are the collector's time rather than the event's time.
3. **`unmapped` is not a failure.** Fields you cannot map go there, rather than being dropped.
4. **Count what you could not map.** A field mapping rate of 60% is a real finding about your pipeline.

**Lab 4.2:** normalise both your sources into one schema. Report: fields mapped, fields unmapped, timestamp parse failures, and events dropped entirely. **Those four numbers are a pipeline quality report.**

---

## 5. Stage 3: Enrichment and features (6 hours)

Now apply Phase 2.

```python
# Per-host, per-window features over the normalised stream
features = (df
    .set_index("time")
    .groupby("device.hostname")
    .resample("5min")
    .agg(
        event_count   = ("template_id", "size"),
        distinct_tmpl = ("template_id", "nunique"),
        error_rate    = ("severity_id", lambda s: (s >= 4).mean()),
        rare_tmpl_hits= ("template_id", lambda s: s.map(template_rarity).mean()),
        new_tmpl_count= ("template_id", lambda s: sum(t not in seen_before for t in s)),
    ))
```

**Features that work on real log data:**
- **Template frequency and rarity.** A template seen 5 times in 11 million lines is interesting
- **New template appearance.** A template never seen before, appearing now
- **Template sequence.** Which templates follow which. Attacks have a shape
- **Burst detection.** Rate change rather than absolute rate
- **Entropy of the template distribution** per host per window
- **Peer deviation.** This host versus others in its role

**Lab 4.3:** build the feature set. Train an Isolation Forest and a gradient boosting classifier against the HDFS anomaly labels. **Evaluate using Phase 13 methods**, with bootstrap CIs and a proper temporal split. Compare to the dumb baseline of "flag any window containing a rare template".

**The honest result you may get:** the dumb baseline does nearly as well. That happens often on this dataset and it is a real finding, not a failure. Report it.

---

## 6. Stage 4: Triage, connecting to Project 1 (6 hours)

Take the anomalous windows and run them through triage.

```
anomalous window -> context assembly -> SOC-LM or encoder classifier -> verdict
                        |
                        +-- raw log lines (truncated, Phase 14)
                        +-- template descriptions
                        +-- host context
                        +-- retrieved runbook section (Phase 6)
```

**Context assembly is where Phase 14 pays off.** A 5-minute window can hold 4,000 log lines. You cannot put them in context. You must summarise: template counts, the rare ones in full, the first and last events, and the deviation from this host's normal.

**Lab 4.4:** build the context assembler. Measure the token count before and after summarisation. Then measure triage quality with the full window versus the summarised window, on the cases where the full window still fits. **If summarising does not hurt accuracy, you have just made the system 10 times cheaper.**

---

## 7. Deliverables

```
projects/soc-log-pipeline/
├── README.md
├── PIPELINE_QUALITY.md        <- the four numbers from Stage 2, plus parse failure rate
├── ingest/
│   ├── download.sh
│   └── parse_drain.py
├── normalise/
│   ├── to_ocsf.py
│   └── field_mapping.md       which source field maps to which OCSF field, and what did not
├── features/
│   └── build_features.py
├── models/
│   ├── anomaly_iforest.py
│   ├── classifier_gbdt.py
│   └── RESULTS.md             Phase 13 format: baselines, CIs, temporal split
├── triage/
│   └── context_assembler.py
└── WRITEUP.md
```

### The writeup

The section that makes this worth reading is not the model results. It is this one:

```markdown
## What the data was actually like

- Lines processed: 11,175,629
- Distinct templates at sim_th 0.4: 48
- Lines in templates seen fewer than 5 times: X%
- Timestamp parse failures: X%
- Events with no mappable hostname: X%
- Field mapping rate to OCSF: X%
- Events dropped entirely, and why: X

## What this means for anyone planning log ML

[Your honest assessment. This is the part people will quote.]
```

---

## 8. Milestones

| # | Milestone | Done when |
|---|---|---|
| 1 | Real data on disk | You have opened it and read 50 raw lines yourself |
| 2 | Drain3 parsing | sim_th swept, elbow found, 20 templates manually reviewed |
| 3 | Parse quality measured | The failure rate number is written down |
| 4 | OCSF normalisation | Field mapping documented, including unmapped |
| 5 | Features built | Temporal split, no leakage |
| 6 | Models evaluated | Against the dumb baseline, with CIs |
| 7 | Context assembler | Token reduction measured, accuracy impact measured |
| 8 | Writeup | The data quality section is the strongest part |

---

## 9. Traps

1. **Generating synthetic data when real data gets annoying.** That is the one rule of this project. Fix the pipeline instead.
2. **Random train/test split.** It is time series. Split by time or your results are fiction.
3. **Skipping the manual template review.** The sim_th elbow is a hint, not an answer. Read the templates.
4. **Dropping unparseable lines silently.** Count them. The count is the finding.
5. **Starting with the model.** The model is stage 3 of 4 and the smallest part. If you reach for sklearn in week one, you have skipped the project.
6. **Using the full window in the LLM context because it fits on your test sample.** It will not fit on the real distribution. Build the summariser.
