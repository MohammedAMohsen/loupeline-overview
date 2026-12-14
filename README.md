<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/loupeline-logo-white-transparent.png">
    <img src="assets/logo/loupeline-logo-light-transparent.png" alt="Loupeline" width="380">
  </picture>
</p>

<p align="center"><b>Client review and approval for creative agencies.</b></p>

<p align="center">
  <img src="assets/mockups/04-review-screen.png" alt="Concept mockup of the Loupeline review screen" width="100%">
  <br><sub><i>Early concept mockup of the review screen. The final interface will differ.</i></sub>
</p>

Each agency gets a review portal under its own name, logo and colours. Its clients pin comments on a design, compare versions and approve, and every final approval produces a certificate anyone can verify. One platform serves every agency, and every agency is fully isolated from the others.

> **Status (December 2026):** in active development, not yet launched. Most of the backend is built and tested (23 of 27 planned build slices); the last backend slices, the web front end and the public launch come next. Launch is targeted for early 2027.
> This repository documents the product and its engineering. The source code is private; access can be given to reviewers on request.

| | |
|---|---|
| Automated tests | **2,268**, all passing, run in three configurations before every slice is accepted |
| API checks | 416 automated Postman checks and 441 WebSocket checks, on a fresh database |
| Data model | 37 database models across 15 Django apps (plus one for seed data) |
| Mutation testing | A deliberate bug injected for every security and concurrency decision; each must make a test fail, or the reason it survives is written down |
| Owner decisions | 100 recorded product, architecture and security decisions |

---

## The problem

Every creative agency runs the same loop every day: *design → send to the client → feedback → revise → approval*. Today that loop usually lives in WhatsApp and email:

- feedback is scattered across chats, emails and calls;
- comments are vague ("change this") with no exact place on the design;
- versions get lost ("final", "final 2", "really final");
- clients reply late, and the team chases them by hand;
- there is no proof of who approved what, and when;
- the agency delivers creative work through a chat app.

## What Loupeline does

| Feature | What it means | Backend |
|---|---|---|
| **Branded review portal** | Each agency's clients review on the agency's own subdomain, with its logo, colours and language | Built |
| **Versions and comparison** | Every upload is a numbered version; any two versions can be compared page by page | Built |
| **Multi-stage approval** | Internal review, client review, final approval — each stage with its own reviewers and due date | Built |
| **Passwordless guests** | Client reviewers have no account: a personal link plus a one-time code sent to their email | Built |
| **Pinned comments and drawing** | Comments on an exact point or area of a page of a specific version (point, rectangle, ellipse, line, arrow), with replies, internal team-only threads, edit window, resolve and reopen | Built |
| **Real time** | Decisions, comments, "typing" and presence appear instantly; a dropped connection catches up without losing anything | Built |
| **Approval certificate** | Final approval produces a PDF certificate in English and Arabic — who approved which version and when, the file's SHA-256 fingerprint and a QR code — and a public verification endpoint | Built |
| **Reminders and email digests** | Automatic reminders for late reviewers, then a heads-up to the project manager; quiet hours in the agency's time zone; comment emails grouped into one digest per person | Built |
| **Plans and billing** | Plans, limits and prices are data the platform owner edits; trials, upgrades, downgrades, renewal invoices and receipts; payment behind a provider interface | Built (manual payments) |
| **Two languages** | Everything the server writes exists in English and Arabic | Built |
| **Phone notifications** | Web Push to team members and client reviewers | Planned |
| **Agency life cycle** | Data export, deletion with a grace period, storage clean-up | Planned |
| **Public demo** | Try the full approval cycle without signing up, in an isolated sandbox | Planned |
| **Web front end** | The screens shown in the mockups below | Next phase |

## Early concept

These mockups were made while planning the product, to show the experience it is aiming for. They are a first visual direction, not the final design: the front end will be built after the backend, and layouts, wording and colours will change along the way. The agencies, clients and people in them are fictional.

**Agency workspace.** What a team member sees first: files waiting on clients, requested changes, approvals this week and the latest activity.

<img src="assets/mockups/03-agency-workspace.png" alt="Concept mockup: agency workspace dashboard" width="100%">

**Review screen** (shown at the top). Pinned comments on version 3, the version switcher and comparison, the approval stages, and an internal comment the client never sees.

**Client portal.** The client reviews under the agency's own brand, with no account and no password: a personal link and a code sent to their email.

<img src="assets/mockups/05-client-portal.png" alt="Concept mockup: client review portal under an agency's brand" width="100%">

**Branding and plan settings.** The agency sets its portal address, logo, colours and email sender name, with a live preview and its plan usage beside it.

<img src="assets/mockups/06-branding-and-plan-settings.png" alt="Concept mockup: workspace branding and plan settings" width="100%">

**Approval certificate.** Produced when a file is approved as final: who approved which version and when, the file fingerprint, and a code anyone can check on the verification page.

<img src="assets/mockups/07-approval-certificate.png" alt="Concept mockup: approval certificate PDF" width="100%">

<details>
<summary><b>Product landing page (concept)</b></summary>
<br>
<img src="assets/mockups/01-landing-page-top.png" alt="Concept mockup: landing page, hero and branded portals" width="100%">
<img src="assets/mockups/02-landing-page-features-pricing.png" alt="Concept mockup: landing page, features, steps and pricing" width="100%">
<p><sub><i>Prices on this page are placeholders from the concept stage.</i></sub></p>
</details>

