# Design: bootstrap-foundation

## Technical Approach

Split the 18-line `src/app.js` into an importable factory (`src/app.js`) and a process entry
(`src/server.js`); `dotenv` and `listen` live only in the entry. Add root `200`, a path-less `404`,
and one 4-arg error middleware. Tests drive the factory with `supertest`, which wraps the app in
`http.createServer` and binds an ephemeral port — `3000` is never touched.

`config.yaml` `rules.design` asks for admin/user access decisions and auth sequence diagrams:
**N/A** — no auth, roles, or data model in this change.

## Decisions

| # | Decision | Choice | Rationale | Rejected |
|---|---|---|---|---|
| 1 | `AppError` signature | `new AppError(message, status = 500, code = 'INTERNAL')`; `extends Error`, sets `name`/`status`/`code`, `Error.captureStackTrace(this, AppError)` | Message-first mirrors native `Error`, so the class is substitutable and `new AppError('x')` is a safe 500/`INTERNAL`. `code` is explicit: deriving `TEAPOT` from `418` needs a ~60-entry table (`http.STATUS_CODES` returns prose). `captureStackTrace` hides the constructor frame. | `(status, message, code)`; deriving `code` from `status`. |
| 2 | 404 body & path | Inline path-less `app.use((req, res) => res.status(404).json({ error: 'Not Found', path: req.originalUrl }))`; the error middleware never sees it | The spec pins exactly two keys (`error`, `path`); the generic handler emits `error`+`code` and would need a path special-case — two drifting contracts. Requirement 4 scopes the middleware to *thrown* errors; a routing miss is not one. | `throw new AppError('Not Found', 404, 'NOT_FOUND')` plus a conditional `path` in the handler. |
| 3 | `PORT` validation | `port = Number(raw)`; accept iff `raw?.trim()` **and** `Number.isInteger(port)` **and** `1 ≤ port ≤ 65535`; else one stderr line `Invalid PORT: "<raw>". Expected an integer between 1 and 65535.` + `process.exitCode = 1`, no `listen` | `isFinite` alone accepts `3000.5` and `0`; `isInteger` rejects `NaN`/`'3000abc'`/`Infinity`, the range rejects `0` (ephemeral — breaks the documented URL) and `65536`. `exitCode` flushes stderr; `process.exit()` can truncate console writes on Windows pipes. | `Number.isFinite`; `process.exit(1)`; treating `0` as valid. |
| 4 | `EADDRINUSE` | `const server = app.listen(port, cb); server.on('error', err => { log one line; process.exitCode = 1 })` | Listen failures are **emitted**, never thrown, so `try/catch` around `listen` cannot see them (verified: `err.code === 'EADDRINUSE'`, exit `1`, only our line on stderr). One line naming the port satisfies the scenario with no stack trace. | `try { app.listen() } catch` (dead code). |
| 5 | Test layout | Exactly one file, `test/app.test.js`; helper/fixture files live outside `test/` | The runner is **Jest 30**, configured with `testMatch: ["**/test/**/*.test.js"]`. That pattern — not a Node convention — is what decides discovery: a `test/support/helper.js` cannot be picked up as a suite, and `*.spec.js` is excluded by config. One file keeps supertest's ephemeral-port setup in one place. | `node:test`; default Jest `testMatch` (`*.spec.js`, `__tests__/`); helpers under `test/`. |
| 6 | File split for `AppError` + middleware | `src/errors/app-error.js` and `src/middleware/error-handler.js`; `src/app.js` re-exports both by name | Future services will throw `AppError`; importing `src/app.js` from a route cycles with the app that mounts it. The handler is stateless and testable alone. Two ~12-line files are not a layer — a `src/config/`, DI container, or error catalog would be. | Both inline in `src/app.js`; one `src/errors/http.js` mixing class and middleware. |
| 7 | Body parsing | **No** `express.json()`/`urlencoded` now; when a body is first read, `app.use(express.json())` goes immediately before routes | No route reads a body, and under "non-`AppError` → 500" a malformed JSON body would become a 500 for a 400-class error. No HTML forms exist, so `urlencoded` is never needed. | `express.json()` "because standard". |
| 8 | Root response | `res.status(200).send('Hello World!')` (text/html); test asserts `res.text` | Keeps the body byte-exact, so "body `Hello World!`" holds. The JSON rule is scoped to 404/errors. | `res.json('Hello World!')` (text becomes `"Hello World!"`); `res.json({ message })`. |
| 9 | 500 mapping | `err instanceof AppError ? [err.status, err.code] : [500, 'INTERNAL']` | The spec says *any other* error is 500; trusting arbitrary `err.status` lets an unvetted dependency pick our public status. | `err.status ?? 500` (idiomatic, weaker contract). |

