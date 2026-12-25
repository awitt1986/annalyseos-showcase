# AnnalyseOS

**Continuity for community college students: pick up where you left off.**

> Created by **Annalyse Crane** · AI & Data Technology AAS (Cybersecurity minor), Mississippi Gulf Coast Community College, May 2027
>
> 🔒 **This is a showcase.** The source code is private. Reviewers, instructors and employers can request read-only access at **awitt@mgccc.edu**.

---

## The problem

Students who miss time because of illness, work or family usually aren't short on ability. They lose **context**: where they left off, what still counts, and who to ask. Most tools respond with a wall of red "missing" marks. AnnalyseOS responds with a plan.

I started designing AnnalyseOS in September 2026, before it was a class project, from my own experience catching up after time away.

## Design principles

1. **Continuity:** save a checkpoint, come back days later, and get a "welcome back" briefing.
2. **Recognition over punishment:** finished work is celebrated, even late work.
3. **Honesty:** grounded answers and an "I don't know" threshold. It never invents a policy or a certification.
4. **Privacy:** sensitive data is blocked before it reaches any model, and the model runs locally.

## What it does

| Feature | What the student gets |
|---|---|
| 👋 **Welcome back** | "What changed while I was away?" Shows what's still done first, then new, changed and needs-attention items, and says what it can't see |
| 🎯 **Smart Next-Action Engine** | Picks **one** next step and explains why. Blockers come first, an unknown due date never creates urgency, and finished work is never the next step |
| 🔁 **Continuum** | Catch-up coach that sorts work into *do now / ask instructor / closed, learn anyway* and builds a day-by-day plan |
| 🧭 **Waypoint** | Pathway guide from courses to skills, careers, certifications and transfer. Answers only from an approved list and says "I'm not aware of that one" otherwise |
| 📨 **Relay** | Turns rough notes into a respectful email to an instructor. The student always reviews and sends it |
| 🛡️ **Sentinel** | Defensive PowerShell command-line triage, explained by an analyst persona |
| ✅ **DocAudit** | Checks a notebook or Word file before submission: unrun cells, errors, blanks, wrong file |
| 🏆 **Wins** | Logs finished work and charts it by course |
| 🧑‍💼 **Supervisor** | Audit log of every request without storing message text, plus a weekly report |

### Adaptive Learning Engine, Instructor Load Guard and Supporter Role

- **Adaptive Learning Engine:** nine student-side rules plus an online risk model that learns each student's patterns. Replayed on my own semester (kept private), the heavy-week rule warned before 4 weeks, and 77% of my missed work fell in or right after those weeks. Anything with real consequences waits for a person's approval, and it never scores a student.
- **Instructor Load Guard:** teacher-side digests and grading packets, so supporting students doesn't add to an instructor's workload.
- **Supporter Role:** one engine with two settings: a teacher for students, or a caregiver for people living with memory loss.

### New: Nonprofit Staff Mode (December 2026)

The same continuity idea, pointed at small nonprofit teams that have more problems than people. Each part follows one rule I hold myself to when using AI at work:

| Rule | What the code does |
|---|---|
| **Leave them stronger** | Exports a reusable template kit staff keep using after the helper leaves |
| **Show your thinking** | Orders incoming requests (safety first, then real deadlines, then people affected) and writes a one-line "why" for each |
| **Measure value** | Tracks minutes saved per task, and won't claim savings with fewer than 3 samples |
| **Security eye** | Names, emails and phone numbers become placeholders like `[PERSON_1]` before anything reaches a model; nothing is sent until a named person approves |
| **Honest about AI** | Logs each AI mistake (made-up fact, wrong number, over-promise, wrong owner, privacy) and how it was caught |
| **Remember the mission** | Every reason names how many people a request affects |

**Interchangeable by design:** one engine with swappable organization profiles. It ships with a food bank profile and an MGCCC profile, and any new organization (for example a free clinic) loads from a small settings file without code changes. 18 new tests cover it, all passing in continuous integration.

## Architecture

```mermaid
flowchart TD
    M[Student message] --> G{Privacy Guard v2<br/>input rail}
    G -->|sensitive data or injection| W[Warning shown<br/>never reaches the model]
    G -->|ok| R[Smart Router<br/>picks a module + confidence]
    R --> K[Grounded retrieval<br/>or approved list]
    K --> L[Local LLM<br/>runs on the student's machine]
    L --> O{Output rail}
    O -->|leak| X[Reply withheld]
    O -->|ok| U[Student sees reply]
    U --> S[(Checkpoints, wins,<br/>event log)]
    M -.-> A[(Audit log<br/>no message text)]
```

The Welcome back screen and Next-Action Engine use an **append-only event log**, so every answer traces to a recorded fact.

## Measured results

| Check | Result |
|---|---|
| Privacy Guard v2, held-out test set (42 messages never used for tuning) | **F1 90%** (was 63%) · recall 86% (was 50%) · precision 95% (was 85%) |
| Smart Router, 5-fold cross-validation, 5 classes (chance = 20%) | **71.7%** |
| Waypoint grounding | Invented certification → "I'm not aware of that one"; real exam codes pass |
| Output rail | A reply containing a test card number is withheld and logged |
| Automated tests | **176 passing** in continuous integration, including regression tests for bugs I found and fixed, plus 18 for Nonprofit Staff Mode |

I report the held-out score, not the development-set score, because the development set was used to write the rules.

**Known gaps I'm working on:** paraphrased prompt injections still get past pattern rules, and the router needs more labeled examples. My next step is a model-based jailbreak detection rail.

## Governance: controls mapped to concepts

| Control | Governance concept |
|---|---|
| Local model | Data-flow and third-party risk |
| Input rail | Data minimization |
| Prompt-injection screen | Secure design |
| Output rail | Defense in depth |
| No tools that act (it can only write text) | Least privilege |
| A person sends every message | Human in the loop |
| Audit log without message text | Accountability and privacy |
| Router confidence shown | Explainability |

## Built from my coursework

Each part of AnnalyseOS comes from something I built in class: LangChain and Guardrails labs (MAIN, IST 2911), text classification and language models (IST 2563 Machine Learning), SQL tables (IST 1513), charts (IST 2734 Data Visualization), the landing page (CodePath WEB101), and my own security research projects.

## Tech

Python · LangChain · Ollama (Llama 3.2 3B) · NVIDIA NeMo Guardrails · scikit-learn · SQLite · Gradio · pytest · GitHub Actions

## AI use

I built AnnalyseOS with Claude (Anthropic) as a build partner. The vision, requirements, rules and testing direction are mine, and I take responsibility for the final code and how it's presented.

## Request access or a demo

Email **awitt@mgccc.edu** with your name and organization. I'm glad to give a live demo or read-only access to the code.

© 2026 Annalyse Crane. All rights reserved. See [LICENSE](LICENSE).
