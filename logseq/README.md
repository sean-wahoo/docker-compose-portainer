# Logseq self-hosted web instance (web app + sync server, one URL)

This stack is a complete self-hosted Logseq you open in a browser at
**<https://logseq.seanreichel.com>**. It runs two containers behind that one
hostname:

- **`logseq-web`** — the Logseq **DB-version web app** (PWA), built from
  [`logseq/logseq`](https://github.com/logseq/logseq) master and served by nginx
  ([`ghcr.io/yshalsager/logseq-selfhost-web`](https://github.com/yshalsager/logseq-selfhost)).
- **`logseq-sync`** — the **DB Sync server** (Node adapter of Logseq's
  [`deps/db-sync`](https://github.com/logseq/logseq/tree/master/deps/db-sync),
  `ghcr.io/yshalsager/logseq-selfhost-sync`). It is where the graphs are
  actually stored, and it is also what your desktop and mobile clients sync
  through.

```
┌────────────┐   ┌────────────┐   ┌─────────────────────────────┐
│ Logseq DB  │   │ Logseq DB  │   │ any modern browser          │
│  desktop   │   │  mobile    │   │ → https://logseq.seanreichel.com │
│  app       │   │  app       │   │   (the web app itself)      │
└─────┬──────┘   └─────┬──────┘   └──────────┬──────────────────┘
      │  wss /sync + REST + assets           │ same URL + origin
      └──────────┬───────────────────────────┘
                 ▼
        Traefik (websecure, Host: logseq.seanreichel.com)
           ├─ /sync /api /assets /graphs /admin /e2ee
           │   /health /openapi.json /mobile  → logseq-sync:8787
           └─ everything else (the SPA)       → logseq-web:8080
                     │
             logseq_sync_data volume
             (index.sqlite + per-graph db.sqlite + uploaded assets)

MCP (deliberately NOT on the server):

┌──────────────┐  MCP (Streamable HTTP)  ┌────────────────────┐
│ Claude Code / │ ──────────────────────▶│ Logseq DB desktop  │
│ any MCP client│  127.0.0.1:12315/mcp   │ app (open graph,   │
└──────────────┘   Bearer <API token>    │ decrypted)         │
                                        └─────────┬──────────┘
                                                  │ normal client sync
                                                  ▼
                                          every other device (incl. the web app)
```

MCP goes **through the desktop client**, not this deploy: the client serves the
currently-open graph (works even for end-to-end-encrypted graphs, since the
client decrypts), and anything an agent writes syncs out to your phone and
the web app like any other edit.

> [!IMPORTANT]
> Logseq's database version is in beta ("the new mobile app and RTC is in
> alpha"). Data loss is possible — run the backups below and enable E2EE on
> graphs you care about. Keep both images roughly contemporary with your
> clients; the sync protocol and web app are still moving.

## Deploy

1. The DNS record and wildcard cert (`myresolver`) for `logseq.seanreichel.com`
   you already have still apply — no new hostnames.
2. In Portainer, redeploy this directory as a stack named **`logseq`** (the
   stack name prefixes the `sync_data` volume: `logseq_sync_data` — existing
   graph data is untouched by the update).
3. Optionally set env overrides — see [`.env.example`](.env.example). The
   defaults match the public Logseq Cognito pool, so the only values you'd
   normally set are `DB_SYNC_ADMIN_TOKEN` and `DB_SYNC_LOG_LEVEL`.
4. Re-pull + redeploy occasionally (stack update) so the **web** and **sync**
   images stay in step with client updates; both auto-track upstream and are
   published weekly.

Verify:

```console
$ curl https://logseq.seanreichel.com/health
{"ok":true}                                     # → logseq-sync
$ curl -i https://logseq.seanreichel.com/graphs  # auth wall → 401  → logseq-sync
$ curl -s https://logseq.seanreichel.com/ | head -1
<!DOCTYPE html>                                 # → logseq-web (the SPA)
```

## Open it on the web

1. Open <https://logseq.seanreichel.com> in a browser (Chromium-based is
   recommended; HTTPS is required for the app's local storage, which Traefik
   already provides).
   > [!WARNING]
   > **Use the https URL — especially on phones.** The web app's local graph
   > database is SQLite-WASM on the browser's OPFS, which browsers only expose
   > in a **secure context**: real HTTPS, or literal `localhost`. That's why
   > `http://127.0.0.1:8080` works from a *desktop* browser (the localhost
   > exemption), while the same address over plain HTTP from a phone sends the
   > app into an **infinite reload loop** — on mobile, the app's sqlite-error
   > handler is literally `window.location.reload()`
   > (`src/main/frontend/persist_db/browser.cljs`), so every failed open just
   > reloads and fails again. There is no way to serve it over plain HTTP and
   > fix this in the proxy — test mobile through Traefik's https (or
   > `adb reverse tcp:8080 tcp:8080` and browse `http://localhost:8080` on an
   > Android phone, which gets the localhost exemption).
   >
   > Browser support at the mobile edge is beta-quality: iOS Safari's OPFS
   > implementation is the least reliable (upstream
   > [logseq#12905](https://github.com/logseq/logseq/issues/12905) documents
   > storage-pressure evictions); Android Chrome works best. For real phone
   > use, prefer the native apps (Android apk / iOS TestFlight) pointed at the
   > same sync server.
   >
   > On **Firefox**: the storage layer is fine — the app's worker uses
   > SQLite-WASM's `opfs-sahpool` VFS (no SharedArrayBuffer, no
   > cross-origin-isolation headers needed), which desktop Firefox supports
   > since v111. But it's a second-class ride: pasting from outside the app is
   > broken by a longstanding clipboard bug
   > ([db-test#919](https://github.com/logseq/db-test/issues/919)), and the web
   > version's backup/export flow officially wants Chromium ("use only
   > Chromium-based browsers" per the DB FAQ — it relies on the File System
   > Access API). And "Firefox" on an iPhone is WebKit under the hood, so it
   > inherits every Safari caveat above.
2. **Sign in / sign up with email** (email + password / verification code).
   The web app's email sign-in talks straight to Logseq's public Cognito pool,
   which allows any origin, so it works from this hostname.
   > [!NOTE]
   > The hosted-UI **social logins** (Google, Apple, …) redirect only to
   > Logseq's own registered origins (`app.logseq.com` etc.) — they cannot come
   > back to a custom domain. If your account was created through a social
   > provider, sign in once at <https://app.logseq.com> and add a
   > password-based login to the account, or keep using the desktop/mobile
   > clients.
3. Set **Settings → Advanced → Sync Server URL** =
   `https://logseq.seanreichel.com` — the same origin you are on. This is a
   per-browser setting (localStorage), and logging out clears it — re-enter it
   after any logout, before signing in again.
4. Your synced graphs appear in the graph list; create more with
   **Create db graph → "Use Logseq Sync?"** (and E2EE if set up — see below).

The browser keeps a local working copy (IndexedDB/OPFS) and syncs continuously.
Clearing site data only loses that browser's copy — the graph lives on the
server and re-downloads after signing in again (just re-enter the Sync Server
URL).

### Testing with a phone (and never triggering the loop)

The loop happens **only** when the app is served over plain HTTP to a
non-localhost origin — which can never happen through this stack:

- the compose publishes **no ports** — Traefik is the only ingress, and
- Traefik 308-redirects `http://logseq.seanreichel.com` → `https://…` globally
  (`entryPoints.web.http.redirections` in `traefik/configs.yaml`).

So the rule is simply: **test the phone against the deployed https URL**.
If you need more surgical setups:

| Goal | How |
| --- | --- |
| Test on a phone at all | deploy the stack, open `https://logseq.seanreichel.com` — done |
| Phone test without public exposure (on-LAN) | AdGuard DNS rewrite `logseq.seanreichel.com` → Traefik host LAN IP; phone gets the same hostname, cert and code path internally |
| Test the bare `:8080` container from an Android phone | `adb reverse tcp:8080 tcp:8080`, then open `http://localhost:8080` in phone Chrome (localhost stays a secure context) |
| Run the container for desktop-only experiments | publish as `-p 127.0.0.1:8080:8080` so phones can never reach the plain-HTTP copy; the desktop then uses the localhost exemption |

The only way to hit the reload loop is `docker run -p 8080:8080 …` (the
upstream example compose binds `0.0.0.0` by default — that's the trap) and
browsing to it from a phone over plain HTTP. If a phone is stuck looping: just
close the tab — the graph never opened, nothing was written.

> [!NOTE]
> There is no proxy- or header-level fix for the loop itself: a "secure
> context" is a browser property ([HTTPS or literal
> localhost](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts)),
> and the reload-on-sqlite-error behavior is compiled into the app
> (`persist_db/browser.cljs`). The only real fix is upstream — don't reload
> when `!window.isSecureContext`, show an error instead.

## Desktop and mobile

Unchanged: same URL, same account, same volume.

1. Install a **database-version** client (not the classic 0.10.x "OG" apps —
   those cannot open DB graphs at all):
   - Desktop: latest release from <https://github.com/logseq/logseq/releases> (2.0.x)
   - Android: the `.apk` from the same releases page (the new native app)
   - iOS: the new DB app via TestFlight
2. Sign in with your **Logseq account** (free; made in-app, at app.logseq.com,
   or on this web instance).
3. Set **Settings → Advanced → Sync Server URL** = `https://logseq.seanreichel.com`.
   (Logging out clears it — re-enter after any logout, before signing in again.)
4. Make sure "Use Logseq Sync Beta" / sync beta is enabled before creating graphs.

### Create a synced graph (once, from the web app or any client)

1. If you want end-to-end encryption, first do the one-time **Settings →
   Encryption** password setup (desktop client).
2. Sidebar graph name → **Create db graph** → name it → check **"Use Logseq Sync?"**
   (and E2EE if set up in step 1).
3. A green sync dot appears in the top bar. Create as many synced graphs as you
   like — each becomes one `db.sqlite` on the server.

Every device signed into the same account with the same Sync Server URL sees
the same graphs; edits on the phone show up on the web app (and vice versa)
moments later over the `/sync/:graph` WebSocket.

## MCP

Two client-side options. Both are Streamable HTTP MCP servers over the same
graph-aware tools; neither needs anything from this deploy except a synced,
up-to-date graph on the machine.

### Option A — the desktop app's built-in MCP server (recommended)

Built into DB-version desktop builds (2.0.1+; `src/electron/electron/mcp_server.cljs`):

1. In the desktop app, enable the **HTTP API server** (Settings →
   Features → *Enable HTTP API server*; or the API/toolbar icon → Start server).
2. **Add an authorization token** (Settings → HTTP API / API icon → tokens).
   With no token set, recent builds accept any local caller — set one, and keep
   the host at the default `127.0.0.1`.
3. Enable the **MCP server** toggle (on 2.0.x: Settings → AI → *MCP Server*; on
   older builds the same Features page). It depends on the HTTP API server.
4. Point any MCP client at `http://127.0.0.1:12315/mcp` with header
   `Authorization: Bearer <your token>`. The endpoint does DNS-rebind checking on
   that exact Host header, so talk to it *as* `127.0.0.1:12315`.

Claude Code:

```bash
claude mcp add --transport http logseq http://127.0.0.1:12315/mcp \
  --header "Authorization: Bearer <your token>"
```

Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "logseq": {
      "type": "http",
      "url": "http://127.0.0.1:12315/mcp",
      "headers": { "Authorization": "Bearer <your token>" }
    }
  }
}
```

Keep the desktop app open while you use it. From another machine, tunnel it
(`ssh -L 12315:127.0.0.1:12315 your-host`) — don't expose the port; the MCP server
only guards the loopback Host header.

### Option B — the `logseq` CLI's MCP server

[`@logseq/cli`](https://www.npmjs.com/package/@logseq/cli) runs the equivalent
server against the in-app graph (with the same API token), or directly against a
local graph file:

```bash
npm install -g @logseq/cli

