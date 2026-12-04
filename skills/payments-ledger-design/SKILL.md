---
name: payments-ledger-design
description: >-
  Designs payment flows and financial ledgers: double-entry accounting,
  immutable journal entries, balances, idempotent payment APIs, payment state
  machines, integration with payment service providers and webhooks,
  reconciliation, exactly-once business effects via idempotency and outbox,
  holds and captures, refunds, currency handling, and audit. Use when
  designing payments, wallets, billing, ledgers, marketplaces, or any system
  that moves money.
---

# Payments and Ledger Design

Money systems optimize for correctness and auditability first, availability
second, latency third. Every state change must be explainable later.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Flows: pay-in, payout, transfers, refunds, chargebacks, subscriptions
- Volume (transactions/s avg/peak), currencies, geographies
- Providers (PSPs, banks) and their APIs/webhooks
- Regulatory scope (payment card data, KYC/AML, licensing)
- Reporting and reconciliation needs; audit retention

## Core principles

1. **Double-entry ledger:** every movement is a journal entry with balanced
   debits and credits across accounts; balances derive from entries.
2. **Immutability:** never update or delete entries; correct with reversing
   entries.
3. **Idempotency everywhere:** client idempotency keys on APIs; provider
   idempotency keys on outbound calls; dedupe webhooks.
4. **Explicit state machines:** payment states (created, authorized,
   captured, settled, refunded, failed) with allowed transitions only.
5. **Reconciliation:** daily (or continuous) matching of internal ledger to
   provider and bank reports; alert on breaks.
6. **Integer minor units** and explicit currency on every amount; no floats.

## Flow sketch (pay-in)

```
client -> payment API (idempotency key) -> create payment (state=created)
  -> call PSP (provider idempotency key, timeout)
  -> outcome: authorized / failed / unknown
  -> unknown => do not retry blindly; query PSP status or await webhook
  -> on success: ledger entry (debit customer receivable, credit merchant
     payable) in one transaction with state change + outbox event
  -> webhooks update state idempotently -> reconciliation confirms settlement
```

## Design points

| Area | Decision |
|------|----------|
| Storage | Relational with serializable or carefully designed transactions for ledger writes; partition by account when needed |
| Balances | Derived from entries; cached running balance updated in the same transaction; hot accounts use sub-account sharding |
| Holds | Authorization holds as separate entries or reserved balance; expiry handling |
| Unknown outcomes | Treat timeouts as unknown; resolve via status query or webhook, not by assuming failure |
| Async effects | Outbox for events to fulfillment, notifications, analytics |
| Security | Tokenize card data via provider; minimize PCI scope; strict access and audit |

## Output must include

Account model and chart of accounts, journal entry schema, state machines,
API idempotency design, provider integration with unknown-outcome handling,
reconciliation process, consistency and isolation choices, audit and
compliance, failure walkthroughs (crash after PSP success before DB commit,
duplicate webhook, partial refund).

## Related skills

`data-consistency-transactions`, `dependency-integration`,
`security-privacy-design`, `distributed-message-queue`, `database-scaling`

## References

- [Stripe: Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)
- [Modern Treasury: Accounting for developers](https://www.moderntreasury.com/journal/accounting-for-developers-part-i)
- [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
