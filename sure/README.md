# Sure — self-hosted personal finance (Maybe Finance fork)

This stack runs [Sure](https://github.com/we-promise/sure), the
community-maintained fork of the archived Maybe Finance app: a full personal
finance app (accounts, transactions, budgets, rules, imports, reports, and an
optional AI assistant) that you open at **<https://sure.seanreichel.com>**.

```
browser / desktop app / mobile app
        │  https://sure.seanreichel.com
        ▼
   Traefik (websecure, wildcard cert)          [traefik stack]
        ▼
   sure-web :3000  (Rails web)          ──┐
   sure-worker     (Sidekiq + cron)      ──┼─ sure_net
   sure-db         (Postgres 16)         ──┤
   sure-redis      (Redis 8)             ──┤
   sure-backup     (daily full backup)   ──┘   → /docker-data/sure/backups
```

- **`web`** — Rails app (`ghcr.io/we-promise/sure:stable`). The image entrypoint
  prepares/migrates the database on boot. Traefik is the only ingress:
  no host ports are published, so session cookies and provider flows never
  leave the wildcard-cert hostname.
- **`worker`** — Sidekiq: bank syncs, imports, recurring transactions, emails,
  and scheduled jobs (daily account sync, market-data import).
- **`db` / `redis`** — Postgres 16 (the data) and Redis 8 (queues + cache;
  safe to wipe). Both behind healthchecks that `web`/`worker` wait on.
- **`backup`** — the upstream `bin/sure-backup` service from the same image.
  Runs **always** (upstream ships it behind a profile), taking a full backup
  daily at 02:00 UTC.

## Deploy

1. **DNS** — point `sure.seanreichel.com` at this host (Cloudflare); the
   wildcard cert via `myresolver` already covers the hostname. Traefik must be
   running for the URL to work (the `traefik` network is external here).
2. **Secrets** — [`.env`](.env) (local compose, gitignored) or the Portainer
   stack env needs, at minimum:
   ```bash
   openssl rand -hex 64   # SECRET_KEY_BASE
   openssl rand -hex 16   # POSTGRES_PASSWORD
   openssl rand -hex 32   # ×3 → ACTIVE_RECORD_ENCRYPTION_* (recommended, before first start)
   ```
   Never rotate `SECRET_KEY_BASE` / the encryption keys on a live install —
   everything encrypted under them (bank tokens, emails, MFA secrets) becomes
   unreadable. Upstream's
   [docker hosting guide](https://github.com/we-promise/sure/blob/main/docs/hosting/docker.md)
   has the safe rotation procedure if you ever must.
3. **Stack name `sure`** — deploy as a stack named **sure** (Portainer, compose
   path `sure/docker-compose.yaml`) or locally:
   ```bash
   cd sure && docker compose up -d
   ```
   The stack name prefixes the data volumes (`sure_postgres-data`, …), so don't
   change it without renaming the volumes in `sure.yaml`.

Verify:

```console
$ docker compose ps          # web healthy (first boot migrates: ~1 min)
$ curl https://sure.seanreichel.com/up
up
$ docker compose logs web | grep -i security   # no [SECURITY] warnings
```

## First run

1. Open <https://sure.seanreichel.com> → **create your account**. The first
   user becomes the super admin (provider keys, instance settings, `/sidekiq`).
2. **Close signups**: since the hostname is public, go to
   **Settings → Self-Hosting → Onboarding → Closed** (or invite-only). Until
   then anyone who finds the URL can register.
3. Optional in the same settings area: require email confirmation, fetch a
   [Twelve Data](https://twelvedata.com/) key for exchange rates/securities
   (or pick Yahoo Finance — no key needed), and set sync schedules.

Bank sync needs your own provider credentials (Plaid/Simplefin/GoCardless
tokens etc.) under **Settings → Bank Sync** — self-hosted instances ship with
none. CSV/PDF imports and fully manual tracking work out of the box.

## Optional features

Everything below needs the variable both **here** (`stack env`/`.env`) **and
uncommented in the `x-rails-env` anchor in `sure.yaml`** — a var that isn't in
the anchor never reaches the containers. See [`sure.yaml`](sure.yaml) and
[`.env.example`](.env.example).

| Feature | How |
| --- | --- |
| AI assistant (chat, auto-categorize, PDF imports) | already configured in `.env` via **ClinePass** (Cline's subscription API): `OPENAI_URI_BASE=https://api.cline.bot/api/v1`, `OPENAI_MODEL=cline-pass/glm-5.3`, and `OPENAI_EXTRA_HEADERS={"X-Response-Format":"openai"}` — the header is mandatory (ClinePass's non-streaming responses nest under `data` without it, and Sure never streams from custom providers). Flat $9.99/mo sub; usage draws the 5 h/weekly/monthly ClinePass quota. Other providers: set the vars here + in the `x-rails-env` anchor on `sure.yaml`. Set-before-start vars: `LLM_CONTEXT_WINDOW=128000`, `LLM_MAX_RESPONSE_TOKENS=4096` (GLM-5.3 is a reasoning model; the 512 default clips replies) |
| Email (password resets, rule notifications) | uncomment the SMTP block in the anchor + set the values. Sent by the worker; `EMAIL_SENDER` should be an address your relay accepts |
| Passkeys / hardware MFA | uncomment the WebAuthn block (RP ID `seanreichel.com`), set *before* users register passkeys |
| Browser push notifications (preview, v0.7.7+) | enable **Settings → Preferences → Enable preview features**, then uncomment the `WEB_PUSH_VAPID_*` block in the anchor + set the three values (`WebPush.generate_key` for the pair — keep it forever: rotating it breaks registered browsers). Upstream [push docs](https://github.com/we-promise/sure/blob/main/docs/hosting/push-notifications.md) |
| Day-one safety copy of your encryption setup | backups already copy `.env` — but for git-based Portainer deploys Portainer's stack env lives in its DB, so the backup misses it: keep secrets in a password manager too |

## Security notes

- **Traefik-only ingress, no published ports** — plain-HTTP paths to this app
  don't exist; `RAILS_ASSUME_SSL=true` (Traefik terminates TLS, and handles the
  `:80 → :443` redirect itself).
- **Host-checking enforced** — `ALLOWED_HOSTS` / `ALLOWED_ORIGINS` are pinned
  to the hostname, and the current `stable` release (v0.7.7 / v2026.11.30) is
  where the checks went **live** (CORS allow-list + DNS-rebinding protection,
  upstream PR #1944): requests arriving with any other `Host`
  get a 403, and `/up` stays exempt for healthchecks. If you also reach the
  app by another name (LAN IP, Tailscale), add it to `ALLOWED_HOSTS` or those
  requests will 403. Only if you pin `SURE_IMAGE_TAG` back to
  ≤ v0.7.6-hotfix.2 do the vars become read-but-not-enforced — there the
  effective guard is Traefik itself, since the router only matches
  `Host(\`sure.seanreichel.com\`)` and no host ports are published.
- Secrets have no defaults: compose refuses to start with an empty
  `SECRET_KEY_BASE`/`POSTGRES_PASSWORD` rather than silently running with a
  guessable one.
- `/sidekiq` (queue dashboard) is visible to signed-in super admins only.

## Operations

**Backups** (automatic, daily 02:00 UTC → `BACKUP_DIR`, default
`/docker-data/sure/backups`; 7 days retained, manual backups never pruned):

```bash
docker compose run --rm backup create    # back up now (do this before upgrades)
docker compose run --rm backup list      # show versions/timestamps
docker compose stop web worker
docker compose run --rm backup restore <version>/<timestamp>-manual   # roll back in place
```

Each backup folder holds `db.dump`, `storage.tar.gz`, a copy of `.env` +
compose files, `manifest.json`, checksums and a standalone `restore.sh` that
can rebuild the instance into a new folder/machine. The backup folder contains
your `SECRET_KEY_BASE` — keep it private, encrypt off-site copies
(`backup-offsite` via rclone is in upstream's `compose.example.yml` if you
want it).

**Updates** (migrations run automatically on boot):

```bash
docker compose pull web worker           # or: re-pull + redeploy in Portainer
docker compose up -d
```

Pin the channel or version with `SURE_IMAGE_TAG` (`stable`, `latest` = alpha,
or e.g. `0.7.4` to hold/roll back), matching the tag across `web`, `worker`
and `backup` — they all use it.

**PostgreSQL major-version note** — this stack pins `postgres:16`, the layout
the `stable` channel (v0.7.7) is built around: v0.7.7's upstream compose pairs
its image with `postgres:16` and the `/var/lib/postgresql/data` mount, and its
backup tooling is PG16-era. Upstream `main` (v0.7.8 alphas, not `stable` yet)
moved their compose to PostgreSQL 18 — different volume mount
(`<vol>:/var/lib/postgresql`), a new `db-version-check` service, and an image
with a v18 `pg_dump`. When 0.7.8 reaches `stable`, this stack keeps working
unchanged (a v18 `pg_dump` backs up a v16 server fine), and to move to 18
later, follow upstream's
["PostgreSQL major version upgrades"](https://github.com/we-promise/sure/blob/main/docs/hosting/docker.md#postgresql-major-version-upgrades)
guide (`sh sure-backup upgrade-postgres`) rather than copying upstream's new
compose example over these files — the `db` service, volume mount, and backup
flow all differ between the two.

**Data layout** — `sure_postgres-data` (accounts, transactions, settings),
`sure_app-storage` (uploads: statements, imports, documents),
`sure_redis-data` (queues only). All top-level volumes, stack-name prefixed.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| URL unreachable | traefik running? DNS record for `sure.seanreichel.com`? `docker compose ps` here — web unhealthy means check `docker compose logs web` |
| 403 on every page (v0.7.7+ images) | `Host` header not in `ALLOWED_HOSTS` (e.g. reached via LAN IP) — add it, `docker compose up -d` |
| `web` stuck restarting | `docker compose logs web db` — first boot waits on db healthcheck; recreated_db volumes need matching `POSTGRES_USER`/`POSTGRES_DB` |
| Market-data sync "Failed to open TCP connection" to Yahoo | already mitigated by the explicit IPv4 `dns:` on web/worker; if it returns, see the `extra_hosts` note in upstream's `compose.example.yml` |
| Emails not arriving | SMTP block uncommented in the anchor **and** values set? Test: `docker compose exec worker printenv SMTP_ADDRESS EMAIL_SENDER` |
| Missed daily syncs (host sleeps) | set `SIDEKIQ_CRON_GRACE_PERIOD_SECONDS=86400`, recreate with `docker compose up -d` |
| Small host (≤512 MB) | the image already ships jemalloc/YJIT and a constrained Puma; only the sample-data generator and huge first imports exceed 512 MB |
| AI chat "no response" | raise `AI_RESPONSE_TIMEOUT` (local LLMs need far more than 90 s) |
| AI replies come back empty (`empty response content`) | reasoning tokens count against `LLM_MAX_RESPONSE_TOKENS` — raise it (4096 set in `.env` for GLM-5.3) |
| AI-status page shows failed probe rows (ClinePass) | expected: Sure's health probes intentionally don't send `OPENAI_EXTRA_HEADERS`, and the `/models` check lists the pay-as-you-go catalog (no `cline-pass/` slugs). Real chat/batch requests carry the header and work — test in the app, not the status page |

More: upstream [docker guide](https://github.com/we-promise/sure/blob/main/docs/hosting/docker.md)
(backups, encryption-key rotation, SMTP, WebAuthn, IPv6 binding) and
[Discord](https://discord.gg/36ZGBsxYEK).

## What's where in this stack

| File | Purpose |
| --- | --- |
| `docker-compose.yaml` | thin Portainer wrapper: external `traefik` network + include |
| `sure.yaml` | the stack: web/worker/db/redis/backup, Traefik + glance labels, env anchors |
| `.env` | real secrets for local compose (gitignored) |
| `.env.example` | every overridable variable, with generate commands |