# in-app graph: needs the desktop app (API server on, token set)
LOGSEQ_API_SERVER_TOKEN=<token> logseq mcp-server -g <graph name>

# or directly against a graph sqlite file (offline / headless)
logseq mcp-server -g /path/to/graph.sqlite
```

Useful for headless setups. For synced graphs use the in-app mode — writes go
through the running client and stay consistent with the open graph.

### Why not MCP on the server?

- The community `sync-worker` image (semantic REST + `POST /mcp` on the server)
  uses storage **incompatible** with this image — you'd pick one or the other.
- Its API authenticates with per-graph personal access tokens (`logseq_pat_…`),
  which only recent **nightly** clients can mint.
- On E2EE graphs the server sees ciphertext: search matches only ciphertext, refs
  degrade — because encryption is the point, we keep the server a dumb pipe and
  do agent access at the client, where data is already decrypted.
- Clients move writes through sync automatically; nothing extra to keep in step.

## Routing (one hostname, two backends)

Traefik paths by prefix. The **api** router claims every top-level path the
db-sync dispatcher serves (upstream `deps/db-sync` `worker/dispatch.cljs`); the
**web** router gets the rest.

| Path prefix | Goes to | Purpose |
| --- | --- | --- |
| `/sync` | `logseq-sync` | per-`<graph-id>` WebSocket sync channel |
| `/api` | `logseq-sync` | `/api/v1/...` semantic REST + personal access tokens |
| `/assets` | `logseq-sync` | asset upload / signed download |
| `/graphs` | `logseq-sync` | graph index (list/create/delete) |
| `/admin` | `logseq-sync` | operator graph-deletion endpoints |
| `/e2ee` | `logseq-sync` | encryption key management |
| `/health`, `/openapi.json` | `logseq-sync` | readiness, API discovery |
| `/mobile` | `logseq-sync` | mobile push-device registration |
| *everything else* | `logseq-web` | the SPA (`/`, `/js`, `/css`, `/img`, `*.mjs`, `*.wasm`) |

If a future `logseq-selfhost-sync` image adds a new top-level route, add its
`PathPrefix` to the `logseq-api` rule in `logseq.yaml` — until then the SPA
(falls back to `index.html`) would swallow it.

## Security notes

- **Anyone with a Logseq account can use this server** if they learn the URL —
  auth is Logseq's public Cognito pool and the Node adapter has no user
  allow-list. Keep the URL private; it's a personal instance in practice.
- **Signing up is open** on the web instance: anyone reaching the site can
  create a Logseq account (at Logseq's Cognito) and then see *their own* graphs
  on your server. They cannot see yours; still, if you want nobody but yourself
  in the data plane, put an IP allow-list or access control (e.g. Traefik
  basic-auth middleware, or Cloudflare Access in front of the web paths) on the
  hostname.
- `DB_SYNC_ADMIN_TOKEN` (header `x-db-sync-admin-token`) **passes the graph access
  check on sync and asset routes** and unlocks operator graph-deletion endpoints.
  It is data-plane access — treat it like a password, or leave it unset.
- E2EE graphs encrypt block titles/names and asset bytes on the server; structure
  (orders, tags, property values, refs) stays plaintext. Enable it per-graph.
- Both containers run read-only/non-root (distroless sync; unprivileged nginx
  web), all caps dropped, no host ports — Traefik is the only way in.

## Operations

**Backups** — everything live in the `logseq_sync_data` volume (`/app/data`:
`index.sqlite`, per-graph `data/graphs/<user>/<graph>/db.sqlite`, `data/assets/`).
The web container is stateless (the bundle is baked into its image):

```bash
docker run --rm -v logseq_sync_data:/data -v /path/on/server:/backup alpine \
  tar czf /backup/logseq-sync-$(date +%F).tar.gz -C /data .
