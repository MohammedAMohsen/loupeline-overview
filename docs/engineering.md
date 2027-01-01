# How Loupeline is engineered

## From idea to code

The project is run in written phases, each with its own document, and nothing moves to the next phase until the previous one is approved by the owner:

1. **Idea** — the problem, the audience, the roles, the full journey, twelve governing rules, the features and what is out of scope.
2. **Brand** — the logo and identity.
3. **Architecture** — 15 documents (overview, tenancy, data model, identity, files, approval, real time, notifications, activity and certificates, billing, i18n and demo, front-end contract, infrastructure, build order, traceability) and 10 decision records, all approved before any code.
4. **Starter base** — the project starts from the author's reusable Django base and is adapted to the architecture; every change from the base is recorded with what changed, why, which tests it touched and its security impact.
5. **Backend** — built in 27 slices (below) and complete.
6. **UX/UI & Frontend** — next, not started.
7. **Release** — testing and review, demo and beta, launch. See [status.md](status.md).

## Who does what

Development is AI-augmented, and the split of work is written down:

- **Mohammed (owner and architect)** defines the product and its rules, owns the architecture and the tenant-isolation and security model, fixes the scope of every slice, and answers every open question as a numbered, recorded decision: 130 by 1 January 2027. Those decisions are binding on every later phase. He decides when a slice is closed. He took part in writing the base code and some of the features, and after the agent's tests pass he tests each build himself, in stages, using Postman and the API documentation.
- **An AI coding agent** writes the rest of the code and the tests for each slice from the written specifications, and writes the slice report.
- **Separate AI reviewer agents**, which did not write the code, review each slice against the idea, the architecture and the decisions. Slices that open a new path to data get a second reviewer focused on isolation, security and concurrency.

## One slice at a time

The build plan split the backend into 27 numbered slices (accounts and tenancy, notifications, team, branding, billing, clients and projects, files and versions, approval flows, guest portal, events, real time, comments, certificates, reminders, phone notifications, agency life cycle, platform dashboard, demo). For each slice:

1. The plan, the tests to write and the starting commit are fixed before the work. The definition of done always starts with the isolation tests: every new endpoint is attacked with the relevant scenarios from a list of eight defined in the architecture.
2. The code is written with its tests.
3. **A table of locks and constraints** is written into the slice report: every row lock, every re-read under a lock, every database constraint — what it protects, what races it, and the name of the test that fails if it is removed. A mutation is tried on every line of that table.
4. **The gate** runs (below).
5. **Independent review rounds.** Each round's findings are fixed, and a fresh reviewer verifies the fixes. Rounds repeat until one passes, or until the owner closes the slice by a recorded decision when only minor points were left and have been fixed. After five rounds without a pass, work stops and the owner decides the direction. All review reports are kept in the repository (more than 150 so far).
6. A slice report records what was built, the important decisions and values, the coverage table, the mutations and the review rounds.

Every few slices, a **periodic idea review** re-read the idea and architecture end to end and checked that the whole system still matched them. Five were done between October and December 2026. The backend then closed with a final review of the whole system, which passed in its third round.

## The gate

| Check | What it guarantees |
|---|---|
| Full test suite, three runs (default; account lockout on; `DEBUG` off as in CI) | The whole system still works, in every configuration |
| Coverage of the slice's changed files | Every line the slice changed is run by a test, or has a written reason. There is no target percentage |
| Mutation testing | A bug deliberately injected for each security and concurrency decision must make a test fail; a surviving mutation is recorded with its reason |
| API collection on a fresh database | Every request in the Postman collection answers as documented, and a script checks the WebSocket connection |
| `ruff`, migration check, `check --deploy`, `pip-audit` | Style and security lint rules, no missing migrations, production settings, and dependencies checked against known vulnerabilities |
| GitHub Actions CI | Linting, migrations, the dependency audit, the deployment check and the full test suite (with lockout off, then on) on every push, with real PostgreSQL 18 and Redis services and the three database roles created as in production |

The dependency audit is not a formality: when it reported new Django vulnerabilities in December 2026, Django was upgraded before the slice was closed, and the full gate was run again.

## Latest results

| Check | Result | When |
|---|---|---|
| Test suite in CI, both configurations | **2,797** tests, all passing | 1 January 2027 |
| Full gate at the close of the backend, three configurations | 2,762 tests, all passing | 28 December 2026 |
| API collection | 537 of 537 requests | 28 December 2026 |
| WebSocket script | 562 of 562 checks | 28 December 2026 |

The test counts are the ones the Django test runner reports.

## Measured on realistic data

A seed command builds agencies of realistic size (for example one agency with 20 members, a 20,000-line activity log, two years of invoices, 40 clients with 200 reviewers and 300 projects), and a measurement command times the main endpoints on that data against target response times written in the build plan.