## File Layout

```
src/
  app.js                  factory: GET / -> 200 text; path-less 404; mounts errorHandler.
                          exports: default app; named AppError, errorHandler (re-exports).
  server.js               entry, side effects only: 'dotenv/config' first, PORT guard, listen,
                          server.on('error'). exports: none.
  errors/app-error.js     Error subclass with status + code. exports: AppError.
  middleware/error-handler.js  4-arg handler. exports: errorHandler.
test/app.test.js          four Jest cases, imports only '../src/app.js'. exports: none.
.env.example              PORT, MONGO_URI, JWT_SECRET placeholders (not enforced at boot).
package.json              main -> src/server.js; dev/start/test scripts; inline "jest" config
                          (transform: {}); devDeps jest@^30 + supertest@^7.
pnpm-lock.yaml            rewritten by the supertest install.
openspec/project.md       stale claims fixed: git repo exists, mongoose/bcrypt installed but
                          unused, entry point src/server.js.
```

## Contracts

```js
export class AppError extends Error { constructor(message, status = 500, code = 'INTERNAL'); }
export function errorHandler(err, req, res, next);   // arity 4 is the contract
export default app;                                   // src/app.js: express() instance
export { AppError, errorHandler };                    // named, for tests
```

| Case | Status | Content-Type | Body |
|---|---|---|---|
| `GET /` | 200 | `text/html` | `Hello World!` (no quotes) |
| unmatched | 404 | `application/json` | `{"error":"Not Found","path":"/nope"}` — two keys only |
| `AppError` | `err.status` | `application/json` | `{"error":"<message>","code":"TEAPOT"}` — no `stack`, no `path` |
| anything else | 500 | `application/json` | `{"error":"<message>","code":"INTERNAL"}` — no `stack`, no file path |

```js
// error-handler.js — the only place a status is decided
if (res.headersSent) return next(err);
const isApp = err instanceof AppError;
if (!isApp || err.status >= 500) console.error(err);
res.status(isApp ? err.status : 500)
   .json({ error: err.message || 'Internal Server Error', code: isApp ? err.code : 'INTERNAL' });
```

Process: valid `PORT` → one stdout line `Server listening on http://localhost:<port>`; invalid →
one stderr line naming `PORT`, exit `1`; `EADDRINUSE` → one stderr line naming the port, exit `1`.

## Request Flow

1. `test/app.test.js` imports `app`; supertest wraps it in `http.createServer(app)` on an ephemeral
   port per test.
2. `pnpm dev`/`pnpm start` → `src/server.js`: `import 'dotenv/config'` runs **before** `./app.js` is
   evaluated (static imports evaluate in source order) → `PORT` guard → `listen` → `on('error')`.
3. Routes match in registration order; `GET /` answers `200`. No match → the path-less `app.use`
   writes `{ error, path }` itself.
4. Sync throws **and** async rejections reach `errorHandler`: Express 5's router attaches
   `ret.then(noop, err => next(err))`, so no `try/catch` or `express-async-errors` is needed. Arity
   4 is how Express recognises the handler.
5. Order is load-bearing: routes → path-less 404 → 4-arg handler. The 404 must come after all
   routes or it swallows them; the handler must be last.

## Test Plan

Runner: **Jest 30** in native ESM mode. Both pieces are already in `package.json` and neither is optional:

```json
"test": "node --disable-warning=ExperimentalWarning --experimental-vm-modules node_modules/jest/bin/jest.js",
"jest": { "testEnvironment": "node", "transform": {}, "testMatch": ["**/test/**/*.test.js"] }
```

