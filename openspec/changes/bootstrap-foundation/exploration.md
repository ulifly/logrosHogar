# Exploration — bootstrap-foundation

Explored: 2026-11-29 by `sdd-explore`.
Change: `bootstrap-foundation` (project `logroxcasax`, product Logroxc).
Scope was pre-narrowed by the user. This document does NOT expand it.

Everything below was read or executed against the real repo. Claims marked
**[verified]** were proven by running a command in this session; nothing is assumed.

---

## Current State

| Fact | Value | Evidence |
|---|---|---|
| Runtime | Node.js v24.14.1 | `node --version` **[verified]** |
| Package manager | pnpm 10.33.0 | `packageManager` field, `pnpm-lock.yaml` |
| Module system | ESM (`"type": "module"`) | `package.json:6` |
| Git | repo present, 1 commit `3eda146 first commit` | `git log --oneline` **[verified]** |
| Working tree | dirty: `package.json`, `pnpm-lock.yaml`, `src/app.js` | `git status --short` **[verified]** |
| Installed deps | `express@5.3.0`, `dotenv@18.0.10`, `mongoose@9.13.1`, `bcrypt@6.0.0` | resolved from `node_modules/.pnpm` **[verified]** |
| Missing dev deps | `supertest` MISSING, `c8` MISSING | `node_modules` probe **[verified]** |
| `.env` | `PORT=3000` only | file read **[verified]** |
| `.env.example` | does not exist | directory listing **[verified]** |
| `.gitignore` | `.env`, `/dist`, `/node_modules` | file read **[verified]** |

### `package.json` — exact anchors

- Line 5: `"main": "APP.js"` → file does not exist. Wrong.
- Line 6: `"type": "module"` → correct, keep.
- Line 8: `"dev": "node --watch ./src/app.js"` → will silently stop starting a server after the split.
- No `"test"`, no `"start"`, no `devDependencies`.

### `src/app.js` — exact anchors (18 lines)

| Line(s) | Content | Verdict |
|---|---|---|
| 1 | `import express from 'express';` | keep |
| 2 | `import dotenv from 'dotenv';` | remove — env loading moves to server |
| 4 | `dotenv.config();` | remove — side effect at import time |
| 6 | `const PORT = process.env.PORT;` | remove — server concern |
| 7 | `const app = express();` | keep |
| 10-12 | `app.get('/', ...)` → `'Hello World!'` | keep (test target) |
| 15-18 | `app.listen(PORT, ...)` | remove — server concern |
| — | **no `export` at all** | **blocker for tests** |

**[verified]** `import app from './src/app.js'` currently throws
`SyntaxError: The requested module ... does not provide an export named 'default'`.
So `export default app` is a hard prerequisite for any test, not a nice-to-have.

**[verified]** Importing the current `src/app.js` for side effects starts a real
listener: it printed `Server is running on http://localhost:3000`. Any test file
that imports it would bind port 3000 — and because `node --test` runs each test
file in its own child process (default `--test-isolation=process` **[verified]**
from `node --help`), two such files collide with `EADDRINUSE`.

### Docs drift (do not trust blindly downstream)

`openspec/project.md` is stale: it says "not a git repository", "no mongoose, no bcrypt",
and "entry point `src/app.js` (one line)". All four are now false. `sdd-spec` / `sdd-design`
must treat the table above as source of truth.

---

## Affected Areas

- `src/app.js` — strip dotenv/PORT/listen, add `export default app`, append 404 handler + error middleware.
- `src/server.js` — **new**. Env load, PORT guard, listen, startup failure handling.
- `package.json` — line 5 `main`, line 8 `dev`, add `start` / `test` / `test:coverage`, add `devDependencies`.
- `.env.example` — **new**. `PORT`, `MONGO_URI`, `JWT_SECRET`, no real values.
- `test/app.test.js` — **new**. `GET /` → 200, unknown path → 404.
- `openspec/config.yaml` — `testing.strict_tdd: true`, `testing.test_command: "pnpm test"`, `rules.apply.tdd: true`.
- `.gitignore` — only if a coverage tool writes an artifact dir.

Not touched (explicitly out of scope): auth, JWT, Mongoose models, task/achievement/points domain,
any MongoDB connection.

---

## Approaches

