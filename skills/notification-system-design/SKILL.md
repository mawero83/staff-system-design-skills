---
name: notification-system-design
description: >-
  Designs multi-channel notification systems (mobile push, email, SMS,
  in-app, webhooks): ingestion API, user preferences and consent, templating
  and localization, per-channel queues and workers, provider integration
  with failover, deduplication, rate limiting and quiet hours, delivery
  tracking, retries, and priority. Use when designing notifications, alerts
  to users, transactional email/SMS, or webhook delivery platforms.
---

# Notification System Design

Notifications fan out to unreliable third-party providers under user
preference, legal, and rate constraints. Delivery is asynchronous by nature;
correctness means no duplicates for important messages, no spam, and
traceable delivery.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Channels and providers; volume per channel (avg/peak, campaign bursts)
- Transactional vs marketing (different priority, consent, and law)
- Latency targets per type (OTP in seconds vs digest in hours)
- Preferences, opt-outs, quiet hours, frequency caps, localization
- Delivery tracking and analytics needs; retention

## Architecture

```
producers -> notification API (validate, idempotency key)
  -> preference/consent check -> template render
  -> priority queues per channel -> channel workers
  -> provider adapters (rate limits, failover) -> providers (push, email, SMS)
  -> delivery receipts/webhooks -> status store -> analytics
```

## Design points

| Area | Decision |
|------|----------|
| Idempotency | Producer-supplied key; dedupe store with TTL so retries do not double-send |
| Priority | Separate queues for critical (OTP, security) vs bulk (marketing); bulk never starves critical |
| Preferences | Central preference service; evaluate at send time; legal suppression lists |
| Rate limits | Per user frequency caps; per provider throughput limits; campaign throttling |
| Retries | Exponential backoff with jitter on transient errors; DLQ; no retry on permanent errors (invalid token, bounced address) |
| Provider failover | Secondary providers for critical channels; health-based routing |
| Device tokens | Token registry with cleanup on invalid-token responses |
| Webhooks (outbound) | Signed payloads, retries with backoff, per-endpoint circuit breaking, replay tooling |
| Tracking | Status per notification (queued, sent, delivered, opened, failed) |

## Output must include

Channel matrix (volume, latency, provider, fallback), pipeline design,
idempotency and dedupe, preference and compliance handling, priority and
rate limiting, retry/DLQ policy, provider failover, tracking, cost per
message by channel.

## Related skills

`distributed-message-queue`, `rate-limiter-design`, `dependency-integration`,
`security-privacy-design`, `cost-architecture`

## References

- [Apple Push Notification service documentation](https://developer.apple.com/documentation/usernotifications)
- [Firebase Cloud Messaging documentation](https://firebase.google.com/docs/cloud-messaging)
- [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Standard Webhooks specification](https://www.standardwebhooks.com/)
