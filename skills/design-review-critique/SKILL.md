---
name: design-review-critique
description: >-
  Reviews an existing design doc, RFC, or architecture proposal like a Staff
  engineer: checks problem framing, numbers, alternatives, failure modes,
  scalability, security, cost, operability, and rollout, then returns
  prioritized findings with severity and concrete asks. Use when reviewing,
  critiquing, red-teaming, or approving a design or architecture proposal.
---

# Design Review Critique

Goal: improve the decision, not score points. Find what would hurt in
production or block evolution, and say exactly what would resolve it.

Rubric: [rubric.md](rubric.md). Contract: `../staff-design-partner/contract.md`.

## Before reviewing

Ask (if not stated): What decision is being requested? Who decides? What is
the deadline? What feedback is in scope (direction vs detail)? Is anything
already committed or built?

## Review passes

1. **Framing:** Is the problem real, quantified, and worth solving now? Are
   goals measurable and non-goals explicit?
2. **Numbers:** Are estimates present, plausible, and peak-aware? Recompute the
   2-3 most important ones.
3. **Options:** Is there a real alternative and a minimal-change option? Is the
   comparison honest?
4. **Critical path:** Walk one read and one write end to end. Where are
   timeouts, retries, queues, caches, and consistency boundaries?
5. **Failure:** For each dependency: what happens when it is slow, down, or
   returns garbage? AZ loss? Region loss? Bad deploy? Poison message?
6. **Scale:** What breaks at 10x? Hot keys? Fan-out? Coordination? Quotas?
7. **Data:** Durability, correctness, schema evolution, backfills, deletion.
8. **Security/privacy:** Trust boundaries, authz model, tenancy, PII handling.
9. **Cost:** Drivers named? Hidden costs (egress, cross-AZ, logs, cardinality)?
10. **Operability:** SLOs, alerts, dashboards, runbooks, ownership.
11. **Rollout:** Phased, flagged, reversible? Migration verification?
12. **Evolution:** Does it paint the org into a corner? Exit strategy?

## Severity

| Severity | Meaning | Example |
|----------|---------|---------|
| BLOCKER | Will cause data loss, outage, security breach, or cannot meet a stated requirement | Dual writes without reconciliation for payments |
| MAJOR | Significant risk or cost; should be resolved before build | No backpressure on unbounded queue |
| MINOR | Improvement; resolve during implementation | Missing dashboard for consumer lag |
| QUESTION | Need information to judge | Peak QPS not stated |

## Output format

```markdown
## Review: <doc title>
**Overall:** Approve / Approve with changes / Needs another pass / Reconsider direction
**Summary:** 2-3 sentences on the biggest issues and strengths.

| # | Severity | Area | Finding | Why it matters | Ask |
|---|----------|------|---------|----------------|-----|

### Strengths
### Questions for the author
```

## Tone

Direct, specific, kind. Prefer "What happens to in-flight orders if the
payment provider times out after charging?" over "Error handling is weak."
Always pair a finding with an ask the author can act on.

## Related skills

`design-doc-authoring`, `reliability-failure-design`, `security-privacy-design`,
`cost-architecture`, `migration-evolution`

## References

- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
