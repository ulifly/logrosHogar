# Tasks: bootstrap-foundation

**Change**: `bootstrap-foundation` · **Phase**: tasks · **Date**: 2026-12-10
**Intent**: split the import-time-booting `src/app.js` into a testable app factory (`src/app.js`) plus a
process entry (`src/server.js`), and prove it with a Jest 30 + supertest suite.
**Context**: `pnpm test` = `node --disable-warning=ExperimentalWarning --experimental-vm-modules node_modules/jest/bin/jest.js`;
Jest 30 + supertest 7.3.2 already installed, `testMatch: ["**/test/**/*.test.js"]`, `transform: {}`; no coverage tool
(`c8` rejected — do not reintroduce). Review budget: 400 lines (`review_budget_lines`).

## Execution Contract (binding for `sdd-apply`)

1. **Granularity is per behavior, ordered RED → GREEN.** Do not reorder to "create files first". `config.yaml`
   has `strict_tdd: false` (the flip is out of scope), but this list is still authored as RED → GREEN.
2. **RED must be the asserted behavior.** `ERR_MODULE_NOT_FOUND` or `does not provide an export named 'default'`
   is a *module-shape* failure, never evidence for an HTTP behavior. Each task below is labelled
   `[GENUINE RED]`, `[FALSE RED]`, or `[CHARACTERIZATION]`.
3. **RED is observed in the working tree; commits are green.** No commit may land a failing suite.
4. `src/app.js`, `src/server.js`, and `package.json` scripts **must** share one commit (Commit 3) or `pnpm dev`
   points at a file that no longer listens. Do not split them.

## Commit Plan

| # | Message | Files | Why this grouping |
|---|---|---|---|
| C1 | `feat(errors): add AppError with status and code` | `src/errors/app-error.js` | Self-contained Error subclass; nothing imports it yet, so the repo is unchanged in behavior. |
| C2 | `feat(middleware): add centralized 4-arg error handler` | `src/middleware/error-handler.js` | Stateless handler, importable alone. Its probe needs only `AppError`, so it can land before the factory. |
| C3 | `feat(app): split app factory from server bootstrap` | `src/app.js`, `src/server.js`, `package.json` | **ATOMIC.** The split strips `listen`/`dotenv` from `app.js`; if `dev` is not retargeted in the same commit, `pnpm dev` starts a process that serves nothing and **no test catches it**. |
| C4 | `feat(app): add 404 JSON fallback with HTTP test coverage` | `src/app.js`, `test/app.test.js` | The failing test and the handler it drives belong together (tests ship with behavior). Root/test-harness cases ride along because the file must exist to run anything. |
| C5 | `docs(env): add .env.example documenting the environment contract` | `.env.example` | Pure documentation of `PORT`/`MONGO_URI`/`JWT_SECRET`; no runtime effect. |
| C6 | `docs(openspec): correct stale project baseline` | `openspec/project.md` | Non-code; safe last, keeps review focus off the docs diff. |

Verification per commit (run from repo root; all are PowerShell):

