# Project 6: AI for Red Team and Purple Team
### Where AI actually helps offensive work, and where the claims are marketing

**Track:** Red team
**Start after:** Phase 06, Phase 07, Phase 13
**Effort:** 30 hours
**Scope:** Your own lab, or an engagement with written authorisation. Nothing else.

---

## 1. Scope, stated once and meant

Everything here runs against **targets you own or have written authorisation to test.** Build the lab: Metasploitable3, Juice Shop, DVWA, a GOAD or Ludus Active Directory range. That is the environment for this project.

**This project does not cover malware development or exploit writing.** Not because the topic is forbidden to a professional, but because it is not where AI currently helps and it is not what this roadmap is for. The honest state of the art is below.

---

## 2. The honest assessment, before you build anything

**"Autonomous pentest agent" is mostly marketing right now.** The reasons are the ones you already know from Phase 7.

- Compounding error. A pentest is a long chain. At 95% per step you are at 36% over 20 steps, and a pentest is 200 steps
- The feedback signal is sparse and ambiguous. "Connection refused" could mean ten things
- Mistakes are expensive. An agent that crashes a production host has done real damage
- Environments vary enormously, so there is no training distribution

**Where AI genuinely helps offensive work today:**

| Area | Why it works |
|---|---|
| **Attack path reasoning** | Graph analysis plus explanation. The data is structured, the output is prose |
| **Recon synthesis** | Aggregating many sources into a target profile. Volume work with a readable output |
| **Finding triage** | Same problem as Project 5, applied to your own output |
| **Report writing** | The single biggest time sink in any engagement, and it is a writing task |
| **Emulation planning** | Turning a threat profile into an ATT&CK-mapped test plan |
| **Detection gap analysis** | Purple team: what fired, what did not, and why |

**Four of those six are analysis and writing, not exploitation.** That is the real finding of this project, and it is worth saying in an interview because most people assume the opposite.

---

## 3. Build the lab

```bash
# Web targets
docker run -d -p 3000:3000 bkimminich/juice-shop
docker run -d -p 8080:80 vulnerables/web-dvwa

# Active Directory range (pick one)
#   GOAD:  github.com/Orange-Cyberdefense/GOAD
#   Ludus: ludus.cloud

# Emulation frameworks
git clone https://github.com/redcanaryco/atomic-red-team
git clone https://github.com/mitre/caldera

# Detection side, so you can measure
#   Elastic or Wazuh + Sysmon on the Windows hosts
#   Sigma rules: github.com/SigmaHQ/sigma
```

**Build the detection side too.** Without it you have a red team project. With it you have a purple team project, which is more useful and far more employable.

---

## 4. Module 1: Attack path reasoning (8 hours)

### The problem

BloodHound tells you a path exists. It does not tell you which of 400 paths matters, why, or what to do about it. That gap is where the work is.

```python
# Collect with SharpHound / BloodHound CE into Neo4j, then query
from neo4j import GraphDatabase

QUERY = """
MATCH p = shortestPath(
  (u:User {owned: true})-[*1..6]->(g:Group {name: 'DOMAIN ADMINS@LAB.LOCAL'})
)
RETURN p LIMIT 50
"""
```

### Where the model helps

Feed the paths, with node and edge metadata, and ask for ranking and explanation.

```python
prompt = f"""You are a red team lead reviewing Active Directory attack paths.

PATHS (from BloodHound, JSON):
{json.dumps(paths[:20], indent=2)}

ASSET CONTEXT:
{json.dumps(asset_context, indent=2)}

For each path, give:
1. A one-line plain-language description of the chain
2. Difficulty: trivial / moderate / hard, with the reason
3. Detection likelihood: would normal logging catch this
4. The single edge that, if removed, breaks the path
5. Priority rank with justification

Use only the data above. Do not invent accounts, groups or permissions.
Reference MITRE ATT&CK technique IDs where applicable."""
```

**Point 4 is the one that matters** and is the hardest to do by hand across hundreds of paths. The defensive recommendation that comes out of it is worth more to the client than the path itself.

**Lab 6.1:** run this on your GOAD range. Then verify every claim by hand. **Report the hallucination rate: how often did it invent a group membership or permission that was not in the data?** Then add a validation guard from Phase 15 that checks every named entity against the graph, and re-measure.

---

## 5. Module 2: Emulation planning (6 hours)

Turn a threat profile into a test plan.

```python
prompt = f"""Build an adversary emulation plan.

THREAT PROFILE:
{threat_actor_description}      # from a public threat intel report

TARGET ENVIRONMENT:
{environment_description}       # your lab: OS versions, services, AD structure

AVAILABLE TEST CATALOGUE:
{atomic_red_team_index}         # the Atomic Red Team technique index

Produce an ATT&CK-mapped emulation plan:
| Phase | Technique ID | Technique name | Atomic test ID | Expected telemetry | Detection to validate |

Only use technique IDs and Atomic test IDs present in the catalogue above.
Order by the kill chain. Note prerequisites between steps."""
```

**Why this works:** the model is doing structured retrieval and mapping over catalogues that already exist. It is not inventing capability. The Atomic test IDs are real, published, and safe to run in a lab.

**Lab 6.2:** generate a plan from a public threat report. **Validate every technique ID against the ATT&CK dataset and every Atomic ID against the repository.** Count the invalid ones. Then run the valid tests in your lab with Caldera or the Atomic runner.

---

## 6. Module 3: Purple team detection gap analysis (8 hours)

**This is the most valuable module and the one almost nobody builds.**

```
Run emulation plan -> collect telemetry -> for each technique:
    did a detection fire?        yes / no
    did it log but not alert?    partial
    did it produce no telemetry? blind spot
```

