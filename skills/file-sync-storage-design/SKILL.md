---
name: file-sync-storage-design
description: >-
  Designs cloud file storage and sync services: chunking and content-defined
  deduplication, metadata service and namespace, block storage, sync protocol
  with change journals, conflict handling, versioning, sharing and
  permissions, notifications to clients, offline edits, and bandwidth
  optimization. Use when designing file sync, cloud drives, backup systems,
  or collaborative document storage.
---

# File Sync and Storage Design

Sync systems split into a metadata plane (namespace, versions, permissions)
and a block plane (content chunks). Correctness of the sync protocol matters
more than raw throughput.

Contract: `../staff-design-partner/contract.md`.

## Intake

- Users, files per user, average and max file size, total storage, growth
- Edit frequency, devices per user, offline usage
- Sharing and collaboration model; real-time co-editing or file-level sync?
- Version history retention; deletion and recovery
- Compliance (encryption, residency, legal hold)

## Architecture

```
client (watcher, chunker, local state DB)
  -> metadata service (namespace, file versions, chunk lists, permissions)
  -> block service (upload missing chunks to object storage by content hash)
  -> change journal per namespace -> notification channel (long poll / push)
  -> other clients pull changes since cursor, download missing chunks
```

## Design points

| Area | Decision |
|------|----------|
| Chunking | Fixed-size (simple) vs content-defined chunking (better dedupe on inserts); chunk hash as ID |
| Dedupe | Per-user or global (global saves storage; security/privacy implications) |
| Metadata | Strongly consistent store; partition by namespace/user; change journal with monotonic cursor |
| Sync protocol | Client sends local changes with base version; server accepts or reports conflict; clients pull journal since cursor |
| Conflicts | File-level: keep both ("conflicted copy"); document-level co-editing needs OT/CRDT (different system) |
| Versioning | Immutable chunks plus version records; retention policy and garbage collection of unreferenced chunks |
| Notifications | Long polling or push to tell clients to pull; never push full data through the notification channel |
| Bandwidth | Delta sync (only changed chunks), compression, LAN sync, throttling |
| Sharing | ACLs on namespace/folder; propagate permission changes to journal |

## Failure modes

Partial uploads (commit metadata only after all chunks present), clock skew
(use server versions not client timestamps), garbage collection deleting
referenced chunks (mark-and-sweep with grace periods), hot shared folders,
client bugs corrupting state (server-side validation, version history).

## Output must include

Metadata and block plane design, chunking and dedupe, sync protocol and
cursor semantics, conflict policy, versioning and GC, notification path,
sharing model, storage cost estimate, consistency guarantees.

## Related skills

`object-storage-design`, `data-consistency-transactions`, `database-scaling`,
`notification-system-design`, `security-privacy-design`

## References

- [Dropbox: Rewriting the heart of our sync engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine)
- [Dropbox: Testing sync at Dropbox](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine)
- [The Google File System](https://research.google/pubs/the-google-file-system/)
