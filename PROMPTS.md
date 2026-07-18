# The 12 Prompts

Copy-paste each block into your AI coding agent (Claude Code, Codex, Jules, Gemini CLI, Cursor,
Copilot, Replit, Lovable, Bolt, v0, Emergent, Devin, Junie, etc.). Run them **in order**.

For the full context, "why it matters" notes, and references, see the
[whitepaper PDF](./Ship-It-Without-Getting-Hacked-v1.0.pdf).

---

## Phase 1 · BUILD

### Check 01 — Secret & Credential Sweep

```text
Do a full secret-safety pass across the entire codebase before deploy.

1. Find every API key, password, token, database URL, JWT secret and OAuth
   secret in the code. NO secret may exist as a string literal anywhere —
   not in config, utilities, comments, or test files. Move each to an
   environment variable and confirm nothing is left inline.

2. Check specifically: Supabase (service_role key must NEVER be client-side;
   anon key only if Row Level Security is ON for every table). Stripe (only
   the publishable key ships to the client; secret key stays server-only).
   MongoDB/Postgres URIs, and any third-party key (OpenAI, SendGrid, Twilio,
   AWS, Firebase) -> env vars only.

3. Frontend exposure: no sensitive value may use a NEXT_PUBLIC_ or
   REACT_APP_ prefix. List every var currently exposed to the browser and
   confirm each is genuinely public-safe.

4. Confirm .env is in .gitignore. Create a .env.example listing every
   required variable with placeholder values and no real secrets.

5. Check console output, error handlers and API responses — none may print
   or return a secret, token or connection string.

6. If any secret was ever hardcoded, it is still in git history. Add a README
   note to ROTATE every previously hardcoded secret immediately.

Show me a table of every secret found, where it was, and what you moved it to.
```

---

### Check 02 — Access Control & IDOR

```text
Audit every read and write path for broken access control and IDOR.

1. List every API endpoint and protected route. For each, confirm auth
   middleware runs BEFORE any data is returned.

2. IDOR check: for every endpoint that accepts a user_id, order_id,
   document_id or similar from the client, verify the code checks that the
   logged-in user actually OWNS that record before returning or modifying it.
   Show me each endpoint and the exact ownership check that guards it.

3. Object references: replace guessable sequential IDs in URLs with
   non-enumerable identifiers (UUIDs) where records are user-scoped, OR
   confirm every access is ownership-checked regardless.

4. Row Level Security: if using Supabase/Firebase/any RLS-capable DB, confirm
   RLS or security rules are ENABLED and correct on every table. Write a test
   proving a query for another user's row returns nothing, not their data.

5. Mass assignment: confirm no endpoint lets a user set fields they shouldn't
   (role, is_admin, account_balance, owner_id) via the request body.

For each issue: the vulnerable endpoint, how an attacker exploits it, and the fix.
```

---

### Check 03 — Personal Data Flow Audit

```text
Audit how user personal data moves through this app, end to end.

1. Map every collection point — emails, phones, passwords, names, addresses,
   DOB, payment info, IP, device data. For each, trace where it goes next.

2. Clean all logs: check every console.log, logger, print and error handler.
   If any emit user PII, tokens or secrets, redact to "[REDACTED]" or remove
   the log. Error handlers must not dump request/response bodies.

3. Third-party audit: for every analytics, error-tracking, email, payment and
   AI/LLM integration, list exactly what user fields are sent. Strip anything
   the service does not strictly need.

4. Passwords: confirm hashing with bcrypt/argon2/scrypt before storage. No
   plaintext password may be stored, logged, returned, or sent anywhere but
   the hashing function.

5. Storage: sensitive cookies need httpOnly + secure + sameSite. No PII or
   auth token in localStorage.

6. Response filtering: no endpoint returns more than the client needs — no
   password hashes, internal IDs, or other users' fields.

7. Deletion: confirm users can delete their account and data; if not, add a
   flow that removes or anonymises all personal data.

Give me a map: data collected, where stored, where sent externally, what you fixed.
```

