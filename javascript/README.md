# TutorNote AI - JavaScript version

The same prototype as the Python version in the main folder, rebuilt in
**JavaScript (Node.js + Express)** with a plain HTML/JavaScript browser page.
It has the same features: AI drafting with Claude Sonnet 5.5, name removal,
automatic checks, tutor approval, and the parent and owner views.

```
browser (public/)  ──►  server.js  ──►  aiClient.js  ──►  Claude API
                              │
                              ├──►  guardrails.js  (automatic checks)
                              └──►  storage.js     (reports + audit log)
```

The browser never sees the API key. Only `server.js` talks to Claude, and it
re-checks every approval itself, so the rules cannot be skipped from the browser.

## Assessment criteria map (A1-A9)

| Criterion | Where in this JavaScript version |
|---|---|
| **A1** Stakeholder analysis | Tutor, Parent and Centre-owner views (`public/index.html`, `public/app.js`) |
| **A3** Prototyping strategy | Functional MVP with demo mode (`aiClient.js`) |
| **A5(b)** Risk control | `guardrails.js` checks; approval gate re-checked on the server (`server.js`); name removal (`aiClient.js`) |
| **A5(c)** Evaluation of risk controls | `tests/guardrails.test.js` (13 tests), `evaluate.js` (live AI cases) |
| **A7** Objection handling | Privacy panel, editable drafts, tutor-approval note in the parent portal |
| **A8** Review and feedback | Owner dashboard and audit log (`storage.js`, `/api/dashboard`) |
| **A9** Experimentation and prototyping | The whole app, its tests and this README |

A2, A4 and A6 are research and analysis criteria; they are answered in the design document.

## Run it

Install **Node.js 20.12 or later** from <https://nodejs.org> (the LTS version), then
open a terminal in this `javascript` folder:

```bash
npm install
npm start          # opens on http://localhost:3000
```

**API key:** the server reads `ANTHROPIC_API_KEY` from `javascript/.env`. If that
file doesn't exist, it uses the Python version's `.env` one folder up, so one key
file works for both versions. With no key, the app runs in **DEMO MODE**.

## Tests

| Command | What it does | Needs key? |
|---|---|---|
| `npm test` | 13 unit tests: safety checks, name removal, and the retry logic (using a stand-in AI) | No |
| `npm run evaluate` | Sends the 7 cases in `../tests/eval_cases.json` to the live model | Yes |

## Files

| File | Purpose |
|---|---|
| `server.js` | Express web server and API routes |
| `aiClient.js` | Generative AI layer: prompt, JSON schema (tool), name removal, demo mode |
| `guardrails.js` | Deterministic checks (block / warn) |
| `storage.js` | JSON-file storage and audit log |
| `public/` | Browser page: `index.html`, `app.js`, `style.css` |
| `tests/guardrails.test.js` | Unit tests (Node's built-in test runner) |
| `evaluate.js` | Live-AI experiment runner |
