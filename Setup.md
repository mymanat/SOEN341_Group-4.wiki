# Setup

## Prerequisites

- Node.js 22 and npm (the version used in CI)
- Git and access to the repository
- No external database server is needed

## 1. Clone the repository

```bash
git clone https://github.com/mymanat/SOEN341_Group-4.git
cd SOEN341_Group-4
git switch dev
git pull origin dev
```

## 2. Configure and start the backend

```bash
cd server
npm ci
```

Create `server/.env` from the example file if it does not exist:

```bash
cp .env.example .env              # macOS / Linux / Git Bash
Copy-Item .env.example .env       # Windows PowerShell
```

Set these variables in `server/.env`:

```dotenv
SESSION_SECRET=replace-with-a-long-random-local-secret
PORT=3000

# Optional: leave empty to use the offline rule-based AI fallback
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
```

Use a unique random session secret. Leave the OpenAI key empty unless you have an authorized key. Restart the backend after changing environment variables. Never commit `.env`, private resumes or the development database.

Initialize the database, optionally add demo data, and start the API:

```bash
npm run db:init
npm run db:seed    # optional demonstration jobs and a development recruiter
npm run dev
```

- The local database is `server/database/careerconnect.db`.
- The API runs at <http://localhost:3000>. Its root returns a message containing `CareerConnect API running`.

## 3. Start the frontend

In a second terminal from the repository root:

```bash
cd client
npm ci
npm run dev
```

Open <http://localhost:5173>. The frontend forwards `/api` requests to `http://127.0.0.1:3000`. For another backend port, set `API_PROXY_TARGET` in `client/.env.local` and restart Vite.

## 4. Demonstration walkthrough

**Job seeker**

1. Register or log in as a job seeker and complete the profile.
2. Upload a PDF or DOCX resume and generate resume feedback.
3. Search jobs with filters, check a posting's statistics, and save a job.
4. Open **Recommended** to see matching scores and skill suggestions.
5. Open a job, click **Apply**, and generate a cover letter with or without the resume.
6. Edit and save the draft, reopen the dialog and load the draft.
7. Submit the application and check the Home page, Dashboard and notifications.

**Recruiter**

1. Log in with a recruiter account.
2. Create or edit a job posting and set a deadline.
3. Review received applications and expand cover letters.
4. Update a candidate's status, optionally scheduling an interview.
5. Confirm that the job seeker receives the notification and updated history.
6. Close the posting and confirm it no longer appears in public search.
7. Browse opted-in candidates on the **Candidates** page.
