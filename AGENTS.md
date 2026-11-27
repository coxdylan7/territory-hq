# Territory

## Scope
Territory HQ and Portal monorepo, Supabase PostgreSQL, and two Netlify sites.

## Commands
- Tests: `npm test`
- Real PostgreSQL tests: `npm run test:postgres`
- Both builds: `npm run build:all`
- Full verification: `npm run verify`
- Diff checks: `npm run check:diff`

## Working rules
- Do not read or modify `.env` files or expose credentials and connection strings.
- Preserve `Territory-Client-Test-Guide.pdf` unless explicitly asked to edit it.
- Keep browser API calls same-origin under `/api/*`; database access stays server-side.
- Preserve cookie security, CSRF, CORS, RLS, owner isolation, idempotency, security headers, and `SKIP_SCHEMA=1` in production.
- Use Supabase transaction pooling on port 6543 with postgres.js `prepare: false`.
- Apply migrations through the documented preflight, backup, verification, and rollback process.
- A green build is not a deployment: verify both exact Netlify deploys, live health, database-backed routes, and authenticated flows when approved credentials exist.
