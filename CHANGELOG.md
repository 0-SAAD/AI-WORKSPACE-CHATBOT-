# Changelog

All notable changes to AI Workspace are documented here. Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] — Initial release

Built in ten phases; each phase's own design decisions are logged in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) rather than repeated here.

### Added

**Core (Assignment 3 requirements)**
- FastAPI backend with `/chat`, `/models`, `/templates`, `/session/{id}`, and `/health` endpoints
- Groq integration with retries, timeouts, and precise error codes
- Vanilla HTML/CSS/JS frontend — no framework
- Chat interface with markdown rendering, syntax highlighting, and sanitized output
- System prompt manager (built-in presets + custom, user-created prompts)
- Model selector (4 real, currently-active Groq models)
- 7 built-in prompt templates, plus user-created custom templates
- Multiple chat sessions with search, pin, rename, archive/restore, and delete
- Full error handling with graceful, non-crashing failure states
- Fully responsive layout (desktop, tablet, mobile)

**Bonus features**
- Dark / light theme
- Export conversations as Markdown or plain text
- Live character + estimated token counter, per-message response time
- Regenerate, edit & resend, retry-on-failure, and cancel-in-flight-request
- Keyboard shortcuts (Ctrl/Cmd+N/K/E/,)
- Usage dashboard (conversation/message/token counts, average response time, top model)
- Live API status panel

**Documentation & quality**
- `docs/ARCHITECTURE.md` — living architecture and design-decision log
- `docs/QA_AUDIT.md` — security, performance, accessibility, and test-coverage audit
- `reports/Prompt_Engineering_Report.md` — Assignment 4 deliverable, 5 real experiments
- `tests/` — the actual Playwright/Node scripts used to verify the above (47 UI/integration checks, 7 XSS-sanitization payloads, a real `ruff` lint pass, and a `pip-audit` dependency scan — all passing)

### Known limitations

Carried over honestly from `docs/QA_AUDIT.md` rather than hidden:
- No full keyboard focus-trap inside open modals/drawer (Escape-to-close and correct initial focus are implemented)
- Verified in Chromium only in the development environment — Firefox/Safari were not tested there
- `renderConversation()` re-renders the full message list on state change rather than patching incrementally — fine at tested scale (60 messages), worth revisiting for very long conversations
- Custom template editing/duplication/categorization/import-export, an onboarding tour, explicit conversation sort controls, and search-by-model/template/date are all described in the original brief but not built — full list in `docs/QA_AUDIT.md` §11

### Fixed (final gap-closure pass)

- HTTP 403 from Groq now maps to a specific, actionable error instead of a generic one
- Added the composer's "Attach" button (UI-only placeholder, as specified)
- Added "export all conversations" alongside the existing single-conversation export
- Expanded built-in system prompt presets from 4 to 10
- Added conversation duplication, a sidebar last-message preview, and a running per-session token total

## [Unreleased]

Nothing currently planned beyond this release. Ideas for a future version, if this project continues past the assignment: file uploads, image generation, voice input, and additional AI providers — the layered backend architecture and decoupled frontend modules in `docs/ARCHITECTURE.md` §3–§4 were deliberately designed to make additions like these possible without a rewrite.
