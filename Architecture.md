# Architecture

CareerConnect is a client/server web application: a React single-page app talks to an Express REST API, which stores data in SQLite.

```mermaid
flowchart LR
  B[Browser] --> C[React + Vite client<br>client/]
  C -- "/api requests<br>(Vite proxy in development)" --> S[Express API<br>server/]
  S --> R[routes] --> CT[controllers] --> SV[services]
  CT --> DB[(SQLite<br>better-sqlite3)]
  SV --> DB
  SV -. optional .-> AI[OpenAI Chat Completions]
  SV -- fallback --> RB[Local rule-based logic]
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite 8, React Router, Axios, CSS |
| Backend | Node.js 22, Express 5, CommonJS JavaScript |
| Database | SQLite (`better-sqlite3`) |
| Authentication | `express-session`, `bcryptjs`, role-based middleware |
| Resume handling | Multer, `pdf-parse`, Mammoth |
| AI | OpenAI Chat Completions API, with local rule-based fallbacks |
| Testing | Vitest, Supertest, React Testing Library, jsdom |
| Quality and automation | ESLint, GitHub Actions, SonarQube Cloud PR analysis |
| Collaboration | Git, GitHub Issues, pull requests, project board |

## Backend layers

| Folder | Responsibility |
| --- | --- |
| `server/routes/` | Maps URLs to controllers and applies authentication and role middleware |
| `server/middleware/` | `requireAuth`, `requireRecruiter`, `requireRole` checks |
| `server/controllers/` | Validates requests and returns responses |
| `server/services/` | Business logic: AI features, notifications, reminders, job statistics, date formatting |
| `server/database/` | Schema, initialization and seed scripts |
| `server/config/db.js` | SQLite connection (`DB_PATH` can point it to an in-memory database for tests) |

Identity always comes from the session cookie set at login, never from the request body, so users can only reach their own data. Recruiter actions also check that the recruiter owns the job or application.

## Data model

The SQLite schema includes users, profiles, resumes, jobs, applications, application status history, saved jobs, notifications, resume feedback, cover letter drafts and job view records.

## Repository structure

```text
SOEN341_Group-4/
├── .github/workflows/ci.yml   # Continuous integration
├── AI_Log/                    # Each member's AI usage records
├── client/                    # React frontend
│   └── src/
│       ├── components/        # Navigation, job cards, statistics, route guards
│       ├── pages/             # Job seeker and recruiter pages (with .test.jsx files)
│       ├── utils/             # Formatting, dashboard and matching helpers
│       └── App.jsx            # Routes
├── server/                    # Express backend
│   ├── config/  controllers/  database/  middleware/  routes/  services/
│   ├── tests/                 # Backend unit and API tests
│   └── server.js
├── documentation/             # Acceptance tests, meeting minutes, team process
├── sprint deliverables/       # Sprint summary reports
└── README.md
```