```

(E2EE graphs are ciphertext at rest, so off-site backups are fine.)

**Updates** — clients auto-update; beta protocol drifts. If devices stop
syncing after a client update, re-pull **both** images (`Re-pull image and
redeploy` in Portainer, or `docker compose pull && docker compose up -d`).
Upstream ref bumps are published roughly weekly and shown as image tags (e.g.
`20261121-9af1a19`); pin `IMAGE_TAG` if you want to control upgrade timing.

**Troubleshooting**

| Symptom | Check |
| --- | --- |
| Phone shows an endless reload loop / unusable over `http://<ip>:8080` | Not a stack bug: OPFS (the web app's local DB) needs a secure context. Plain HTTP on a phone = no OPFS = mobile's reload-on-sqlite-error loop. Use the https URL; see the warning in "Open it on the web" |
| `curl /health` fails | stack down/up, `docker logs logseq-sync`; port is 8787 via Traefik only |
| `/` returns 404 or JSON instead of the app | `logseq-web` up? `docker logs logseq-web`; check the `logseq-web` router exists in Traefik |
| 401 from `/graphs` in the browser console | expected — that's the auth wall working |
| Web app loads, can't sign in (Google/Apple button) | hosted-UI social logins are bound to Logseq's own origins — use the email sign-in (see note above) |
| Sign-in OK on web but no graphs sync | Sync Server URL set to `https://logseq.seanreichel.com`? re-enter after any logout; sync beta enabled? |
| A sync/API path 404s *in the app but not curl* via another path container | new top-level route upstream — add its `PathPrefix` to the `logseq-api` rule |
| Client can't sign in / sync | re-enter Sync Server URL (cleared on logout); client build ≥ Apr 2026; check cloud icon in top bar |
| Mobile can't see a graph | created *with* "Use Logseq Sync?"? Same account? Graphs tab → remote graphs → download |
| Large uploads/downloads fail mid-way | Traefik v3's default `readTimeout` (60s) can cut big slow asset uploads: raise `entryPoints.websecure.transport.respondingTimeouts.readTimeout` |
| General debugging | set `DB_SYNC_LOG_LEVEL=debug` (logs every request incl. failed downloads), redeploy, `docker logs -f logseq-sync` |

## What's where in this stack

| File | Purpose |
| --- | --- |
| `docker-compose.yaml` | thin Portainer wrapper: external `traefik` network + include |
| `logseq.yaml` | the actual stack: `web` + `sync` services, path-split Traefik labels, data volume |
| `.env.example` | overridable env vars (defaults match upstream image defaults) |
