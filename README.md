# TutorNote AI

AI-assisted progress reports and practice questions for a small tuition centre.
Prototype for **BELLS Module 8: Problem Solving for IT Professionals**, by Edward.

A tutor types rough lesson notes. Claude (Anthropic, model `claude-sonnet-5-5`)
drafts a parent progress report and practice questions on the student's weak
topics. Automatic checks flag problems, the tutor edits and approves, and only
then can the parent see the report. The centre owner sees a quality dashboard
and an audit log.

```
Tutor notes ──► name removed ──► Claude (draft) ──► automatic checks ──► tutor edits + approves ──► parent portal
                                                                    └──► audit log / owner dashboard
```

## Assessment criteria map (A1-A9)

Where each criterion from the BELLS handout is covered. The full written answers are in the
design document; this shows where the prototype puts them into practice.

| Criterion | In the design document | In the prototype (Python / JavaScript) |
|---|---|---|
| **A1** Stakeholder analysis | A1(a) Identification, A1(b) Requirement elicitation | One view per stakeholder: Tutor, Parent, Centre owner (`app.py` / `javascript/public/app.js`) |
| **A2** Engagement and empathy | A2(a) Engagement strategy, A2(b) Pain point discovery | - (research and planning) |
| **A3** Problem-solving and prototyping | Features, prototyping strategy, justification | Functional MVP with demo mode (`ai_client.py` / `javascript/aiClient.js`) |
| **A4** Big picture and root cause | Fishbone diagram, root causes, problem statements | - (analysis) |
| **A5** Risk analysis and management | A5(a) Identify and assess, A5(b) Control, A5(c) Evaluate | Checks: `guardrails.py` / `javascript/guardrails.js`; approval gate; name removal; tests and `evaluate.py` |
| **A6** Feasibility, viability, desirability | Feature scoring and selected features | Selected features F1-F3 are the ones built |
| **A7** Objection handling | A7(a) Objections, A7(b) LAER strategy | Privacy panel, editable drafts, "reviewed by your child's tutor" note |
| **A8** Review and feedback | Four feedback methods | Owner dashboard and audit log (`storage.py` / `javascript/storage.js`) |
| **A9** Experimentation and prototyping | A9(a) Functional prototype, A9(b) Documentation | The whole app; `tests/`, `evaluate.py`, `results/evidence/`, this README |

## Two versions

| Version | Folder | Run with |
|---|---|---|
| **Python** (Streamlit) | this folder | `streamlit run app.py` → http://localhost:8501 |
| **JavaScript** (Node.js + Express) | [`javascript/`](javascript/) | `npm install` then `npm start` → http://localhost:3000 |

Both versions have the same features and use the same model, prompt and safety checks.
See [`javascript/README.md`](javascript/README.md) for the JavaScript version.

## Run it (Python version)

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # then paste your API key into .env
streamlit run app.py              # opens http://localhost:8501
```

**API key:** create one at <https://console.anthropic.com>. API usage is billed
separately from a Claude.ai subscription, so the Console account needs a small
amount of credit. Never commit `.env`.

**Demo mode:** with no key, the app still runs. It uses stored sample AI output
(`data/demo_responses.json`), and every screen says **DEMO MODE**.

## Tests and experiments

| Command | What it does | Needs key? |
|---|---|---|
| `python -m pytest -q` | 12 unit tests of the safety checks and name removal | No |
| `python evaluate.py` | Sends 7 test cases (`tests/eval_cases.json`) to the live model and records PASS/FAIL in `results/eval_results.csv` | Yes |
| `python tools/capture_screenshots.py` | Captures every stage of the app into `results/evidence/` (start the app first; needs `pip install playwright && playwright install chromium`) | Optional |

## Files

| File | Purpose |
|---|---|
| `app.py` | Streamlit interface: Tutor, Parent and Centre-owner views |
| `ai_client.py` | Generative AI layer: prompt, JSON schema (tool), name removal, demo mode |
| `guardrails.py` | Deterministic checks: personal data, wrong student, tone, unverified scores, missing answers, off-target questions |
| `storage.py` | JSON-file storage for reports and the audit log |
| `data/students.json` | Three fictional students |
| `evaluate.py` | Experiment runner against the live model |
| `tests/` | Unit tests and evaluation cases |

## Limitations

This is a prototype. It has no logins (the view is chosen in the sidebar),
stores data in a JSON file, holds three fictional students, and does not email
parents. The AI's maths answers are not machine-checked; the tutor has to
confirm each one before approval. All student data is fictional.
