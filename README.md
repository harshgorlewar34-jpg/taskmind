# TaskMate

TaskMate is a beginner-friendly full-stack task management application.

## Project layout

```text
Task Management/
├── backend/      # Express API and SQLite database
├── frontend/     # React + Vite + Tailwind UI
└── package.json  # Root scripts for running both apps
```

## Run the project

```bash
npm install
npm run install:all
npm run dev
```

- Frontend: http://localhost:5173
- Backend health check: http://localhost:5000/api/health

The SQLite database file is created automatically at `backend/data/taskmate.db` when the server starts.

## Local workspace mode

TaskMate opens directly to the dashboard and does not require login or registration. Frontend API requests do not send session tokens. The backend selects the earliest existing user as the local workspace identity so existing `user_id` relationships and AI/scheduler records remain intact. A new empty database creates a disabled workspace identity automatically. Existing authentication source files are retained but are no longer mounted or used by the application routes.

Task API:

Copy `backend/.env.example` to `backend/.env` and set a private `JWT_SECRET` before using the app outside local development.

Authentication endpoints:

- `POST /api/auth/register` — `{ name, email, password }`
- `POST /api/auth/login` — `{ email, password }`
- `POST /api/auth/logout` — requires `Authorization: Bearer <token>`
- `GET /api/auth/me` — requires a token

Task endpoints work without authentication and continue using the workspace identity for task ownership:

- `GET /api/tasks?priority=High&deadline=2026-12-31&status=To%20do&search=roadmap`
- `POST /api/tasks`
- `GET /api/tasks/:id`
- `PUT /api/tasks/:id`
- `PATCH /api/tasks/:id/status`
- `DELETE /api/tasks/:id`

Passwords are stored as bcrypt hashes. Logout increments the user session version, invalidating the current JWT and any other active tokens for that account.

## AI Productivity Assistant

The assistant uses Gemini from the backend only. Copy `backend/.env.example` to `backend/.env` and configure:

```env
AI_PROVIDER=gemini
GEMINI_API_KEY=your-private-key
GEMINI_MODEL=gemini-2.5-flash
```

Assistant endpoints require the existing bearer token:

- `GET /api/assistant/conversations`
- `POST /api/assistant/conversations`
- `GET /api/assistant/conversations/:id/messages`
- `POST /api/assistant/conversations/:id/messages`
- `DELETE /api/assistant/conversations/:id`

The assistant reads only the authenticated user's tasks. AI responses use structured JSON, are validated on the server, and suggested tasks are only saved after the user confirms them in the UI through the existing task API.

## Smart Scheduler

The scheduler combines a deterministic allocator with Gemini-generated explanation. The allocator is responsible for ordering, breaks, time bounds, overlap prevention, and unscheduled-task detection; Gemini does not control the saved time slots.

Scheduler endpoints require the existing bearer token:

- `GET /api/schedules?date=YYYY-MM-DD`
- `POST /api/schedules/generate` — `{ scheduleDate, availableStart, availableEnd, breakMinutes, preferences }`
- `GET /api/schedules/:id`
- `PATCH /api/schedules/:id/items/:itemId` — manual time/status edits

Tasks may include `estimated_minutes` between 5 and 1440. Tasks without an estimate use a 30-minute planning fallback.

## AI Task Breakdown and migration rollback

Task breakdown uses Gemini only to suggest subtasks. Suggestions are validated by the backend and are saved only after the authenticated user approves them. Approved subtasks remain in the existing `tasks` table and are linked with `parent_task_id`.

Migration `004_task_breakdown` adds `parent_task_id`, `subtask_order`, an ownership index, and two ownership triggers. With SQLite 3.44.2, the migration has a safe rollback when no subtasks exist: dependent triggers and indexes are removed, then the two columns are dropped while task rows, IDs, and other task relationships are preserved.

If subtasks exist, rollback is intentionally refused because removing `parent_task_id` would destroy their parent relationship. The database remains unchanged and the migration stays applied. Use `npm run migrate:down` only against a verified backup or test copy.
# taskmind
