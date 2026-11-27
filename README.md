# AI-Powered Rural Healthcare Assistance System

First-level healthcare assistance for rural and tier-3 users: symptom communication,
urgency guidance, and finding nearby care. The system **does not diagnose diseases
and does not prescribe medicines**.

## Repository layout

| Folder | What it is |
|---|---|
| `frontend/` | React app (Vite). Talks to the backend over HTTP only. |
| `backend/` | FastAPI app. Exposes the versioned REST API under `/api/v1`. |
| `ai-engine/` | Standalone Python package for triage logic. Independent of FastAPI. |
| `docs/` | Architecture notes, API contract, safety policy, evaluation results. |

## Prerequisites

- Node.js 20.19 or newer
- Python 3.10 or newer

## Run the backend

```bash
cd backend
python -m venv .venv
# macOS/Linux:  source .venv/bin/activate
# Windows:      .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

- Health check: http://localhost:8000/api/v1/health
- API docs: http://localhost:8000/docs

## Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## Run the tests

```bash
cd backend && python -m pytest app/tests -q
cd ai-engine && python -m pytest triage_engine/tests -q
cd ai-engine && python -m triage_engine.evaluation
cd frontend && npm test
```

The evaluation command prints a markdown report and exits non-zero if a safety
threshold fails. See `docs/evaluation.md` for the methodology and latest results.

## Deploy

The backend deploys to Render from `render.yaml`; the frontend deploys to Vercel
from `frontend/`. Full instructions, including CORS and database persistence, are
in `docs/deployment.md`.

## Environment files

Copy `.env.example` to `.env` inside `frontend/` and `backend/` when you need to
change a value. Defaults work without a `.env` file. Never commit `.env`.

## Development rules

- Built in small phases, UI first. Each stage is tested before the next begins.
- Frontend and backend stay independent; the frontend never imports backend code.
- No feature is added before its phase.

## Current status

- Symptom triage API implemented at `POST /api/v1/triage/symptoms`, backed by the
  standalone `ai-engine` rule-based provider and deterministic safety layer.
- Frontend "Check Your Symptoms" screen calls the triage API and shows urgency
  guidance, red flags, and safe next steps.
- `GET /api/v1/facilities/nearby` lists facilities from a local SQLite database,
  seeded with demo data on first start.
- Frontend "Nearby Healthcare" screen filters facilities by place, type, and
  emergency/24x7 availability, shows distance and contact details, can sort by
  the user's browser location (with a radius filter in the API), and links to
  directions in Maps.
- Nearby results include an interactive OpenStreetMap/Leaflet map with a marker
  for each facility. The map is lazy-loaded so the initial bundle stays small.
- `GET /api/v1/medicines/availability` searches medicine stock by name, place,
  and stock status; the "Medicine Availability" screen shows stock, price, and
  the supplying facility.
- Accounts: register/login/logout with DB-backed session tokens, profile editing,
  and triage history that is saved automatically for signed-in users.
- Pharmacist portal: users with the `pharmacist` role can manage their facility's
  medicine stock (`GET/POST/PATCH/DELETE /api/v1/pharmacist/stock`). In development,
  a demo pharmacist is seeded as `pharmacist@sevacare.demo` / `Pharmacist123`.
- Multi-language UI: English, Hindi, Kannada, Tamil, Telugu, and Marathi
  (stored in `localStorage`, switchable from the header and home page). Triage
  guidance, urgency labels, red flags, and disclaimers are localized by the
  `ai-engine`; unsupported codes fall back to English.
- Voice symptom input: browsers that support the Web Speech API can dictate
  symptoms in the selected language. Unsupported browsers fall back to typing.
- SMS and low-connectivity support: `POST /api/v1/sms/inbound` accepts a text
  message, runs the same triage engine, and replies with short guidance. A
  language prefix such as `hi:` switches the reply language. SMS goes through a
  mock provider (`backend/app/integrations/sms/`) until a real gateway is
  configured; the "SMS Support" screen demonstrates the flow in-app.
- Testing and research evaluation: 52 backend tests, 15 ai-engine tests, 17
  frontend tests (Vitest + React Testing Library), and a 44-case triage
  evaluation harness covering urgency, emergency escalation, red-flag recall,
  and language behavior. Results are in `docs/evaluation.md`.