# Status and roadmap

_Last updated: 1 January 2027_

Loupeline is **in development and not launched**. There is no public deployment.

| | Stage | What it covers | State |
|---|---|---|---|
| **Build** | 1. Idea & Brand | The problem, the rules, the logo | Done |
| | 2. System Architecture | Design documents and decision records | Done |
| | 3. Backend & API | All 27 planned slices, then a final review of the whole backend | **Complete** (28 December 2026) |
| | 4. UX/UI & Frontend | The visual identity and every screen | **Next**, not started |
| **Release** | 5. Testing & Review | The whole journey tested through the screens, on real devices | Planned |
| | 6. Demo & Beta | The public demo, and a trial with the first agencies | Planned |
| | 7. Public Launch | Production setup and public release | Planned, no date yet |
| | 8. Improve & Grow | Feedback and new features | After launch |

## Milestones

| Date | Milestone | Automated tests |
|---|---|---|
| 12 Oct 2026 | Project started from the author's reusable Django starter base | 124 (from the base) |
| 17 Oct 2026 | First periodic review of the whole system (after accounts, tenancy, team, branding) | 378 |
| 1 Nov 2026 | Second periodic review (after billing, clients, projects, files) | 1,185 |
| 21 Nov 2026 | Third periodic review (after approvals, guest portal, events, real time) | 1,753 |
| 20 Dec 2026 | Fourth periodic review (after comments, certificates, reminders, phone notifications) | 2,366 |
| 23 Dec 2026 | Fifth periodic review (after the agency life cycle and the platform dashboard) | 2,639 |
| 28 Dec 2026 | Backend closed, after the public demo and the final review | 2,762 |
| 1 Jan 2027 | Clearer admin pages for the platform owner | **2,797** |

## Built (backend)

Everything below works on the server and is tested. None of it has a screen yet.

- **Accounts:** registration, activation, JWT sign-in and refresh, logout with token blacklisting, password reset and change, email change, Google sign-in, account closing
- **Agencies (workspaces):** creation, settings, roles and permissions, invitations, members, suspension and restore when a plan shrinks
- **Branding:** logos (light and dark), colours, sender name, badge, applied per plan
- **Billing:** plans as data, trial, subscription life cycle, upgrades and downgrades, renewal invoices before a period ends, manual payment activation, receipts in two languages
- **Clients, guest reviewers and projects**, with archiving and plan limits
- **Files and versions:** direct signed uploads, real content-type detection, fingerprinting, previews with colour profiles, comparison, downloads, deletion, and a list of an agency's files by size so it can free storage
- **Approval flows:** stages, reviewers, due dates, templates, rounds per version, decisions, automatic stage progression, final approval and version locking
- **Guest portal:** personal links, one-time email codes, guest sessions, the guest's files, versions, decisions, comments and bell, and a web app manifest so each portal can be installed under the agency's name and icon
- **Comments:** on a point, area or whole page, drawing shapes (rectangle, ellipse, line, arrow), replies, internal team-only threads, a 15-minute edit window with kept revisions, resolve and reopen, bulk resolve
- **Events and real time:** catch-up after a disconnect, WebSocket connections for team and guests, presence, "typing" indicator, live bell
- **Approval certificates:** PDF in English and Arabic with QR code and SHA-256 file fingerprint, downloadable by the team and by guests who received the approved version, and a public verification endpoint
- **Notifications:** in-app bell, email in the recipient's language and the agency's identity, and Web Push to phones and browsers; reminders for late reviewers with quiet hours, manager alerts, grouped comment emails, automatic resending of what did not go out
- **Agency life cycle:** data export as a ZIP file, deletion with a 30-day read-only period during which the owner can change their mind, then a full clean-up of rows and storage
- **Platform owner's dashboard:** agencies, invoices, plans and prices, filters and statistics
- **Public demo:** a private sandbox for each visitor, with two fictional agencies, a switch between team and client views, and removal after two idle hours
- **Activity log:** rows are added, never changed
- **English and Arabic** throughout

## Next: UX/UI & Frontend

- The visual identity of the interface
- The team's workspace, the client portal, the marketing page and the certificate verification page
- The parts of phone notifications, installation and the demo that live in the browser

The [concept mockups](../README.md#concept-mockups) show the direction, not the final design.

## Then: release

- **Testing & Review:** the full journey from upload to certificate, through the real screens, in both languages, on phones and computers
- **Demo & Beta:** the public demo opens, and the first agencies try the product
- **Public Launch:** certificates for every agency subdomain, object storage, backups with a real restore test, then the public release. A date will be announced when the product is ready
- **Improve & Grow:** changes based on feedback, and new features after version 1
