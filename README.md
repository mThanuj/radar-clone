# Radar

An independently developed issue tracker with an enterprise-style domain model
(components, classification, state and substate, milestones, typed relationships,
watchers and CC lists), a Linear-style interface and a global activity timeline.
It is a personal project and is not affiliated with any company.

Next.js 16 · React 19 · TypeScript · Tailwind v4 + shadcn (Base UI) ·
Prisma 7 · Neon Postgres · better-auth · Upstash · Vitest

> There is no live demo: the Vercel deployment is currently unavailable.

## Feature status

"Implemented" means the code path exists and is exercised by a unit or
integration test, or is straightforward UI over tested logic. The UI itself has
no automated browser tests.

| Area | Status | Notes and main files |
|---|---|---|
| Dashboard | Partial | `/` redirects to the radar list (`src/app/(app)/page.tsx`). There is no overview page, but the pieces exist: a milestone burnup chart (`src/components/milestone/burnup-chart.tsx`), a drag-and-drop board (`src/components/board/board-view.tsx`) and six default queues per user (`src/server/saved-queries/queries.ts`). |
| Issue lifecycle | Implemented | State x substate matrix, legal transitions and defaults in `src/lib/radar/state-machine.ts`; no separate resolution field. |
| Audit trail | Implemented | `applyUpdate` in `src/server/radars/mutations.ts` writes one `ActivityEvent` with per-field `FieldChange` rows; a Prisma extension in `src/lib/db.ts` rejects un-audited radar updates and all hard deletes. |
| Activity timeline | Implemented | Global stream with actor filter: `src/app/(app)/timeline/page.tsx`, `src/server/activity/queries.ts`. |
| Search and filtering | Implemented | 18 filterable fields declared once in `src/lib/search/fields.ts`; filters live in the URL (`src/lib/search/url.ts`); text search is trigram `ILIKE` (`src/lib/search/to-prisma.ts`); sorting, grouping, columns and bulk edit on `/radars`. |
| Saved queries | Implemented | Private or shared visibility, pinning, owner-only edit and delete: `src/server/saved-queries/`. |
| Notifications | Implemented | 20-reason catalog (`src/lib/notifications/catalog.ts`), transactional fan-out (`src/server/notifications/fanout.ts`), email outbox with retries (`src/server/email/outbox.ts`), per-user preferences, daily cron backstop (`src/app/api/cron/daily/route.ts`). See [docs/NOTIFICATIONS.md](docs/NOTIFICATIONS.md). |
| Realtime | Implemented | SSE relay over Upstash pub/sub (`src/app/api/notifications/stream/route.ts`, `src/server/realtime/`) with a 20 s polling fallback (`src/components/notifications/notification-provider.tsx`). |
| Chat | Implemented | Per-radar private chat with live membership checks: `src/lib/chat/membership.ts`, `src/server/chat/`. |
| Authorization | Partial | Only `User.isAdmin` exists. It gates chat access and widens comment and chat-message deletion. There are no roles or per-project permissions; see [Security model](#security-and-permission-model). |
| Optimistic concurrency | Implemented | `version` check in `applyUpdate`; a conflict raises `StaleRadarError`. Bulk edits are last-write-wins. |
| Transactions | Implemented | Mutations, activity, notifications and outbox rows commit together (`src/server/tx.ts`, `db.$transaction` in `src/server/*`). |
| Typed relations | Implemented | Six types stored once in canonical direction (`src/lib/radar/relations.ts`); `wouldCreateCycle` guards `PARENT_OF`, `BLOCKS` and `DUPLICATE_OF` (`src/server/relations/actions.ts`). |
| Authentication | Implemented | Email and password via better-auth with rate limits and an MX check at sign-up (`src/lib/auth.ts`). Email verification is sent but not required to sign in. |
| Error handling | Partial | Server actions return typed results (`src/server/action-result.ts`); there are an app-level `error.tsx` and a radar `not-found.tsx`. There is no `global-error.tsx`. |
| Command palette | Implemented | Cmd+K or `/`: jump to a radar, run a saved query, file a radar (`src/components/layout/command-palette.tsx`). |
| Keyboard shortcuts | Implemented | `c` new radar, `/` palette, `g` then `i`/`r`/`b`/`t`/`m`/`c` to jump to inbox, radars, board, timeline, milestones, components (`src/components/layout/keyboard-shortcuts.tsx`). |
| Mobile navigation | Implemented | Drawer below `md` (`src/components/layout/mobile-nav.tsx`). |
| Attachments | Not yet | Text and Markdown only. |
| Browser (e2e) tests | Not yet | `@playwright/test` is a dev dependency, but there are no browser tests in the repository. |

## Architecture

```mermaid
flowchart LR
  Browser["Browser<br/>React 19 client components"]

  subgraph Next["Next.js 16 on Vercel"]
    RSC["Server components<br/>queries and rendering"]
    Actions["Server actions<br/>validated with zod"]
    Mutations["Audited mutations<br/>applyUpdate"]
    SSE["SSE route<br/>/api/notifications/stream"]
    Unread["Polling route<br/>/api/notifications/unread"]
    Outbox["Email outbox dispatcher"]
    Cron["Cron route<br/>/api/cron/daily"]
  end

  DB[("Neon Postgres<br/>via Prisma")]
  PubSub["Upstash Redis<br/>pub/sub"]
  SMTP["SMTP provider"]

  Browser -->|page requests| RSC
  Browser -->|mutations| Actions
  RSC -->|reads| DB
  Actions --> Mutations
  Mutations -->|one transaction: radar, activity, notifications, outbox rows| DB
  Mutations -->|after commit: publish| PubSub
  Mutations -->|after commit: schedule| Outbox
  PubSub -->|subscribe per user| SSE
  SSE -->|event stream| Browser
  Browser -.->|fallback: poll every 20 s| Unread
  Unread --> DB
  Outbox -->|claim pending rows| DB
  Outbox -->|send| SMTP
  Cron -->|due-soon notifications| DB
  Cron -->|sweep backlog| Outbox
```

## Engineering highlights

- **Audited write path.** Every radar edit (inline field, form, board drag, bulk
  edit, close as duplicate) goes through `applyUpdate` in
  `src/server/radars/mutations.ts`: drop no-ops, validate the transition, apply
  derived effects, check the version, then write the row and one activity event
  with a field-level diff. A Prisma client extension in `src/lib/db.ts` throws on
  any radar update that did not declare an actor and on every hard delete. An
  integration test applies 21 patches, folds every recorded `FieldChange` back
  over the creation snapshot and asserts it reproduces the current row
  (`tests/integration/audit.test.ts`).
- **Optimistic concurrency.** Edits carry the `version` they were rendered with;
  the conditional update affects zero rows if someone else wrote first and
  `StaleRadarError` is raised. An integration test races two writers and
  expects exactly one to win.
- **Transactional outbox.** Email rows are written in the same transaction as the
  notifications they belong to, so mail is never sent for a rolled-back change
  and is never lost for a committed one. Sending runs in `after()`, retries
  with backoff, and recovers claims abandoned by a crashed sender
  (`src/server/email/outbox.ts`).
- **SSE with a fallback.** Events are published after commit to Upstash, relayed
  over a session-scoped SSE route, and replaced by polling when the stream keeps
  failing. The transport is isolated in `src/server/realtime/bus.ts`.
- **One field registry.** `src/lib/search/fields.ts` declares each filterable
  field once (label, operators, options, Prisma `where`, sort, column), and that
  entry drives the filter bar, URL parsing and validation, the query and the
  result table. The URL codec is property-tested with `fast-check`.

More detail and the reasoning behind each choice: [docs/DECISIONS.md](docs/DECISIONS.md).

## Security and permission model

What is enforced:

- Every page and server action requires a session (`requireUser()` in
  `src/server/guards.ts`); `src/middleware.ts` only bounces requests without a
  session cookie.
- Chat is the one access-controlled surface: readable by the originator, the
  assignee, helpers and admins, checked live on every read and write.
- Comments can be edited only by their author and deleted by their author or an
  admin. Chat messages are deleted by their author or an admin. Saved queries
  can be changed only by their owner.
- Radars are never hard-deleted and every change is attributed to an actor.
- Cron endpoints reject all requests unless `CRON_SECRET` is set and presented.
- Markdown is sanitized before rendering. Sign-in and sign-up are rate limited.

What is not enforced: any signed-in user can view, edit, reassign and close any
radar, and can manage components and milestones. `requireAdmin()` exists in
`src/server/guards.ts` but is not used by any route, and nothing in the app
grants admin rights (`User.isAdmin` is set in the database). The app is suited
to a small trusted team, not to multi-tenant use.

## Tech stack

| Layer | Choice |
|---|---|
| App | Next.js 16 (App Router, server components and actions), React 19, TypeScript |
| UI | Tailwind v4, shadcn on Base UI, cmdk, dnd-kit, sonner |
| Data | Prisma 7 with the Neon driver adapter, Neon Postgres (`pg_trgm`) |
| Auth | better-auth (email and password) |
| Realtime | Upstash Redis pub/sub over REST, Server-Sent Events |
| Email | nodemailer over SMTP, transactional outbox |
| Validation | zod |
| Tests | Vitest, fast-check |

## Local setup

Prerequisites: Node 24 (as used in CI) and a Neon database, plus SMTP and Upstash
credentials; see [docs/SETUP.md](docs/SETUP.md) for where to get each value.

```bash
cp .env.example .env     # fill in the values; do this before installing
npm ci                   # postinstall runs `prisma generate`, which reads DIRECT_URL
npm run db:migrate       # apply migrations
npm run db:seed          # taxonomy only: 1 component, 1 milestone
npm run dev              # http://127.0.0.1:3000
```

Then sign up at `/sign-up`. These commands are the scripts in `package.json`;
the dev server was not started while preparing this README, so the steps are
taken from the scripts and the CI workflow rather than from a fresh local run.
Set `EMAIL_TRANSPORT="json"` to render emails to the console instead of sending
them.

Other scripts: `npm run typecheck`, `npm run lint`, `npm run build`,
`npm run build:check` (webpack build, as CI uses), `npm run db:status`,
`npm run db:reset`, `npm run db:sql "..."`.

## Tests

- `npm run test` runs the unit suite (no database): 9 files, 89 tests covering
  the state machine, relations and cycle detection, the search URL codec,
  notification classification, mentions, Markdown rendering, email templates,
  chat membership and the middleware.
- `npm run test:integration` runs the integration suites (audit trail and
  concurrency, notifications and outbox, chat) against a real Postgres database.
  Point `DATABASE_URL` and `DIRECT_URL` at a scratch Neon branch, never at data
  you care about; the tests write to it. They are not run in CI unless the
  repository variable `RUN_INTEGRATION_TESTS` is `true` and test database
  secrets are configured, so CI currently skips them.

## CI

`.github/workflows/ci.yml` runs on pushes to `main` and on pull requests:
`npm ci`, typecheck, lint, unit tests and `next build --webpack`, using
placeholder environment values (nothing connects to a real service). A second
job runs migrations and the integration suite on `main` only when
`RUN_INTEGRATION_TESTS` is enabled.

## Deployment

Designed for Vercel with Neon: `vercel.json` runs
`prisma generate && prisma migrate deploy && next build` and registers one daily
cron. Required variables are listed in [docs/SETUP.md](docs/SETUP.md). The
deployment is currently unavailable, so no live link is provided.

## Current limitations

- No dashboard page and no attachments.
- Authorization is coarse (see above); there is no per-project access control.
- No `global-error.tsx`; no browser-level tests; integration tests do not run in
  CI by default.
- Bulk edits are last-write-wins.
- Text search uses trigram `ILIKE` without ranking.

## Roadmap

- Replace the redirect at `/` with a dashboard built from the existing queues,
  board and burnup chart.
- Add roles or per-project permissions and use `requireAdmin()` where needed.
- Add `global-error.tsx` and a browser test suite.
- Enable the integration job in CI against a scratch database branch.
- Search ranking if `ILIKE` stops being enough.
