# netbird

Self-hosted [NetBird](https://netbird.io) VPN on the homelab, giving LAN/internet
peers a WireGuard mesh into `docker-ubuntu` (192.168.1.50) and onward to other
LAN resources. Primary use case: remote access to the local Radiance LLM API
(`http://<peer-netbird-ip>:8000/v1`) without exposing it to the internet.

- **Dashboard URL**: `https://netbird.miikonet.net` (catch-all vhost → dashboard);
  management API/gRPC on the same hostname.
- **Deployment**: Dockhand git stack `netbird` (Prod env) on 192.168.1.50.

## Stack

| Service | Image | Host ports (192.168.1.50) | Role |
|---|---|---|---|
| netbird-server | `netbirdio/netbird-server:0.85.2` | `8091/tcp` (mgmt+signal+relay HTTP/gRPC), `3478/udp` (embedded STUN) | Combined management server |
| dashboard | `netbirdio/dashboard` pinned by digest (= upstream `main`) | `8090/tcp` | Web UI (embedded Dex IdP) |

Host ports 8080/8081 on the Docker box are already taken (gluetun/pelican), hence
8090/8091. State lives in the named volume `netbird_data` (`/var/lib/netbird`,
SQLite store — no postgres/nats/coturn).

## Architecture

```
peer (WireGuard/UDP) ──> OPNsense DNat wan udp 3478 ──> 192.168.1.50:3478 (embedded STUN)
peer (control plane) ──> netbird.miikonet.net (CF DNS-only → WAN → Caddy :443)
                          │
                          ├─ @grpc matcher (Content-Type: application/grpc*) ──> h2c://192.168.1.50:8091
                          ├─ /relay* /ws-proxy/* /api/* /oauth2/* ──────────────> http://192.168.1.50:8091  (PLAIN http!)
                          └─ catch-all ─────────────────────────────────────────> 192.168.1.50:8090 (dashboard)
```

The combined server does management + signal + relay + STUN in one container;
`config.yaml` sets `exposedAddress`, auth issuer/redirect URIs, and the SQLite
store. `dashboard.env` (secret-free) points the dashboard's embedded Dex at the
same OAuth endpoints.

## Public surface

- `netbird.miikonet.net` — Cloudflare A record → `144.138.112.76`, **DNS-only**
  (gRPC/WebSocket/STUN need raw connectivity; no CF proxy).
- OPNsense: DNat WAN `tcp/udp 443 → 192.168.1.50:443` (existing Caddy rule) and
  DNat WAN `udp 3478 → 192.168.1.50:3478` (STUN). WAN pass rules for 443/3478 sit
  **above** the bogon/private-network block rules so CGNAT clients (100.64/10)
  can connect. STUN reachability from the WAN verified.

## Secrets (dockhand env store → `.env.dockhand`)

| Var | Purpose | Generate with |
|---|---|---|
| `NB_AUTH_SECRET` | Relay/signal shared secret | `openssl rand -base64 32`, strip `=` padding |
| `NB_STORE_ENCRYPTION_KEY` | SQLite datastore encryption | `openssl rand -base64 32`, keep `=` padding |
| `NB_SETUP_PAT_ENABLED` | `true` only during first-boot owner bootstrap, then remove | — |

The owner PAT + dashboard password live in Proton Pass item **"NetBird
(netbird.miikonet.net)"**; the reusable setup key is also recorded there.
`config.yaml` and `dashboard.env` are secret-free and safe to keep public.
A `.env.example` with the three var names ships in this repo for non-Dockhand
deployments.

## Prerequisites

- Docker Engine + Compose v2 on the host; free LAN ports 8090, 8091, 3478/udp.
- DNS record + reverse proxy for `netbird.miikonet.net` (Caddy with a wildcard
  LE cert works; TLS resolvers 1.1.1.1).
- UDP/3478 reachable from the internet (DNat) for direct peer connections;
  without it everything falls back to the relay (works, slower).

## Setup from scratch

### Directory layout

```
netbird/
├── compose.yaml
├── config.yaml      # server config (exposedAddress, auth, sqlite)
├── dashboard.env    # dashboard env (secret-free)
└── .env.example     # NB_AUTH_SECRET etc. for non-Dockhand deploys
```

### compose.yaml

```yaml
name: netbird

x-logging: &logging
  driver: json-file
  options:
    max-size: "50m"
    max-file: "3"

services:
  dashboard:
    # No semantic version tags are published for the dashboard image; pinned by
    # digest (currently = upstream "main" @ 2026-12-23). Bump deliberately.
    image: netbirdio/dashboard@sha256:4af46a95c7b66f1b3197af0392272d5cdac81d024e8d976630e0d25e5f98d116
    restart: unless-stopped
    ports:
      - "192.168.1.50:8090:80"
    env_file:
      - dashboard.env
    logging: *logging

  netbird-server:
    image: netbirdio/netbird-server:0.85.2
    restart: unless-stopped
    ports:
      # HTTP/gRPC (management + signal + relay) for Caddy via host LAN IP
      - "192.168.1.50:8091:80"
      # Embedded STUN — OPNsense DNat forwards WAN udp/3478 here
      - "3478:3478/udp"
    environment:
      - NB_AUTH_SECRET=${NB_AUTH_SECRET}
      - NB_STORE_ENCRYPTION_KEY=${NB_STORE_ENCRYPTION_KEY}
      - NB_SETUP_PAT_ENABLED=${NB_SETUP_PAT_ENABLED:-false}
    volumes:
      - netbird_data:/var/lib/netbird
      - ./config.yaml:/etc/netbird/config.yaml
    command: ["--config", "/etc/netbird/config.yaml"]
    logging: *logging

volumes:
  netbird_data:
```

### Validate and start

```bash
docker compose config
docker compose up -d
curl -fsS https://netbird.miikonet.net/oauth2/.well-known/openid-configuration >/dev/null && echo server-up
```

## Deploy (dockhand git stack)

1. Gitea repo `miikonet/netbird` (this repo), dockhand git stack in Prod env.
2. Env store: `NB_AUTH_SECRET`, `NB_STORE_ENCRYPTION_KEY`, `NB_SETUP_PAT_ENABLED=true`.
3. Deploy; wait for `netbird-server` to pass its readiness check (OIDC
   discovery above returns 200).
4. Bootstrap owner (one-time):
   ```bash
   curl -fsS -X POST https://netbird.miikonet.net/api/setup \
     -H 'Content-Type: application/json' \
     -d '{"email":"<admin email>","name":"Owner","password":"<long random>","create_pat":true,"pat_expire_in":7}'
   ```
   Store the returned PAT + password in Proton Pass, then set `NB_SETUP_PAT_ENABLED=false`
   (or delete the var) and redeploy. (`NB_SETUP_PAT_ENABLED` now ships false in the
   env store; the bootstrap already ran.)
5. In the dashboard (or via API with the PAT): create setup keys, groups and a
   policy allowing the needed peer→peer traffic (e.g. remote peer → PC peer,
   tcp/8000). API gotcha: `POST /api/policies` creates the policy **disabled** —
   `PUT` it with `enabled: true` and the rules (`enabled: true` each).

## Clients

```bash
netbird up --management-url https://netbird.miikonet.net --setup-key <KEY>
```

Windows: `netbird_installer_0.85.2_windows_amd64.exe` from the GitHub release.
Synology/QNAP-style NAS without systemd: run the binary with the foreground flag
(`netbird up -F --management-url ... --setup-key ...`) from an autostart script.

## Healthchecks & troubleshooting

- **Readiness**: `curl -fsS https://netbird.miikonet.net/oauth2/.well-known/openid-configuration`
  → 200 once the server is up.
- **Clients hang "missing port in address"**: `exposedAddress` in `config.yaml`
  must include the port — `https://netbird.miikonet.net:443`, not the bare host.
- **Peers stuck at "Connecting" after a server restart**: expected — existing
  peers hold stale registrations. Restart the netbird daemon on each peer
  (fresh registration) or remove/re-add the peer.
- **Relay returns 502/426 on WebSocket upgrade**: the Caddy vhost must proxy
  `/relay*` `/ws-proxy/*` `/api/*` `/oauth2/*` with plain `http://` (HTTP/1.1),
  **not** `h2c://` — h2c breaks the upgrade. Only the gRPC matcher uses `h2c://`.
- **No direct peer connections (relay only)**: check OPNsense DNat udp/3478 and
  that STUN answers from the WAN (`stun.server.com` test or `netbird status -d`
  on a peer showing the server's public endpoint).
- **Signal path**: the signal WebSocket is served at `/ws-proxy/signal` on the
  management port; Caddy must pass it through (covered by `/ws-proxy/*` above).

## Operations

- **Upgrades**: bump the `netbirdio/netbird-server` tag in `compose.yaml`; the
  dashboard tracks `main` (no semver tags published) — re-pin the digest
  deliberately and test.
- **Backup**: stop the stack, tar the `netbird_data` volume + `config.yaml`.
  Restore = untar into a fresh volume; keep `NB_AUTH_SECRET`/`NB_STORE_ENCRYPTION_KEY`
  identical.
- **Config changes**: `config.yaml` is a bind mount — `docker compose up -d
  netbird-server` after edits; existing peers need a daemon restart (see above).
- **Firewall note (peer hosts)**: if the peer's host has a restrictive firewall
  (ufw), docker-bridge → host traffic can be silently dropped; allow the
  service port on the docker bridge interfaces and the WireGuard interface
  (`wt0`) explicitly.