# AGENTS.md

Guidance for AI agents (and humans) working in this repository.

## What this repo is

Docker Compose stack that runs [Gluetun](https://github.com/qdm12/gluetun) as a
VPN sidecar gateway for qBittorrent, exposed through Traefik. Deployment is
driven by Jenkins (`Jenkinsfile`), which notifies Pumble on failure.

## Hard rules

1. **Docs move with the code, same change set.** Any change to behaviour, compose/env variables, defaults, credentials, or the pipeline must update `README.md` **and this `AGENTS.md`** in the same change set, before handoff. Undocumented drift is a defect.
2. **Pipeline = shared library.** `Jenkinsfile` opens with `@Library('tosinlab-jenkinslib') _` and composes library steps (`checkoutRepo`, `composeDeploy`, `pipelineDefaults`) plus only the app-specific VPN gate and downstream trigger. No inlined checkout/deploy/credential/curl/cleanWs code; all `sh` bodies single-quoted (`'''`) with values via `withEnv`/credentials only. Missing library capability → change the library repo (`~/Projects/jenkins-shared-library`; contract change — its AGENTS.md owns the rules).
3. Secrets through Jenkins credentials only; the user commits and pushes personally.

## The golden rule: keep it dynamic

This repo is published for other users. **No site-specific values may be
hardcoded** in `docker-compose.yaml` (or any committed file). Everything that
varies per environment — IP addresses, subnets, hostnames, credentials,
network names, resource limits — must come from `.env` via `${VAR}` or
`${VAR:-default}` interpolation.

- New environment-specific value? Add it to `docker-compose.yaml` as a variable
  AND document it in `.env.example` (format-example value) and in the
  `README.md` variable tables.
- Use `${VAR:-default}` only for values with a universally safe default
  (e.g. `DNS_UPSTREAM_RESOLVER_TYPE=plain`, `TRAEFIK_NETWORK=proxy`). Truly
  user-specific values (DNS IP, `FIREWALL_OUTBOUND_SUBNETS`,
  `QBITTORRENT_HOST`, VPN keys) must be plain `${VAR}` so compose fails
  loudly instead of silently using someone else's environment.
- `.env.example` shape: REQUIRED block uncommented (only what a new user must
  provide), then an OPTIONAL block where every `${VAR:-default}` override is
  **commented out** — users uncomment to override; do not pin defaults in
  their `.env`. One variable per concept: e.g. `DNS_SERVER` feeds
  `DNS_UPSTREAM_PLAIN_ADDRESSES` (compose doesn't interpolate `.env` values,
  so cross-references belong in the compose file).
- `.env` is git-ignored and must NEVER be committed. `.env.example` is the
  committed template — keep the two in sync on every change.

## Comments style

- Do not add unnecessary inline comment explanations to any committed file
  (`docker-compose.yaml`, `.env.example`, `Jenkinsfile`, etc.). If a line is
  self-explanatory, it gets no comment. Section markers plus the one-line
  non-obvious safety notes (`FIREWALL_OUTBOUND_SUBNETS` must include the DNS
  server /32; auth value must stay raw unescaped JSON) are the maximum.
  Everything else belongs in `README.md`, not in config files.

## Files

| File                 | Purpose                                                        |
|----------------------|----------------------------------------------------------------|
| `docker-compose.yaml`| The stack. Fully parameterized — see golden rule above.        |
| `.env.example`       | Documented template; copy to `.env` to deploy.                 |
| `.env`               | Real values. Git-ignored. Injected by Jenkins at deploy time.  |
| `Jenkinsfile`        | CI deploy via `tosinlab-jenkinslib`: `checkoutRepo` → `composeDeploy(composeFile: docker-compose.yaml, envFile: gluetun-env-file)` → VPN exit-IP health gate → triggers `build-docker-app-media-stack` → `pipelineDefaults` cleanup + Pumble webhook `jenkins-job-webhook-url`. |
| `README.md`          | User-facing docs. Update when variables change.                |

## CI/deploy notes

- The Jenkins workspace is wiped each build; `.env` exists only because the
  pipeline copies the secret file into place, so the compose file must never
  depend on values outside `.env`.
- Secrets go through Jenkins credentials (secret-file + webhook), never through
  repo contents or plain build parameters.
- Never print `.env` contents or secret values in pipeline logs.

## Verifying changes

Before proposing changes to `docker-compose.yaml`:

```bash
cp .env.example .env.local   # fill in values, or reuse a real .env
docker compose --env-file .env.local config   # must render with no missing-variable warnings
```

`docker compose config` output is the ground truth: scan it for leftover
`$ {`, empty required values, or any hardcoded site-specific value you
introduced.

## Conventions

- Branch names: PascalCase with hyphens and a verb prefix
  (e.g. `Move-environment-variable-to-env-file`).
- Do not commit or push unless explicitly asked by the maintainer.
- Gluetun control-server auth (`HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE`) must
  be passed as **raw unescaped JSON** (`{"auth":"basic",...}`). Current
  gluetun decodes it strictly, silently ignores the error on malformed JSON,
  and then panics with "missing code for authentication method:" — do not
  add backslash-escaped quotes. Allowed JSON fields (DisallowUnknownFields):
  `name`, `auth`, `apikey`, `username`, `password`.
- gluetun (Dec 2026+) replaced the old DNS env vars: use
  `DNS_UPSTREAM_PLAIN_ADDRESSES` + `DNS_UPSTREAM_RESOLVER_TYPE=plain`;
  `DNS_ADDRESS`, `DOT` and `DNS_KEEP_NAMESERVER` are obsolete/retro keys —
  do not reintroduce them.
