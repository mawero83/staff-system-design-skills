# Installation

Each skill is a folder containing `SKILL.md` (YAML frontmatter `name` and
`description`) plus optional supporting markdown files. Agents load the
description at startup and read the full skill when relevant.

**Always copy all skill folders together.** Skills reference the shared
contract at `../staff-design-partner/contract.md` and sibling catalogs.

## Cursor

- User-level (all projects): `~/.cursor/skills/<skill-name>/SKILL.md`
- Project-level (shared with the repo): `.cursor/skills/<skill-name>/SKILL.md`

```bash
mkdir -p ~/.cursor/skills && cp -R skills/* ~/.cursor/skills/
```

## Claude Code

- User-level: `~/.claude/skills/<skill-name>/SKILL.md`
- Project-level: `.claude/skills/<skill-name>/SKILL.md`

```bash
mkdir -p ~/.claude/skills && cp -R skills/* ~/.claude/skills/
```

## Codex and other Agent Skills-compatible tools

Many agents read `.agents/skills/` at the project level; some also support a
user-level directory. Check your tool's documentation for the current path.

```bash
mkdir -p .agents/skills && cp -R skills/* .agents/skills/
```

## Updating

```bash
cd staff-system-design-skills && git pull
cp -R skills/* ~/.cursor/skills/   # repeat for each tool you use
```

## Verifying

Ask your agent: "Which system design skills do you have?" or start with
"Use staff-design-partner to help me design ...". The agent should respond
with clarifying questions before proposing a design.

## Uninstalling

Remove the skill folders listed in [CATALOG.md](CATALOG.md) from the
directory you installed into.
