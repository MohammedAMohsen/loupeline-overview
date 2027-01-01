<p align="center">
  <img src="assets/hero/hero.png" alt="Loupeline: client review and approval for creative agencies" width="100%">
</p>

<p align="center">
  Each agency gets a review portal under its own name, logo and colours.<br>
  Its clients pin comments on a design, compare versions and approve.<br>
  Every final approval produces a certificate anyone can verify.
</p>

<p align="center">
  <b>In development, not launched.</b> The backend is built and tested. The screens are not started.
</p>

<p align="center">
  <a href="docs/status.md"><picture><source media="(max-width: 600px)" srcset="assets/hero/roadmap-phone.png"><img src="assets/hero/roadmap.png" alt="Roadmap. Build: idea and brand done, system architecture done, backend and API complete, UX/UI and frontend next. Release, all planned: testing and review, demo and beta, public launch, then improve and grow after launch." width="100%"></picture></a>
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#features">Features</a> ·
  <a href="#concept-mockups">Mockups</a> ·
  <a href="#architecture-at-a-glance">Architecture</a> ·
  <a href="#how-it-is-built">How it is built</a> ·
  <a href="#in-numbers">Numbers</a> ·
  <a href="docs/status.md">Roadmap</a>
</p>

<p align="center">
  <img src="assets/mockups/04-review-screen.png" alt="Concept mockup of the Loupeline review screen" width="100%">
  <br><sub><i>Early concept mockup of the review screen. It is not built yet, and the final interface will differ.</i></sub>
</p>

This repository documents the product and its engineering. The source code is private; access can be given to reviewers on request.

---

## The problem

Every creative agency runs the same loop every day: *design → send to the client → feedback → revise → approval*. Today that loop usually lives in WhatsApp and email:

- feedback is scattered across chats, emails and calls;
- comments are vague ("change this") with no exact place on the design;
- versions get lost ("final", "final 2", "really final");
- clients reply late, and the team chases them by hand;
- there is no proof of who approved what, and when.

Loupeline puts that loop in one place. One platform serves every agency, and every agency is fully isolated from the others.

## How it works

1. **Upload.** The team uploads a design (an image or a PDF) and chooses the approval stages, their reviewers and due dates.
2. **Review.** The client opens a personal link on the agency's own portal, confirms with a code sent by email, and comments on the exact spot. No account, no password.
3. **Revise.** Each new upload is a numbered version. Open comments stay visible, and any two versions can be compared.
4. **Approve.** When everyone in the last stage approves, the version is locked and a PDF certificate is produced, with a code anyone can check.

## Features

"Built" means the server side works and is tested. Screens are the next phase. A dash means the feature needs no screen of its own.

| Feature | What it means | Backend | Screens |
|---|---|---|---|
| **Branded review portal** | Clients review on the agency's own subdomain, with its logo, colours and language | Built | Not started |
| **Versions and comparison** | Every upload is a numbered version; any two can be compared page by page | Built | Not started |
| **Multi-stage approval** | Internal review, client review, final approval: each stage with its own reviewers and due date | Built | Not started |
| **Passwordless guests** | Client reviewers need only a personal link and a one-time code sent to their email | Built | Not started |
| **Pinned comments and drawing** | Comments on a point, an area or a shape, with replies, internal team-only threads, resolve and reopen | Built | Not started |
| **Real time** | Decisions, comments, "typing" and presence appear instantly; a dropped connection catches up without losing anything | Built | Not started |
| **Approval certificate** | A PDF in English and Arabic: who approved which version and when, the file's SHA-256 fingerprint, a QR code and public verification | Built | Not started |
| **Reminders and email digests** | Late reviewers are reminded, then the project manager is told; comment emails are grouped into one digest | Built | – |
| **Phone notifications** | Web Push to team members and client reviewers, in each person's language | Built | Not started |
| **Plans and billing** | Plans, limits and prices are data the platform owner edits; trials, upgrades, downgrades, invoices and receipts | Built (manual payments) | Not started |
| **Agency life cycle** | An owner can export the agency's data, or delete the agency with a 30-day period to change their mind | Built | Not started |
| **Public demo** | Try the full approval cycle without signing up, in a private sandbox with fictional agencies | Built | Not started |
| **Two languages** | Everything the server writes exists in English and Arabic | Built | Not started |

## Concept mockups

These mockups were made while planning the product, to show the experience it is aiming for. They are a first visual direction, not screenshots. Layouts, wording, colours, web addresses and prices in them are placeholders, and some details they show are not part of version 1. The agencies, clients and people are fictional.

**Client portal.** The client reviews under the agency's own brand, with no account and no password.

<img src="assets/mockups/05-client-portal.png" alt="Concept mockup: client review portal under an agency's brand" width="100%">

**Approval certificate.** Who approved which version and when, the file fingerprint, and a code anyone can check.

<img src="assets/mockups/07-approval-certificate.png" alt="Concept mockup: approval certificate PDF" width="100%">

<details>
<summary><b>More mockups: agency workspace, branding settings, landing page</b></summary>
<br>

