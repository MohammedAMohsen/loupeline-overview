# Security beyond tenant isolation

Tenant isolation is described in [tenant-isolation.md](tenant-isolation.md). This page lists the other measures in the backend today. Items marked *planned* are not built yet.

## Identity and sessions

- **Two identities that never mix.** Team members sign in with JWT (access and refresh tokens, refresh tokens blacklisted on logout) or Google sign-in. Client reviewers are guests with no account: a personal link (only its fingerprint is stored), then a six-digit code sent by email (valid 10 minutes, 5 attempts, 5 codes an hour), then an `HttpOnly`, `SameSite=Strict` session cookie scoped to their agency's subdomain. A guest cookie on a team endpoint, or a team token on a portal endpoint, is refused by the authentication layer itself.
- **Revocation.** Deactivating a guest, or changing their email, ends every link and session they have at once. A real-time connection checks the account's password and email fingerprint with every message, so a password change or a ban cuts it as it would a REST token.
- **Account lockout** after repeated failed sign-ins (also on the admin sign-in), and rate limits on sign-in, guest codes, comments, decisions, downloads and the public verification endpoint.
- **CSRF protection** on every portal request that changes something.

## Real time

- The team's WebSocket opens with a one-time ticket valid for 30 seconds, never a token in the URL. Guests connect with their session cookie, on their own agency's subdomain only.
- The `Origin` header must match the host exactly. Messages are limited in size, and the WebSocket server listens only on the local machine behind nginx.
- Audiences are computed on the server: an internal comment, or a version the guest has not received, never reaches a guest's connection.

## Files and documents

- Uploads go straight to private storage through signed URLs bound to the announced size and type; the server then checks the real content type from the bytes, the pixel and page limits, and fingerprints the file.
- Originals are never modified, and are readable only through short-lived signed links (minutes) after a permission check.
- The PDF renderer for certificates and receipts can only load the project's own fonts and images embedded in the page, never an outside URL.

## Hardening against bad input

- A malformed request from anyone — a broken header, cookie, body or token — is answered with 400 or 415 instead of a server error, and JSON bodies nested deeper than 32 levels are refused. Remaining edge cases of this kind are tracked on a pre-launch checklist.
- Errors share one shape (`detail` and a stable `code`), so the front end branches on codes, never on translated text.
- Production settings are checked with `check --deploy` in every gate and in CI.

## Dependencies and monitoring

- `pip-audit` runs in every gate and in CI. Any ignored advisory is listed by name, with the reason written next to it (for example, code in a dependency that is never executed). New Django vulnerabilities reported in December 2026 were fixed by upgrading before the slice was closed.
- New libraries are added only after their licence is checked for commercial use.
- Errors are reported to Sentry, with fixed messages and identifiers in tags so that one outage becomes one report, not thousands.

## Planned before launch

- Closing the pre-launch checklist for malformed requests.
- Production setup: TLS for every agency subdomain, a separate deploy user, backups with a real restore test, and a delay on deleting files from storage that is longer than the backup retention.