```powershell
# C1
node --input-type=module -e "import { AppError } from './src/errors/app-error.js'; const a = new AppError('boom'); const b = new AppError('pot', 418, 'TEAPOT'); console.log(a.name, a.status, a.code, a instanceof Error, b.status, b.code)"
# expect: AppError 500 INTERNAL true 418 TEAPOT

# C2
node --input-type=module -e "import express from 'express'; import request from 'supertest'; import { AppError } from './src/errors/app-error.js'; import { errorHandler } from './src/middleware/error-handler.js'; const a = express(); a.get('/b', () => { throw new AppError('The pot is empty', 418, 'TEAPOT'); }); a.get('/x', () => { throw new Error('kaboom'); }); a.use(errorHandler); const r1 = await request(a).get('/b'); const r2 = await request(a).get('/x'); console.log(r1.status, JSON.stringify(r1.body)); console.log(r2.status, JSON.stringify(r2.body))"
# expect: 418 {"error":"The pot is empty","code":"TEAPOT"} / 500 {"error":"kaboom","code":"INTERNAL"}

# C3
node --input-type=module -e "const m = await import('./src/app.js'); console.log(typeof m.default, typeof m.AppError, typeof m.errorHandler)"
# expect: function function function  (and NO dotenv "injected env" banner on stderr)
$env:PORT='3000'; Start-Process pnpm -ArgumentList 'start' -WindowStyle Hidden; Start-Sleep 3
(Invoke-WebRequest http://localhost:3000/ -UseBasicParsing).StatusCode
# expect: 200   then kill the port owner (see 4.4), not the wrapper
Select-String -Path src\app.js -Pattern 'listen|dotenv'            # expect: no matches
Select-String -Path src\app.js -Pattern "app.use\('\*'"            # expect: no matches

# C4
pnpm test        # exit 0, 4 passing ($LASTEXITCODE, not the red paint)

# C5
Test-Path .env.example                                            # expect: True
Select-String -Path .env.example -Pattern '^(PORT|MONGO_URI|JWT_SECRET)='   # expect: 3 matches
Select-String -Path .gitignore -Pattern '^\.env$'                 # expect: 1 match

# C6
Select-String -Path openspec/project.md -Pattern 'not a git repository|"APP.js"|none installed'   # expect: no matches
Select-String -Path openspec/project.md -Pattern 'src/server.js'  # expect: >= 1 match
```

---

## Phase 1 — Error primitives

### 1.1 `AppError` class `[GENUINE RED]`
- [x] `new AppError(message, status = 500, code = 'INTERNAL')`, `extends Error`, sets `name`/`status`/`code`,
      `Error.captureStackTrace(this, AppError)`.
- **RED first**: `node --input-type=module -e "import('./src/errors/app-error.js')"` → `ERR_MODULE_NOT_FOUND`.
  *(Module-shape RED — legitimate only for "the module exists and exports `AppError`"; it is not evidence of any
  HTTP behavior.)* Then the real assertion: `new AppError('x')` → `status 500`, `code 'INTERNAL'`.
- **GREEN**: `src/errors/app-error.js` (~12 lines), exactly the design's signature.
- **Verify**: C1 command. **Depends**: —. **Done when**: `AppError` importable, defaults `500/INTERNAL`, `418/TEAPOT` pass through.
- **Risk**: deriving `code` from `status` is rejected by Decision 1 — do not add a status→code table.

### 1.2 `errorHandler` 4-arg middleware `[GENUINE RED]`
- [ ] `export function errorHandler(err, req, res, next)`: bail to `next(err)` when `res.headersSent`; log to
      `console.error` only when not an `AppError` or `status >= 500`; answer `{ error, code }` with
      `instanceof AppError ? [err.status, err.code] : [500, 'INTERNAL']`.
- **RED first** (probe app in C2, run before the file exists): `express()` + `get('/b', () => { throw new AppError('The pot is empty', 418, 'TEAPOT') })` + `use(errorHandler)`
  → currently `ERR_MODULE_NOT_FOUND`; with the file stubbed/absent the route yields Express's default **HTML**
  500, so `res.body.code` is `undefined`. That is the behavioral RED.
- **GREEN**: `src/middleware/error-handler.js` (~14 lines). **Arity 4 is the contract** — never add or drop a param.
- **Verify**: C2 command → `418 {"error":"The pot is empty","code":"TEAPOT"}` and `500 {"error":"kaboom","code":"INTERNAL"}`.
- **Depends**: 1.1. **Done when**: `errorHandler.length === 4`; body has no `stack` key and no `.js` substring.
- **Risk**: `err.status ?? 500` is **rejected** (Decision 9). Any non-`AppError` is `500/INTERNAL`, even if it carries a `status`.

## Phase 2 — Enabling the factory (Commit C3, atomic)