**Agency workspace.** What a team member sees first: files waiting on clients, requested changes, approvals this week and the latest activity.

<img src="assets/mockups/03-agency-workspace.png" alt="Concept mockup: agency workspace dashboard" width="100%">

**Branding and plan settings.** The portal address, logo, colours and email sender name, with a live preview and plan usage beside them.

<img src="assets/mockups/06-branding-and-plan-settings.png" alt="Concept mockup: workspace branding and plan settings" width="100%">

**Product landing page.**

<img src="assets/mockups/01-landing-page-top.png" alt="Concept mockup: landing page, hero and branded portals" width="100%">
<img src="assets/mockups/02-landing-page-features-pricing.png" alt="Concept mockup: landing page, features, steps and pricing" width="100%">

</details>

## Architecture at a glance

This is the designed production setup. It is not deployed yet.

```mermaid
flowchart LR
  subgraph Users
    TM["Team member<br/>app subdomain"]
    GR["Guest reviewer<br/>the agency's subdomain"]
    PO["Platform owner"]
  end
  NG["nginx<br/>TLS · routing · rate limits"]
  WS["gunicorn<br/>REST API: all writes"]
  AS["daphne<br/>WebSocket: listen only"]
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

## Engineering highlights

- **Tenant isolation in layers.** Explicit filtering in every view, composite foreign keys, and PostgreSQL **Row-Level Security** under three separate database roles, so a mistake in one layer is still stopped by the next. → [Tenant isolation](docs/tenant-isolation.md)
- **An explicit approval state machine.** Stages move only through defined states and events, each transition in one transaction under a lock. Decisions belong to a review round, so the history of v3 survives when v4 arrives. → [Architecture](docs/architecture.md)
- **Direct uploads, untouched originals.** Files go from the browser straight to private storage through a signed URL; the server then checks the real content and builds previews in the background. → [Security](docs/security.md)
- **Certificates that hold.** A database trigger refuses any change to what a finished certificate says, and a separate registry keeps it verifiable even after the agency is deleted.
- **Writes through REST, real time as acceleration.** Every change is saved first and broadcast after the commit, so a screen that lost its connection simply asks for what it missed.
- **Plans as data.** Code asks about a feature ("can this agency hide the Loupeline badge?"), never about a plan name.

The reasons behind these choices are in [Decisions](docs/decisions.md).

## How it is built

Loupeline is an AI-augmented engineering project by **Mohammed Alaa Aldeen Mohsen**. He defined the product and its rules, is the architect of the system, and leads its tenant-isolation and security model. Before any code, the product was written down as an idea document, a decision log, a full architecture and a build plan split into slices.

**An AI coding agent writes the code and its tests from these written specifications, and separate AI reviewer agents review it.** Mohammed sets the scope of each slice, answers every open question as a recorded decision, reads the reports and reviews, and decides when a slice is closed. Every slice goes through the same gate of tests, mutation testing, API checks and independent review. → [How Loupeline is engineered](docs/engineering.md)

## In numbers

| | | As of |
|---|---|---|
| Backend build slices | **27 of 27** finished, then a final review of the whole backend | 28 Dec 2026 |
| Automated tests | **2,797**, all passing in CI | 1 Jan 2027 |
| API and real-time checks | 537 automated API requests and 562 WebSocket checks, all passing on a fresh database | 28 Dec 2026 |
| Data model | 41 database models across 17 Django apps, plus one app for development data | 1 Jan 2027 |
| Recorded decisions | 130 product, architecture and security decisions | 1 Jan 2027 |

## Tech stack

| | |
|---|---|
| **Backend** | Python 3.14, Django 6, Django REST Framework, Djoser + JWT, Google sign-in |
| **Data** | PostgreSQL 18 (Row-Level Security, composite constraints, triggers, UUIDv7 keys), Redis |
| **Async and real time** | Celery (two queues + beat), Django Channels on daphne, Web Push |
| **Files and documents** | S3-compatible object storage with signed URLs, background previews, WeasyPrint for PDF certificates and receipts |
| **Quality** | GitHub Actions CI, ruff, pip-audit, coverage |
| **Prepared for production** | nginx, gunicorn, systemd, Sentry |

## Documentation

| Document | What is in it |
|---|---|
| [Status and roadmap](docs/status.md) | What is built, what comes next, and the milestones so far |
| [Architecture](docs/architecture.md) | Components, apps and boundaries, one request from end to end |
| [Tenant isolation](docs/tenant-isolation.md) | How agencies are kept apart, and how that is tested |
| [Security](docs/security.md) | Identity, real time, files and input handling |
| [Decisions](docs/decisions.md) | The ten architecture decision records in short |
| [Engineering](docs/engineering.md) | Who does what, the slices and the gate |

---

**Author:** Mohammed Alaa Aldeen Mohsen, Gaza, Palestine
[GitHub](https://github.com/MohammedAMohsen) · [LinkedIn](https://www.linkedin.com/in/mohammed-alaa-mohsen)