```python
def analyse_coverage(technique_id, execution_time, siem):
    window = (execution_time - 60, execution_time + 300)
    alerts = siem.query_alerts(window)
    events = siem.query_raw(window)

    return {
        "technique": technique_id,
        "alerted": len(alerts) > 0,
        "alert_names": [a["rule"] for a in alerts],
        "telemetry_present": len(events) > 0,
        "event_ids_seen": sorted({e.get("event_id") for e in events}),
        "verdict": ("DETECTED" if alerts else
                    "LOGGED_NOT_ALERTED" if events else "BLIND"),
    }
```

Then the model writes the analysis:

```python
prompt = f"""COVERAGE RESULTS:
{json.dumps(coverage, indent=2)}

AVAILABLE SIGMA RULES NOT CURRENTLY DEPLOYED:
{candidate_rules}

For each technique with verdict LOGGED_NOT_ALERTED or BLIND:
1. Why was it missed: missing log source, missing rule, or rule too narrow
2. The specific fix, naming the log source or the Sigma rule from the list above
3. Estimated false positive impact of deploying that fix
4. Priority

Use only the rules listed above. Do not write new detection logic."""
```

**The output is an ATT&CK heat map with a remediation plan attached.** That is a deliverable a client pays for and a SOC manager acts on, and it is the strongest artifact in this project.

**State its limits on the same page, every time.** A green cell means one Atomic test, executed one way, in a lab, was detected on that day. It does not mean the technique is covered. A real adversary varies the implementation, and the lab has no production noise, no scale and no evasion.

**So write the denominator and the coverage state explicitly:**

| State | Meaning |
|---|---|
| DETECTED | Alerted on this specific test variant |
| LOGGED_NOT_ALERTED | Telemetry exists, no rule fired |
| BLIND | No telemetry at all |
| NOT_TESTED | **Say this out loud.** Most of the matrix will be this, and a heat map that hides it is misleading |

A heat map claiming coverage without the tested-variant count and the not-tested cells is marketing, and anyone senior will say so.

**Lab 6.3:** run 20 Atomic tests, measure coverage, generate the gap analysis, deploy three of the recommended rules, re-run. **Measure the coverage change.** Before and after is the whole story.

---

## 7. Module 4: Report generation (6 hours)

The biggest time sink in any engagement, and the clearest win.

```
finding data (structured) + evidence (screenshots, requests) + house template
        |
  [ RAG over your previous reports for house style and standard language ]
        |
  [ LLM with constrained output ]
        |
  [ validation: every CVE, CVSS, host and port checked against source ]
        |
  [ human review ]
        |
      draft
```

**Validation rules, all mandatory:**
- Every CVE in the output appears in the input
- Every CVSS score matches the source exactly, recomputed from the vector
- Every hostname, IP and port appears in the evidence
- Every remediation claim cites a retrieved source
- No severity rating invented, only the one in the finding data

**Lab 6.4:** generate 30 findings from real lab scan data. **Check every identifier.** Report the error rate before and after the validation guard. This is the same measurement discipline as Project 5 and it is what separates a usable tool from a liability.

**Multimodal note:** VAPT evidence is screenshots. A vision-capable model can read a screenshot of a response and extract the relevant detail, which saves transcription time. **It also misreads text in images more often than people expect, so every extracted value needs checking against the raw request and response.**

---

## 8. What to measure overall

Three numbers, across the whole project:

| Metric | How |
|---|---|
| **Hallucination rate** | Entities, identifiers and claims invented per 100 outputs, before and after guards |
| **Time saved** | Your own time, on a real task, with and without the tool. Measure it honestly |
| **Coverage change** | ATT&CK techniques detected, before and after the gap analysis |

**The time-saved number is the one people ask about and almost nobody measures.** Do the stopwatch version: write 10 findings by hand, generate and review 10 with the tool, compare total minutes including review. **Review time counts.** A tool that drafts in 30 seconds and takes 15 minutes to verify has not saved you anything.

---

## 9. Deliverables

```
projects/redteam-ai/
├── README.md + SCOPE.md        lab inventory and authorisation statement
├── lab/                        build scripts for the range
├── pathfinder/                 BloodHound ingestion, ranking, entity validation
├── emulation/                  plan generator, ID validators, Caldera runner
├── purple/                     coverage analyser, gap report, ATT&CK heat map
├── reporting/                  generator, house templates, validators
├── eval/                       hallucination measurement, time-saved study
└── WRITEUP.md
```

### The writeup

```markdown
# AI in offensive security: what works, measured

## Scope and authorisation
## What I built: four modules
## Module results
  - Path reasoning: hallucination rate before/after validation
  - Emulation planning: invalid technique and test IDs per plan
  - Purple team: coverage before/after, heat map
  - Reporting: identifier error rate, time saved including review
## What did not work
  **The most useful section.** Where the model was confidently wrong, where
  validation caught it, where a simple script would have been better.
## Honest conclusion on autonomous pentest agents
```

**That "what did not work" section is why anyone would read this.** Everybody publishes the wins.

---

## 10. Traps

1. **Scope creep outside the lab.** Written authorisation or your own hardware. No exceptions, ever.
2. **Trusting an unvalidated entity.** The model will invent a group membership or a CVE. Validate every named thing against source data.
3. **Not building the detection side.** Without it you cannot measure coverage and you have lost the most valuable module.
4. **Measuring generation time instead of total time.** Review time counts, and it is usually most of it.
5. **Claiming autonomy you do not have.** Section 2 is the honest position. Say it in the writeup and you will be more credible than the vendors.
6. **Skipping the heat map.** It is the artifact a client understands at a glance and the one that gets the follow-on work.