> **The TDD exception, stated plainly.** Until `src/app.js` exports a default, *no* Jest test in
> `test/app.test.js` can even load: the top-level `import app from '../src/app.js'` throws
> `does not provide an export named 'default'`. That error is a **FALSE RED** — it says "module shape", not
> "`GET /` returned the wrong status". Therefore 2.1–2.4 are *enabling* tasks verified by executable probes,
> and the first honest behavioral RED is **3.2**. Do not claim 2.1 drove the 200 behavior.

### 2.1 `src/app.js` becomes the factory `[FALSE RED — enabling]`
- [ ] Strip `dotenv`, `PORT`, `app.listen`; keep `app.get('/', (req, res) => res.send('Hello World!'))`;
      add `export default app` **and** named re-exports `export { AppError } …`, `export { errorHandler } …`.
- **RED first**: `node --input-type=module -e "const m = await import('./src/app.js'); console.log(typeof m.default)"`
  → today `undefined` (no default export). Recorded as a **FALSE RED** for HTTP behavior.
- **GREEN**: the factory rewrite (~20 added / 18 removed).
- **Verify**: C3 import command → `function function function`, and stderr shows **no** dotenv banner.
- **Depends**: 1.1, 1.2. **Done when**: `Select-String -Path src\app.js -Pattern 'listen|dotenv'` is empty.
- **Risk**: do not mount `express.json()` (Decision 7) and do not add `app.use('*')` (throws in Express 5).

### 2.2 `src/server.js` process entry `[GENUINE RED]`
- [ ] `import 'dotenv/config'` as the **first** import, then `./app.js`; `const server = app.listen(port, cb)`;
      `server.on('error', …)`.
- **RED first**: from a cwd with no `.env`, `node <repo>/src/server.js` exits with `ERR_SOCKET_BAD_PORT` +
  stack instead of one clean line — assert on the exit code and the single-line shape.
- **GREEN**: `src/server.js` (~22 lines), side effects only, **no exports**.
- **Verify**: part of C3. **Depends**: 2.1. **Done when**: valid `PORT` prints exactly one stdout line
  `Server listening on http://localhost:<port>`.
- **Risk**: `try { app.listen() } catch` is **dead code** — listen failures are *emitted*, not thrown (Decision 4).

### 2.3 `PORT` guard `[GENUINE RED]`
- [ ] `const port = Number(raw)`; accept iff `raw?.trim()` **and** `Number.isInteger(port)` **and** `1 ≤ port ≤ 65535`;
      else one stderr line `Invalid PORT: "<raw>". Expected an integer between 1 and 65535.` + `process.exitCode = 1`, no `listen`.
- **RED first**: missing `PORT` → the 2.2 stack trace naming `ERR_SOCKET_BAD_PORT`, no `PORT` mention in our line.
- **GREEN**: the guard (~6 lines) at the top of `src/server.js`. Use `process.exitCode`, **not** `process.exit()`.
- **Verify**: 4.1 and 4.2. **Depends**: 2.2. **Done when**: both cases exit non-zero with one line naming `PORT`.
- **Risk (hard)**: on Windows `$env:PORT=''` **deletes** the variable, and `.env` still supplies `PORT=3000` from
  the repo root — so a naive check boots instead of failing. See 4.1. Also `app.listen('not-a-port')` is treated
  as a **named pipe** and hangs forever: never run the invalid-PORT check before this guard exists, and wrap it in a timeout.

### 2.4 `package.json` metadata and scripts `[CHARACTERIZATION]`
- [ ] `main` → `src/server.js` (currently the broken `"APP.js"`); `dev` → `node --watch ./src/server.js`;
      add `start` → `node ./src/server.js`. **Touch nothing else**: `test`, `test:watch`, `jest` config, and
      `devDependencies` (`jest`, `supertest`) already match the runner facts.
- **RED**: none possible — `main` and `start` are static strings. The *observable* failure is a stale `dev`,
  which only a real boot request catches (4.4).