---

### Check 04 — Input, Injection & Output Handling

```text
Audit every input and output path for injection and unsafe rendering.

1. SQL injection: find every database query. Replace any query built by
   string concatenation or interpolation with parameterised queries /
   prepared statements. Cover search, filters, sort params and login forms.

2. NoSQL / query injection: if using MongoDB or similar, confirm user input
   can't inject operators ($gt, $ne, $where) via request bodies or params.

3. XSS: find everywhere user input is rendered into HTML. Confirm output is
   escaped/sanitised. Flag any use of dangerouslySetInnerHTML, innerHTML, or
   v-html with unsanitised data. Cover usernames, bios, comments, filenames.

4. Command / template injection: confirm no user input reaches a shell
   command, eval, or server-side template unsanitised.

5. File uploads: validate file type by content (not just extension) and
   enforce a size limit SERVER-SIDE. Store uploads outside the web root and
   serve them without execute permission, ideally from a separate domain/CDN.

6. Validate and normalise all input on the server — never trust client-side
   validation alone.

For each finding: the vulnerability, its location, an example exploit, the fix.
```

---

## Phase 2 · PRE-DEPLOY

### Check 05 — Pre-Deploy Production Audit

```text
This app is about to deploy. Run every check below and fix what fails.

1. Env vars: every required variable is referenced safely and the app REFUSES
   to start if a critical one (DB URL, API keys, auth secret) is missing —
   no silent insecure fallback.

2. Debug removal: strip debugging console.logs, commented-out code, and any
   test-only endpoints (/test, /debug, /admin-backdoor, /seed-data) and
   hardcoded test credentials. Debug mode defaults to OFF.

3. Error handling: no client error response includes stack traces, SQL, file
   paths or internal info. Return a generic message + correlation ID; log
   details server-side. Confirm the app fails CLOSED, not open.

4. Security headers on every response: X-Content-Type-Options: nosniff,
   X-Frame-Options: DENY, Strict-Transport-Security (max-age >= 1 year),
   and a Content-Security-Policy restricting scripts to your domain. On
   Express, add helmet. Confirm CSRF protection on state-changing routes.

5. CORS: not set to * unless the API is genuinely public. Restrict to your
   frontend origin(s).

6. Database: TLS/SSL enforced in production, no default credentials, no DB
   port open to the internet without auth.

List every check, pass/fail, and exactly what you changed.
```

---

### Check 06 — Rate Limiting & Abuse Prevention

```text
Audit the app for abuse and add rate limiting where missing.

1. Auth endpoints: add rate limiting to login, signup, password reset and
   OTP. Baseline: 5 login attempts/min/IP, 3 password resets/hour. Add
   exponential backoff or lockout on repeated failures.

2. Enumeration: login and password-reset responses must not reveal whether an
   email exists (same message + timing for valid and invalid accounts).

3. Resource abuse: add per-user quotas to file uploads (count + total size),
   messaging/comments (spam), and any endpoint that calls a paid external
   API (email, SMS, LLM). Cap request body size globally.

4. Business logic: check promo codes, referrals, free trials and credits for
   infinite reuse. Each should be single-use or hard-capped and enforced
   server-side.

5. Global protection: add a sensible per-IP request ceiling and confirm the
   app sits behind rate limiting at the edge/proxy if available.

Show me every endpoint, its current limit, and the limit you applied.
```

---

### Check 07 — Supply Chain & Dependency Audit

