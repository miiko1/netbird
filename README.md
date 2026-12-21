# netbird

Self-hosted [NetBird](https://netbird.io) VPN on the homelab, giving LAN/internet
peers a WireGuard mesh into `docker-ubuntu` (192.168.1.21) and onward to other
LAN resources. Primary use case: remote access to the local Radiance LLM API
(`http://<pc-netbird-ip>:8000/v1`) without exposing it to the internet.

## Stack

| Service | Image | Host ports (192.168.1.21) | Role |
|---|---|---|---|
| netbird-server | `netbirdio/netbird-server:0.85.2` | `8081/tcp` (mgmt+signal+relay HTTP/gRPC), `3478/udp` (embedded STUN) | Combined management server |
| dashboard | `netbirdio/dashboard:main` | `8080/tcp` | Web UI (embedded Dex IdP) |

State lives in the named volume `netbird_data` (`/var/lib/netbird`, SQLite store).

## Public surface

- `netbird.miikonet.net` — Cloudflare A record → `144.138.112.76`, **DNS-only**
  (gRPC/WebSocket/STUN need raw connectivity; no CF proxy).
- OPNsense: DNat WAN `tcp/udp 443 → 192.168.1.21:443` (existing Caddy rule) and
  DNat WAN `udp 3478 → 192.168.1.21:3478` (STUN). WAN pass rules for 443/3478 sit
  **above** the bogon/private-network block rules so CGNAT clients (100.64/10)
  can connect.
- Dockhand Caddy vhost routes `netbird.miikonet.net`: gRPC (`Content-Type:
  application/grpc*`) and `/relay* /ws-proxy/* /api/* /oauth2/*` → `h2c://192.168.1.21:8081`,
  everything else → `192.168.1.21:8080` (dashboard). TLS = existing wildcard LE cert.

## Secrets (dockhand env store → `.env.dockhand`)

| Var | Purpose |
|---|---|
| `NB_AUTH_SECRET` | Relay/signal shared secret (`openssl rand -base64 32`, strip `=`) |
| `NB_STORE_ENCRYPTION_KEY` | SQLite datastore encryption (`openssl rand -base64 32`, keep `=` padding) |
| `NB_SETUP_PAT_ENABLED` | `true` only during first-boot owner bootstrap, then remove |

`config.yaml` and `dashboard.env` are secret-free and safe to keep public.

## Deploy (dockhand git stack)

1. Gitea repo `miikonet/netbird` (this repo), dockhand git stack in Prod env.
2. Env store: `NB_AUTH_SECRET`, `NB_STORE_ENCRYPTION_KEY`, `NB_SETUP_PAT_ENABLED=true`.
3. Deploy; wait for `netbird-server` to pass its readiness check:
   `curl -fsS https://netbird.miikonet.net/oauth2/.well-known/openid-configuration`
4. Bootstrap owner (one-time):
   ```bash
   curl -fsS -X POST https://netbird.miikonet.net/api/setup \
     -H 'Content-Type: application/json' \
     -d '{"email":"<admin email>","name":"Owner","password":"<long random>","create_pat":true,"pat_expire_in":7}'
   ```
   Store the returned PAT + password in Proton Pass, then set `NB_SETUP_PAT_ENABLED=false`
   (or delete the var) and redeploy.
5. In the dashboard (or via API with the PAT): create setup keys, groups and a
   policy allowing the needed peer→peer traffic (e.g. gf peer → PC peer, tcp/8000).

## Clients

```bash
netbird up --management-url https://netbird.miikonet.net --setup-key <KEY>
```

Windows: `netbird_installer_0.85.2_windows_amd64.exe` from the GitHub release.

## Upgrades

Bump `netbirdio/netbird-server` tag in `compose.yaml`; dashboard tracks `main`
(no semver tags published) — re-pull to upgrade. Backup: stop stack, tar the
`netbird_data` volume + `config.yaml`.