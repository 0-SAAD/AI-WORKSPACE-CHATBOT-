# AI Workspace

A self-contained, ChatGPT/Claude/Gemini-style AI chat interface — built with **FastAPI + Groq** on the backend and **plain HTML/CSS/JavaScript** on the frontend, with no frontend framework.

> Full architecture, API contracts, and design decisions: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — the living document this project was built from, phase by phase.
> Full QA audit (security, performance, accessibility, testing evidence): [`docs/QA_AUDIT.md`](docs/QA_AUDIT.md). Verification scripts: [`tests/`](tests/README.md).

---

## Features

- **Chat** with streaming-ready, markdown-rendered responses (code highlighting, tables, lists)
- **Multiple chat sessions** — create, switch, pin, rename, delete, all persisted locally
- **Model selector** — pick between real, currently-active Groq models
- **System prompts** — built-in presets plus your own, editable and switchable per chat
- **Prompt templates** — seven ready-made starting points, click to populate the composer
- **Search** conversations by title or message content, with match highlighting
- **Regenerate**, **edit & resend**, **retry on failure**, and **cancel an in-flight request**
- **Export** any conversation as Markdown or plain text
- **Copy** a response as Markdown or as plain text
- **Dark / light theme**, remembered across sessions
- **Live character + estimated token counter**, response time shown per reply
- **Fully responsive** — icon-rail sidebar on tablet, off-canvas drawer on mobile
- Graceful error handling throughout — a failed request never crashes the UI

## Technology stack

| Layer | Choice |
|---|---|
| Backend | FastAPI + Uvicorn, Pydantic / pydantic-settings, httpx |
| AI | [Groq](https://groq.com) chat completions API |
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES6 modules) — no framework |
| Markdown | marked.js, sanitized with DOMPurify, highlighted with highlight.js |
| Icons / fonts | Font Awesome, Google Fonts (Space Grotesk, Inter, JetBrains Mono) |
| Storage | Browser LocalStorage (conversations, settings) — no database |

## Architecture

```
User (browser) → frontend/js/api.js → FastAPI (backend/) → Groq API
                       ↑                                       │
                       └───────────── JSON response ───────────┘
```

The frontend never talks to Groq directly — the API key lives only in `backend/.env`. Full request/response contracts and every design decision are documented in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Folder structure

```
AI-Workspace/
├── backend/            FastAPI application (see below)
├── frontend/            Static HTML/CSS/JS application (see below)
├── docs/
│   ├── ARCHITECTURE.md  Living architecture & design-decision document
│   └── QA_AUDIT.md      Security, performance, accessibility & test audit
├── reports/
│   └── Prompt_Engineering_Report.md   Assignment 4 deliverable
├── tests/                Verification scripts backing the QA audit's claims
├── docker-compose.yml
├── .gitignore
├── LICENSE
├── CHANGELOG.md
└── README.md             This file
```

<details>
<summary>Full backend/ and frontend/ tree</summary>

```
backend/
├── main.py                 FastAPI app, middleware, exception handlers
├── config.py                Settings + the Groq model registry
├── requirements.txt
├── .env.example
├── routes/                  chat.py · models.py · templates.py
├── services/                 groq_service.py · conversation_service.py · template_service.py
├── models/                    request_models.py · response_models.py
└── utils/                     validators.py · helpers.py · logger.py

frontend/
├── index.html
├── css/                      themes.css · style.css · animations.css · responsive.css
├── js/                        state.js · api.js · ui.js · chat.js · history.js ·
│                               templates.js · settings.js · markdown.js · theme.js · utils.js · app.js
└── assets/
```
</details>

## Running from VS Code's terminal

Open the `AI-Workspace` folder in VS Code, then open two terminals (Terminal → New Terminal, then the `+` icon for a second one):

**Terminal 1 — backend:**
```bash
cd backend
python -m venv venv
# macOS/Linux:
source venv/bin/activate
# Windows (PowerShell):
venv\Scripts\Activate.ps1

pip install -r requirements.txt
cp .env.example .env        # Windows: copy .env.example .env
# open .env and set your real GROQ_API_KEY
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

**Terminal 2 — frontend:**
```bash
cd frontend
python -m http.server 5500
```

Then open **http://localhost:5500** in a browser. Leave both terminals running while you use the app — closing either one stops that half of the stack. (The VS Code "Live Server" extension is a one-click alternative to the second terminal, if installed.)

## Installation & setup (full detail)

### Requirements

- Python 3.10+
- A [Groq API key](https://console.groq.com/keys) (free tier available)
- Any static file server for the frontend (a code editor's "Live Server" extension, or Python's built-in server — see below)

### 1. Clone / unzip the project

```
cd AI-Workspace
```

### 2. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env            # then edit .env and set GROQ_API_KEY

uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Visit **http://localhost:8000/docs** to confirm it's running — you should see the interactive API docs.

### 3. Environment variables

All configured in `backend/.env` (see `backend/.env.example` for the full, commented list):

| Variable | Purpose | Default |
|---|---|---|
| `GROQ_API_KEY` | Your Groq API key — **required** for `/chat` to work | *(empty)* |
| `GROQ_API_BASE` | Groq's OpenAI-compatible base URL | `https://api.groq.com/openai/v1` |
| `GROQ_TIMEOUT_SECONDS` | Per-request timeout | `30` |
| `GROQ_MAX_RETRIES` | Retries on transient Groq failures | `2` |
| `HOST` / `PORT` | Where Uvicorn listens | `0.0.0.0` / `8000` |
| `DEBUG` | Verbose logging | `False` |
| `CORS_ORIGINS` | Comma-separated frontend origins allowed to call the API | `localhost:5500`, `localhost:3000` |
| `MAX_PROMPT_LENGTH` | Hard ceiling on prompt length (characters) | `8000` |

