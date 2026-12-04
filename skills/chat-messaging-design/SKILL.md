---
name: chat-messaging-design
description: >-
  Designs real-time chat and messaging systems: persistent connections
  (WebSockets, long polling), connection gateways and presence, message
  routing across servers, per-conversation ordering and IDs, storage for
  message history, delivery and read receipts, offline sync and push, group
  chat fan-out, and end-to-end encryption considerations. Use when designing
  chat, messaging, collaboration, or other real-time bidirectional systems.
---

# Chat and Messaging Design

Real-time messaging combines stateful connection management, ordered
delivery, durable history, and mobile offline behavior.

Contract: `../staff-design-partner/contract.md`.

## Intake

- DAU, concurrent connections, messages per user per day, message size
- 1:1 vs group (max group size), channels/broadcast
- Delivery guarantees, ordering scope (per conversation), history retention
- Presence and typing indicators? Read receipts?
- Multi-device sync, offline delivery, push notifications
- End-to-end encryption requirement

## Architecture

```
clients <-> connection gateways (WebSocket, stateful, sticky)
  -> session registry (user/device -> gateway)
  -> message service (validate, assign per-conversation sequence, persist)
  -> message store (partitioned by conversation)
  -> fan-out to recipients' gateways (pub/sub) or push service if offline
```

## Design points

| Area | Decision |
|------|----------|
| Connections | WebSockets with heartbeats; gateways sized by concurrent connections and memory per connection; graceful drain on deploy (clients reconnect with backoff and jitter) |
| Routing | Session registry in fast key-value store; pub/sub between gateways |
| Ordering | Per-conversation monotonic sequence assigned by a single owner per conversation (partitioned), or time-ordered IDs with tie-breaking |
| Delivery | Persist before ack to sender; at-least-once to recipients with client-side dedupe by message ID |
| Sync | Client keeps last seen sequence per conversation; fetch gaps on reconnect |
| Storage | Wide-column or key-value partitioned by conversation and time bucket; cold history to cheaper storage |
| Groups | Small groups: fan out per member; very large channels: pull model or tiered fan-out |
| Presence | Ephemeral, heartbeat-based with TTL; batch presence updates to avoid storms |
| E2EE | Server stores ciphertext only; key distribution and multi-device complicate search and moderation |

## Failure modes

Gateway crash dropping thousands of connections (reconnect storm: jittered
backoff, connection rate limiting), hot conversations, partition hot spots,
duplicate delivery, out-of-order arrival, push provider delays.

## Output must include

Connection and gateway sizing, routing, message ID and ordering scheme,
storage model and partitioning, delivery and sync protocol, group fan-out
strategy, presence design, offline and push path, security model.

## Related skills

`distributed-id-generation`, `notification-system-design`,
`distributed-message-queue`, `database-scaling`, `news-feed-design`

## References

- [Discord: How Discord stores trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)
- [Slack: Real-time messaging](https://slack.engineering/real-time-messaging/)
- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455)
- [Signal Protocol documentation](https://signal.org/docs/)
