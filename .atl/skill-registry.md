# Skill Registry — logroxcasax

Generated: 2026-11-29 by `sdd-init`.
This is an INDEX, not a summary. Subagents must read the full `SKILL.md` at the given path before use.

## Project Skills

None. No project-level skill directories exist (`skills/`, `.opencode/skills/`, `.claude/skills/`,
`.gemini/skills/`, `.cursor/skills/`, `.github/skills/`, `.codex/skills/`, `.qwen/skills/`,
`.kiro/skills/`, `.openclaw/skills/`, `.pi/skills/`, `.agent/skills/`, `.agents/skills/`, `.atl/skills/`).

## Project Convention Files

None. No `AGENTS.md`, `agents.md`, `CLAUDE.md`, `.cursorrules`, `GEMINI.md`, or
`copilot-instructions.md` in the repository. No project-specific standards to enforce at this time.

## User Skills (scope: user)

| Skill | Trigger | Path |
| --- | --- | --- |
| branch-pr | creating, opening, or preparing PRs for review | `C:\Users\ulifl\.config\opencode\skills\branch-pr\SKILL.md` |
| chained-pr | PRs over 400 lines, stacked PRs, review slices | `C:\Users\ulifl\.config\opencode\skills\chained-pr\SKILL.md` |
| cognitive-doc-design | writing guides, READMEs, RFCs, onboarding, architecture, or review-facing docs | `C:\Users\ulifl\.config\opencode\skills\cognitive-doc-design\SKILL.md` |
| comment-writer | PR feedback, issue replies, reviews, Slack messages, GitHub comments | `C:\Users\ulifl\.config\opencode\skills\comment-writer\SKILL.md` |
| go-testing | Go tests, coverage, Bubbletea teatest, golden files | `C:\Users\ulifl\.config\opencode\skills\go-testing\SKILL.md` |
| issue-creation | creating GitHub issues, bug reports, feature requests | `C:\Users\ulifl\.config\opencode\skills\issue-creation\SKILL.md` |
| judgment-day | judgment day, dual review, adversarial review | `C:\Users\ulifl\.config\opencode\skills\judgment-day\SKILL.md` |
| skill-creator | new skills, agent instructions, documenting AI usage patterns | `C:\Users\ulifl\.config\opencode\skills\skill-creator\SKILL.md` |
| skill-improver | improve, audit, or refactor skills | `C:\Users\ulifl\.config\opencode\skills\skill-improver\SKILL.md` |
| work-unit-commits | implementation, commit splitting, chained PRs, tests with code | `C:\Users\ulifl\.config\opencode\skills\work-unit-commits\SKILL.md` |

## Excluded

`sdd-*` (phase executors, invoked by the orchestrator), `_shared` (reference docs, not a skill),
`skill-registry` (generator of this file).

## Notes

- `go-testing` is irrelevant to this project (JavaScript/Node.js stack) but is indexed for completeness.
- `work-unit-commits`, `chained-pr`, and `branch-pr` assume git. This repository is not under version
  control yet, so those skills are inert until `git init` runs.
- No project skills exist, so nothing overrides the user-level entries above.