- `transform: {}` disables `babel-jest`; without it Jest rewrites ESM to CJS and the suite dies on `export`.
- `--experimental-vm-modules` is required; without it any `import` raises `SyntaxError: Cannot use import statement outside a module`.
- Invoking `node` directly with the flag replaces `cross-env NODE_OPTIONS=...`, which is the usual Windows workaround.
- `--disable-warning=ExperimentalWarning` keeps the flag's own warning out of the output.
- Jest writes its report to **stderr**; PowerShell's `pnpm.ps1` wrapper paints that red as `NativeCommandError`. Exit code stays `0`. Trust `$LASTEXITCODE`, not the colour.

ESM has no injected globals, so every test imports the Jest API explicitly:

```js
import { describe, test, expect } from '@jest/globals';
import request from 'supertest';
import app from '../src/app.js';
```

| Case | Assertion |
|---|---|
| root | `await request(app).get('/')` → `res.status === 200`, `res.text === 'Hello World!'` |
| unknown | `await request(app).get('/nope')` → `404`, `res.type` matches `json`, `res.body` deep-equals `{ error: 'Not Found', path: '/nope' }` |
| `AppError` | probe app: `express()` + `get('/boom', () => { throw new AppError('The pot is empty', 418, 'TEAPOT') })` + `use(errorHandler)` → `418`, body deep-equals `{ error: 'The pot is empty', code: 'TEAPOT' }` |
| unexpected | probe with a sync throw and an `async` throw → `500`, `res.body.code === 'INTERNAL'`, no `stack` key, no `.js` substring in `JSON.stringify(res.body)` |

Crux: tests import only `../src/app.js`; nothing under `test/` imports `src/server.js` (that would bind a
port and collide across suites). `supertest` drives the app through `http.createServer(app)` on an
ephemeral port, so no port is ever hardcoded. `pnpm test` must exit `0` with four passing.

TDD note: the first RED is real and already verified — `test/app.test.js` importing `../src/app.js`
fails today with `does not provide an export named 'default'`. Write the root and unknown cases
first, get them green, then the two error cases.

## Rollback and Risk

`git checkout -- src/app.js package.json openspec/project.md && git clean -fd src/errors src/middleware test .env.example`
restores the tree; nothing is deployed, no data exists. Dominant risk: the `dev` regression — after
the split, `pnpm dev` still pointing at `app.js` serves nothing and **no test catches it**. Mitigate
by landing the `app.js` split, `src/server.js`, and the `package.json` script edit in one atomic
commit, then verifying with a real request. Also: `node --watch` spawns a child that owns the port,
so an automated check must kill the port owner
(`Get-NetTCPConnection -LocalPort 3000 -State Listen | % { Stop-Process -Id $_.OwningProcess -Force }`)
rather than the wrapper PID — that is how `pnpm dev` is verified without leaving a zombie.
`openspec/project.md` is stale and must be corrected here or it misleads the next phase. supertest
rewrites `pnpm-lock.yaml` (review noise only); `mongoose`/`bcrypt` stay untouched.

`pnpm dev` acceptance: it stays the daily command, retargeted to `node --watch ./src/server.js`,
and its server answers `GET /` → `200 Hello World!`.

## Implementation Order

1. `src/errors/app-error.js` — class only, nothing imports it yet.
2. `src/middleware/error-handler.js` — imports `AppError`, still unwired.
3. **Atomic:** rewrite `src/app.js` (strip dotenv/PORT/listen, `export default`, path-less 404,
   mount + re-export) **+** create `src/server.js` **+** `package.json` `main`/`dev`/`start`.
   Verify: `pnpm dev` → `GET /` 200; `node --input-type=module -e "const m=await import('./src/app.js'); console.log(typeof m.default)"`
   → `function` with no `injected env` banner; `$env:PORT=''; node src/server.js` → non-zero + `PORT`.
4. **Atomic:** `test/app.test.js` (four cases) + confirm the already-present `"test"` and `"jest"` keys.
   Runner infrastructure already landed: `jest@^30`, `supertest@^7`, `transform: {}`, and the
   `--experimental-vm-modules` invocation. Verify `pnpm test` exits `0` with four passing. Tests cannot
   land earlier: before step 3 nothing can import the app (RED is the verified
   `does not provide an export named 'default'`).
5. `.env.example`; confirm `.gitignore` still lists `.env`.
6. `openspec/project.md` corrections — no code impact, safe last.
7. Full spec Verification block (`Select-String` greps, both boot paths) — `sdd-verify`'s job; steps
   3–4 each run their subset.
