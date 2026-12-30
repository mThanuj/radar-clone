# Setup and credentials

All of the variables in `.env.example` are required except where noted. The app
validates them at startup (`src/lib/env.ts`) and refuses to boot with a message
naming whatever is missing, rather than failing later when the first email tries
to send.

`prisma generate` runs as a `postinstall` step and reads `prisma.config.ts`,
which needs `DIRECT_URL`. Create `.env` from `.env.example` before running
`npm install`, or export placeholder values for the variables (the CI workflow
does the latter).

## Neon (database)

1. [console.neon.tech](https://console.neon.tech) -> **New Project**.
2. **Connection Details** -> copy the **pooled** string (host contains
   `-pooler`) into `DATABASE_URL`. The runtime uses it through the Neon driver
   adapter in `src/lib/db.ts`.
3. Toggle off "Pooled connection" and copy the **direct** string into
   `DIRECT_URL`. Migrations need this one; pgbouncer cannot run DDL.

## Email (SMTP)

Any SMTP provider works. With Gmail you need an app password, which requires
2-Step Verification:

1. [myaccount.google.com/security](https://myaccount.google.com/security) ->
   turn on **2-Step Verification** if it is not already.
2. [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
   -> create an app password and copy the 16 characters (shown once).
3. Fill in:
   ```
   SMTP_HOST="smtp.gmail.com"
   SMTP_PORT="587"
   SMTP_USER="you@gmail.com"
   SMTP_PASS="the 16 characters, spaces removed"
   SMTP_FROM="Radar <you@gmail.com>"
   ```

Gmail allows roughly 500 messages a day and rewrites the From header to your own
address, which is fine for a small instance. **Settings -> Notifications -> Send a
test email** goes straight through SMTP rather than the queue, so a bad password
surfaces immediately.

To avoid real mail during development, set `EMAIL_TRANSPORT="json"`: every
message is rendered to the server console instead.

## Upstash (realtime)

1. [console.upstash.com](https://console.upstash.com) -> **Create Database** ->
   Redis, in the region closest to your Vercel region.
2. On the database page, open **REST API** and click **.env**.
3. Copy `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`.

Use the read-write token. It stays server-side: the browser talks to the app's
own SSE endpoint, never to Upstash.

## Cron secret

Any random string; Vercel Cron sends it as `Authorization: Bearer $CRON_SECRET`.

```bash
openssl rand -hex 24
```

Required in production. The cron endpoints reject every request until it is set,
so an unconfigured deployment has closed endpoints rather than open ones.

## Seed data

`npm run db:seed` is idempotent. It creates the taxonomy only (one component and
one milestone) and no users or radars; sign up at `/sign-up` to create the first
account. The `SEED_ADMIN_*` variables in `.env.example` are not read by any
script in the repository. Nothing in the app grants admin rights: `User.isAdmin`
defaults to false and can only be set directly in the database. The default
queues (My Open Radars, Assigned to Me, Originated by Me, Watching, Unassigned,
Recently Closed) are created for each account the first time the sidebar loads.

## Deploying to Vercel

`vercel.json` runs `prisma generate && prisma migrate deploy && next build` and
registers one daily cron (`/api/cron/daily`). Set `DATABASE_URL` (pooled),
`DIRECT_URL` (unpooled), `BETTER_AUTH_SECRET`, the SMTP and Upstash variables
and `CRON_SECRET` in the Vercel project. `BETTER_AUTH_URL` is optional there:
`src/lib/auth.ts` derives the host from Vercel's system variables.
