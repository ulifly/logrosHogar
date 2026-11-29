# Proposal: bootstrap-foundation

## Intent

`src/app.js` loads dotenv and calls `app.listen` at import time, exporting nothing: no test
can import it, and any import binds port 3000 (`node --test` is one process per file →
`EADDRINUSE`). Split an app factory from a server bootstrap. No auth, roles, or data-model impact.

## Scope

### In Scope — per file

| File | Intent |
|---|---|
| `src/app.js` | Remove dotenv, `PORT`, `listen`; add `export default app`, `AppError` (status+code), one 4-arg error middleware (`err.status ?? 500`, `err.code ?? 'INTERNAL'`), path-less 404 `app.use`; keep `GET /` → `'Hello World!'`; always `res.status(n).json(...)`. |
| `src/server.js` (new) | `import 'dotenv/config'` first; fail fast on missing `PORT`; `app.listen` + `EADDRINUSE` handler. |
| `package.json` | `main` → `src/server.js`; `dev` → `node --watch ./src/server.js`; add `start` (`node ./src/server.js`), `test` (`node --test`); devDep `supertest@^7`. |
| `.env.example` (new) | `PORT`, `MONGO_URI`, `JWT_SECRET` placeholders; not enforced at startup. |
| `test/app.test.js` (new) | `GET /` 200, unknown 404, `AppError` → its status; supertest, no port. |
| `openspec/project.md` | Fix stale claims: git repo exists, mongoose/bcrypt installed (unused), entry point `src/server.js`. |

`import 'dotenv/config'` (dotenv 18.0.10) loads `.env` without a banner — that subpath defaults
to `quiet: true`, so `DOTENV_CONFIG_QUIET` is unnecessary. It reads `cwd`, so scripts run from
the repo root.

### Out of Scope

Auth, JWT, bcrypt, Mongoose models/connection, domain logic (tasks, reminders, achievements,
points), linting, TypeScript, Docker, CI, coverage tooling (`c8` rejected; native
`--experimental-test-coverage` not wired), `config.yaml` strict-TDD flip.

## Capabilities

- **New** `http-foundation`: root 200, unknown route 404 JSON, thrown/`AppError` → status + code JSON.
- **Modified**: None.

## Alternatives Rejected

- vitest — duplicates Node 24's runner, needs config.
- `src/config/env.js` — validates one variable; promote when `MONGO_URI` is required.
- `c8` — user-rejected; the native flag adds no dependency.
- `listen` in `app.js` — unimportable, binds a port per test file.
- `app.use('*')` — throws in Express 5.

## Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| `dev` still targets `app.js` → serves nothing | High | Same-commit edit; boot check |
| ESM hoisting hides env | Med | `dotenv/config` first |
| Test imports `server.js` → real port | Med | Tests import only `app.js` |
| `*.spec.js` silently skipped | Med | All tests `*.test.js` |
| Unused mongoose/bcrypt break installs | Low | Touch neither; no bcrypt rebuild |

## Rollback

`git checkout -- src/app.js package.json openspec/project.md && git clean -fd src test .env.example`
— no users, data, or migrations.

## Dependencies

`supertest@^7`, dev only. No runtime dependency added.
## Success Criteria

- [ ] `pnpm test` exits 0, ≥3 tests pass.
- [ ] Importing `src/app.js` yields a function, binds no port, no dotenv banner.
- [ ] `pnpm dev` and `pnpm start` serve `GET /` → 200; `GET /nope` → 404 JSON.
- [ ] Missing `PORT` → clear message, non-zero exit.
- [ ] No `listen`/`dotenv` in `src/app.js`; `main` = `src/server.js`.
