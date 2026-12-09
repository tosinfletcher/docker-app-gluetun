# docker-app-gluetun

[Gluetun](https://github.com/qdm12/gluetun) running as a VPN gateway for qBittorrent.
The qBittorrent container (deployed with the media stack) shares Gluetun's network
namespace, so all of its traffic exits through the WireGuard tunnel, and its Web UI
is routed back out through Traefik on this container's network.

Everything environment-specific is parameterized via `.env` — see
[.env.example](.env.example). No values are hardcoded in the compose file.

## Overview

| Item | Value |
|---|---|
| Image | `qmcgaw/gluetun:latest` |
| VPN protocol | WireGuard (any gluetun-supported provider) |
| qBittorrent route | `https://${QBITTORRENT_HOST}` → `gluetun:8080` |
| Control server | `http://gluetun:8000` (internal to the Traefik network, Basic auth) |
| Networks | `proxy` (external — Traefik ingress) |
| DNS | Built-in DNS server forwarding plain DNS to `${DNS_SERVER}:53` |

## Setup

1. Create (or reuse) the external Docker network used by Traefik:
   ```bash
   docker network create proxy   # or set TRAEFIK_NETWORK to an existing network
   ```
2. Copy the template and fill in the REQUIRED block:
   ```bash
   cp .env.example .env
   ```
3. Start the stack:
   ```bash
   docker compose up -d
   ```
4. Verify the tunnel is up:
   ```bash
   docker compose logs gluetun | grep -i server
   docker exec gluetun wget -qO- ifconfig.me/ip
   ```
5. Attach qBittorrent with `network_mode: "service:gluetun"` (see the media stack)
   and open `https://${QBITTORRENT_HOST}` through Traefik.

## Configuration

### Required `.env` variables

| Variable | Description |
|---|---|
| `VPN_SERVICE_PROVIDER` | Provider slug, e.g. `protonvpn` (see gluetun docs) |
| `VPN_TYPE` | `wireguard` or `openvpn` |
| `WIREGUARD_PRIVATE_KEY` | WireGuard private key from your provider |
| `WIREGUARD_ADDRESSES` | WireGuard tunnel address, e.g. `10.71.242.8/32` |
| `SERVER_COUNTRIES` | VPN server selection, e.g. `Sweden` |
| `DNS_SERVER` | IP of your local resolver (AdGuard Home / Pi-hole); Gluetun forwards plain DNS to it |
| `FIREWALL_OUTBOUND_SUBNETS` | CIDRs allowed through the VPN firewall — **must include `${DNS_SERVER}/32`** plus every LAN/Docker subnet that must reach this container (e.g. the Traefik network subnet) |
| `QBITTORRENT_HOST` | Hostname of the Traefik route for the qBittorrent Web UI |
| `GTN_USERNAME` / `GTN_PASSWORD` | Basic-auth credentials for the Gluetun control server |

### Optional overrides (defaults live in `docker-compose.yaml`)

| Variable | Default | Description |
|---|---|---|
| `TRAEFIK_NETWORK` | `proxy` | Name of the external Traefik network |
| `TRAEFIK_CERT_RESOLVER` | `cloudflare` | Traefik certificate resolver |
| `TRAEFIK_ENTRYPOINT` | `https` | Traefik entrypoint |
| `TRAEFIK_TLS` | `true` | Enable TLS on the router |
| `QBITTORRENT_PORT` | `8080` | Container port of the qBittorrent Web UI |
| `DNS_PORT` | `53` | DNS port on `${DNS_SERVER}` |
| `CONTAINER_NAME` | `gluetun` | Container name (used by `network_mode` joins and the pipeline) |
| `MEM_LIMIT` / `MEM_RESERVATION` | `512M` / `128M` | Memory limits |
| `HTTP_CONTROL_SERVER_ADDRESS` | `0.0.0.0:8000` | Control server listen address |
| `DNS_UPSTREAM_RESOLVER_TYPE` | `plain` | `plain`, `dot`, or `doh` |
| `DNS_UPDATE_PERIOD` | `0` | Block-list update period (`0` = disabled) |
| `BLOCK_IPV6` | `true` | Block IPv6 inside the container |
| `VPN_PORT_FORWARDING` | `off` | Enable port forwarding (provider support required) |
| `VPN_PORT_FORWARDING_PROVIDER` | — | Provider used for port forwarding |

## Control server

Reachable from containers on the Traefik network at `http://gluetun:8000`
(not published to the host):

```bash
docker exec <any-container-on-proxy> wget -qO- \
  --header "Authorization: Basic $(printf '%s:%s' "$GTN_USERNAME" "$GTN_PASSWORD" | base64)" \
  http://gluetun:8000/v1/version
```

The auth config (`HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE`) is strict JSON —
do not add backslash-escaped quotes or gluetun will crash-loop with
`missing code for authentication method:`.

## Deployment (Jenkins)

The pipeline is a thin wrapper around `tosinlab-jenkinslib`:

1. `checkoutRepo(repo: 'docker-app-gluetun')` — wipe workspace + clone `BRANCH_NAME` (default `main`).
2. `composeDeploy(composeFile: 'docker-compose.yaml', envFile: 'gluetun-env-file')` — inject the secret file as `.env`, then `pull` + `up -d --remove-orphans --force-recreate`.
3. VPN health gate — polls `docker exec gluetun wget -qO- ifconfig.me/ip` for up to 60 s; the build fails if the tunnel never returns an IP.
4. Downstream trigger — `build-docker-app-media-stack` (blocking, propagate), so the media stack only recreates against a healthy tunnel.
5. Post-deploy status check (`docker inspect -f '{{.State.Status}}' gluetun`) then `post`: `pipelineDefaults()` cleans the workspace (including `.env`); `pipelineDefaults(phase: 'success'/'failure')` posts the Pumble message (`jenkins-job-webhook-url`).

Credentials: `github-access-token`, `gluetun-env-file`, `jenkins-job-webhook-url`.
## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Crash loop: `panic: missing code for authentication method:` | Auth JSON was passed with escaped quotes (`{\"auth\"...}`); it must be raw JSON |
| Warnings about `DNS_ADDRESS` / `DOT` / `DNS_KEEP_NAMESERVER` | Obsolete retro env keys removed in current gluetun; use `DNS_UPSTREAM_PLAIN_ADDRESSES` + `DNS_UPSTREAM_RESOLVER_TYPE=plain` |
| Container healthy but DNS resolution fails through VPN | `FIREWALL_OUTBOUND_SUBNETS` is missing `${DNS_SERVER}/32` or the Traefik network subnet |
| `required variable ... is missing` on `docker compose up` | Key absent from `.env` (locally) or from the `gluetun-env-file` Jenkins credential |
| VPN never establishes | Provider/key mismatch in `VPN_SERVICE_PROVIDER` / `WIREGUARD_*`; check `docker compose logs gluetun` |

## Resources

- [qmcgaw/gluetun](https://github.com/qdm12/gluetun) — image & provider docs
- [WireGuard](https://www.wireguard.com/)
- [Traefik](https://traefik.io/)
