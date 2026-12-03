# AI Features

All three AI features use the OpenAI Chat Completions API when `OPENAI_API_KEY` is set (model from `OPENAI_MODEL`, default `gpt-4o-mini`). Without a key, or when the AI request fails, each feature falls back to local rule-based logic, so the app and the automated tests work offline.

## Resume feedback (US-15)

- **Problem:** job seekers don't know how to improve their resume.
- **Access:** job seekers request feedback on their uploaded resume; the result is stored and can be viewed again.
- **How it works:** the PDF or DOCX text is extracted (`pdf-parse`, Mammoth), then scored and turned into strengths and suggested improvements.
- **Safeguards:** only the resume's owner can request or read its feedback; unreadable files return a clear error.

## Cover letter generation (US-17)

- **Problem:** writing a tailored cover letter for every posting takes time.
- **Access:** **Generate with AI** in the Apply dialog, optionally including the uploaded resume.
- **How it works:** the letter is built from the job posting, the profile and, if chosen, the resume text. Drafts are saved per job, can be edited and reloaded, and the original generated text is kept.
- **Safeguards:** letters are limited to 2,000 characters; generation is limited to five requests per minute; closed jobs, missing resumes and unreadable resumes are rejected; drafts are private to their owner.
- **Tests:** `server/tests/coverLetters.test.js` covers provider timeouts and failures, invalid or empty AI output, the no-key fallback and authorization.

## Job recommendations (US-19)

- **Problem:** job seekers miss postings that match their skills.
- **Access:** the **Recommended** page for job seekers.
- **How it works:** skills from the profile and resume are compared with each open posting's requirements to give a match score; the AI adds explanations and suggested skills for the top matches. The score and ranking are computed locally, so the AI cannot change them. Results are cached.
- **Safeguards:** falls back to local recommendations if the AI request fails; handles empty profiles without calling the AI; users only see their own recommendations.
- **Tests and validation:** `server/tests/jobMatching.test.js` and `jobMatchingValidation.test.js`; see the [US-19 acceptance tests](https://github.com/mymanat/SOEN341_Group-4/blob/main/documentation/acceptance-tests/US-19/README.md).
- **Known limitations:** other spellings of skills (for example "NodeJS" or "REST API") and skills outside the recognized vocabulary are not matched. These are recorded as expected-fail tests.
