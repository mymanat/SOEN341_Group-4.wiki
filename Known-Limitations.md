# Known Limitations

- **Recruiter messaging (US-13) and candidate availability calendar (US-14)** are not implemented. Interview scheduling and in-app notifications are.
- **Salary filtering** is a minimum yearly salary only; there is no date-posted filter.
- **Skill matching** for recommendations depends on a fixed vocabulary: other spellings ("NodeJS", "REST API") and skills outside the list are missed.
- **AI fallbacks** don't reproduce everything a generative model can do; the cover letter fallback is English only.
- **Single-instance setup:** sessions, rate limits and recommendation caching are kept in the running server's memory. The project is built for course demonstration, not a multi-server production deployment.