### Fork 1 — Test runner: `node:test` vs `vitest`

**A. `node:test` (built-in)**

- Pros: zero runner dependency; already present in Node 24; `node --test` discovers files with no config; works natively with ESM and `"type": "module"`; the split app factory is all supertest needs.
- Cons: no watch-mode DX as polished as vitest; assertion errors are plainer; coverage is a separate concern.
- Effort: Low.

**B. `vitest`**

- Pros: watch mode, better diffing, built-in coverage and mocking, familiar to many.
- Cons: pulls a large Vite/Rollup dependency tree into a project that currently has 4 deps; needs a config file; duplicates a capability Node already ships; "Do not adopt both" (already recorded in `openspec/project.md`).
- Effort: Medium.

**Recommendation: A (`node:test`).** The only reason to pay for vitest is watch-mode ergonomics or heavy mocking, and this change needs neither. `node --test` is native, and `node --watch --test` already covers the watch case.

Verified discovery behaviour for Node 24.14.1 **[verified by running a fixture tree]**:

| File | Discovered? |
|---|---|
| `src/a.test.js` | yes |
| `d.test.js` (root) | yes |
| `test/c.js` | yes (`**/test/**/*.js`) |
| `test/support/helper.js` | **yes** — executed as a test file, counted as a passing test with 0 subtests |
| `src/b.spec.js` | **no** — `*.spec.js` is NOT a default pattern |
| `node_modules/fake/z.test.js` | no — `node_modules` is excluded |

Consequences for the design: name test files `*.test.js`; do not rely on `.spec.js`;
do not put helper/fixture modules under `test/` unless you accept them being executed as test files.

### Fork 2 — Where dotenv lives

**A. `dotenv.config()` in the `server.js` module body**

- Pros: obvious, one call.
- Cons: **broken by ESM hoisting.** All static imports evaluate before the module body, so any imported module that reads `process.env` at module scope sees `undefined`. **[verified]**: with `import dotenv from 'dotenv'` followed by `console.log(process.env.PORT)` before `dotenv.config()`, the log printed `undefined` and only the post-`config()` log printed `3000`. The first Mongo-connection module or JWT module will hit exactly this.
- Effort: Low, but a latent bug.

**B. `import 'dotenv/config';` as the first import in `server.js`**

- Pros: one line; ordering is correct by ESM spec (static imports evaluate in source order), so later imports already see the env; subpath export exists in dotenv 18. **[verified]**: `import 'dotenv/config'` printed `PORT= 3000`.
- Cons: no validation; `dotenv/config` reads `.env` from `process.cwd()`, so the server must be started from the repo root (all current scripts do).
- Effort: Low.

**C. `src/config/env.js` — load + validate + export a frozen config object**

- Pros: single typed contract; validation in one place; grows cleanly for `MONGO_URI` / `JWT_SECRET`.
- Cons: for this change it validates exactly one variable — ceremony. And it invites the trap below.
- Effort: Medium for one variable.

**Recommendation: B for this change.** One line, ordering-correct, no module to maintain. Promote to C in the change that first *requires* `MONGO_URI` (the Mongo connection change), where validation finally has more than one input.

**Trap to avoid in either case:** do NOT validate `MONGO_URI` and `JWT_SECRET` as required now. Nothing consumes them in this change. Requiring them would force every developer to invent fake values or the server refuses to boot — a self-inflicted startup failure. `.env.example` documents them; validation does not enforce them yet.

**dotenv v18 behaviour that matters** **[verified]**: every `config()` call prints
`◇ injected env (N) from .env` unless suppressed. Suppression works two ways, both verified:
`dotenv.config({ quiet: true })` or `DOTENV_CONFIG_QUIET=true`. Because the app factory must not
load dotenv, tests never see this banner — another reason the split is worth doing.

### Fork 3 — Error-handling shape (Express 5)

**A. Small `AppError` class + one 4-arg error middleware, plain `Error` still accepted**

- Pros: `err.status` / `err.code` give the handler enough to answer without a library; ordinary `throw new Error(...)` still degrades to 500; ~20 lines total; no new dependency.
- Cons: one more class to learn; no built-in `isOperational` convention unless you add it.
- Effort: Low.

**B. Plain `Error` with a `status` property, no class**

