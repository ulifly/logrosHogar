# Proposal: bootstrap-foundation

## Intent

`src/app.js` is 18 lines that load dotenv, call `app.listen` at import time, and export
nothing. So no test can import it (`SyntaxError: no export named 'default'`), any import
binds port 3000, and `node --test` (one process per file) would collide on `EADDRINUSE`.
Splitting an app factory from a server bootstrap — `app.js` returns a configured app,
`server.js` owns env, port, and listen — is what makes the app testable without a port.
Touches neither auth, roles, nor the data model.

## Scope

### In Scope — per file

| File | Change |
|---|---|
| `src/app.js` | Remove `dotenv` import, `dotenv.config()`, `PORT`, `app.listen`. Add `export default app`. Append minimal `AppError` (status + code), ONE 4-arg error middleware (`err.status ?? 500`, `err.code ?? 'INTERNAL'`, JSON body), and a path-less 404 fallback `app.use((req, res) => …)`. Keep `GET /` → `'Hello World!'`. Use `res.status(n).json(...)` only. Export `AppError` and the error middleware as named exports so the test can drive the real middleware; default export stays the app. |
| `src/server.js` (new) | `import 'dotenv/config'` as the FIRST import, then the app. Fail fast when `PORT` is absent (clear message, non-zero exit). `app.listen`, plus a `listen` error handler (`EADDRINUSE`) that reports and exits non-zero. |
| `package.json` | `main` → `src/server.js`; `dev` → `node --watch ./src/server.js`; add `start` → `node ./src/server.js`; add `test` → `node --test`; add devDependency `supertest@^7`. |
| `.env.example` (new) | `PORT`, `MONGO_URI`, `JWT_SECRET` placeholders, no real values. Not enforced at startup — nothing consumes them yet. |
| `test/app.test.js` (new) | `GET /` → 200; unknown route → 404; `AppError` → its own status. supertest drives the app object; no port. |
| `openspec/project.md` | Correct stale claims: git repo exists (1 commit), `mongoose`/`bcrypt` installed but unused, entry point now `src/server.js`. |

**dotenv form, precisely:** `import 'dotenv/config'` (verified against dotenv 18.0.10) loads
`.env` and prints **no** banner — the `config` subpath defaults to `quiet: true`. Neither
`dotenv.config({ quiet: true })` nor `DOTENV_CONFIG_QUIET` is needed. `.env` is read from
`process.cwd()`, so the server runs from the repo root (all scripts do).

### Out of Scope

Auth, JWT, bcrypt usage, Mongoose models/connection, domain logic (tasks, reminders,
achievements, points), linting, TypeScript, Docker, CI pipelines, coverage tooling (`c8`
rejected; Node's native `--experimental-test-coverage` exists but is not wired here), and the
`openspec/config.yaml` strict-TDD flip.

## Capabilities

### New Capabilities
- `http-foundation`: observable HTTP bootstrap contract — root route 200, unknown route 404 JSON, thrown/`AppError` mapped to status + code JSON.

### Modified Capabilities
- None.

## Alternatives Rejected

- **vitest** — duplicates Node 24's built-in runner, needs config, large dependency tree.
- **`src/config/env.js`** — validates exactly one variable now; promote it in the change that first *requires* `MONGO_URI`.
- **`c8`** — user-rejected; the native coverage flag needs no dependency.
- **Keeping `listen` in `app.js`** — unimportable by tests; binds a real port per test file.
- **`app.use('*')` for 404** — throws in Express 5 (path-to-regexp v8); path-less `app.use` is the fix.

## Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| `dev` left pointing at `app.js` → process serves nothing | High if missed | Same-commit `package.json` edit; boot check in success criteria |
| ESM hoisting hides env from later imports | Med | `import 'dotenv/config'` first; no body-level `config()` |
| A test imports `server.js` → real port bound | Med | Only `app.js` is imported in tests |
| `*.spec.js` silently skipped by `node --test` | Med | All test files named `*.test.js` |
| Unused `mongoose`/`bcrypt` break installs | Low | Touch neither; never rebuild native bcrypt |
| Stale `openspec/project.md` misleads later phases | Med | Corrected in this change |
| PORT-missing fail-fast path has no unit test | Low | Manual boot check, listed below |

## Rollback

Pure refactor of an 18-line file with no users, no data, no migrations: `git checkout -- src/app.js package.json openspec/project.md && git clean -fd src test .env.example` (or a plain `git checkout .` plus removing the three new paths), then `pnpm install --frozen-lockfile` to drop `supertest`.

## Dependencies

- `supertest@^7` — dev only. No runtime dependency added.

## Success Criteria

- [ ] `pnpm test` exits 0 with at least 3 passing tests.
- [ ] `import('./src/app.js')` resolves a function, binds no port, and emits no dotenv banner.
- [ ] `pnpm dev` and `pnpm start` both serve `GET /` → 200.
- [ ] `GET /nope` → 404 with a JSON body.
- [ ] Missing `PORT` → clear message and non-zero exit.
- [ ] `src/app.js` contains no `listen` and no `dotenv`; `package.json` `main` is `src/server.js`.