```text
Audit this app's dependencies and build supply chain.

1. Verify every dependency in package.json / requirements.txt / etc. resolves
   to a REAL, actively maintained package. Flag anything obscure, recently
   created, or with very low download counts — it may be a typo-squat or a
   hallucinated name. List each one you couldn't confidently verify.

2. Run the ecosystem audit (npm audit / pip-audit / equivalent). List every
   known vulnerability, its severity, and the safe version to upgrade to.
   Apply non-breaking upgrades.

3. Confirm a lockfile exists and is committed, pinning exact versions. Flag
   floating ranges (^, ~, *) on security-sensitive packages.

4. Remove unused dependencies — every extra package is attack surface.

5. Check for secrets or tokens accidentally committed in CI config, Docker
   files, or build scripts, and confirm the build doesn't pull code from
   untrusted or unpinned sources.

Give me: unverifiable packages, known CVEs with fixes, and lockfile status.
```

> **Slopsquatting:** when an AI recommends a plausible-but-nonexistent package name and an
> attacker has already published malware under that exact name. Always confirm a package exists
> and is trusted before it enters your build.

---

## Phase 3 · DEPLOY

### Check 08 — Environment, Backups & Agent Guardrails

```text
Audit this app's environments, credentials and backups for resilience
against destructive actions — by an AI agent, a bug, or an attacker.

1. Environment separation: confirm dev/staging/production are separate, with
   SEPARATE databases and SEPARATE credentials. No production credential or
   infrastructure token may be readable from the dev workspace, config files,
   or anywhere in the repository.

2. Least privilege: list every API token and database user with its scope.
   The app's runtime DB user must not be able to DROP or TRUNCATE tables.
   Deploy/infra tokens must be scoped to a single environment. Flag and
   replace any broad token that can perform destructive operations.

3. Backups: confirm automated backups exist for the production database, that
   a RESTORE has actually been tested, and that backups are stored with
   SEPARATE credentials so no single key can delete both data and backups.
   Enable deletion protection / point-in-time recovery where the host offers it.

4. Destructive-operation gates: schema changes go through reviewed migration
   files (with dry-run where supported), never ad-hoc commands against prod.
   Seed/test/reset scripts must check the environment and REFUSE to run
   against production.

5. Rollback: deploys go through version control and CI, and the previous
   version can be restored quickly. Document the rollback steps.

Report: the environment layout, every token and its scope, backup/restore
status, and each guardrail you added.
```

> **The nine-second lesson:** in an April 2026 incident, a coding agent used an over-scoped token
> to wipe a production database *and its backups* — because the backups were reachable with the
> same credential. Guardrails must live in the architecture, not the agent's good intentions.

---

## Phase 4 · FEATURES

### Check 09 — Deep Auth & Payment Logic

> ⚠️ **Before you paste:** edit the bracketed line to describe YOUR app —
> e.g. "This app has Stripe payments and custom email/password auth." Delete the brackets.

```text
This app has [ PAYMENTS / CUSTOM AUTH / COMPLEX SERVER LOGIC ]. Deep-audit
the critical paths below.

AUTH & AUTHORIZATION:
- Every protected route runs auth middleware before doing anything.
- No IDOR: no endpoint returns a record by client-supplied ID without an
  ownership check (re-verify even after Check 02).
- Password reset tokens: random, single-use, expire in <= 15 min, tied to one
  user and invalidated after use.
- JWT: strong signing secret from env, enforced expiry, alg pinned (reject
  alg:none), and a logout/blacklist path. Confirm tampered tokens are rejected.

PAYMENT LOGIC:
- Server independently calculates totals, tax and discounts. Reject any
  price, quantity or discount value taken from the request body.
- Verify webhook signatures from the payment provider on every callback,
  and make webhook handlers idempotent (a replayed event must not double-
  credit or double-charge).
- Confirm payment status is verified SERVER-SIDE before unlocking paid
  features. Check for negative amounts, stacked discounts, trial restarts,
  and self-referral loops. Check for race conditions on balance updates.

SESSIONS:
- Session tokens rotate on login, expire, and are cleared on logout.

For each issue: the vulnerability, its location, how an attacker exploits it, the fix.
```

---

### Check 10 — AI / LLM Feature Security

