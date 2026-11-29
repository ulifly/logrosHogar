# Project Baseline — logroxcasax (Logroxc)

Detected: 2026-11-29 by `sdd-init`. Everything below was read from the repository, not assumed.
Product intent comes from the user-written `SPECS.MD`.

## Product Context

Backend for a household-chores app with reminders and achievements. Admin creates users, tasks,
reminders, and point values; users receive tasks, get notified when it is time, complete tasks,
and accumulate points and digital achievements (icons/badges).

User's own words (`SPECS.MD`, Spanish, verbatim — typos preserved):

> **Descripción**: Logroxc es una aplicación de backend diseñada para ayudar a
> realizar las tareas diaras del hogar con recordatorios y logros.
> La aplicación permite al administrador crear tareas, establecer
> recordatorios y marcar logros cuando se complete una tarea.
> el usuario recibe las tareas y recordatorios en su dispositivo
> y recibe notificaciones cuando sea el momento ademas de acumular puntuiacion.
> el objetivo es mejorar la eficiencia y organización del hogar.
> La aplicación se desarrollará en Node.js y Express.

Declared features (translated, roles normalized):

| Feature | Admin | User |
|---|---|---|
| Create users | MUST | — |
| Create tasks | MUST | MUST |
| Set task reminders | MUST | MUST |
| Assign points to tasks | MUST | — |
| Mark task as completed (achievement) | — | MUST |
| Create achievements/rewards (icons, badges) | MUST | — |
| View achievements and accumulated points | MUST | MUST |

Declared technical requirements: Node.js, MongoDB, per-user/admin auth, Express, dotenv, JWT, Mongoose.

## Detected Stack

| Item | Value | Evidence |
|---|---|---|
| Runtime | Node.js 24.14.1 | `node -v` |
| Module system | ESM (`"type": "module"`) | `package.json` |
| Package manager | pnpm 10.33.0 | `packageManager` field + `pnpm-lock.yaml` (lockfileVersion 9.0) |
| Web framework | Express 5.3.0 | `dependencies`, `node_modules/express/package.json` |
| Env loading | dotenv 18.0.10 | `dependencies` |
| Database / ODM | **none installed** | `node_modules` contains only `express`, `dotenv` |
| Auth library | **none installed** | no `jsonwebtoken`, no `bcrypt` |
| Entry point | `src/app.js` (one line: `import express from 'express';`) | file contents |
| Dev script | `pnpm dev` → `node --watch ./src/app.js` | `package.json` |
| Language | JavaScript (no TypeScript, no `tsconfig.json`) | file tree |
| VCS | **none** — not a git repository | `Test-Path .git` → false |
| Existing env file | `.env` with `PORT=3000` only | key inspection, values not read |

## Conventions

Observed (thin, because there is almost no code yet):

- ESM `import` syntax; no CommonJS `require`.
- Single quotes, 2-space indentation, semicolons (from the one existing line in `src/app.js`).
- Entry file lives under `src/`.
- English for code, identifiers, comments, commit messages, and SDD artifacts; Spanish only for
  the user's product spec and for chat replies to the user.
- Express 5 semantics apply (async errors propagate, `req.query` is a getter, no `app.del`).

Not yet established (design phase must decide, not guess): folder layout for routes/models/services,
error-handling strategy, response envelope shape, validation library, config module for `dotenv`.

## Testing Capabilities

**Strict TDD Mode**: disabled
**Detected**: 2026-11-29

### Test Runner

- Command: — (none)
- Framework: none

### Test Layers

| Layer | Available | Tool |
| --- | --- | --- |
| Unit | ❌ | — |
| Integration | ❌ | — |
| E2E | ❌ | — |

### Coverage

- Available: ❌
- Command: —

### Quality Tools

| Tool | Available | Command |
| --- | --- | --- |
| Linter | ❌ | — |
| Type checker | ❌ | — |
| Formatter | ❌ | — |

### Recommended setup (to enable Strict TDD)

1. `pnpm add -D supertest c8` — `node:test` and `node:assert` ship with Node 24, so no runner dep is needed.
2. Add `"test": "node --test"` (and optionally `"test:coverage": "c8 node --test"`) to `package.json` scripts.
3. Add a first failing test (e.g. `GET /health` returns 200) so RED-GREEN-REFACTOR has a target.
4. Then set `testing.strict_tdd: true`, `testing.test_command: pnpm test`, and `rules.apply.tdd: true`
   in `openspec/config.yaml`.

Alternative: `vitest` if watch mode and mocking ergonomics matter more than zero dependencies.
Do not adopt both.

## Gaps Found at Init

| # | Gap | Impact |
|---|---|---|
| 1 | Not a git repository; no `.gitignore` | No commits, branches, PRs, or rollback. `.env` and `node_modules` are unprotected if `git init` runs carelessly. |
| 2 | `package.json` `main` is `"APP.js"`, but the real entry is `src/app.js` | Broken package metadata; misleading for tooling. |
| 3 | Spec requires MongoDB/Mongoose/JWT; none installed | Every data and auth requirement is currently unimplementable. Needs an approved dependency change. |
| 4 | `src/app.js` has no server bootstrap (`app.listen`, dotenv load, error middleware) | `pnpm dev` starts a process that serves nothing. |
| 5 | No test runner, linter, formatter, type checker | `strict_tdd: false`; verification must rely on manual checks until item 3 of the recommended setup lands. |
| 6 | No `.env.example`, no config module | No documented environment contract (`PORT`, Mongo URI, JWT secret). |
| 7 | `SPECS.MD` is free-form Spanish prose with no acceptance criteria or data model | `sdd-spec` must convert it into testable requirements; ambiguity in roles ("Crear tareas (Administrador, ususarios)") must be resolved with the user. |
| 8 | No project skills, no project convention files (`AGENTS.md`, `.cursorrules`, etc.) | No project-specific standards to enforce; only user-level skills are indexed in `.atl/skill-registry.md`. |

## Next Step

Run `/sdd-explore` (or `/sdd-new`) to turn `SPECS.MD` into the first change proposal. Recommended first
change: auth + user model foundation (it unblocks roles on every other feature), preceded by a small
"bootstrap" change that fixes gaps 1–4 and 6.
