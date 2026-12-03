# Testing and CI

## Automated tests

| Suite | Tools | Location | Run |
| --- | --- | --- | --- |
| Backend unit and API tests | Vitest, Supertest | `server/tests/` | `cd server && npm test` |
| Frontend component tests | Vitest, React Testing Library, jsdom | `client/src/**/*.test.jsx` | `cd client && npm test` |

- Backend tests use an **in-memory SQLite database** (`DB_PATH=:memory:` in `server/vitest.config.mjs`), so they never touch the development database. Always run them from `server/`.
- Frontend tests mock API calls with `vi.mock("axios")`.
- `npm run test:watch` re-runs tests on save; `npx vitest run <file>` runs one file.
- AI providers are mocked, so tests cover timeouts, failures, invalid output and the no-key fallback without a real API key.

A run on December 3, 2026 gave **360 backend tests passed plus 3 expected failures** (known skill-matching limits of US-19) and **139 frontend tests passed**.

## Acceptance tests

Each user story has Given / When / Then scenarios with steps, expected and observed results, and screenshots in [`documentation/acceptance-tests/`](https://github.com/mymanat/SOEN341_Group-4/tree/main/documentation/acceptance-tests), one folder per user story (for example `US-05/README.md`).

To run one manually, start the backend and frontend as described in [[Setup]], follow the steps in the browser and record the result.

## Continuous integration

The [GitHub Actions workflow](https://github.com/mymanat/SOEN341_Group-4/blob/main/.github/workflows/ci.yml) runs on every push to `main` and `dev` and on pull requests targeting them, with Node.js 22.

| Frontend checks | Backend checks |
| --- | --- |
| Install dependencies | Install dependencies and build the SQLite module |
| ESLint | JavaScript syntax check |
| Vitest tests | Initialize the database and run Vitest tests |
| Production build | Start the server and run a smoke test |

SonarQube Cloud analyses each pull request and reports its quality gate as a PR check and comment.
