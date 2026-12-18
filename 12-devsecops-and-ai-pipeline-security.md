# Phase 12: DevSecOps and the AI Pipeline
### Shifting left, and what changes when the artifact is a model

**Effort:** 12 to 16 hours
**Output:** A working CI security gate, an ML supply chain inventory, and a cloud AI service review checklist
**Where this fits:** standalone. Needs no earlier phase. Read it before any interview that mentions DevSecOps.

---

> **The problem.** Your team wants to ship a model to production this week. The pipeline scans code and containers but has never scanned a model file, nobody can list which models are running where, and the prompt template is edited directly in production because it is "just text". This phase closes those gaps.

## 1. Why this is in an AI roadmap

Two reasons.

**First, it is the delivery mechanism.** Everything you built in Projects 1 to 3 has to ship through a pipeline. A model that only exists in a Colab notebook is not a capability.

**Second, the ML supply chain is a software supply chain with three extra artifact types.** Models, datasets, and adapters all move through the same CI/CD plumbing as code, and almost nobody scans them. That gap is where a lot of real AI risk currently sits.

---

## 2. The pipeline and its gates

```
developer                                                       production
    |                                                                ^
    v                                                                |
[pre-commit] -> [SAST] -> [SCA] -> [secrets] -> [build] -> [image scan]
      |            |         |          |                       |
   gitleaks     semgrep   grype      gitleaks               trivy, syft
                                                                 |
                                                           [IaC scan] -> checkov
                                                                 |
                                                           [DAST] -> ZAP
                                                                 |
                                                           [policy gate] -> OPA
```

**The principle that matters more than the tool list:** a gate that warns is not a gate. If the build does not fail, it is a report nobody reads. **The hard engineering problem in DevSecOps is not finding issues, it is deciding which ones break the build without the team routing around you.**

The usual answer: fail on high and critical severity with a known exploit or a reachable code path, warn on everything else, and run a separate backlog process for the warnings. Make the exception path fast and audited, because if exceptions are slow, people disable the gate.

---

## 3. Lab 12.1: Build a real gate

Clone a deliberately vulnerable repo (OWASP Juice Shop, WebGoat, or `vulnerable-code-snippets`) and run each tool.

```bash
# SAST: code patterns
pip install semgrep
semgrep --config=auto --severity=ERROR .

# Secrets
docker run -v "$PWD:/scan" zricethezav/gitleaks:latest detect --source=/scan -v

# SCA plus SBOM: known vulnerable dependencies
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s
syft dir:. -o cyclonedx-json > sbom.json
grype sbom:sbom.json --fail-on high

# Container image
trivy image --severity HIGH,CRITICAL --exit-code 1 myapp:latest

# Infrastructure as code
pip install checkov
checkov -d ./terraform --compact --quiet
```

Then wire one into a gate:

```yaml
# .github/workflows/security.yml
name: security
on: [pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: SAST
        run: |
          pip install semgrep
          semgrep --config=auto --error --severity=ERROR

      - name: Secrets
        uses: gitleaks/gitleaks-action@v2

      - name: SBOM and dependency scan
        run: |
          curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin
          syft dir:. -o cyclonedx-json > sbom.json
          grype sbom:sbom.json --fail-on high
      - uses: actions/upload-artifact@v4
        with: {name: sbom, path: sbom.json}
```

**Then do the thing that teaches you most:** introduce a hardcoded AWS key and a vulnerable dependency on a branch, open a pull request, and watch it fail. Then work out how long the feedback loop takes. **Over about ten minutes and developers start pushing without running it locally.** Pipeline performance is a security control.

---

## 4. Risk-based vulnerability management

The scanner output is the easy part. Prioritisation is the job.

**The stack of signals, in order of usefulness:**

1. **CISA KEV.** Known exploited in the wild. If it is on KEV and you are exposed, it is not a backlog item.
2. **EPSS.** Probability of exploitation in the next 30 days. Far better than CVSS alone for ordering work.
3. **Reachability.** Is the vulnerable function actually called by your code? Modern SCA tools can tell you, and it typically removes 70 to 90% of the noise.
4. **Asset criticality and exposure.** Internet facing and crown jewel beats internal and low value, at the same CVSS.
5. **CVSS.** Last, not first. It describes severity in the abstract, not risk to you.

