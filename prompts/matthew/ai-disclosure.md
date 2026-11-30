# AI Assistance Disclosure: Matthew Feyler

Format: see [`AI Disclosure Template.md`](../../AI%20Disclosure%20Template.md). One entry for each use.

- **Tool**: Claude Opus 5.5 (Anthropic), via Claude Code in VS Code
- **Dates**: October 27-28, 2026
- **Scope**: `POST /restaurants/nearby` with chain matching (#30); the auth endpoints (register, login, email
  verification, resend, forgot and reset password) and the JWT middleware that protects nearby (#12, #13, #21,
  #65); their unit and integration tests; `backend/README.md`, `docs/api-contract.md` and `docs/deploy.md`
  updates; PRs #71 and #72
- **Use**: Code and test generation from `docs/api-contract.md` and the issues. Code review. End-to-end checks
  against a local MongoDB loaded with `db/schema.js` and `db/seed.js`. PR descriptions.

- **Tool**: Claude Opus 5.5 (Anthropic), via Claude Code in VS Code
- **Dates**: October 28, 2026
- **Scope**: The users, calories, menu search, recommendations and favorites endpoints (#23, #24, #31, #32, #33),
  the `tests/db` suite against a seeded MongoDB that CI runs (#41), and the Postman collection (#14); the fixes
  from Polter's review of PR #86, which made the Postman collection safe to re-run
- **Use**: Code and test generation from `docs/api-contract.md` and the issues. Changed nearby's `placeId` to
  `osm-node-123` after finding that the favorites validator rejected the old format. Ran the Postman collection
  with newman against a fresh seed. PR description.

- **Tool**: Claude Opus 5.5 (Anthropic), via Claude Code in VS Code with Claude in Chrome, and the Claude Code CLI
- **Dates**: November 3, 2026
- **Scope**: Meal-log endpoints, Calories macros and the `trackedNutrients` preference (#108, PR #143); the
  stale-cache and UCF snapshot fallback for Nearby when every Overpass server fails, with
  `scripts/capture-places-snapshot.js` (#128, PR #145); reviewing and merging Polter's PRs #144 and #146; a local
  before-and-after demo of #128; a walkthrough of running the site on localhost
- **Use**: Code and test generation from the issues and `docs/api-contract.md`. PR descriptions, and watching CI
  on each PR. An explanation of why Polter opened #144 (my macro rounding in #143 didn't match the contract, and I
  hadn't updated the contract). For #144 and #146, Claude checked the changes against `calories.js` and the
  diagram source, then approved and merged them from my account when I asked it to. For the demo, Claude ran
  `main` and my branch side by side on a local MongoDB and checked both in the browser.

- **Tool**: Claude Opus 5.5 (Anthropic), via Claude Code in VS Code
- **Dates**: November 5, 2026
- **Scope**: Questions only, no repo changes: a summary of my contributions, and how to show the API at the
  presentation
- **Use**: Explanation. Claude compared SwaggerHub with the free Swagger Editor. It first said Postman wasn't
  required, then corrected itself after finding issue #14 and the Gantt chart, and confirmed that PR #86 had
  already met that requirement.

- **Tool**: Claude Opus 5.5 (Anthropic), via Claude Code in VS Code
- **Dates**: November 11-12, 2026
- **Scope**: Test results for the slides (#41, PR #160): both suites rerun (388 stubbed tests, and 20 against
  MongoDB 8.0.4), terminal-style screenshots and `docs/test-results/render.js`, and two `GET /meal-plans` database
  tests; a CI fix that pins mongosh to 2.14.1; a search of the repo, issues and branches for the presentation
  deck, which changed nothing
- **Use**: Code and test generation, running the suites, and diagnosing the CI failure: mongosh 2.14.2 installs
  without `mongodb-redact` and exits at startup. PR description.

- **Tool**: Claude Opus 5.5 (Anthropic), via Claude Code in VS Code
- **Dates**: November 30, 2026
- **Scope**: This file and its summary in the README
- **Use**: Drafted from my Claude Code session logs, the commit messages and the PRs, and reviewed by me.

The commits from these sessions are marked `Co-Authored-By: Claude`. All AI-generated code and text was reviewed
and tested before it was committed.
