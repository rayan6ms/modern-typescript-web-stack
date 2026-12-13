# Data & Services

Load only the section matching the database or service your project actually uses.

## PostgreSQL + Drizzle (default relational)

- Use reviewed SQL migrations (`drizzle-kit generate` + `migrate`) rather than blind `push` in production.
- **Migration CLI gotcha:** Verify the migration CLI's database driver and journal-schema privileges separately from the runtime adapter; keep the runtime DB role least-privileged (no DDL in app traffic).
- Use parameterized queries, explicit connection pool bounds, statement timeouts, and safe wire formats for IDs/timestamps/money (no JS `Number` for currency cents/decimals).
- For zero-config disposable local dev/test Postgres, `pgboxdb` or rootless Podman Postgres works cleanly without polluting host installs.

## Turso / SQLite (embedded, local-first, or per-tenant)

- Enable `WAL` mode and `PRAGMA foreign_keys = ON` on local SQLite connections.
- Distinguish libSQL/embedded replicas (writes forward to primary by default) from Turso Sync (local writes + explicit push/pull with last-push-wins conflict semantics). Verify concurrency and offline conflict rules before adopting sync.

## Convex (conditional reactive backend)

- When Convex is selected, it owns its database, functions, native validators, real-time subscriptions, scheduling, and file storage—do **not** layer Drizzle, oRPC, or duplicate client stores on top of Convex-owned data.
- Authorize inside every public Convex query/mutation/action (never trust client arguments). Remember actions are non-transactional and need explicit idempotency/reconciliation when calling external APIs.
- For private files, Convex `getUrl` URLs are unauthenticated once issued; use authenticated download handlers if every fetch requires an auth check.

## Caches, uploads, & durable jobs

- Partition private caches by user/tenant or set `Cache-Control: private, no-store`.
- Validate uploaded files by size limit, magic bytes, and safe opaque storage keys (never trust client filenames or `Content-Type` alone).
- Any retried mutation, webhook handler, or background job needs a durable idempotency key and bounded retries/dead-letter handling.

## Managed applications

For Supabase, generate types from the migrated schema, enforce row and private storage policies, test denied cross-account access, and keep privileged keys server-side. Scope caches to the user and workspace and clear them on account changes. Verify migration recovery, backup coverage (including objects), regional requirements and free-tier limits before relying on the service.