- **Verify**: C3 `pnpm start` → `200`; plus `node -e "const p=require('./package.json'); console.log(p.main, JSON.stringify(p.scripts))"`.
- **Depends**: 2.1 (target must exist in the same commit). **Done when**: `main` is `src/server.js`, `dev`/`start`/`test` targets exist on disk.
- **Risk (dominant)**: this is the `dev` regression. No test guards it. Same-commit edit + 4.4 manual boot is the only defense.

## Phase 3 — HTTP behavior suite (Commit C4)

### 3.1 Suite harness + export contract + root `200` `[CHARACTERIZATION for the 200]`
- [ ] Create `test/app.test.js` (the only file under `test/`): `import { describe, test, expect } from '@jest/globals'`,
      `import request from 'supertest'`, `import app from '../src/app.js'`. Cases:
      `describe('app factory')` → `test('exports a request handler by default')` (`typeof app === 'function'`) and
      `test('answers GET / with 200 and the root body')` (`res.status === 200`, `res.text === 'Hello World!'`).
- **RED**: the 200 case is a **characterization** test — the route pre-exists, so it is green on first run. Its
  only RED was the FALSE-RED import error in 2.1. Say that out loud in the commit body.
- **GREEN**: no production code.
- **Verify**: `pnpm test` → these two pass, `$LASTEXITCODE` is `0`.
- **Depends**: 2.4. **Done when**: `node …jest.js --listTests` reports exactly one file.
- **Risk**: Jest writes its report to **stderr**; PowerShell paints it red as `NativeCommandError`. Trust `$LASTEXITCODE`.

### 3.2 Unmatched route → `404` JSON `[GENUINE RED]`
- [ ] Write `test('answers an unknown route with 404 JSON')` first: `GET /nope` → `404`, `res.type` matches
      `json`, `res.body` deep-equals `{ error: 'Not Found', path: '/nope' }`.
- **RED first**: run it against C3's app → Express's default **HTML** 404, `res.body` is `{}`. Genuine behavioral RED.
- **GREEN**: add the **path-less** `app.use((req, res) => res.status(404).json({ error: 'Not Found', path: req.originalUrl }))`
  **after** all routes (~3 lines). Minimum code, nothing else.
- **Verify**: `pnpm test` → 3 passing.
- **Depends**: 3.1. **Done when**: the case passes and `Select-String -Path src\app.js -Pattern "app.use\('\*'"` is empty.
- **Risk**: `app.use('*')` throws in Express 5; the handler must stay **last-in-order after routes**, and the
  generic error handler must not be used for routing misses (Decision 2 — two keys, no `code`).

### 3.3 `AppError` → its own status and code `[CHARACTERIZATION]`
- [ ] Add `test('maps an AppError to its status and code')`: probe `express()` + `get('/boom', () => { throw new AppError('The pot is empty', 418, 'TEAPOT') })`
      + `use(errorHandler)`, importing both from `../src/app.js`; expect `418` and body `{ error: 'The pot is empty', code: 'TEAPOT' }`.
- **RED**: genuine RED already occurred at 1.2 (handler absent → HTML 500). Here it is a permanent regression guard.
- **GREEN**: no production code.
- **Verify**: `pnpm test` → 4 passing. **Depends**: 3.2. **Done when**: body has no `stack` and no `path` key.

### 3.4 Unexpected error → `500 INTERNAL` `[CHARACTERIZATION]`
- [ ] Add `test('turns an unexpected error into a 500 without leaking details')` for **both** a sync `throw new Error('kaboom')`
      and an `async` throw; expect `500`, `res.body.code === 'INTERNAL'`, no `stack` key, and
      `JSON.stringify(res.body)` contains no `.js`.
- **RED**: as 3.3 — its RED was 1.2. **GREEN**: none.
- **Verify**: `pnpm test` → exit `0`, 4 passing. **Depends**: 3.3.
- **Done when**: async rejection reaches the handler with no `try/catch` (Express 5 router behavior).
- **Risk**: if a case fails with an HTML body, the handler arity was mutated (must be exactly 4).

