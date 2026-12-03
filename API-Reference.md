# API Reference

The API is served from the Express server (default `http://localhost:3000`). Protected endpoints use the session cookie set at login; the user's identity always comes from the session.

## Authentication and profiles

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Register an account |
| POST | `/api/auth/login` | Log in and create a session |
| POST | `/api/auth/logout` | End the session |
| GET / PUT | `/api/auth/profile` | Read or update your own profile |
| PATCH | `/api/auth/profile/board-visibility` | Opt in or out of the recruiter candidate board |
| GET | `/api/auth/user/:username` | Read a profile by username (signed in) |

## Resumes and AI feedback (job seekers)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/resume` | Your resume's details |
| POST | `/api/resume` | Upload or replace a resume (multipart field `resume`) |
| GET | `/api/resume/download` | Download your resume |
| DELETE | `/api/resume` | Delete your resume if no application uses it |
| POST | `/api/resume/feedback` | Generate resume feedback |
| GET | `/api/resume/feedback` | Read stored feedback |

## Jobs, statistics and recommendations

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/jobs` | List and search open jobs |
| GET | `/api/jobs/:id` | Details of an open job |
| GET | `/api/jobs/:id/stats` | Public job statistics |
| POST | `/api/jobs/:id/view` | Record a job seeker's view (once per job) |
| GET | `/api/jobs/recommendations` | Job seeker recommendations |

Search parameters: `search`, `location`, `category`, `employment_type`, `min_salary`, `sort`, `page`, `limit`.
Example: `GET /api/jobs?search=developer&location=Montreal&min_salary=60000&page=1&limit=10`

## Cover letters (job seekers)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/jobs/:id/cover-letter/generate` | Generate a cover letter draft |
| GET | `/api/jobs/:id/cover-letter` | Read your saved draft |
| PATCH | `/api/jobs/:id/cover-letter` | Save an edited draft |

## Applications and analytics

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/jobs/:id/apply` | Submit an application |
| DELETE | `/api/jobs/:id/apply` | Withdraw your application |
| GET | `/api/applications/me` | Your applications, with optional status and sort filters |
| GET | `/api/applications/me/analytics` | Status breakdown and activity over time |
| GET | `/api/applications/:id` | One application with its status history |

Application body (both fields optional):

```json
{ "coverLetter": "I am interested in this position.", "resumeId": 1 }
```

`resumeId` must be your own resume. Success returns HTTP `201` with `status: "Applied"`; a duplicate returns `409`.

## Recruiters

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET / POST | `/api/recruiter/jobs` | List your postings or create one |
| GET / PUT | `/api/recruiter/jobs/:id` | Read or edit one of your postings |
| PATCH | `/api/recruiter/jobs/:id/status` | Close or reopen a posting |
| PATCH | `/api/recruiter/jobs/:id/deadline` | Set an application deadline |
| GET | `/api/recruiter/applications` | Applications to your postings |
| PATCH | `/api/recruiter/applications/:id/status` | Update status or schedule an interview |
| GET | `/api/recruiter/candidates` | Browse opted-in candidates (`search`, `skill`, `qualification`, `experience`, `location`, `page`; 24 per page) |

## Notifications and saved jobs

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/notifications` | Your notifications |
| GET | `/api/notifications/unread-count` | Unread count |
| PATCH | `/api/notifications/:id/read` | Mark one as read |
| PATCH | `/api/notifications/read-all` | Mark all as read |
| GET | `/api/notifications/saved-jobs` | Your saved jobs |
| POST / DELETE | `/api/notifications/saved-jobs/:jobId` | Save or unsave a job |
| PATCH | `/api/notifications/saved-jobs/:jobId/favorite` | Mark or unmark a favourite |
