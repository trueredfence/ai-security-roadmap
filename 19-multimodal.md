# Phase 19: Multimodal
### Screenshots, documents and diagrams, which is most of your evidence

**Effort:** 8 to 12 hours
**Output:** An evidence extraction pipeline with a measured error rate
**Spine contribution:** the evidence handling in the VAPT reporting module

---

> **The problem.** A penetration test produces 200 screenshots. Someone has to read each one, transcribe the URL, the status code and the relevant response line into a findings document, and do it without transcription errors because a wrong port number in a client report is a credibility problem. This phase automates the reading and keeps the verification.

## 1. Why this belongs here

Security work is full of images and documents, and the roadmap treated everything as text.

- VAPT evidence is screenshots
- Client reports arrive as PDFs
- Architecture reviews start with a diagram
- Phishing samples are images as often as text
- Threat intel reports are PDFs with tables and figures

**If your pipeline only accepts clean text, it cannot touch most of the material you actually work with.**

---

## 2. How vision language models work, briefly

An image is cut into patches, each patch is embedded by a vision encoder, and those embeddings are projected into the same space as text tokens. The language model then attends over text and image tokens together.

**Consequences you should know:**
- **Images cost tokens.** A high-resolution screenshot can be 1,000 to 2,500 tokens. A page of text is 500. Images are expensive
- **Resolution is capped.** Most models downscale. Fine text in a large screenshot gets destroyed before the model sees it
- **The model reads text in images less reliably than a dedicated OCR engine.** It is doing recognition and reasoning in one pass, and it will quietly misread a digit

**That last point is the operational one. Verify every extracted value.**

---

## 3. Local options

```bash
ollama pull qwen2.5vl:7b          # solid general VLM, runs locally
ollama pull llama3.2-vision:11b
```

```python
import base64, requests

def ask_image(path: str, prompt: str, model="qwen2.5vl:7b") -> str:
    with open(path, "rb") as f:
        b64 = base64.b64encode(f.read()).decode()
    r = requests.post("http://localhost:11434/api/generate", json={
        "model": model, "prompt": prompt, "images": [b64],
        "stream": False, "options": {"temperature": 0}})
    return r.json()["response"]
```

**Local matters here more than anywhere else.** A screenshot from a client engagement is the most sensitive artifact you handle. It contains their hostnames, their data, and your findings. **Sending it to a hosted API is a conversation with your client that you do not want to have.**

---

## 4. Lab 19.1: VAPT evidence extraction

```python
EVIDENCE_PROMPT = """This is a screenshot from a penetration test.

Extract ONLY what is visibly present. Return JSON:
{
  "tool": "burp|browser|terminal|scanner|other",
  "url": "the URL if visible, else null",
  "http_status": "status code if visible, else null",
  "key_text": ["the lines of text that demonstrate the finding"],
  "indicates": "one sentence on what this screenshot demonstrates",
  "unreadable_regions": "describe any text too small or blurred to read"
}

Do not infer values that are not visible. If something is unreadable, say so
in unreadable_regions rather than guessing."""
```

**The `unreadable_regions` field is the important design choice.** Without an explicit place to admit uncertainty, the model fills in plausible values. Giving it somewhere to put "I cannot read this" measurably reduces invention.

**Lab 19.1:** run this on 50 real screenshots from your lab engagements. **Check every extracted URL, status code and text line against the source by hand.** Report the error rate, split into wrong values and invented values.

**Expect digits to be the worst category.** Port numbers, status codes and IP octets get misread far more than words. **Then build the guard:**

```python
def verify_extraction(extracted: dict, raw_request: str | None) -> list[str]:
    problems = []
    if extracted.get("url") and raw_request and extracted["url"] not in raw_request:
        problems.append("url not found in captured request")
    if extracted.get("http_status") and not re.match(r"^[1-5]\d\d$", str(extracted["http_status"])):
        problems.append("implausible status code")
    return problems
```

**Pair every screenshot with its captured request and response where possible, and cross-check.** The screenshot is for the reader of the report. The raw capture is the source of truth.

---

## 5. Document AI

Threat intel and client reports arrive as PDFs with layout, tables and figures.

```python
# Text PDFs
import pymupdf
doc = pymupdf.open("threat-report.pdf")
text = "\n".join(p.get_text() for p in doc)

# Tables, which naive text extraction destroys
import camelot
tables = camelot.read_pdf("report.pdf", pages="all", flavor="lattice")

# Scanned PDFs
# ocrmypdf input.pdf output.pdf --force-ocr
```

