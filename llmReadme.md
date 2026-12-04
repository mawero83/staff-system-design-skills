# llmReadme

machine-oriented maintenance notes for agents editing this repo.

## repo_type
skill_pack (markdown only). NO code, scripts, tests, or dependencies may be committed. `.gitignore` blocks `*.py`, `scripts/`, `tests/`, `requirements*.txt`.

## layout
```
skills/<skill-name>/SKILL.md      # required, one per skill, 35 total
skills/<skill-name>/*.md          # optional supporting files, one level deep
skills/staff-design-partner/contract.md    # SHARED contract, referenced by all skills as ../staff-design-partner/contract.md
skills/staff-design-partner/references.md  # curated public references
docs/CATALOG.md                   # skill index; update on add/remove
docs/install.md                   # per-tool install paths
README.md                         # human overview; update skill tables on add/remove
AGENTS.md, CONTRIBUTING.md, LICENSE
```

## skill_contract (SKILL.md)
- frontmatter: `name` (lowercase, hyphens, <=64 chars, MUST equal directory name), `description` (third person, WHAT + WHEN, <=1024 chars, includes trigger terms).
- body < 500 lines; supporting detail in sibling files linked from SKILL.md.
- standard sections (in order, omit only if irrelevant): title + stance paragraph, Contract line, Intake, design space tables, Workflow or design points, Failure modes, Output must include, Red flags (optional), Related skills, References.
- Related skills: backticked names; every name MUST exist as a directory under skills/.
- References: public URLs only (official docs, RFCs, papers, SRE books, Builders' Library, Well-Architected, reputable engineering blogs). No paywalled-only sources, no book-title-based naming, no internal company links.

## behavioral_invariants
- ask_before_design: skills instruct the agent to elicit current state, desired state, scale, constraints, non-goals; never invent; label ASSUMED/MISSING/UNKNOWN.
- every design output: alternatives + comparison, cost, scalability (10x/100x), reliability, security, rollout, long-range evolution, decision + confidence.
- supportability_mandatory: every design includes observability (resource + service + business metrics; traces; structured logs with trace_id), ownership, paging/runbooks. Run skills/staff-design-partner/whole-design-checklist.md before finishing. Fail closed — mark MISSING with owner, never silently omit.
- telemetry_default: prefer trace-then-log; metrics at three layers; see skills/observability-platform-design/telemetry-signals.md.
- vendor neutrality: name products with pros AND cons; verify-in-docs caveat on limits and pricing.

## validation_checklist (run locally, do not commit tooling)
1. each skills/* dir has SKILL.md with valid frontmatter; name == dir.
2. description length <= 1024.
3. SKILL.md line count < 500.
4. all `Related skills` names resolve to dirs.
5. all relative links resolve to files.
6. no files matching *.py, *.sh, *.js, *.ts, requirements*.txt tracked.
7. README tables and docs/CATALOG.md list exactly the skills present.

## adding_a_skill
1. mkdir skills/<name>; write SKILL.md per skill_contract.
2. reference ../staff-design-partner/contract.md.
3. add to README tables, docs/CATALOG.md, staff-design-partner routing table if it is an entry route.
4. add reverse links in 1-3 related skills.
5. run validation_checklist.

## limitations
- product facts (limits, pricing, features) drift; catalogs carry verify caveats.
- skills rely on the host agent to follow instructions; no enforcement runtime.
