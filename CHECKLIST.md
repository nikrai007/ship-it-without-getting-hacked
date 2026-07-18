# The One-Page Launch Checklist

Tick every box before real users — or real money — touch your app.

### 1 · Build
- [ ] No secret, key, or connection string exists anywhere in source code or git history.
- [ ] Every endpoint that returns a record checks that the logged-in user owns it.
- [ ] Row Level Security / access rules are ON for every table (Supabase, Firebase, etc.).
- [ ] No PII, password, or token is written to logs or stored in localStorage.
- [ ] Passwords are hashed with bcrypt/argon2/scrypt — never stored or returned in plaintext.
- [ ] All database queries are parameterised; all user output is escaped/sanitised.

### 2 · Pre-Deploy
- [ ] Debug mode is OFF; error responses reveal no stack traces, SQL, or file paths.
- [ ] Security headers (CSP, HSTS, X-Frame-Options, nosniff) and CSRF protection are set.
- [ ] CORS is restricted to your own frontend origin, not `*`.
- [ ] Login, signup, and reset endpoints are rate-limited; abuse-prone flows are capped.
- [ ] Every dependency is real, current, pinned in a lockfile, and free of known CVEs.

### 3 · Deploy
- [ ] Production credentials are unreachable from the dev/agent workspace; every token is scoped to one environment.
- [ ] Automated, isolated backups exist, and a restore has actually been tested.

### 4 · Features
- [ ] Server recomputes all prices; payment webhooks are signature-verified and idempotent.
- [ ] JWTs have a strong secret, an expiry, and are invalidated on logout.
- [ ] If the app uses AI: untrusted input can't hijack the model, and it has only the tools it needs.

### 5 · Operate
- [ ] Security events are logged, alerts fire on suspicious activity, and an incident runbook exists.

### 6 · Validate
- [ ] The attacker's-perspective pass (Check 12) has been run and its findings fixed.

---

*Security is a habit, not a one-time task. For anything handling real money or sensitive data at
scale, pair this with a professional human security review before launch.*
