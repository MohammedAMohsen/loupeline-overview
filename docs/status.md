# Status and roadmap

_Last updated: December 2026_

Loupeline is **in development and not yet launched**. There is no public deployment yet. The backend is built in numbered slices; 23 of the 27 planned slices are finished, each one tested, reviewed and accepted through the same gate (see [engineering.md](engineering.md)). Launch is targeted for early 2027.

## Progress in numbers

| Date | Milestone | Automated tests |
|---|---|---|
| 12 Oct 2026 | Project started from the author's reusable Django starter base | 124 (from the base) |
| 17 Oct 2026 | First periodic review of the whole system (after accounts, tenancy, team, branding) | 378 |
| 1 Nov 2026 | Second periodic review (after billing, clients, projects, files) | 1,185 |
| 21 Nov 2026 | Third periodic review (after approvals, guest portal, events, real time) | 1,753 |
| 12 Dec 2026 | Slice 12a accepted (reminders, email digests, renewals) | **2,268** |

## Built (backend)

- **Accounts:** registration, activation, JWT sign-in and refresh, logout with token blacklisting, password reset and change, email change, Google sign-in, account closing
- **Agencies (workspaces):** creation, settings, roles and permissions, invitations, members, suspension and restore when a plan shrinks
- **Branding:** logos (light and dark), colours, sender name, badge — applied per plan
- **Billing:** plans as data, trial, subscription life cycle, upgrades and downgrades, renewal invoices before a period ends, manual payment activation, receipts in two languages, the platform owner's dashboard
- **Clients, guest reviewers and projects**, with archiving and plan limits
- **Files and versions:** direct signed uploads, real content-type detection, fingerprinting, previews with colour profiles, comparison, downloads, deletion with storage clean-up
- **Approval flows:** stages, reviewers, due dates, templates, rounds per version, decisions, automatic stage progression, final approval and version locking
- **Guest portal:** personal links, one-time email codes, guest sessions, the guest's files, versions, decisions, comments and bell
- **Comments:** pinned comments on a point, area or whole page, drawing shapes (rectangle, ellipse, line, arrow), replies, internal team-only threads, a 15-minute edit window with kept revisions, resolve and reopen, bulk resolve
- **Events and real time:** catch-up after a disconnect, WebSocket connections for team and guests, presence, "typing" indicator, live bell
- **Approval certificates:** PDF in English and Arabic with QR code and SHA-256 file fingerprint, generated in the background with retries, unchangeable once ready, downloadable by the team and by guests who received the approved version, and a public verification endpoint
- **Notifications:** in-app bell and email in the recipient's language and the agency's identity; reminders for late reviewers with quiet hours, manager alerts, grouped comment emails, automatic resending of emails that did not go out
- **Activity log** (rows are added, never changed)
- **English and Arabic** throughout

## Remaining backend slices

- **12b** — phone notifications (Web Push)
- **13a** — agency life cycle: data export, deletion with a grace period, full clean-up of storage
- **13b** — the rest of the platform owner's dashboard, the installable portal (PWA manifest), clean-up jobs, and a way for agencies to free storage
- **14** — the public demo, in an isolated sandbox per visitor
- A final review of the whole backend, then a pre-launch hardening list

## After the backend

- The web front end (the screens in the concept mockups)
- Deployment runbook and production setup (certificates for every agency subdomain, object storage, backups with a real restore test)
- Public launch — **targeted for early 2027**