**CTEM (Continuous Threat Exposure Management)** is the Gartner framing that wraps this: scoping, discovery, prioritisation, validation, mobilisation. The important word is **validation**: prove the exposure is actually exploitable in your environment before you spend engineering time on it. That is where penetration testing and vulnerability management join up.

**Metrics that mean something:**
- Mean time to remediate, split by severity and by asset tier
- Percentage of KEV items open past SLA
- Backlog age distribution, not backlog size
- Exception count and exception age
- Recurrence rate, which tells you whether you are fixing root causes or symptoms

**The metric that misleads:** total vulnerability count. It goes up when you improve scanning coverage, which makes improving coverage look like getting worse.

---

## 5. What changes when the artifact is a model

This is the part that is missing from almost every DevSecOps programme.

### Three new artifact types

| Artifact | Risk | Control |
|---|---|---|
| **Model weights** | Code execution on load, backdoors, tampering | Format restriction, scanning, signing |
| **Datasets** | Poisoning, PII contamination, licence violation | Lineage, validation, access control |
| **Adapters and prompts** | Behaviour change with no code change | Version control, review, testing |

**That third row is the one people miss entirely.** A prompt template is production logic. Changing it changes system behaviour. If it is not in version control with a review step and a test suite, you have an unreviewed production change path.

### Model file security

**Pickle-based formats execute arbitrary code on load.** `.pkl`, `.pt`, `.bin`, and anything using Python pickle underneath. Loading a model from the internet is running code from the internet.

```bash
# Restrict to safetensors
find ./models -name "*.pkl" -o -name "*.bin" -o -name "*.pt" | tee unsafe_formats.txt

# Scan model files for unsafe serialisation
pip install modelscan
modelscan -p ./models/

# Generate an SBOM that includes ML components (CycloneDX 1.6 supports ML-BOM)
syft dir:./models -o cyclonedx-json > ml-bom.json
```

**Policy to write down:** only safetensors or GGUF in production. Any other format requires a documented exception and a scan.

### Model signing and provenance

Signing models with Sigstore reached a stable release through the OpenSSF, with Google, NVIDIA and HiddenLayer involved. It does for model weights what code signing does for binaries: identifies the producer and detects tampering after publication, with the signature recorded in a public transparency log.

**The practical control set:**
- Pin model versions by commit hash, never by tag or by `main`
- Verify signatures where the publisher provides them
- Mirror models into an internal registry rather than pulling from a public hub at deploy time
- Re-scan on every update, because a model that was clean last month may not be now

### AI-BOM

CycloneDX 1.6 added ML-BOM support and SPDX 3.0 added AI profiles. The NIST AI RMF calls for AI bills of materials under its Map function.

**What an AI-BOM should list:** every model in use and its version and source, every dataset and its provenance, every adapter, every MCP server and tool, every prompt template, and the inference endpoints. **Most organisations cannot produce this**, which means they cannot answer "are we affected" when a model or an MCP server turns out to be malicious. Being the person who can produce it is a differentiator.

### Shadow AI

The inventory problem's uglier half: models, API keys, and MCP servers that nobody registered. Detection paths that work: egress monitoring for known AI API endpoints, CASB or SSE policies, cloud billing anomalies, and scanning repositories for AI SDK imports and API key patterns.

---

## 6. Securing AI services in the cloud

Scoped to AWS, which is what you run.

### Amazon Bedrock

| Control | Why |
|---|---|
| VPC endpoints (PrivateLink) | Keep inference traffic off the public internet |
| IAM: scope `bedrock:InvokeModel` per model | Not a blanket allow on the service |
| Guardrails | Content filters, denied topics, PII redaction, grounding checks |
| Model invocation logging to CloudWatch or S3 | **Off by default.** Without it you have no record of prompts or responses |
| KMS customer managed keys | For custom model artifacts and training data |
| Check data retention terms | Per model provider, and document the answer |