## Architecture at a glance

```mermaid
flowchart LR
  subgraph Users
    TM["Team member<br/>app.loupeline.com"]
    GR["Guest reviewer<br/>agency.loupeline.com"]
    PO["Platform owner"]
  end
  NG["nginx<br/>TLS · routing · rate limits"]
  WS["gunicorn<br/>REST API — all writes"]
  AS["daphne<br/>WebSocket — listen only"]
  CW["Celery workers<br/>default + files queues"]
  RD[("Redis<br/>cache · broker · channel layer · presence")]
  PG[("PostgreSQL<br/>shared tables + Row-Level Security")]
  OS[("Object storage<br/>private + public buckets")]
  TM & GR & PO --> NG
  NG --> WS & AS
  WS & AS & CW --> RD
  WS & AS & CW --> PG
  WS & CW --> OS
  TM -. "direct upload (signed URL)" .-> OS
```

More detail: [docs/architecture.md](docs/architecture.md) · [docs/tenant-isolation.md](docs/tenant-isolation.md) · [docs/security.md](docs/security.md) · [docs/decisions.md](docs/decisions.md) · [docs/engineering.md](docs/engineering.md) · [docs/status.md](docs/status.md)

## Engineering highlights

- **Tenant isolation in layers.** Shared tables with a `workspace_id` on every tenant row, explicit filtering in every view, composite foreign keys that stop a row from pointing into another agency, and PostgreSQL **Row-Level Security** with `FORCE`, under three separate database roles (owner, app, platform). The application never connects as the table owner, so RLS applies to every request, WebSocket message and background task. Automated guards walk every model and every RLS policy and fail if a rule is missing. Details: [docs/tenant-isolation.md](docs/tenant-isolation.md)
- **An explicit approval state machine.** Each stage moves only through defined states and events; decisions are stored per review round, so the history of v3 survives when v4 arrives; every transition runs in one transaction under a lock on the file's flow row.
- **Direct uploads, untouchable originals.** Files go from the browser straight to private storage through a signed URL. The server then checks the real content type and size, fingerprints the file, and builds previews in a background queue. Originals are never modified and are only readable through short-lived links after a permission check.
- **Certificates that cannot be changed.** A certificate records what was approved at that moment; a database trigger keeps a finished certificate from being edited, and a separate registry keeps it verifiable even after the agency is deleted.
- **Writes through REST, real time as acceleration.** Every change is saved first, then broadcast after the commit. A screen that lost its connection asks for "everything after event N". Team and guest audiences are separate, so an internal comment or event can never reach a client.
- **Separate guest identity.** A guest session cannot open any team endpoint, and a team token cannot open any portal endpoint; the split lives in the authentication layer itself.
- **Plans as data.** Code asks about a feature ("can this agency hide the Loupeline badge?"), never about a plan name.

More on security beyond isolation: [docs/security.md](docs/security.md)

## How it is built

Loupeline is an AI-augmented engineering project by **Mohammed Alaa Aldeen Mohsen**. He defined the product and its rules, is the architect of the system, and leads its **tenant-isolation and security model** — shared tables under PostgreSQL Row-Level Security, composite tenant keys and separated database roles, a choice fixed from day one. Before any code, the product was written down as an idea document, an owner's decision log, a full architecture (15 documents and 10 architecture decision records) and a build plan split into slices.

The work is done slice by slice. **An AI coding agent writes the code and its tests from these written specifications, and separate AI reviewer agents review it.** Mohammed sets the scope of each slice, answers every open question as a recorded decision (100 so far), reads the reports and reviews, and accepts a slice only when it passes the same gate:

- the full test suite (**2,268 automated tests**), run three ways: default, with account lockout enabled, and with `DEBUG` off;
- a coverage review on every line the slice changed — every uncovered line gets a test or a written reason;
- **mutation testing**: a deliberate bug is injected for every security and concurrency decision in the slice, and each one must make a test fail (or the reason it survives — usually that a deeper layer such as RLS still blocks it — is written down);
- the automated API collection (416 Postman checks) and the WebSocket script (441 checks) on a fresh database;
- independent review rounds by reviewer agents that did not write the code, repeated with no limit until a round passes;
- linting, migration checks, `check --deploy`, and a dependency vulnerability audit, also run in GitHub Actions on every push.

Progress and decisions are written into the repository after every slice, so the project's memory lives in files, not in anyone's head. More: [docs/engineering.md](docs/engineering.md)

## Tech stack

**Backend:** Python 3.14, Django 6, Django REST Framework, Djoser + JWT, Google sign-in
**Data:** PostgreSQL 18 (Row-Level Security, composite constraints, triggers, UUIDv7 keys), Redis
**Async and real time:** Celery (two queues + beat), Django Channels on daphne
**Files and documents:** S3-compatible object storage with signed URLs, background preview generation, WeasyPrint for PDF certificates and receipts
**Operations:** nginx, gunicorn, systemd, Sentry, GitHub Actions CI, ruff, pip-audit, coverage
**Languages:** English and Arabic (Django i18n)

## Status and roadmap

See [docs/status.md](docs/status.md).

---

**Author:** Mohammed Alaa Aldeen Mohsen — Gaza, Palestine
[GitHub](https://github.com/MohammedAMohsen) · [LinkedIn](https://www.linkedin.com/in/mohammed-alaa-mohsen)
