# Project 5: Scanner Triage and Findings Engine
### The highest return project in this roadmap

**Track:** VAPT
**Start after:** Phase 02, Phase 13, Phase 16
**Effort:** 35 hours
**Hardware:** Laptop. GPU optional.

---

## 1. Why this one first

This sits directly on work you already do: monthly scanner reporting, VAPT engagements, vulnerability management across client estates. It is the only project here where **the output is something you could put into production and measure in hours saved.**

It also answers four JD lines at once: application and infrastructure vulnerability management, penetration testing, DevSecOps tooling, and AI applied to security operations.

**The problem it solves:** a scanner returns 40,000 findings. Perhaps 400 matter. An analyst spends days separating them, every month, and does roughly the same work again next month because nothing learned from last month's dispositions.

---

## 2. What you are building

```
scanner exports (OpenVAS / Trivy / ZAP, plus any commercial export you are given)
        |
  [1] NORMALISE      one schema across scanners
        |
  [2] DEDUPLICATE    same issue, different scanner, different host
        |
  [3] CLASSIFY       false positive probability, from past dispositions
        |
  [4] ENRICH         KEV, EPSS, asset context, exposure, reachability
        |
  [5] PRIORITISE     one ranked list with a defensible score
        |
  [6] EXPLAIN        why this ranking, in words an owner will act on
        |
  [7] REPORT         findings document in your house format
```

Steps 1, 2, 4 and 5 are deterministic engineering. Step 3 is a classifier. Steps 6 and 7 are the LLM. **That split is deliberate: use the model only where it is the right tool**, which is the Phase 16 lesson applied.

---

## 3. Getting data

**Do not use client data.** Three legitimate sources:

**Generate real scanner output in a lab.** Stand up intentionally vulnerable targets and scan them for real.

```bash
# Vulnerable targets
docker run -d -p 3000:3000 bkimminich/juice-shop
docker run -d -p 80:80 vulnerables/web-dvwa
# Metasploitable3 or VulnHub images for infrastructure

# Scanners that are free
docker run -t ghcr.io/zaproxy/zaproxy zap-baseline.py -t http://target:3000 -J zap.json
trivy image --format json -o trivy.json vulnerables/web-dvwa
# OpenVAS / Greenbone Community Edition for infrastructure (GPL, no IP limit)
```

**Public vulnerability data for enrichment.** NVD JSON feeds, CISA KEV catalogue, EPSS scores from FIRST, all free and API-accessible.

**Public scan result sets.** Some exist on Kaggle and in research repositories.

**For the false positive classifier you need dispositions.** In a lab you create them by verifying findings yourself, which is slow but teaches you the ground truth problem directly. Target 500 to 1,000 labelled findings. **This is the same labelling discipline as Project 1, so apply the Phase 13 self-agreement check here too.**

---

## 4. Stage by stage

### Stage 1: Normalise (4 hours)

Every scanner has its own schema. Map them to one.

```python
FINDING = {
    "finding_id": "sha256 of (scanner, plugin_id, asset, port, param)",
    "scanner": "openvas|trivy|zap|other",
    "plugin_id": "...",
    "title": "...",
    "cve": ["CVE-2024-3400"],
    "cwe": ["CWE-78"],
    "cvss_v3": 9.8,
    "cvss_vector": "CVSS:3.1/AV:N/...",
    "asset": {"hostname": "...", "ip": "...", "port": 443, "service": "https"},
    "evidence": {"request": "...", "response": "...", "output": "..."},
    "first_seen": "...", "last_seen": "...",
    "scanner_confidence": "high|medium|low",
}
```

**The identity decision is the one that matters.** What makes two findings "the same"? Same CVE on the same host and port? Same plugin on the same host? Same CWE on the same URL parameter? **Get this wrong and your dedup is either useless or destructive.** Write the rule down and defend it.

### Stage 2: Deduplicate (4 hours)

Three kinds of duplicate, and they need different handling:

| Kind | Example | Handling |
|---|---|---|
| **Exact** | Same scanner, same finding, two runs | Merge, keep first_seen |
| **Cross-scanner** | OpenVAS and Trivy both find CVE-2024-3400 on host A | Merge, keep both as evidence, raise confidence |
| **Semantic** | "SSL cert expired" and "Certificate validity period ended" | Needs embedding similarity |

