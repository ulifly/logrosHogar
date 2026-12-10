# Proposal: bootstrap-foundation

## Intent

`src/app.js` loads dotenv and calls `app.listen` at import time, exporting nothing: no test
can import it, and any import binds port 3000 (a test runner executes each suite in its own
process → `EADDRINUSE`). Split an app factory from a server bootstrap. No auth, roles, or data-model impact.

## Scope

### In Scope — per file

| File | Intent |
|---|---|
| `src/app.js` | Remove dotenv, `PORT`, `listen`; add `export default app`, `AppError` (status+code), one 4-arg error middleware (`err instanceof AppError` → its status/code, anything else → `500`/`INTERNAL`), path-less 404 `app.use`; keep `GET /` → `'Hello World!'`; always `res.status(n).json(...)`; named-export `AppError` and the middleware so tests can drive them. |
| `src/server.js` (new) | `import 'dotenv/config'` first; fail fast on missing `PORT`; `app.listen` + `EADDRINUSE` handler. |
| `package.json` | `main` → `src/server.js`; `dev` → `node --watch ./src/server.js`; add `start` (`node ./src/server.js`), `test` (Jest 30 in ESM mode); devDeps `jest@^30` + `supertest@^7` (both already installed). |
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

- `node:test` — Node 24's built-in runner, originally selected; replaced by Jest 30 at the user's
  request on 2026-12-10 (see Amendment).
- vitest — rejected: the user standardised on Jest, and a second runner duplicates both.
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
| `*.spec.js` silently skipped | Med | `testMatch` is `**/test/**/*.test.js`; a `.spec.js` is never collected |
| Unused mongoose/bcrypt break installs | Low | Touch neither; no bcrypt rebuild |

## Rollback

`git checkout -- src/app.js package.json openspec/project.md && git clean -fd src test .env.example`
— no users or data.

## Success Criteria

- [ ] `pnpm test` exits 0, ≥3 tests pass.
- [ ] Importing `src/app.js` yields a function and binds no port.
- [ ] `pnpm dev` and `pnpm start` serve `GET /` → 200; `GET /nope` → 404 JSON.
- [ ] Missing `PORT` → clear message, non-zero exit.
- [ ] No `listen`/`dotenv` in `src/app.js`; `main` = `src/server.js`.

## Amendment — 2026-12-10

The test runner changed after this proposal was accepted. Recorded here rather than rewritten
away, so the reasoning trail stays intact and a reader can see *why* the runner is Jest.

| Item | Original | Now | Why |
|---|---|---|---|
| Runner | `node:test` (`node --test`) | Jest 30, ESM mode (`node --experimental-vm-modules node_modules/jest/bin/jest.js`) | User requirement; Jest was already in the repo's devDependencies |
| Jest config | — | inline `"jest"` key: `testEnvironment: node`, `transform: {}`, `testMatch: ["**/test/**/*.test.js"]` | `transform: {}` is mandatory for ESM; explicit `testMatch` keeps discovery deterministic |
| Dev deps | `supertest@^7` only | `jest@^30` + `supertest@^7` (installed: `jest@30.5.2`, `supertest@7.3.2`) | — |
| Error mapping | `err.status ?? 500` | `err instanceof AppError` → its status/code; anything else → `500`/`INTERNAL` | Spec requirement 4: an unvetted dependency must not choose our public status (design decision 9) |
| Ambiguous statuses | inherited from `err.status` | `AppError` only | Same reason; a library error with a stray `.status` cannot impersonate ours |
| Coverage | none | none — still no coverage tool | `c8` remains rejected by the user |

Unchanged by this amendment: scope, capability `http-foundation`, commit granularity, and the
`strict_tdd` flip staying out of scope.
