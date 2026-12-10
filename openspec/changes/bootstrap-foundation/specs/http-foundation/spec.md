# http-foundation Specification

## Purpose

`http-foundation` guarantees three things: the Express app can be imported without booting a
process (so tests never bind a port), every request gets a JSON answer — `200` on the root,
`404` on unknown paths, `4xx/5xx` on errors — and the project can be installed, started, and
tested with documented commands on a clean checkout. Auth, JWT, Mongoose, and domain logic are
out of scope.

## Requirements

### Requirement: Testable app factory

`src/app.js` SHALL export the Express app as its default export. Importing it SHALL NOT bind a
network port, SHALL NOT read `process.env`, and SHALL NOT load dotenv. `src/app.js` SHALL also
expose named exports for `AppError` and the error middleware so the suite can drive them
directly.

#### Scenario: Import yields an app and binds nothing

- GIVEN port 3000 is free and `.env` contains `PORT=3000`
- WHEN a Node process does `await import('./src/app.js')`
- THEN `typeof defaultExport` is `'function'`
- AND port 3000 stays unbound and no startup log is printed
- AND stderr shows no dotenv "injected env" banner
- AND `AppError` and the error middleware are importable by name

#### Scenario: No server concerns remain in the factory

- GIVEN the file `src/app.js` on disk
- WHEN searched for `listen`, `dotenv`, and `app.use('*')`
- THEN none of the three appear

### Requirement: Server bootstrap

`src/server.js` SHALL be the process entry point. It SHALL load the environment with
`import 'dotenv/config'` as its first import and SHALL then call `app.listen(PORT)`. It SHALL
exit non-zero with a message naming `PORT` when `PORT` is missing or not a valid port number. It
SHALL handle listen failures, including `EADDRINUSE`, with an error log and a non-zero exit
instead of an unhandled rejection.

#### Scenario: Missing PORT fails fast

- GIVEN `PORT` is unset or empty
- WHEN `node src/server.js` runs
- THEN the process exits non-zero within a few seconds
- AND stderr contains a message naming `PORT`

#### Scenario: Invalid PORT fails fast

- GIVEN `PORT=not-a-port`
- WHEN `node src/server.js` runs
- THEN the process exits non-zero and no listener is opened

#### Scenario: Port already in use

- GIVEN another process already listens on the configured port
- WHEN `node src/server.js` runs
- THEN the process logs a single-line error mentioning `EADDRINUSE` or the port
- AND exits non-zero with no unhandled-rejection stack trace

### Requirement: 404 fallback

An unmatched route SHALL return status `404` with a JSON body. The app SHALL NOT register a
catch-all handler with a `*` path pattern.

#### Scenario: Unknown route returns 404 JSON

- GIVEN the app is mounted
- WHEN `GET /nope` is requested
- THEN the status is `404`
- AND `content-type` is `application/json`
- AND the body is `{ "error": "Not Found", "path": "/nope" }`

### Requirement: Centralized error handling

Every thrown error and every rejected promise from a route SHALL be handled by exactly one
4-argument error middleware. An `AppError` SHALL be answered with its own status and code.
Any other error SHALL be answered with status `500` and code `INTERNAL`. The response body
SHALL NOT contain a stack trace or internal error details beyond the error message.

#### Scenario: AppError maps to its status and code

- GIVEN a probe app mounting the exported error middleware and a route that throws an `AppError` with status `418` and code `TEAPOT`
- WHEN `GET /boom` is requested
- THEN the status is `418`
- AND the body is `{ "error": "<message>", "code": "TEAPOT" }`

#### Scenario: Unexpected error becomes 500

- GIVEN a probe app with a route that throws a plain `Error`, and one that returns a rejected promise
- WHEN either route is requested
- THEN the status is `500` and the body code is `INTERNAL`
- AND the body contains no `stack` field and no file path

### Requirement: Package metadata and scripts

`package.json` SHALL set `main` to `src/server.js` and SHALL expose `dev`, `start`, and `test`
scripts whose targets exist on disk. `test` SHALL run Jest 30 in ESM mode (invoking `node` with
`--experimental-vm-modules` and an empty `transform`). `jest` and `supertest@^7` SHALL be the
test-related devDependencies; no coverage dependency SHALL be added.

#### Scenario: Metadata points at real files

- GIVEN `package.json` and the repo tree
- WHEN `main` and every script target are resolved
- THEN `main` is `src/server.js` and each target file exists
- AND `devDependencies` contains `jest` and `supertest`, and no `c8` or other coverage tool

### Requirement: Environment contract

`.env.example` SHALL document `PORT`, `MONGO_URI`, and `JWT_SECRET` with placeholder values.
`.env` SHALL stay git-ignored. Startup SHALL require only `PORT`; `MONGO_URI` and `JWT_SECRET`
SHALL NOT be validated or required.

#### Scenario: Example file documents the full contract

- GIVEN `.env.example` at the repo root
- WHEN its keys are inspected
- THEN `PORT`, `MONGO_URI`, and `JWT_SECRET` are each present with non-real values
- AND `.gitignore` lists `.env`

#### Scenario: Boot needs only PORT

- GIVEN `.env` defines `PORT` and nothing else
- WHEN `node src/server.js` runs
- THEN the server listens and `GET /` returns `200`

### Requirement: Test suite

The suite SHALL be discovered by Jest under `testMatch: ["**/test/**/*.test.js"]` and SHALL cover root
`200`, unknown `404`, and `AppError` mapping using supertest against the factory app. No test
SHALL import `src/server.js`.

#### Scenario: Documented command runs the suite

- GIVEN `jest` and `supertest` are installed
- WHEN `pnpm test` runs
- THEN it exits `0` with at least three passing tests
- AND `GET /` returned `200` with body `Hello World!`

#### Scenario: Tests cannot bind ports

- GIVEN every file under `test/`
- WHEN searched for an import of `server.js` or a `listen` call
- THEN no match is found

## Verification

Run from the repo root (`dotenv` reads `cwd`), in order:

```powershell
pnpm install
pnpm test                                        # exit 0, >= 3 passing (Jest, ESM mode)
node --disable-warning=ExperimentalWarning --experimental-vm-modules node_modules/jest/bin/jest.js --listTests   # exactly one file
node -e "const p=require('./package.json'); console.log(p.main, JSON.stringify(p.scripts), JSON.stringify(p.devDependencies))"
node --input-type=module -e "const m = await import('./src/app.js'); console.log(typeof m.default)"
Select-String -Path src\app.js -Pattern 'listen|dotenv'        # expect: no matches
Select-String -Path src\app.js -Pattern "app.use\('\*'"        # expect: no matches
Test-Path .env.example                          # expect: True
$env:PORT=''; node src/server.js                # expect: non-zero exit + PORT message
$env:PORT='not-a-port'; node src/server.js      # expect: non-zero exit
pnpm start                                      # then: GET / -> 200 'Hello World!'; GET /nope -> 404 JSON; stop
```
