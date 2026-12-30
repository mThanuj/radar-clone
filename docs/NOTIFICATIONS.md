# Notifications, email and chat

## Notifications

There are 20 notification reasons in four categories (assignment, discussion,
workflow, planning). Each is deliverable in-app, by email, or both, per user.
The catalog in `src/lib/notifications/catalog.ts` is the single definition: the
settings page renders from it and the server filters on it, so a toggle cannot
mean two different things. `tests/unit/notifications.test.ts` checks that the
catalog covers every reason in the schema and that precedence values are unique.

Fan-out (`src/server/notifications/fanout.ts`) runs inside the same transaction
as the change that caused it. Suppression is applied in a fixed order: actor,
per-radar mute, global email switch, category toggle, with `@mention` overriding
the last two. The integration suite (`tests/integration/notifications.test.ts`)
covers these cases.

`@all` in a comment reaches every active account rather than the radar's
followers. It is a separate reason from `@mention` so that it does not inherit
the override: a broadcast still answers to each reader's mute, category toggle
and global mail switch. The handle `all` is reserved so no account can shadow
it, and the composer shows the number of recipients before sending.

## Email outbox

Mail goes through an outbox (`src/server/email/outbox.ts`) written in the same
transaction as the notification, so mail can neither be lost nor sent for a
change that rolled back. Sending happens in `after()` so it never delays a save.
Each sweep claims pending rows from the whole backlog (in batches) rather than
only the rows it just created, so a failed message is retried the next time anyone changes a radar,
with backoff and a maximum attempt count. A row stuck in the in-flight state
after a crashed sender is taken back after a timeout instead of being lost.

`/api/cron/daily` is the backstop for stretches when nobody uses the app. It is
one job because Vercel's Hobby plan allows cron only once per day: it raises
`DUE_SOON` notifications and sweeps the outbox.

When mail is not arriving, ask the deployment rather than guessing. The same
endpoint drains the queue and reports it:

```bash
curl -H "Authorization: Bearer $CRON_SECRET" "https://<host>/api/cron/email?verify=1"
```

`queue.byStatus` empty with `queue.notifications: 0` means fan-out found nobody
to tell, which is a different problem from mail that will not send. Fan-out
drops the actor, so a deployment with a single account never notifies anyone;
the test button on `/settings/notifications` is the only path that mails you
directly.

## Realtime delivery

After commit, `schedulePush` (`src/server/realtime/notify.ts`) publishes an
event per recipient to Upstash pub/sub. The SSE route
(`src/app/api/notifications/stream/route.ts`) derives the channel from the
session, so a user can only ever receive their own events, and it keeps the
Upstash credential server-side. The client (`notification-provider.tsx`) falls
back to polling `/api/notifications/unread` every 20 seconds after repeated
stream failures.

## Chat

Each radar has a private chat beside its activity feed, for the people working
it: comments are the public technical record, chat is the short exchange around
it. It notifies nobody (no inbox row, no email, no settings toggle), only an
unread badge on the tab and a toast if a message lands while you are elsewhere.
It is deliberately not searchable: the search layer has no concept of per-row
authorization, and adding one for a single table is how leaks happen.

Who can read it: the originator, the assignee, anyone helping, and any admin.
Membership is evaluated live on every read and write, so handing a radar on
hands the conversation with it.

This is the only access-controlled surface in the app; see the security notes in
the README. The rule lives in one pure function (`src/lib/chat/membership.ts`)
behind one gate (`src/server/chat/access.ts`), and every chat read takes the
`ChatAccess` that gate returns, so a query cannot forget to authorize itself.

Messages ride the existing per-user realtime channels rather than a channel of
their own, which makes "you can only receive your own" structural rather than a
check someone has to remember.
