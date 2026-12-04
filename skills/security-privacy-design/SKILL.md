---
name: security-privacy-design
description: >-
  Builds security and privacy into system designs: trust boundaries and threat
  modeling (STRIDE), authentication and authorization models (RBAC, ABAC,
  relationship-based), multi-tenancy isolation, secrets and key management,
  encryption, data classification, PII minimization, retention and deletion,
  auditability, and abuse prevention. Use when designing or reviewing any
  system handling user data, multi-tenant platforms, external APIs, or
  regulated data.
---

# Security and Privacy by Design

Security is a design property, not a review stage. Identify trust boundaries
and the data that crosses them, then decide controls deliberately.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Data types handled and their classification (public, internal,
  confidential, restricted/PII/payment/health)
- Users and actors: end users, admins, services, partners, support staff
- Tenancy model (single, pooled multi-tenant, siloed)
- Regulatory scope (privacy laws, payment card, health, residency)
- Existing identity provider, secrets management, key management
- Threats of most concern: account takeover, data exfiltration, abuse, fraud,
  insider risk, supply chain

## Workflow

1. **Data flow diagram** with trust boundaries (internet, edge, service mesh,
   data stores, third parties, admin plane).
2. **Threat model** per boundary with STRIDE: spoofing, tampering,
   repudiation, information disclosure, denial of service, elevation of
   privilege. Rank by likelihood x impact.
3. **Controls** per threat (table below).
4. **Privacy:** minimize collection, purpose limitation, retention and
   deletion (including backups, logs, analytics copies, caches), user data
   export, residency.
5. **Verify:** security requirements as tests, review checklist (OWASP ASVS),
   pen testing for high-risk surfaces.

## Control menu

| Area | Controls |
|------|----------|
| Authentication | Central IdP, OIDC/OAuth 2.0, MFA, short-lived tokens, service identity (mTLS, workload identity) |
| Authorization | Least privilege; RBAC for coarse roles; ABAC or relationship-based (Zanzibar-style) for fine-grained sharing; check at every service, not only the edge |
| Tenancy isolation | Tenant ID in every query path, row-level security, per-tenant keys, cells/silos for high-tier tenants, tenant-scoped caches |
| Secrets | Secrets manager, rotation, no secrets in code, images, or logs |
| Encryption | TLS everywhere in transit; at-rest encryption with managed KMS; envelope encryption; field-level encryption for restricted data |
| Input and API security | Validation, output encoding, rate limits, request size limits, schema validation, SSRF protections for URL fetchers |
| Audit | Immutable audit logs for admin and data access; who, what, when, from where |
| Supply chain | Dependency scanning, signed artifacts, provenance, minimal base images |
| Abuse | Rate limiting, bot detection, anomaly detection, account protections |
| Admin plane | Separate, strongly authenticated, just-in-time access, break-glass with audit |

## Output must include

Data classification table, data flow with trust boundaries, top threats with
controls, authn/z model, tenancy isolation design, key and secret management,
retention and deletion plan, audit design, residual risks accepted with owner.

## Red flags

- Authorization only at the API gateway.
- Shared caches or search indexes without tenant scoping.
- PII in logs, traces, or analytics without controls.
- Long-lived static credentials for services.
- Deletion requests that miss backups, replicas, or downstream copies.

## Related skills

`dependency-integration`, `caching-strategies`, `observability-platform-design`,
`rate-limiter-design`, `payments-ledger-design`, `design-review-critique`

## References

- [Building Secure and Reliable Systems](https://google.github.io/building-secure-and-reliable-systems/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Top Ten](https://owasp.org/www-project-top-ten/)
- [Microsoft threat modeling (STRIDE)](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)
- [Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
