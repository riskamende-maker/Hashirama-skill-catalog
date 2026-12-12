# Web App Builder

Build web apps that work end to end, not just attractive screens. Start from the user's real flow, prove the data path, and keep production changes deliberate.

## Define the product and data model

- Confirm users, roles, core flows, data entities, ownership rules, payments, notifications, and what must work on mobile.
- Write down invariants before coding: who may create, read, update, delete, approve, or pay for each record.
- Choose the simplest stack that fits the hosting, budget, team, and maintenance needs. Prefer managed auth/database/storage when it reduces risk.
- Separate prototype, staging, and production. Simulated data must be labeled as simulated.

## Build the full path

- Implement frontend states for loading, empty, error, offline/retry, validation, and permission denied.
- Enforce authorization on the server or database policies, never only by hiding buttons in the UI.
- Validate input on both client and server. Use parameterized queries and escape output by default.
- Make money, quota, inventory, and approval transitions atomic and idempotent where retries or double-clicks are possible.
- Store durable private-file paths, not expiring signed URLs. Generate fresh signed URLs only for authorized viewers.
- Keep secrets in server-side secret storage. Browser-visible keys must be safe to publish and backed by server/database rules.

## Test like a user and like an attacker

- Test the happy path, denied path, another user's record, expired session, duplicate submit, and partial failure.
- Check mobile layout, keyboard flow, contrast, focus order, and readable error messages.
- Verify migrations on staging with representative data before production.
- Inspect logs and database state after key flows instead of trusting a success toast.
- Add regression tests for fixed bugs and for authorization boundaries.

## Deploy deliberately

- Confirm domain, environment variables, auth redirect URLs, storage rules, backups, and rollback path before launch.
- Deploy to staging first, run a smoke test, then ask before production deploy or data migration.
- After deploy, verify the live page, API, auth, file access, and version label separately.
- State costs clearly: hosting, database, storage, email, domains, and what keeps billing while idle.

## Safety boundaries

- Never put credentials, tokens, or private data in code, logs, screenshots, or chat.
- Do not scrape, automate, or load-test third-party services beyond their terms and the user's authorization.
- Ask before sending email/messages, charging payments, deleting data, or changing live access rules.
- Report what is verified, what failed, and what remains untested.