> Skip this check if your app has no AI features.

```text
This app uses an LLM / AI agent. Audit it against the OWASP LLM Top 10.

1. Prompt injection: identify every place untrusted content reaches the model
   (user messages, uploaded files, retrieved documents, fetched web pages).
   Confirm system instructions are separated from user content and that
   retrieved data cannot override the system prompt. Add input filtering for
   obvious injection patterns.

2. Excessive agency: list every tool/function the model can call. Confirm each
   is the minimum needed, scoped to the current user's permissions, and that
   any high-impact action (delete, pay, email, external call) requires an
   explicit server-side check or human approval — never the model's word alone.

3. Insecure output handling: wherever model output is rendered as HTML, used
   in a DB query, executed as code, or placed in a shell command, sanitise it
   as untrusted input. Never eval or auto-run raw model output.

4. Sensitive disclosure: confirm the system prompt and any secrets/keys can't
   be extracted by asking the model, and that responses don't leak other
   users' data from shared context or vector stores.

5. Unbounded consumption: add per-user rate/token limits so the AI feature
   can't be abused to run up cost or cause denial of service.

For each finding: the risk, where it is, an example attack, and the fix.
```

---

## Phase 5 · OPERATE

### Check 11 — Logging, Monitoring & Incident Readiness

```text
Add a minimum viable detection-and-response layer to this app.

1. Security event log: record login success/failure, password changes,
   role/permission changes, payment events, bulk data exports and all admin
   actions — each with timestamp, acting user ID and IP. The log itself must
   contain NO passwords, tokens, or unnecessary PII.

2. Alerts: notify me (email or webhook) on: repeated failed logins per
   account/IP, a spike in 401/403/500 responses, an unusual traffic surge,
   creation of a new admin account, and any mass data export.

3. Log protection: logs are centralised or append-only, have a retention
   period, and are never publicly accessible. If an error tracker (e.g.
   Sentry) is used, confirm it scrubs PII before sending.

4. Health monitoring: add an uptime check with alerting so downtime or
   defacement is noticed within minutes, not by users.

5. Incident runbook: create INCIDENT.md documenting, step by step: how to
   rotate every secret, revoke all active sessions, take the app offline,
   restore the latest backup, and what to tell affected users (including any
   legal notification duty in my jurisdiction).

Report: what is now logged, what alerts exist, and where the runbook lives.
```

---

## Phase 6 · VALIDATE

### Check 12 — The Attacker's Perspective Pass

> Run this last. Re-run it after any major feature ships.

```text
Think like an attacker trying to break this app. Test these paths and fix
what you find. Prioritise data theft and unauthorised access first.

1. ID manipulation: for every endpoint taking a user/order/document ID, try
   changing it to another user's ID. Does the app verify ownership? Report
   any endpoint that leaks data.

2. Auth bypass: does any endpoint work with no token, an expired token, or a
   malformed/tampered token? Are there default admin accounts with known
   credentials?

3. Privilege escalation: can a normal user reach admin functions by guessing
   URLs or editing their role in the JWT/session? Role checks must be
   server-side, not just hidden UI.

4. Feature abuse: test rate limits on signup (mass accounts), messaging
   (spam), uploads (storage fill), API calls (DoS), promo/referral (infinite use).

5. Injection: put JavaScript and SQL payloads into every text field — names,
   bios, comments, search, filenames. Report anything that executes.

6. Internal exposure: check for an exposed DB admin panel, .env via direct
   URL, .git directory, internal-only API docs (Swagger), and health/debug
   endpoints leaking system info.

7. Business logic: can I pay a negative amount, stack discounts, restart free
   trials, or refer myself? These are logic flaws, not code bugs.

For each vulnerability: what an attacker does, the damage, and fix it immediately.
```

---

*© 2026 Nikhil Kumar · CC BY 4.0 · The prompts themselves may be used and adapted without
restriction. Not a substitute for professional security testing.*
