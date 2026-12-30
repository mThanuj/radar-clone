# Engineering decisions

Short records of choices that shape the code, with the reason for each.

## `state` + `substate` are the only status columns

There is no resolution field. What other trackers call a resolution is the
substate vocabulary of the `CLOSED` state, so `Closed / Duplicate` is one cell in
a (state x substate) matrix. Storing it as one pair means the two cannot
disagree. The table lives in `src/lib/radar/state-machine.ts` and drives the
state picker, the close dialog, the board's legal drop targets and server-side
validation, so it is defined once.

## One audited write path

Every radar edit goes through `applyUpdate` in `src/server/radars/mutations.ts`
inside a transaction. The actor is carried in an `AsyncLocalStorage` context
(`src/server/context.ts`) instead of a parameter a caller could omit, and a
Prisma client extension in `src/lib/db.ts` throws on `radar.update`,
`updateMany` and `upsert` when no actor was declared and on every hard delete.
Closing a radar as a duplicate writes the foreign key, the relation edge, the
state, the substate and `resolvedAt` together or not at all.

## Optimistic concurrency, except for bulk edits

Single-radar edits carry the `version` they were rendered with; a mismatch
raises `StaleRadarError` and nothing is written. Bulk edits omit the version and
are last-write-wins, which is the usual expectation for that operation.

## Migrations through `scripts/migrate.mjs`

`prisma migrate deploy` talks to Postgres over raw TCP on port 5432 from its
Rust schema engine. That is not available everywhere (for example networks that
only allow outbound HTTPS). `scripts/migrate.mjs` applies the same
`prisma/migrations/*/migration.sql` files over Neon's WebSocket driver on port
443 and records them in Prisma's own `_prisma_migrations` table with Prisma's
checksum format. A later `prisma migrate deploy`, which is what `vercel.json`
runs, sees that history as already applied and continues from there. The driver
is handed an HTTPS proxy agent when `HTTPS_PROXY` is set (`scripts/neon-driver.mjs`,
`src/lib/db.ts`).

The runtime uses Neon's WebSocket driver rather than the HTTP one because the
audited write path needs interactive transactions, which the HTTP driver cannot
provide.

## Lockfile normalization

`npm run lockfile:normalize` (`scripts/normalize-lockfile.mjs`) rewrites
`resolved` URLs in `package-lock.json` to `registry.npmjs.org`. An install made
through a registry mirror records the mirror's URLs, which do not resolve from
GitHub Actions, so `npm ci` would fail there. Mirrors serve identical tarballs
under identical paths, so `integrity` hashes are untouched and still verify.
Run it after any `npm install` or `npm uninstall`, or install with
`--registry=https://registry.npmjs.org/`.

## Realtime: SSE with a polling fallback

Updates are pushed over Server-Sent Events from a relay route that subscribes to
Upstash pub/sub, rather than WebSockets, because SSE works on serverless
platforms with plain HTTP and `EventSource` reconnects by itself. Streams are
bounded (about four minutes) to stay under platform duration limits. The client
falls back to polling a cheap unread-count endpoint every 20 seconds after
repeated stream failures, which covers the broker being down as opposed to
unconfigured. Upstash is used through its REST API rather than its SDK (publish
is one POST, subscribe is one streaming GET). The bus in
`src/server/realtime/bus.ts` is the only file that knows the transport, so it
could be replaced by Postgres `LISTEN/NOTIFY`.

Publishing happens after commit, never inside the transaction, so a rolled-back
change is never announced.

## Transactional email outbox

Email rows are written in the same transaction as the notification and sent from
`after()`. A failed message is retried by the next sweep (any mutation, or the
daily cron) with backoff, and a claim abandoned by a crashed sender expires after
ten minutes. Vercel Hobby allows one cron run per day, so the cron is a backstop
and not the primary path.

## Search

Filters are AND-of-ORs; nested boolean groups would force an opaque blob into
the URL. Every list view is therefore shareable, and a saved query is a
canonical query string. Free-text search is trigram `ILIKE` (`pg_trgm` GIN
indexes), not `tsvector`: a generated `tsvector` column forces the whole list
query into raw SQL and duplicates the filter mapper. Each filterable field is
declared once in `src/lib/search/fields.ts`.

## Relations are stored once

Only canonical directions exist as rows (`DUPLICATE_OF`, `BLOCKS`, `PARENT_OF`,
`CLONE_OF`, `CAUSED_BY`, `RELATED_TO`); the inverse reading comes from
`invertRelation()`. Mirrored rows would double writes and could disagree.
Symmetric edges are stored in a stable order, and the acyclic types
(`PARENT_OF`, `BLOCKS`, `DUPLICATE_OF`) are checked with `wouldCreateCycle`.

## No attachments

Radars hold text and Markdown only. Rendered Markdown is sanitized with
`rehype-sanitize`.

## Session check split

`src/middleware.ts` only checks that a session cookie exists, because it runs on
the edge with no database. Real authorization is `requireUser()` in the app
layout and in every server action. The "already signed in" redirect lives in the
auth layout so that a stale cookie cannot cause a redirect loop.