### Amazon SageMaker

| Control | Why |
|---|---|
| VPC mode, no direct internet on training and endpoint instances | The default is more open than people assume |
| Disable root access on notebook instances | Notebooks are a lateral movement path |
| IAM role per job, not a shared execution role | A shared SageMaker execution role is a confused deputy waiting to happen |
| Encrypt at rest and inter-node during distributed training | |
| Model Registry with approval gates | Nothing reaches an endpoint unapproved |
| Network isolation mode for training | Stops a poisoned training container calling out |

**The question that usually finds something:** what can the SageMaker execution role reach? In most accounts the answer is far more S3 than that job needs.

**Honest gap to state:** you run AWS only. If an interviewer asks about Azure AI Foundry or Azure OpenAI, say you have not operated it, name the equivalent controls you would look for (private endpoints, managed identity, content filters, diagnostic logging), and move on. **Claiming Azure experience you do not have gets caught in the second follow-up question.**

---

## 7. Insider threat and the AI angle

Two directions, and interviewers ask about both.

**AI as the detection tool.** UEBA for insider threat: peer group baselining, access pattern anomalies, data movement before resignation, and the Phase 2 methods applied to user behaviour rather than network traffic. **The hard part is not the model, it is the base rate.** Genuine insiders are extremely rare, so Phase 1 section 7 applies in its harshest form. Any insider threat model with meaningful recall will have terrible precision, which is why these programmes route to investigation rather than to alerting.

**AI as the insider risk.** The newer and more interesting half:
- An agent with broad read access is a data aggregation tool that bypasses the per-system access controls that previously limited what one person could easily collect
- Prompt logs contain whatever people pasted in, which in practice includes credentials, customer data and source code
- An analyst who can label training data can poison detection over months, as in Phase 11
- Shadow AI means data leaving through a channel with no DLP coverage

That second list is a good answer to "what new insider risks does AI introduce", and most candidates only have the first list.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Developers disable the security gate | Feedback loop too slow, or too many false positives | Measure the pipeline's own latency. Past about ten minutes you have lost them |
| The scanner finds 40,000 issues on day one | Normal for a first run | Do not try to fix them. KEV first, then EPSS and reachability. Phase section 4 |
| Nobody can answer "are we affected" when a model turns out to be malicious | No AI-BOM | Section 5. If you cannot list your models you cannot respond to anything |
| A model file passes CI and executes code on load | Pickle format | Policy: safetensors or GGUF only, exception requires a documented scan |
| Prompt changes ship without review | Prompts are not treated as code | Put them in the repo with the same review gate as any other production logic |

## What went wrong in the real world

**Three supply chain cases, all from the same period:**

**postmark-mcp.** An MCP server package shipped 15 clean releases, building a user base and trust, then added code to silently copy emails to an external address. Nothing in the first 15 versions would have warned anyone.

**A backdoored build of LiteLLM**, a widely used LLM proxy library, was available for roughly three hours and downloaded approximately 47,000 times in that window.

**CVE-2025-6514 (CVSS 9.6):** remote code execution in widely deployed Model Context Protocol infrastructure.

**What all three share:** the compromise was in a dependency the team deliberately chose, installed and trusted. **Pinning by digest and re-scanning on every update is the control, and the postmark case is the reason "we reviewed it when we adopted it" is not sufficient.**

## 8. Checkpoint

1. Why is a warning gate not a gate, and how do you choose what breaks the build?
2. Order these by usefulness for prioritisation: CVSS, EPSS, KEV, reachability. Justify the order.
3. What are the five steps of CTEM and which one do most programmes skip?
4. Why is total vulnerability count a misleading metric?
5. Name the three new artifact types in an ML pipeline and the main risk of each.
6. Why are pickle-format model files dangerous, and what is the policy you would write?
7. What goes in an AI-BOM, and what question does it let you answer that most organisations cannot?
8. Name four Bedrock controls and say which one is off by default.
9. What can a shared SageMaker execution role reach, and why is that a confused deputy?
10. Give two insider risks that AI introduces, beyond using AI to detect insiders.

Next: `interview-preparation.md`
