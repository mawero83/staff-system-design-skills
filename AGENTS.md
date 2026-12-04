# AGENTS.md

Guidance for AI agents contributing to this repository.

## What this repo is

A markdown-only Agent Skills pack for Staff-level system design. Skills live
in `skills/<name>/SKILL.md`. Machine-oriented details: [llmReadme.md](llmReadme.md).

## Rules

- **No code.** Do not add scripts, tests, packages, or config for tooling.
  Local validation helpers must stay untracked (they are gitignored).
- **Skill names** are lowercase-hyphenated and must match their directory.
- **Descriptions** are third person and state both what the skill does and
  when to use it.
- **Keep SKILL.md under 500 lines.** Put depth in sibling files one level deep.
- **Shared contract** lives in `skills/staff-design-partner/contract.md`.
  Reference it; do not duplicate it.
- **References** must be public, reputable sources. No internal links, no
  naming skills after books or proprietary courses.
- **Never invent** product capabilities, limits, or prices; add a
  verify-in-docs caveat for anything that drifts.
- When adding or removing a skill, update `README.md`, `docs/CATALOG.md`,
  and the routing table in `staff-design-partner/SKILL.md`.

## Commit style

Imperative, 72 characters or fewer, describing the change (e.g.,
"Add stream aggregation skill").