## Phase 4 — Process acceptance (no new code; proves Commit C3)

### 4.1 Missing `PORT` fails fast `[GENUINE RED]`
- [ ] Run **from a cwd without `.env`** (the repo `.env` has `PORT=3000` and would mask the guard):
      `Push-Location $env:TEMP; Remove-Item Env:PORT -ErrorAction SilentlyContinue; node G:\Development\logroxcasax\src\server.js; "exit=$LASTEXITCODE"; Pop-Location`
- **RED (pre-2.3)**: `ERR_SOCKET_BAD_PORT` stack, no `PORT` in a clean line. **GREEN**: one stderr line naming
  `PORT`, `exit=1`, no listener.
- **Depends**: 2.3. **Done when**: `exit=1` and stderr names `PORT`.

### 4.2 Invalid `PORT` fails fast `[GENUINE RED]`
- [ ] `$env:PORT='not-a-port'; node src/server.js; "exit=$LASTEXITCODE"; Remove-Item Env:PORT`
- **RED (pre-2.3)**: the process **hangs** on a named pipe (assert with a 10 s timeout, then kill). **GREEN**: `exit=1`, no listener opened.
- **Depends**: 2.3. **Risk**: never run this before the guard — it is the one check that can leave a zombie.

### 4.3 `EADDRINUSE` handled once, no stack `[GENUINE RED]`
- [ ] Occupy 3000, then boot a second instance:
      `$a = Start-Job { Set-Location G:\Development\logroxcasax; $env:PORT='3000'; node src/server.js }; Start-Sleep 2; node src/server.js; "exit=$LASTEXITCODE"; Stop-Job $a; Remove-Job $a`
- **RED (pre-2.2 `on('error')`)**: `Unhandled 'error' event` stack, `exit=1`. **GREEN**: one stderr line naming
  `3000`/`EADDRINUSE`, `exit=1`, no unhandled-rejection trace.
- **Depends**: 2.2. **Risk**: `Stop-Job` kills the wrapper only — if 3000 stays bound, kill the port owner (4.4).

### 4.4 `dev`/`start` serve, and `node --watch` leaves no zombie `[CHARACTERIZATION — the regression guard]`
- [ ] `$env:PORT='3000'; Start-Process pnpm -ArgumentList 'dev' -WindowStyle Hidden; Start-Sleep 4`
      then `(Invoke-WebRequest http://localhost:3000/ -UseBasicParsing).StatusCode` → `200`; same for `/nope` → `404`.
- [ ] Kill the **port owner**, never the wrapper: `Get-NetTCPConnection -LocalPort 3000 -State Listen | % { Stop-Process -Id $_.OwningProcess -Force }`
      then confirm `Get-NetTCPConnection -LocalPort 3000 -State Listen` is empty.
- **Depends**: 2.4. **Done when**: both statuses match and port 3000 is free afterwards.
- **Risk**: `node --watch` spawns a **child** that owns the port; killing the `pnpm`/`node` wrapper leaves the
  child listening and the next run fails with a phantom `EADDRINUSE`. This is the only check that can catch the
  `dev` regression — it is required, not optional.

## Phase 5 — Contract docs

### 5.1 `.env.example` `[CHARACTERIZATION]`
- [ ] Add `.env.example` with `PORT=3000`, `MONGO_URI=mongodb://localhost:27017/<db>` (placeholder),
      `JWT_SECRET=replace-me`; confirm `.gitignore` still lists `.env`.
- **RED**: `Test-Path .env.example` → `False`. (File presence, not behavior.) **GREEN**: 3-line file.
- **Verify**: C5 command. **Depends**: —. **Done when**: all three keys present with non-real values and `.env` stays ignored.
- **Risk**: these two vars are **not** validated at boot (Requirement 6) — do not add validation.

