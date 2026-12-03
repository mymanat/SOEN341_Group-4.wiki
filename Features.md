# Features

Features as implemented on the `dev` branch at the end of Sprint 4 (December 2026). Each user story is a GitHub issue broken into task sub-issues.

## Accounts and profiles

**US-01 Create an account and log in ([#1](https://github.com/mymanat/SOEN341_Group-4/issues/1))**
- Registration and login for job seekers (`JOB_SEEKER`) and recruiters (`RECRUITER`), with hashed passwords, session-based authentication, logout and role-based authorization.

**US-02 Manage a profile ([#4](https://github.com/mymanat/SOEN341_Group-4/issues/4))**
- Create, view and edit a profile: name, location, biography, skills, experience and education.

**US-03 Upload and manage a resume ([#5](https://github.com/mymanat/SOEN341_Group-4/issues/5))**
- Upload, download, replace and delete a PDF or DOCX resume (maximum 5 MB).
- File type, signature, size and ownership are validated; files are stored privately on the server.
- Replacing keeps the same resume ID; a resume used by a submitted application cannot be deleted.

## Job search

**US-04 Search for jobs ([#6](https://github.com/mymanat/SOEN341_Group-4/issues/6))**
- Browse open postings and search by keyword across title, company and description.
- View a posting's description, requirements, company, location, salary and deadline.
- Closed postings never appear in public search.

**US-05 Filter job listings ([#7](https://github.com/mymanat/SOEN341_Group-4/issues/7))**
- Filter by location, category, employment type and minimum yearly salary, with paginated results.

**US-08 Save and favourite postings ([#10](https://github.com/mymanat/SOEN341_Group-4/issues/10))**
- Save jobs and mark favourites; saved jobs are also used for deadline reminders.

**US-16 Job posting statistics ([#32](https://github.com/mymanat/SOEN341_Group-4/issues/32))**
- Each posting shows how many job seekers viewed it, applicant count, recruiter response rate, offer rate and a competition level. Rates stay hidden until a posting has 5 applications.

## Applications

**US-06 Submit applications ([#8](https://github.com/mymanat/SOEN341_Group-4/issues/8))**
- Apply to an open job with an optional cover letter (up to 2,000 characters) and resume, and get a confirmation.
- Duplicate applications, applications to closed jobs and use of another person's resume are rejected.
- Withdraw an application and apply again.

**US-07 Track application status ([#9](https://github.com/mymanat/SOEN341_Group-4/issues/9))**
- Five statuses: **Applied**, **Under Review**, **Interview**, **Offered** and **Rejected**, with a full status history.

**US-18 Application analytics and history ([#527](https://github.com/mymanat/SOEN341_Group-4/issues/527))**
- Job seeker **Dashboard** with a status breakdown, applications over time (weekly or monthly, from 30 days to all time) and a filterable, sortable history.
- A **View history** button on the Home page shows each application's status timeline.

## Recruiters

**US-09 Create and manage job postings ([#11](https://github.com/mymanat/SOEN341_Group-4/issues/11))**
- Create, edit, close and reopen postings; set application deadlines.

**US-12 Manage applications ([#28](https://github.com/mymanat/SOEN341_Group-4/issues/28))**
- Review applications to the recruiter's own postings, read cover letters, update statuses and schedule interviews.

**US-11 Candidate board ([#27](https://github.com/mymanat/SOEN341_Group-4/issues/27))**
- Job seekers can opt in from their profile; recruiters browse listed profiles and filter by keyword, skill, qualification, experience and location. Profiles start unlisted.

## Notifications

**US-10 Notifications and reminders ([#12](https://github.com/mymanat/SOEN341_Group-4/issues/12))**
- In-app notifications for new applications (recruiters), status updates and interview invitations (job seekers), and reminders for saved jobs whose deadline is approaching. Unread count, mark as read and mark all as read.

## AI features

See [[AI Features]] for details.

- **US-15** AI resume feedback ([#31](https://github.com/mymanat/SOEN341_Group-4/issues/31))
- **US-17** AI cover letter generation ([#319](https://github.com/mymanat/SOEN341_Group-4/issues/319))
- **US-19** AI job recommendations ([#586](https://github.com/mymanat/SOEN341_Group-4/issues/586))
