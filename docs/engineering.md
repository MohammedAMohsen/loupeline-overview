# How Loupeline is engineered

## From idea to code

The project is run in written phases, each with its own document, and nothing moves to the next phase until the previous one is approved by the owner:

1. **Idea** — the problem, the audience, the roles, the full journey, twelve governing rules, the features and what is out of scope.
2. **Brand** — the logo and identity.
3. **Architecture** — 15 documents (overview, tenancy, data model, identity, files, approval, real time, notifications, activity and certificates, billing, i18n and demo, front-end contract, infrastructure, build order, traceability) and 10 decision records, all approved before any code.
4. **Starter base** — the project starts from the author's reusable Django base and is adapted to the architecture; every change from the base is recorded with what changed, why, which tests it touched and its security impact.
5. **Backend** — built in slices (below). Current state: [status.md](status.md).
6. **Front end** and **launch** — next.

## Who does what

Development is AI-augmented, and the split of work is written down:

- **Mohammed (owner and architect)** defines the product and its rules, owns the architecture and the tenant-isolation and security model, fixes the scope of every slice, and answers every open question as a numbered, recorded decision — 100 decisions by December 2026. Those decisions are binding on every later phase. He accepts a slice only after it passes the gate.
- **An AI coding agent** writes the code and its tests for each slice from the written specifications, and writes the slice report.
- **Separate AI reviewer agents**, which did not write the code, review each slice against the idea, the architecture and the decisions. Slices that open a new path to data get a second reviewer focused on isolation, security and concurrency.

## One slice at a time

The build plan splits the backend into numbered slices (accounts and tenancy, notifications, team, branding, billing, clients and projects, files and versions, approval flows, guest portal, events, real time, comments, certificates, reminders, phone notifications, agency life cycle, platform dashboard, demo). For each slice:

1. The plan, the tests to write and the starting commit are fixed before the work. The definition of done always starts with the isolation tests: every new endpoint is attacked with the relevant scenarios from a list of eight defined in the architecture.
2. The code is written with its tests.
3. **A table of locks and constraints** is written into the slice report: every row lock, every re-read under a lock, every database constraint — what it protects, what races it, and the name of the test that fails if it is removed. A mutation is tried on every line of that table.
4. **The gate** runs (below).
5. **Independent review rounds** until a round passes, with no limit on the number of rounds. Each round's findings are fixed, every fix gets its own mutation, and a fresh reviewer verifies the fixes. All review reports are kept in the repository (about 140 so far).
6. A slice report records what was built, the important decisions and values, the coverage table, the mutations and the review rounds.

Every few slices, a **periodic idea review** re-reads the idea and architecture end to end and checks that the whole system still matches them. Three have been done so far (October and November 2026).

## The gate

| Check | What it guarantees |
|---|---|
| Full test suite, three runs (default; account lockout on; `DEBUG` off as in CI) | 2,268 tests, all passing in every configuration |
| Coverage of the slice's changed files | Every line the slice changed is run by a test, or has a written reason. There is no target percentage |
| Mutation testing | A bug deliberately injected for each security and concurrency decision must make a test fail; a surviving mutation is recorded with its reason |
| API collection on a fresh database | 416 automated Postman checks, plus 441 WebSocket checks run as a script |
| `ruff`, migration check, `check --deploy`, `pip-audit` | Style and security lint rules, no missing migrations, production settings, no known vulnerable dependency |
| GitHub Actions CI | The same checks on every push, with real PostgreSQL 18 and Redis services and the three database roles created as in production |

The dependency audit is not a formality: when it reported new Django vulnerabilities in December 2026, Django was upgraded before the slice was closed, and the full gate was run again.

## How the tests are counted

The Django test runner reports **2,268 tests** in the final gate of slice 12a (12 December 2026). The same number comes from counting test functions in the source: 2,244 in 182 test files under the apps, plus 24 in the project configuration package.

## Measured on realistic data

A seed command builds agencies of realistic size (for example one agency with 20 members, a 20,000-line activity log, two years of invoices, 40 clients with 200 reviewers and 300 projects), and a measurement command times the main endpoints on that data against target response times written in the build plan.