### 5.2 `openspec/project.md` correction `[CHARACTERIZATION]`
- [ ] Fix the stale claims only: VCS (git repo exists, commits on disk), `main` is now `src/server.js`,
      mongoose/bcrypt are installed but unused, entry point `src/server.js`, and the testing block
      (Jest 30 + supertest installed; `strict_tdd` still `false`).
- **RED**: C6 grep finds `not a git repository`, `"APP.js"`, `none installed`. **GREEN**: doc edits only.
- **Verify**: C6 command. **Depends**: 2.4 (so the claims are true). **Done when**: the stale greps are empty.
- **Risk**: `openspec/project.md` recommends `node:test` + `c8`; record the Jest reality, but **do not** reintroduce `c8`.

---

## Dependency Graph

```
1.1 AppError ──► 1.2 errorHandler ──┐
                                    ├──► 2.1 app.js factory ──► 2.2 server.js ──► 2.3 PORT guard
                                    │           │                                   │
                                    │           ▼                                   ├──► 4.1 missing PORT
                                    │        2.4 package.json  ◄── (same commit) ────┼──► 4.2 invalid PORT
                                    │           │                             2.2 ──┴──► 4.3 EADDRINUSE
                                    │           ▼
                                    │        3.1 harness + root 200 ──► 3.2 404 ──► 3.3 AppError ──► 3.4 500
                                    │                                                     │
                                    └─────────────────────────────────────────────────────┘
                                            (3.3/3.4 reuse the named re-exports from 2.1)
5.1 .env.example  (independent)        5.2 project.md ──► needs 2.4 landed
Commits: C1=1.1 · C2=1.2 · C3=2.1+2.2+2.3+2.4 · C4=3.1..3.4 · C5=5.1 · C6=5.2
```

## Risks and Open Items

| # | Item | Handling |
|---|---|---|
| R1 | Proposal says `test` = `node --test` and `devDep supertest`; runner is **Jest 30** and supertest is already installed. | Drift in an earlier artifact. Spec + design + runner facts win. Do **not** edit the proposal in this change; flag it to the orchestrator. |
| R2 | Proposal says error mapping `err.status ?? 500` / `err.code ?? 'INTERNAL'`. | **Contradicts design Decision 9** (`instanceof AppError`). Design wins. Reported, not silently resolved. |
| R3 | Design's Test Plan calls the first RED "real"; it is a **module-shape** RED. | Follow the orchestrator's locked framing: FALSE RED, documented in Phase 2 preamble. |
| R4 | `dev` regression is invisible to the suite. | C3 atomic + task 4.4 mandatory. |
| R5 | Missing-PORT check masked by `.env`. | Run from a cwd with no `.env` (4.1). |
| R6 | Invalid-PORT check hangs on a named pipe. | Only after 2.3; timeout + kill (4.2). |

## Review Workload Forecast

| Field | Value |
|---|---|
| Estimated changed lines | **≈ 200 (185–235)** — added 178 / removed 23 |
| 400-line budget risk | **Low** |
| Chained PRs recommended | **No** |
| Suggested split | single PR (6 work-unit commits) |
| Delivery strategy | `ask-always` (user-set) |
| Chain strategy | `pending` — not needed; single PR fits the budget |

Per file: `src/app.js` +20/−18 · `src/server.js` +22 · `src/errors/app-error.js` +12 ·
`src/middleware/error-handler.js` +14 · `test/app.test.js` +60 · `package.json` +3/−2 ·
`.env.example` +3 · `openspec/project.md` ~+45/−30 · `pnpm-lock.yaml` 0 (supertest already installed).

```text
Decision needed before apply: No
Chained PRs recommended: No
Chain strategy: pending
400-line budget risk: Low
```

The forecast is **Low**: ~200 lines across 8 files, no migrations, no lockfile churn, no generated code.

**Why no stop-and-ask:** the estimate is well under the 400-line budget, so there is no chain or `size:exception`
decision to put to the user. The `ask-always` delivery setting still means the orchestrator confirms the
transition to `sdd-apply`; nothing in this forecast pre-approves chaining on the user's behalf.