```python
# Semantic dedup with embeddings (Phase 3 and Phase 16)
from sentence_transformers import SentenceTransformer, util
model = SentenceTransformer("soc-embeddings")   # fine-tuned in Phase 16 if you did it
emb = model.encode([f["title"] + " " + f["description"] for f in findings])
sim = util.cos_sim(emb, emb)
# cluster above a threshold, then review the clusters by hand
```

**The rule that matters more than the dedup rate: grouping is not deletion.**

The same CVE on 40 hosts is **one vulnerability family and 40 remediation tasks**. If your dedup collapses it to a single record, 39 hosts silently stop being tracked and nobody notices until an audit. Separate the three concepts and keep all three:

| Concept | Cardinality |
|---|---|
| Duplicate observation | Same scanner, same host, two runs. Collapse these |
| Vulnerability family | One per CVE or plugin. Group for reporting |
| **Finding instance** | **One per affected asset, endpoint, component and version. Never collapse these** |

Each instance keeps its own evidence, first and last seen, disposition and retest history.

**Also: a high false-positive probability is a candidate for review, not an authorisation to close.** Critical findings never auto-close regardless of the classifier's confidence.

**Lab 5.1:** measure your dedup rate. Then **manually check 50 merges.** Report the false merge rate, and separately confirm that no merge reduced the count of affected asset instances.

### Stage 3: False positive classifier (8 hours)

This is the money step. Phase 16 says use an encoder, not an LLM.

```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer

# Input: the finding rendered as text
def render(f):
    return (f"{f['title']}\n"
            f"Scanner: {f['scanner']} confidence {f['scanner_confidence']}\n"
            f"CVE: {','.join(f['cve'])} CVSS {f['cvss_v3']}\n"
            f"Service: {f['asset']['service']} port {f['asset']['port']}\n"
            f"Evidence: {f['evidence']['output'][:800]}")

# Label: analyst disposition -> TRUE_POSITIVE / FALSE_POSITIVE / NEEDS_VERIFICATION
```

**Features that carry most of the signal, and this surprises people:**
- The scanner's own confidence field, which most teams ignore
- Whether the evidence contains an actual observed response versus a version banner inference
- Whether the plugin is a known noisy one, which you learn from your own disposition history
- Service and port mismatch, such as a Windows finding on a Linux host
- Whether multiple scanners agree

**Lab 5.2:** train the classifier. Evaluate with Phase 13 rigour. **Report precision and recall separately for the FALSE_POSITIVE class**, because that is the class you will act on. Then compute the business number:

```
analyst minutes saved = (findings auto-closed as FP) x (minutes per verification)
                        - (true positives wrongly auto-closed) x (cost of a miss)
```

**Set your auto-close threshold where the precision on FP is above 0.98.** Anything less and you are closing real findings, and one of those will eventually be the one that mattered.

### Stage 4: Enrich (4 hours)

```python
# CISA KEV
kev = requests.get("https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json").json()
kev_cves = {v["cveID"] for v in kev["vulnerabilities"]}

# EPSS
epss = requests.get(f"https://api.first.org/data/v1/epss?cve={','.join(cves)}").json()

finding["kev"] = any(c in kev_cves for c in finding["cve"])
finding["epss"] = max(epss_scores, default=0.0)
finding["internet_facing"] = asset_db.is_exposed(finding["asset"]["ip"])
finding["asset_criticality"] = asset_db.criticality(finding["asset"]["hostname"])
finding["compensating_controls"] = controls_db.for_asset(...)   # WAF, segmentation
```

### Stage 5: Prioritise (3 hours)

```python
def priority_score(f):
    if f["kev"] and f["internet_facing"]:
        return 100, "KEV and internet facing"

    score = 0
    score += 30 * f["epss"]                       # exploitation likelihood
    score += 10 * (f["cvss_v3"] / 10)             # severity, deliberately small weight
    score += 25 * f["asset_criticality"]
    score += 20 if f["internet_facing"] else 0
    score += 15 * (1 - f["fp_probability"])       # confidence it is real
    score -= 20 if f["compensating_controls"] else 0
    return score, explain_components(...)
```

**CVSS gets the smallest weight on purpose.** It describes severity in the abstract. KEV and EPSS describe whether anyone is actually exploiting it. That weighting is the Phase 12 lesson made concrete, and **be ready to defend it**, because someone will ask why their CVSS 9.8 is ranked 400th.

