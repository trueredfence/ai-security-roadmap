# Interview Preparation
### How to turn what you built into answers, whoever you are

This is the method. `interview-question-bank.md` is the content. Use this file to work out what to prepare; use that one to practise.

---

## 1. The principle

**Interview preparation is a by-product of having built things, not a separate activity.**

Candidates who memorise answers get caught on the second follow-up, because the follow-up is always a detail you only know from having done the work. Candidates who built something get asked the same question and reach for a number.

> "How do you choose a model size?"
>
> **Memorised:** "You balance quality against cost and latency."
> **Built:** "Here is the curve I measured on my own task. Quality plateaus at 3B. 7B costs 2.2x the latency for two points of F1 that sit inside the confidence interval."

Same question. The second answer cannot be faked, and the interviewer knows it.

**So: do the 15% interview share from the start.** After each phase, answer its Interview angle questions out loud and attach each answer to something you built or measured. Do not save it for the end.

---

## 2. Work out which role you are actually interviewing for

The same technical knowledge gets assessed completely differently depending on the level. Read the job description and decide which of these it is, because preparing for the wrong one is the most common waste of effort.

| Role shape | What they are testing | Where to spend your preparation |
|---|---|---|
| **AI security engineer** | Can you find and fix it | Phases 09, 11, 15, and Project 3. Be ready to whiteboard an attack chain |
| **AI security architect** | Can you design it so the failure is contained | Trust boundaries, the dual-LLM pattern, least agency, model selection with evidence. The capstone architecture |
| **ML or AI engineer** | Can you build and ship it | Phases 05, 13, 16, 22, 24, 26, 27. Expect to be asked to debug a training run |
| **AI security manager** | Can you run a programme | Phases 10, 15, 21. Control matrix, governance frameworks, how you would staff it |
| **Director or head of** | Can you decide and defend | Phase 21 and the leadership section of the question bank. Build versus buy, TCO, where the budget goes |

**A signal worth reading:** if the job description's responsibilities are mostly verbs about other people ("partner with", "unblock", "serve as a sounding board"), it is a senior individual contributor or leadership role and the behavioural questions will decide it. If they are verbs about systems ("build", "deploy", "assess"), it is a hands-on role.

---

## 3. Build an evidence map

Take the job description. Make one row per requirement. Fill in what you have.

| Requirement from the JD | Your evidence | The number you can quote |
|---|---|---|
| | | |

Three rules for filling it in:

**Rule 1: every row needs a number.** "I built a triage model" is a claim. "I built a triage model, 0.86 F1 with a 95% interval of 0.83 to 0.89 on a 400-example golden set, against a 0.74 few-shot baseline" is evidence. The roadmap's capstone has a numbers table for exactly this reason.

**Rule 2: a row you cannot fill is a row to prepare an honest answer for**, not a row to invent something for. See section 5.

**Rule 3: find the one row nobody else will have.** Most candidates for an AI security role have either security depth or AI depth. If you have an unusual combination, that is your strongest row and it should be the first thing you say, not the last.

---

## 4. Prepare the behavioural half properly

Senior roles are lost here more often than on the technical questions, and most technical candidates under-prepare it badly.

Write one story for each of these, in STAR form, under two minutes spoken:

| Theme | What they are actually testing |
|---|---|
| A problem with no playbook | Judgement without precedent |
| A high-stakes situation you stayed calm in | Composure |
| A time you unblocked someone else | Whether you lift the people around you |
| Working across a boundary with no authority | Influence |
| Something you shipped that stuck | Whether you finish |
| Something you built that failed | Honesty, and whether you learn |
| A time you changed your mind | Whether you can be argued with |

**Two rules for every one of them:**

1. **"I" for your action, "we" for the outcome.** A story told entirely in "we" gets discounted. Told entirely in "I" it gets distrusted.
2. **End with a number, or with a change that outlasted you.** "The process is still running two years later" is a different ending from "it went well".

**The failure story is the one to spend most time on.** Have a real one with a real number. The candidate who says "the model lost to a keyword baseline and we shipped the keyword rule" is instantly more credible than the one with four successes and no failures.

---

## 5. Handling the gap, whatever your gap is

Everyone has one. The JD asks for five years of something you have two years of, or a cloud platform you have not used, or a scale you have not operated at.

**The method, in order:**

1. **Never inflate it.** Background checks and follow-up questions both catch it, and being caught costs you the role and the reference.
2. **State the real position in one sentence, then move to substance immediately.** *"Two years in a dedicated capacity, so just under what you have asked for. What I can walk you through is the actual assessments."* Then do that.
3. **Beat the gap with evidence.** Two years with three measured projects beats four years of vague exposure, and any competent technical interviewer knows it.
4. **For a tool or platform you have not used, name the equivalent controls you would look for.** *"I have not operated that platform. The controls I would look for are private endpoints, workload identity instead of keys, content filtering and diagnostic logging to a separate account. I would need a short ramp, not a long one."* That answer is respected. Bluffing it is not.
5. **Where your title does not match your scope**, which is extremely common, put the official title on the CV and describe the scope in the bullets underneath. Verification checks the title. Nobody blinks at scope in bullets. A mismatch discovered at offer stage is a bad conversation and an avoidable one.

---

## 6. Questions to ask them

Ask three or four. Choose ones whose answers actually change whether you want the job.

1. "Is this role assessing AI systems other teams build, or building AI capability for the security function?" Many job descriptions read like both and the day job is only one.
2. "What is in production today, and what is still at prototype stage?" **This is the most informative question on the list.** A team with nothing in production after a year has an organisational problem a new hire will not fix.
3. "Can you answer 'which models are running where' today?" Tells you whether there is an inventory, which tells you the maturity level.
4. "Where does this team's remit end and the existing security engineering team's begin? Where does that get contested?"
5. "What does a wrong answer from one of these systems cost, and has that happened yet?"

---

## 7. A preparation cycle that works

**After each phase:**
- Answer its Interview angle questions out loud. Recorded, if you can stand it
- Add one line to your evidence map with a number from that phase
- Note anything you could not explain clearly; that is a gap in understanding, not in phrasing

**Before an interview:**
- Re-read the evidence map and the job description side by side
- Rehearse the seven behavioural stories, timed
- Prepare the gap answers from section 5
- Pick your questions from section 6

**After an interview:**
- Write down every question you could not answer well. That list is your next study plan, and it is more accurate than any curriculum, including this one.

---

## 8. What they are really deciding

Underneath every technical question is one assessment: **can this person be trusted with a decision when nobody is checking?**

Three things signal yes:

- **You volunteer limitations before being asked.** "It will not out-reason a frontier model, the confidence scores are not calibrated, and it will degrade as the estate changes" is what a trustworthy engineer sounds like.
- **You can say "I do not know, here is how I would find out."** The candidates who bluff are the ones who will ship something broken and not tell anyone.
- **You distinguish what you measured from what you believe.** "I think" and "I measured" are different sentences, and senior people notice which one you use.
