---
name: design-doc-authoring
description: >-
  Writes Staff-quality design documents and architecture decision records
  layered by altitude: long-range context, high-level design, integration
  contracts, low-level design, operations, rollout, and evolution. Interviews
  the author for missing facts instead of inventing them. Use when drafting,
  restructuring, or completing a design doc, RFC, ADR, or technical proposal.
---

# Design Doc Authoring

A design doc exists to make a decision reviewable and to record why it was
made. Write for the reviewer who has 15 minutes and the engineer who joins in
two years.

Templates: [design-doc-template.md](design-doc-template.md),
[adr-template.md](adr-template.md). Contract:
`../staff-design-partner/contract.md`.

## Intake before writing

Ask for (or mark `MISSING`):

1. The decision to be made, the decision owner, and the review audience.
2. Problem, impact, and why now (cost of delay).
3. Current state with evidence (metrics, incidents, architecture).
4. Desired state with measurable success criteria.
5. Scale numbers and growth, SLO targets.
6. Constraints: deadlines, budget, team, compliance, platform.
7. Options already considered and why they were rejected.
8. Dependencies and teams affected.

Never fill gaps with plausible-sounding fiction. Use a visible marker:
`MISSING: peak write QPS (owner: data team)`.

## Layering (write top-down, review bottom-up)

| Layer | Section(s) in template | Reader |
|-------|------------------------|--------|
| Long-range | Context, Goals, Long-range evolution | Directors, partner teams |
| High-level | Proposed design overview, diagrams, alternatives | All reviewers |
| Integration | APIs, events, contracts, SLAs between systems, versioning | Partner teams |
| Low-level | Data model, algorithms, state machines, concurrency | Implementers |
| Operational | SLOs, observability, capacity, DR, runbooks | On-call, SRE |
| Delivery | Rollout, migration, milestones, risks | Program, leadership |

## Writing rules

- Put the **decision and recommendation in the first screen**.
- Goals and non-goals are lists of outcomes, not tasks.
- Every component maps to a requirement; every requirement has a number.
- Alternatives are real and steel-manned, with a comparison table.
- Diagrams: one context diagram (C4 level 1), one container diagram (level 2),
  sequence diagrams for the critical read and write paths.
- Use precise words: "p99 < 200 ms at 10k QPS" not "fast".
- Separate facts, assumptions, and opinions.
- Record what is irreversible and how you would detect a wrong choice early.
- Keep it as short as the decision allows; move detail to appendices.

## ADRs

Use an ADR for each significant, hard-to-reverse decision inside or outside a
design doc: context, decision, status, consequences (positive and negative),
alternatives. ADRs are append-only; supersede rather than edit.

## Review readiness checklist

- [ ] Decision, owner, reviewers, and deadline stated at top.
- [ ] Current state backed by data; desired state measurable.
- [ ] Estimates with math; bottleneck identified.
- [ ] At least two options plus minimal-change option compared.
- [ ] Failure modes, overload behavior, and data safety covered.
- [ ] Security, privacy, and compliance covered.
- [ ] Cost ranges and drivers stated.
- [ ] Rollout and rollback plan; migration reversible or flagged.
- [ ] Supportability: resource + service + business metrics; traces; logs with
      `trace_id`; dashboards; SLOs; alerts.
- [ ] Ownership: team, on-call/escalation, runbooks for pages.
- [ ] Whole-design checklist run; open questions have owners.

## Red flags in a draft

- Solution-first narrative with no problem statement.
- "We will use X" without the requirement that forces X.
- No non-goals (scope will creep).
- No rollout or no rollback.
- A wall of text with no diagrams or tables.

## Related skills

`staff-design-partner`, `design-review-critique`, `capacity-estimation`,
`migration-evolution`, `cost-architecture`

## References

- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [C4 model](https://c4model.com/)
- [arc42](https://arc42.org/)