**Lab 5.3:** rank the full set both ways, by CVSS and by your score. **Compare the top 50 of each.** The overlap is usually under 40%, and that gap is the entire argument for risk-based prioritisation. Put that comparison in your writeup.

### Stage 6 and 7: Explain and report (8 hours)

**Now the LLM, and only now.**

```python
prompt = f"""You are writing a vulnerability finding for a client report.

FINDING DATA:
{json.dumps(finding, indent=2)}

RETRIEVED REMEDIATION GUIDANCE:
{retrieved_guidance}

Write: a one-paragraph description in plain language for a system owner,
the business impact in terms of what an attacker could do, and three
specific remediation steps for this exact service and version.
Do not invent CVE numbers, versions, or configuration paths not present above.
Cite the guidance source for remediation claims."""
```

**Guardrails from Phase 15 are mandatory here:**
- Constrained decoding so the finding structure is guaranteed
- A check that every CVE in the output appears in the input, because hallucinated CVE numbers in a client report are a credibility event
- No remediation claim without a cited source
- A human reviews before anything leaves

**Lab 5.4:** generate 50 findings. **Verify every CVE, version and config path against the source data.** Report the hallucination rate. Then add the validation guard and report it again. That before-and-after is a strong result.

---

## 5. Deliverables

```
projects/vapt-triage/
├── README.md
├── normalise/   parsers per scanner + FINDING schema + identity rule, documented
├── dedup/       dedup.py + DEDUP_QUALITY.md (merge rate, false merge rate)
├── classify/    train_fp_classifier.py + RESULTS.md (Phase 13 format)
├── enrich/      kev.py, epss.py, asset_context.py
├── prioritise/  score.py + CVSS_VS_RISK.md (the top-50 comparison)
├── report/      generate_findings.py + templates/ + hallucination_check.py
├── eval/        golden_set.jsonl + run_eval.py
└── WRITEUP.md + BUSINESS_CASE.md
```

### The business case document

This is the one that makes you useful in a room with a budget holder, and it plays to your BD background.

```markdown
# Business case: automated scanner triage

## Current state
- Findings per month: X
- Analyst minutes per finding verification: Y
- Monthly analyst hours on triage: X*Y/60
- Fully loaded hourly cost: Z

## With the pipeline
- Auto-deduplicated: A% (measured)
- Auto-closed as FP at >0.98 precision: B% (measured)
- Remaining for human review: C%
- Hours saved per month: [calculated]

## Costs
- Build: [your hours]
- Run: [compute, negligible if local]
- Maintain: [retraining cadence, model drift]

## Risk
- True positives wrongly auto-closed: measured at D%
- Mitigation: threshold, sampling audit of auto-closed items, quarterly recall test
- Residual risk: [state it honestly]

## Payback period
```

**The "true positives wrongly auto-closed" line is the one that gets scrutinised.** Have the number and the audit plan ready, because without them nobody responsible will approve auto-closure.

---

## 6. Milestones

| # | Milestone | Done when |
|---|---|---|
| 1 | Lab targets scanned | Real scanner output from 2+ scanners on disk |
| 2 | Normalised | One schema, identity rule written down |
| 3 | Dedup | Rate measured, 50 merges manually checked |
| 4 | 500 findings labelled | Self-agreement kappa measured (Phase 13) |
| 5 | FP classifier | FP-class precision above 0.98 at a usable recall |
| 6 | Enrichment live | KEV and EPSS pulling automatically |
| 7 | Ranking | Top-50 CVSS versus risk comparison documented |
| 8 | Report generation | Hallucination rate measured before and after guards |
| 9 | Business case | Hours saved calculated from measured rates |

---

## 7. Traps

1. **Using client data.** Do not. Lab targets and public feeds only.
2. **Auto-closing at 0.9 precision because recall looks better.** You are closing one real finding in ten. Hold the line at 0.98 and audit a sample anyway.
3. **Using an LLM for the FP classification.** Phase 16. Slower, more expensive, usually less accurate on this task.
4. **Trusting your dedup without checking merges by hand.** A false merge hides a finding permanently.
5. **Letting the LLM write CVE numbers.** Validate every identifier against the source. A hallucinated CVE in a client report costs you the client.
6. **Skipping the business case.** The engineering is half the project. The number of hours saved is what makes anyone care.