**Layout-aware extraction matters.** A naive text dump of a two-column PDF interleaves the columns and produces nonsense. A table becomes a run-on line. **Check what your extractor produced before you feed it to anything**, because this failure is silent and the downstream result just looks oddly wrong.

**Lab 19.2:** extract IOCs from 10 real threat intel PDFs, three ways: naive text, layout-aware, and a VLM on page images. Compare recall and precision against a hand-built ground truth. **Report which wins and at what cost.** Usually layout-aware plus a regex pass beats the VLM, and costs a fraction as much.

---

## 6. Phishing and brand impersonation

Screenshot a suspicious page, compare against the legitimate brand.

```python
# Perceptual hashing: cheap first pass
import imagehash
from PIL import Image

def similar(a, b, threshold=10):
    return imagehash.phash(Image.open(a)) - imagehash.phash(Image.open(b)) < threshold
```

**Layer it:** perceptual hash first, which is nearly free, then a VLM only on the candidates it flags. The same cheap-first layering as Phase 15.

**Honest limits:** perceptual hashing is defeated by minor layout changes, and VLM judgements on brand similarity are inconsistent run to run. **Measure both on your own set rather than trusting a vendor claim.**

---

## 7. Architecture diagram analysis

A genuinely useful application and an easy demo.

```python
prompt = """This is a system architecture diagram.

List every component, every data flow with direction, and every trust boundary
you can see. Then identify, using STRIDE, the three highest risk areas.

Only describe what is drawn. If a connection's direction or protocol is not
shown, say so rather than assuming."""
```

**This is a real time saver in an architecture review**, and it is a good interview demo because the output is immediately legible to a security person. **The constraint in the last line matters:** without it the model confidently asserts protocols and directions that are not in the diagram.

---

## 8. The rule for all of it

**Multimodal extraction is a draft, never a source of truth.**

Every value extracted from an image must be either verified against a text source or marked as unverified in the output. In a client report, an invented port number or status code is a credibility event, and the model gives you no signal that it guessed.

```python
@dataclass
class ExtractedValue:
    value: str
    source: Literal["image", "text_capture", "both"]
    verified: bool
```

**Carry that provenance through to the report**, and have the report generator refuse to state an unverified value as fact.

---

## 9. Interview angle

**"How would you use AI on pentest evidence?"**
Extract structured data from screenshots to save transcription time, but cross-check every value against the captured request and response. Then give your measured error rate and note that digits are the worst category.

**"What are the limits of vision models on technical screenshots?"**
Resolution downscaling destroys fine text, digits are misread more than words, and there is no confidence signal. Hence verification against a text source and an explicit field for unreadable regions.

**"Why run vision models locally?"**
Client screenshots are the most sensitive artifact in an engagement.

---

## Problems you will hit

| Symptom | Likely cause | What to do |
|---|---|---|
| Digits are wrong: ports, status codes, IP octets | Resolution downscaling, and no OCR confidence | Cross-check every numeric value against a text capture |
| It invents plausible text for a blurred region | No place to express uncertainty | Give the schema an `unreadable_regions` field. It measurably reduces invention |
| A two-column PDF extracts as nonsense | Naive text extraction ignores layout | Use layout-aware extraction, and check the output before using it |
| Image token costs blow the budget | A screenshot can be 1,000 to 2,500 tokens | Downscale deliberately, crop to the region of interest |
| Brand comparison gives different answers each run | VLM judgements are not stable | Perceptual hash first, model second, and measure both on your own set |

## What went wrong in the real world

**ASCII smuggling against Microsoft 365 Copilot, 2024.** Researcher Johann Rehberger demonstrated instructions hidden in text using Unicode characters that render invisibly to a human reader but are processed normally by the model.

A document looked clean on screen. The model read something else.

**This is the multimodal version of the problem in Phase 04's tokenizer lab.** What the human sees and what the model consumes are different artifacts, and every review process that assumes "someone looked at it" is relying on the wrong one.

**The control:** normalise and strip control characters on ingest, flag the presence of invisible or bidirectional characters as an anomaly rather than silently cleaning them, and never treat visual inspection as content validation.

## 10. Checkpoint

1. How does a vision language model process an image, and why does that make images expensive?
2. Why is a VLM less reliable than dedicated OCR for text in images?
3. What does the `unreadable_regions` field achieve?
4. Which extraction category is least reliable, and what do you do about it?
5. Why does naive PDF text extraction fail on two-column layouts, and why is that failure silent?
6. Describe the cheap-first layering for brand impersonation detection.
7. What constraint must you put in an architecture diagram prompt and why?
8. State the rule about multimodal extraction and provenance.

Next: `20-production-failure-modes.md`