- Pros: absolute minimum.
- Cons: no guarantee the property was set intentionally; `throw Object.assign(new Error('x'), {status: 404})` at every call site is noisier than `throw new AppError('x', 404)`; easy to leak a 500 message to clients.
- Effort: Low.

**C. `http-errors`**

- Pros: battle-tested, `createError(404)`.
- Cons: it is only a *transitive* dependency of Express (`http-errors@^2` in `express`'s deps **[verified]**). Depending on a transitive package is a footgun; it would need an explicit dependency, which adds a package to a bootstrap change.
- Effort: Low.

**Recommendation: A.** One ~8-line `AppError`, one error middleware reading `err.status ?? 500` and `err.code ?? 'INTERNAL'`, `next` kept as the 4th parameter (Express only recognises the handler as an error handler by arity). No `isOperational`, no error catalog, no logger — that is over-engineering for a hello-world bootstrap.

The whole shape was executed end-to-end against Express 5.3.0 in a scratch script **[verified]**:

```
/             -> 200 {"ok":true}
/nope         -> 404 {"error":"Not Found","path":"/nope"}
/boom-async   -> 500 {"error":"async blew up","code":"INTERNAL"}
/boom-sync    -> 500 {"error":"sync blew up","code":"INTERNAL"}
/boom-app     -> 404 {"error":"not found here","code":"NOT_FOUND"}
```

This proves, for this exact version: async rejections reach the error middleware with no
`try/catch`, sync throws do too, the path-less `app.use((req,res)=>...)` 404 fallback works,
and an `AppError` carrying `status`/`code` is honoured. No `express-async-errors` shim needed —
`router@2.3.0` (Express 5's router) wires `ret.then(noop, err => next(err))` **[verified in source]**.

### Fork 4 — Coverage tool (flagged, needs a scope decision)

The pre-narrowed scope says `c8`. There is a real alternative:

**A. `c8`** — `c8@12.0.0` **[registry-verified]**, engines `^20.19 || ^22.12 || >=23` (Node 24 OK), 15 transitive deps, optional `monocart-coverage-reports` peer, gives HTML/lcov reports and `--check-coverage`.

**B. Node 24 built-in** — `node --test --experimental-test-coverage` with `--test-coverage-lines=<n>` for the threshold **[verified in `node --help`]**. Zero dependencies, no install step. Caveats: the flag is still marked experimental, and there is no HTML report.

**Recommendation: B (drop `c8`),** which removes one dependency and its tree from a bootstrap change. But this is a deliberate deviation from the stated scope, so it needs explicit user approval before `sdd-tasks` encodes it. If the answer is "keep c8", nothing else in this exploration changes.

---

## Risks

1. **`app.use('*')` throws in Express 5.** **[verified]** `app.use('*', ...)` raises
   `Missing parameter name at index 1: *; visit https://git.new/pathToRegexpError for info`.
   path-to-regexp v8 rejects a bare `*`. The 404 handler MUST be path-less: `app.use((req, res) => ...)`.
   If a path is ever needed, `/{*splat}` and `/*splat` both work **[verified]**. Do not copy Express 4 tutorials.
2. **`res.send()` lost its status-code overload.** **[verified]** `res.send(404)` returns **200** with body `"404"`; `res.send('ok', 201)` returns **200** with body `"ok"` (second arg ignored). `res.sendStatus(418)` still works, `res.status(422).json()` works. Use `res.status(n).json(...)` everywhere.
3. **`src/app.js` has no export today.** **[verified]** importing it as default throws. Tests cannot exist until `export default app` lands; this must be the first task.
4. **Port collision across test files.** `node --test` isolates each file in a child process **[verified]**; a module that calls `listen` at import time binds a real port per file. The app/server split plus supertest (which drives the app object directly, no port) is what removes this class of flake. Never import `server.js` from a test.
5. **dotenv banner noise.** **[verified]** v18 prints to stderr on every `config()` call unless `quiet: true` / `DOTENV_CONFIG_QUIET=true`. Harmless for pass/fail, but it pollutes output and can be mistaken for an error in CI logs.
6. **`*.spec.js` is silently skipped.** **[verified]** a `b.spec.js` was not run by bare `node --test`. A test that "exists but never runs" is worse than no test — standardise on `*.test.js`.
7. **Anything `.js` under `test/` is executed as a test file.** **[verified]** `test/support/helper.js` ran and was counted as a passing test. Keep fixtures outside `test/` (e.g. `src/…` or a `fixtures/` dir) or accept the noise.
8. **ESM hoisting vs `dotenv.config()`.** **[verified]** code evaluated before the module body sees `undefined`. Use `import 'dotenv/config'` as the first import, not a body call.
9. **`mongoose@9.13.1` and `bcrypt@6.0.0` are installed but unused.** Do not connect Mongoose, do not import bcrypt, do not add models in this change. `bcrypt` is a native addon and already built — do not reinstall or rebuild it. A "Mongo connection later" hook in `server.js` is fine only as a documented seam, not as a live `mongoose.connect()`.
10. **`pnpm dev` regression.** After moving the bootstrap to `src/server.js`, `package.json:8` still points at `src/app.js`. If not updated, `pnpm dev` starts a process that serves nothing — a silent regression that no test would catch.
11. **`main` value.** Must become `src/server.js` (the real entry). `APP.js` is a phantom path.
12. **Stale `openspec/project.md`.** It asserts "not a git repo", "mongoose/bcrypt not installed", "app.js is one line". All false. Downstream phases must not import those assumptions.
13. **`bcrypt`/`mongoose` in `dependencies` while unused** means `pnpm install` builds a native module on every fresh clone for code that does not exist yet. Acceptable for now (already committed in the lockfile); worth revisiting when the auth change lands.

---

## Verification Target (for `sdd-verify`)

Static / structural:

```powershell
node -e "const p=require('./package.json'); console.log(p.main, JSON.stringify(p.scripts), JSON.stringify(p.devDependencies))"
# expect: src/server.js, scripts incl. test/start, devDeps incl. supertest
Select-String -Path src\app.js -Pattern 'listen|dotenv'   # expect: no matches
Select-String -Path src\app.js -Pattern 'export default app'  # expect: 1 match
Select-String -Path src\app.js -Pattern "app.use\('\*'"   # expect: no matches
Test-Path .env.example                                    # expect: True
```

Behaviour:

```powershell
pnpm test          # expect exit 0, >= 2 tests passing (GET / 200, unknown path 404)
node --test        # expect exit 0, same result
```

Server boot (after the split):

```powershell
node src\server.js
# expect a listening log on http://localhost:3000
# then: Invoke-WebRequest http://localhost:3000/        -> 200, body "Hello World!"
# then: Invoke-WebRequest http://localhost:3000/nope    -> 404, JSON error body
# stop it, then verify the fail-fast path:
$env:PORT=''; node src\server.js    # expect non-zero exit + a clear "PORT is required" message
```

Coverage (per the Fork 4 decision):

```powershell
pnpm test:coverage                      # if c8 is approved
# or, if the built-in is chosen:
node --test --experimental-test-coverage
```

App factory is env-free (the testability contract):

```powershell
node --input-type=module -e "const m = await import('./src/app.js'); console.log(typeof m.default)"
# expect: function, and NO 'injected env' banner on stderr
```

Size forecast for `sdd-tasks`: roughly 120–160 changed lines across 5–6 files — well under the
400-line review budget. A single PR is appropriate; no chaining needed.

---

## Recommendation

Proceed with `bootstrap-foundation` exactly as scoped, with these four decisions:

1. **`node:test` + `supertest@^7`**, no vitest. Test files named `test/*.test.js`.
2. **`import 'dotenv/config';` as the first import of `src/server.js`.** No config module yet; no required `MONGO_URI`/`JWT_SECRET`. `PORT` missing → clear message + non-zero exit.
3. **`AppError` (status + code) + one 4-arg error middleware + path-less `app.use` 404.** Nothing more.
4. **Ask the user about `c8` vs Node's built-in coverage** before `sdd-tasks` fixes the dependency list.

Plus one non-negotiable ordering constraint: `export default app` and the removal of `app.listen`
from `src/app.js` land *before* the first test is written, otherwise the RED phase cannot even import
the module.

---

## Ready for Proposal

**Yes.** The scope is unambiguous, every risky claim is backed by a command run in this session,
and the only open question is the `c8` vs built-in coverage dependency (Fork 4) — which is a
one-line decision the orchestrator should put to the user, not a blocker.