### 4. Frontend

The frontend is static — any local server works. From the `frontend/` folder:

```bash
python -m http.server 5500
```

...or use VS Code's **Live Server** extension. Then open **http://localhost:5500**.

> If your backend runs somewhere other than `http://localhost:8000`, set `window.AI_WORKSPACE_API_BASE` before `app.js` loads (add a small inline `<script>` in `index.html`, above the `js/app.js` script tag).

### 5. Optional: Docker

A `docker-compose.yml` at the project root runs both services together:

```bash
cd backend && cp .env.example .env   # then add your real GROQ_API_KEY
cd ..
docker compose up --build
```

Backend on `http://localhost:8000`, frontend on `http://localhost:5500` (served by nginx).

> **Honesty note:** this Compose setup was written to standard, well-established patterns (a slim Python image for the backend, `nginx:alpine` serving the frontend read-only) and the YAML was validated for correctness, but Docker itself isn't available in the sandbox this project was built in, so the actual `docker compose up` was not run end-to-end. Worth a real test run before relying on it for submission or deployment.

### 6. Verify it's working

Open the app, pick a model, and send a message. If you see a clear error toast instead of a reply, check:

- Is the backend running and reachable at the URL `api.js` is configured for? (`/health` should return `groq_configured: true`)
- Is `GROQ_API_KEY` actually set in `backend/.env`, and did you restart Uvicorn after editing it?
- Open the browser console — every failure is logged with the backend's error code.

## API overview

Full request/response JSON for every endpoint is in [`docs/ARCHITECTURE.md` §7](docs/ARCHITECTURE.md#7-api-design). Summary:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/chat` | Send a prompt, get a completion |
| `GET` | `/models` | List available models |
| `GET` | `/templates` | List built-in prompt templates |
| `DELETE` | `/session/{id}` | Clear a session's transient server-side cache |
| `GET` | `/health` | Liveness + whether a Groq key is configured |

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Toast: "Could not reach the AI Workspace backend" | Backend isn't running, or it's on a different port than `api.js` expects |
| Toast: "The server has no Groq API key configured" | `GROQ_API_KEY` missing from `backend/.env`, or Uvicorn wasn't restarted after adding it |
| Toast: "Groq rejected the API key" | The key in `.env` is invalid or revoked |
| Messages render as plain escaped text, no formatting/highlighting | A CDN library (marked.js / DOMPurify / highlight.js) failed to load — check your internet connection; the app fails safe rather than showing unsanitized HTML |
| CORS error in the browser console | Add your frontend's origin to `CORS_ORIGINS` in `backend/.env` |

## Quick-start guide

- **New chat:** sidebar "New chat" button, or `Ctrl/Cmd+N`
- **Change model:** click the model chip in the header
- **Change system prompt:** Settings → AI → pick or create one
- **Use a template:** sidebar "Prompt templates" → click a card (or create your own with "New")
- **Export a chat:** Settings → Conversations → Markdown or Plain text
- **Switch theme:** the toggle in the sidebar footer, or Settings → Appearance
- **Search conversations:** the sidebar search box, or `Ctrl/Cmd+K` to focus it
- **See usage stats:** Settings → Dashboard
- **Archive / restore a chat:** hover a conversation → archive icon; "Archived" link at the bottom of the sidebar to view and restore

## Demonstration script (5–10 minutes)

1. Launch the app, show the empty welcome state and suggestion cards
2. Start a new chat, send a message, point out the typing indicator and markdown rendering
3. Switch models via the header chip
4. Open Settings → AI, create a custom system prompt, apply it
5. Open the template picker, use a built-in template, then create a custom one
6. Create 2–3 sessions, use search to find one, pin one, archive one and restore it
7. Trigger an error path (e.g. stop the backend) to show graceful error handling + Retry
8. Regenerate a response, then edit & resend a message
9. Export the conversation as Markdown
10. Toggle dark/light mode
11. Show the Dashboard tab's live stats and the API status panel
12. Open `docs/ARCHITECTURE.md` and `docs/QA_AUDIT.md` briefly to show the documentation depth
13. Open `reports/Prompt_Engineering_Report.md` for the Assignment 4 deliverable

## Quality summary

Full audit with methodology: [`docs/QA_AUDIT.md`](docs/QA_AUDIT.md) — including an honest, item-by-item recheck against all 10 original build prompts (§11), listing exactly what was added in that final pass and what's still genuinely not implemented. Headline numbers: 8/8 required features, 6 bonus features (double the minimum), **55 automated UI/integration checks passing**, 7/7 real XSS payloads sanitized correctly, 0 known dependency vulnerabilities, 0 uncaught JavaScript errors across every test run.

## Future improvements

Ideas beyond this release, tracked in [`CHANGELOG.md`](CHANGELOG.md)'s Unreleased section and [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): file uploads, image generation, voice input, additional AI providers, and the known limitations honestly logged in [`docs/QA_AUDIT.md`](docs/QA_AUDIT.md) (modal focus-trapping, cross-browser verification beyond Chromium, incremental message rendering for very long conversations).

## License

[MIT](LICENSE)

## Changelog

See [`CHANGELOG.md`](CHANGELOG.md).

## Acknowledgements

Built with [FastAPI](https://fastapi.tiangolo.com/), [Groq](https://groq.com/), [marked.js](https://marked.js.org/), [highlight.js](https://highlightjs.org/), [DOMPurify](https://github.com/cure53/DOMPurify), and [Font Awesome](https://fontawesome.com/).
