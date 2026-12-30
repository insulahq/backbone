# AGENTS.md -- Hosting Platform Infrastructure

> **Read this file first.** Single entry point for any agent or developer resuming work.

---

## 1. What This Is

Ansible automation for deploying two fully redundant DNS + VPN mesh servers on two geographically separated servers. This is the infrastructure foundation for a web hosting platform (Hosting Platform). The hosting platform itself (API, panels, workloads) is built separately on top of this infrastructure.

**Scope:** Two Debian 13 servers running WireGuard, PowerDNS, Traefik, PostgreSQL HA, NetBird VPN mesh, Zitadel IAM, and Restic backups.

**Servers:**

| Server | Location | WireGuard IP | Role |
|--------|----------|-------------|------|
| ns1 | Location A | 10.100.0.1 | **Primary** — PostgreSQL primary, DNS preferred, all services |
| ns2 | Location B | 10.100.0.2 | **Secondary** — PostgreSQL standby, DNS failover, all services |

**Network Architecture:**
- **WireGuard (`wg0`)** — Infrastructure backbone. All internal services (PostgreSQL, PowerDNS API, Portainer) bind to WireGuard IPs. Zero external dependencies, established in Step 2.
- **NetBird (`wt0`)** — Overlay VPN mesh for Phase 2 servers, client access, and remote administration. Uses embedded Dex IdP for local authentication. Deployed in Step 7 after all dependencies are ready.

---

## 2. Components

| Component | Version | Description |
|-----------|---------|-------------|
| OS | Debian 13 | Hardened with nftables + fail2ban |
| WireGuard | kernel | Infrastructure backbone tunnel, zero-dependency private network |
| PowerDNS | 5.1.8 | Both nodes Native (read-write), shared PostgreSQL HA backend |
| Traefik | 3.7.23 | Reverse proxy, DNS-01 ACME via PowerDNS API |
| PostgreSQL | 18.7 | Streaming replication via repmgr 5.5, auto-failover. Image pinned to a dated build (gotcha 158) |
| NetBird | 0.85.2 | Combined management+signal+relay, PostgreSQL backend, active-passive DNS, primary-only (fenced, gotchas 149/150) |
| NetBird Reverse Proxy | 0.85.2 | Public HTTPS ingress to NetBird-mesh services. Sits behind Traefik in TCP-passthrough mode at `*.proxy.<domain>`; terminates TLS itself with ACME TLS-ALPN-01. Version must track the server (0.73.x showed skew breaks it). |
| Zitadel | 4.23.2 | Central IAM (OIDC/OAuth2), PostgreSQL backend, multi-tenant |
| Gatus | 5.38.0 | HA monitoring dashboard + alert receiver, PostgreSQL backend |
| ntfy | 2.38.4 | Push notifications, PostgreSQL backend, primary-only (fenced, gotcha 156). Optional — `ntfy_enabled` |
| OpenZiti | 1.6.23 | Zero-trust network overlay, active-standby controller, active-active edge routers |
| Portainer | 2.45.6 | Docker management UI, WireGuard + NetBird access |
| Uptime Kuma | 2.5.13 | UI-based monitors for user checks, SQLite, on `uptime_kuma_node` only. Optional — `uptime_kuma_enabled` |
| Restic | 0.20.0 | Incremental backup to SFTP backup server |

### Maintenance Automation

| Component | Schedule | Description |
|-----------|----------|-------------|
| Docker cleanup | Weekly (Sun 4AM) | Prunes unused images, containers, networks, build cache |
| PostgreSQL maintenance | Weekly (Sun 3AM) | VACUUM ANALYZE + REINDEX SYSTEM on all databases |
| Disk monitoring | Hourly | Checks disk usage, alerts via webhook at 80%/90% thresholds |
| Restic cache cleanup | Weekly (Sun, with backup) | Cleans stale Restic cache entries |
| Journal rotation | Automatic | systemd journal capped at 500MB, 4-week retention |

### Alerting

All infrastructure alerts flow through **Gatus** (HA monitoring dashboard at `status.platform_domain`). Gatus receives push events from all services and forwards to configured notification targets (Slack, Discord, ntfy, email, Telegram, PagerDuty, etc.).

| Service | Events | Level |
|---------|--------|-------|
| `backup` | Backup failed, unexpected error | critical |
| `disk` | Filesystem 80%+ full | warning/critical |
| `docker` | Cleanup script failed | critical |
| `postgresql` | VACUUM/REINDEX failed, replication slot lag >5GB, inactive slot, no stable WAL streaming for ~2 min (`PG-Standby-Streaming`, both nodes) | warning |
| `repmgr` | Node started as primary/standby, failback detected, promotion, split-brain detected, self-demotion | info/warning/critical |

Host-side scripts use a shared library (`/usr/local/lib/platform-alert.sh`) that pushes to the local Gatus instance; the PostgreSQL container uses an inline implementation via `GATUS_URL`/`GATUS_TOKEN` env vars. A raw `alert_webhook_url` fallback exists for non-Gatus setups.

Gatus also performs **active monitoring**: DNS resolution on both servers, Traefik HTTPS, and Zitadel health checks.

> **No `gatus_alerting_*` target → no notifications at all.** Without one, Gatus renders an empty `alerting:` block: every endpoint still turns red on the dashboard, but nothing is sent anywhere. Deploying the ntfy role does not wire it in — it prints the three `gatus_alerting_ntfy_*` values to add to `group_vars/all.yml`. Verify with `python3 -c "import yaml; print(list((yaml.safe_load(open('/opt/gatus/config.yaml')).get('alerting') or {})))"` on a node: the list must not be empty.

**Self-hosted ntfy (optional, `ntfy_enabled`)** adds a push-notification sink at `ntfy.<domain>`, backed by the same PostgreSQL HA cluster and fenced to the PG primary (gotcha 156). Gatus publishes to it with the provisioned `tk_` token from `.generated_secrets/ntfy_publish_token` — the server runs `auth-default-access: deny-all`, so an untokened Gatus is rejected outright.

> **Keep an off-platform sink configured as well.** ntfy runs on the platform it reports on: if both nodes are down, or PostgreSQL is unwritable, the alert saying so cannot be delivered. Configure at least one `gatus_alerting_*` target that does not depend on this infrastructure (a public ntfy.sh topic, email, Telegram). The strongest form is a dead-man's-switch — something external that alerts when it *stops* hearing a heartbeat — because only that survives total platform loss.

**Receiving the alerts.** Two identities are provisioned: `admin` holds the publish token Gatus uses, and `subscriber` (`ntfy_subscriber_enabled`, on by default) holds a **read-only** token scoped to the alert topic only — a workstation can read alerts but never forge one. Consumer options:

| Consumer | Always-on? | Third party in the path |
|---|---|---|
| `scripts/ntfy-notify-install.ps1` (Windows Scheduled Task) | yes, no browser needed | none — direct to your server |
| ntfy Android / iOS app | yes | FCM / APNs |
| Web app in a browser tab | only while the tab is open | none |
| Web Push (`ntfy_web_push_enabled`) | while the browser runs | Google FCM / Mozilla / Apple |

The browser web app **only delivers while a tab is open** — that is ntfy's documented behaviour, not a misconfiguration. Web Push fixes it via a service worker but routes through the browser vendor's push service, and **Brave disables Web Push by default** (`brave://settings/privacy` → "Use Google services for push messaging"), so it silently does nothing there until that is enabled. The Windows Scheduled Task is the only always-on option with no third party in the delivery path; it runs as the **logged-in user** (a SYSTEM task is in session 0 and cannot raise a toast), holds `ntfy subscribe` open, replays anything missed via `--since`, and de-duplicates across reconnects.

---

## 3. How to Deploy

```bash
cd ansible

# Full deploy (phases 1-4: backbone → primary → secondary → peers)
ansible-playbook -i inventory/hosts.yml site.yml

# Phase-specific deployment
ansible-playbook -i inventory/hosts.yml site.yml --tags phase1   # Infrastructure backbone
ansible-playbook -i inventory/hosts.yml site.yml --tags phase2   # Services on primary (ns1)
ansible-playbook -i inventory/hosts.yml site.yml --tags phase3   # Services on secondary (ns2)
ansible-playbook -i inventory/hosts.yml site.yml --tags phase4   # NetBird peers

# Service-specific deployment (deploys primary first, then secondary)
ansible-playbook -i inventory/hosts.yml deploy-traefik.yml       # Traefik only
ansible-playbook -i inventory/hosts.yml deploy-postgresql.yml    # PostgreSQL HA only
ansible-playbook -i inventory/hosts.yml deploy-powerdns.yml      # PowerDNS only
ansible-playbook -i inventory/hosts.yml deploy-netbird.yml       # NetBird management
ansible-playbook -i inventory/hosts.yml deploy-netbird-peers.yml # NetBird peers
ansible-playbook -i inventory/hosts.yml deploy-netbird-ha.yml    # Traefik + PG + DNS + NetBird
ansible-playbook -i inventory/hosts.yml deploy-zitadel.yml       # Zitadel IAM
ansible-playbook -i inventory/hosts.yml deploy-gatus.yml         # Gatus monitoring
ansible-playbook -i inventory/hosts.yml deploy-ntfy.yml          # ntfy push notifications
ansible-playbook -i inventory/hosts.yml deploy-portainer.yml     # Portainer Docker UI
ansible-playbook -i inventory/hosts.yml deploy-backup.yml        # Backup only
```

**Fresh deployment** uses a three-phase approach: infrastructure backbone on both
nodes, services on the primary node (ns1), then the secondary (ns2). See `docs/BOOTSTRAP.md`.

**SSH keys:** Per-server ED25519 keypairs are auto-generated in `.generated_secrets/ssh/`. The bootstrapping SSH key (`hosting-platform.key`) is only needed for the first run:
```bash
ansible-playbook -i inventory/hosts.yml site.yml --tags phase1 -e "ansible_ssh_private_key_file=$HOME/hosting-platform.key"
```
All subsequent runs use the per-server keys automatically (configured in `group_vars/all.yml`).

---

## 4. Agent Instructions

### Git

Commit every meaningful unit of work. Convention: `type(scope): summary`

Types: `feat`, `fix`, `infra`, `refactor`, `docs`, `chore`
Scopes: `ansible`, `dns`, `backup`, `auth`

Rules:
- Run from `/config/backbone/` (repo root — project home: https://github.com/insulahq/backbone)
- Never commit secrets or credentials
- Never force-push to `main`

### Decision Making

- If the implementation idea conflicts with a doc in `docs/`, ask the user first
- When tradeoffs exist, present options with pros/cons and ask
- Prefer low-cost, simple solutions
- Update AGENTS.md after significant work

---

## 5. Gotchas

Lessons from deployment. These explain **why** the code is written a specific way.

### Docker & Networking

| # | Issue | Fix |
|---|-------|-----|
| 1 | Docker `0.0.0.0` port binding bypasses nftables INPUT chain | Traffic goes through FORWARD chain |
| 2 | `flush ruleset` in nftables wipes Docker's iptables chains | Superseded by 184: the file replaces only its own `inet filter` table, so reloads keep Docker's chains and no Docker restart follows |
| 7 | Complex DNAT/SNAT/NAT rules broke server access | Keep firewall simple. Let Docker and NetBird manage their own NAT |
| 22 | Container restart in partial network state loses port forwarding | `docker compose up -d --force-recreate` to reconnect all networks |
| 85 | Docker network name derived from install directory — changing dir breaks downstream | Explicitly name networks (`postgresql_default`, `powerdns_internal`) in docker-compose.yml |

### PowerDNS

| # | Issue | Fix |
|---|-------|-----|
| 29 | `pdns_control ping` is invalid in PowerDNS 5.0 | Use `pdns_control uptime > /dev/null 2>&1` for health checks |
| 30 | `pdnsutil add-record` does NOT auto-increment SOA serial | Always run `pdnsutil increase-serial` after |
| 33 | `soa_edit_api: INCEPTION-INCREMENT` doesn't fire when serial is 0 | Manually increment serial after zone creation |
| 45 | PowerDNS `.secrets` file and API key in debug output | pdns.conf mode 0640 (group: pdns UID 953); no API key in debug msgs |
| 46 | PowerDNS `webserver-allow-from=0.0.0.0/0` | Restrict to `127.0.0.0/8,172.16.0.0/12,10.0.0.0/8` |
| 71 | `pdns.conf` mode `0600` unreadable by pdns user (UID 953) | `mode: 0640, group: 953` |

### PostgreSQL & repmgr

| # | Issue | Fix |
|---|-------|-----|
| 11 | `bitnami/postgresql-repmgr` removed from registries | Use `sourcemation/postgres-repmgr:5.5.0` (PG18 + repmgr 5.5) |
| 12 | Entrypoint crashes on restart ("already registered") | Custom `entrypoint-wrapper.sh` with `--force` flag |
| 13 | Docker hairpin NAT: container can't reach its own forwarded port | `extra_hosts`: own hostname → 127.0.0.1, peer → WireGuard IP |
| 14 | pg_hba.conf blocks Docker bridge networks | Add `host all all 172.16.0.0/12 scram-sha-256` |
| 20 | Stale `postmaster.pid` after unclean stop | Entrypoint wrapper cleans PID + socket files on startup |
| 37 | repmgrd `conninfo` with `host=127.0.0.1` masked failures | Cross-wire via extra_hosts: peer sees real WireGuard IP |
| 41 | `promote_command` used `/usr/bin/repmgr` (doesn't exist) | Use `$(which repmgr)` — actual path is `/usr/lib/postgresql/18/bin/repmgr` |
| 43 | PostgreSQL on `0.0.0.0` with `trust` auth | Bind to WireGuard IP only, `scram-sha-256` for all pg_hba entries |
| 49 | Entrypoint blindly trusted `REPMGR_ROLE` env var — split-brain after failover | `determine_role()` queries peer + compares timelines; `promote-check.sh` validates connectivity; runtime watchdog self-demotes lower timeline; `.demoted` marker survives restarts |
| 57 | Replication slots hold WAL indefinitely when standby offline | `max_slot_wal_keep_size = 10GB`; standby re-clones if behind |
| 67 | `set -e` + `[ -e "$f" ] && { cmd }` returns exit 1 when test is false | Use `if [ -e "$f" ]; then cmd; fi` instead of `&&` short-circuit |
| 68 | `determine_role()` debug on stdout polluted `$(determine_role)` capture | Redirect debug to stderr (`>&2`); only final role goes to stdout |
| 69 | `promote-check.sh` in `/usr/local/bin/` not writable by postgres user | Write to `/tmp/promote-check.sh` |
| 70 | `docker_container_exec` returns dict without `.rc` during startup | Use `pg_ready.rc \| default(1) == 0` |
| 80 | `listen_addresses` missing from `postgresql.conf` — default `localhost` | Added `listen_addresses = '*'` to `init_primary()` postgresql.conf block |
| 81 | Superuser password never set — scram-sha-256 auth fails for `postgres` | Added `ALTER USER postgres WITH PASSWORD` in `init_primary()` |
| 86 | Zitadel/Gatus `start-from-init` on PG standby — migrations need write access | Two-play pattern: PG primary node runs first, then remaining nodes |

### Traefik & ACME

| # | Issue | Fix |
|---|-------|-----|
| 74 | Traefik v3.6 filters unhealthy/starting containers from routing | Removed Docker healthcheck from netbird-server |
| 75 | Traefik can't reach PowerDNS API from inside container via host IP | Traefik joins `powerdns_internal` network; uses `http://powerdns-nginx:8081` |
| 76 | `defaultCertificate` (empty) + `defaultGeneratedCert` conflict | Removed empty `defaultCertificate` block |
| 89 | PDNS API URL via WireGuard IP relied on fragile Docker DNAT hairpin | Same as #75 — direct Docker network, no DNAT |

### NetBird

| # | Issue | Fix |
|---|-------|-----|
| 17 | NetBird IPs change on re-enrollment (fresh PG DB) | Check IPs via `netbird status --json`, update configs |
| 72 | Encryption key: 32 alphanumeric chars base64-decode to only 24 bytes | `openssl rand -base64 32` (44 chars → 32 bytes) |
| 82 | Health check uses DNS domain before record exists | Use `ansible_host` with `Host` header (same as Zitadel) |
| 84 | `config.yaml` templated before OIDC client_id created | Re-template task after OIDC app creation triggers restart handler |

### OpenZiti

| # | Issue | Fix |
|---|-------|-----|
| 136 | VPS hairpin NAT: router can't reach controller via own public IP | Router uses `network_mode: host` with `127.0.0.1` as first controller endpoint |
| 137 | Enrollment JWTs embed `edge.api.address` — if set to Traefik URL, verification fails | `edge.api.address` uses WireGuard IP:8441 (OpenZiti PKI). Traefik proxies public API separately |
| 138 | ZAC serves HTTP on port 1408, not HTTPS on 8443 | Traefik handles TLS. Since 4.6 the console's server passes the browser's calls (`/c/<controller>/...`) on to `ZAC_CONTROLLER_URLS`, the public domain, and keeps the session token to itself. It runs as `no-legacy`, without the deprecated `/api` layer |
| 139 | Router caches controller endpoint in `/openziti/router/endpoints` after enrollment | Watchdog clears file + restarts router after failover/failback so it falls back to config |
| 140 | `docker compose up -d` on standby starts stale controller container (Docker DNAT cache) | Watchdog uses `--force-recreate` to rebuild from scratch |
| 141 | `restart: unless-stopped` auto-starts standby controller on Docker daemon restart | Controller + console use `restart: "no"`. Watchdog is sole authority for lifecycle |
| 142 | OpenZiti reconnect dialer has exponential backoff — takes minutes to try second endpoint | `127.0.0.1` listed FIRST in `ctrl.endpoints`. Connection refused (fast) vs i/o timeout (slow) |
| 143 | `chmod -R 777` on controller DB dir / `chmod -R a+r` on PKI | Container UID 2171 (ziggy). Keys `0640 root:2171`, DB `0750 2171:2171`, configs `0640 root:2171` |
| 144 | Admin password baked into bootstrap.sh and enroll-router.sh | Scripts deployed mode 0700, template tasks have `no_log: true` |
| 145 | Failback synced DB while peer controller still writing (TOCTOU) | Stop peer controller FIRST, then rsync. Controller quiesced = safe copy |
| 146 | `openziti/zac` is versioned independently of the controller | It once published only `:latest`; it now has version tags, and an unpinned `:latest` under `pull: missing` silently froze at first-deploy age (pre-4.5.3 = critical unauthenticated `/sso`, GHSA-p7rg-vcfw-3gx7, on the public console). Pinned via `openziti_console_version`; all other OpenZiti images use `{{ openziti_version }}` |
| 147 | pg-maintenance.sh `CONTAINER` var was Gatus alert name, not Docker container | Renamed to `PG_CONTAINER="postgresql"` and `ALERT_NAME="PG-Maintenance-OK"` |

### Backup

| # | Issue | Fix |
|---|-------|-----|
| 5 | Restic `--group-by "host"` causes snapshot conflicts | Use `--group-by "host,paths"` |
| 9 | NetBird SSH config intercepts all SSH connections | Backup script uses `-F /dev/null` in SFTP args |
| 10 | Wrong restic password corrupts repo permanently | Wipe ALL files before re-init |
| 42 | `ProtectSystem=strict` blocks restic reading `/opt/*` | Use `ProtectSystem=full` |

### Security & Secrets

| # | Issue | Fix |
|---|-------|-----|
| 44 | `lookup('password', '/dev/null')` regenerates secrets each run | Use `lookup('password', 'path/to/file')` to persist |
| 47 | Docker images unpinned (`latest` tags) | Pin all images to specific versions |
| 65 | Single shared SSH key for all servers | Per-server ED25519 keypairs in `.generated_secrets/ssh/` |

### IPv6

| # | Issue | Fix |
|---|-------|-----|
| 50 | PowerDNS `local-address=0.0.0.0` — IPv4 only | Changed to `0.0.0.0, ::` with `[::]:53` port bindings |
| 51 | Traefik ports IPv4 only, Docker network IPv4-only | `[::]:80/443` bindings, dual-stack IPAM with ULA subnet |
| 52 | No AAAA DNS records in default config | AAAA template in `all.example.yml`, `public_ipv6` in inventory |
| 53 | `pg_hba.conf` only allowed IPv4 Docker CIDRs | Added `fd00::/8` (Docker ULA) |
| 54 | Promote-check only tested IPv4 DNS resolvers | Added `2001:4860:4860::8888` and `2606:4700:4700::1111` |
| 55 | NetBird STUN port bound to IPv4 only | Added `[::]:3478` binding |
| 56 | NetBird trusted proxy list IPv4 only | Added Traefik IPv6 container address |
| 66 | Docker ULA subnets used non-hex labels (`fd00:traefik::`) | Proper ULA: `fd00:dead:beef:1::/112`, `fd00:dead:beef:2::/112` |

### Disk & Data Growth

| # | Issue | Fix |
|---|-------|-----|
| 58 | PowerDNS containers had no log limits | `json-file` driver with `max-size: 100m, max-file: 2` |
| 59 | No Docker daemon.json — unlimited logs | `daemon.json` with default `max-size: 100m, max-file: 3` |
| 60 | No Docker image cleanup — old images accumulate | Weekly `docker-cleanup.timer` |
| 61 | systemd journal grows unbounded | `SystemMaxUse=500M`, `MaxRetentionSec=4week` |
| 62 | No disk space alerting | `disk-monitor.timer` (hourly): warns 80%, critical 90% |
| 63 | All DB tables lack scheduled maintenance | Weekly `pg-maintenance.timer`: VACUUM ANALYZE + REINDEX |
| 64 | Restic cache grows indefinitely | Weekly `restic cache --cleanup` in backup script |

### Ansible & Control Machine

| # | Issue | Fix |
|---|-------|-----|
| 73 | `ansible.cfg` ignored in world-writable directories | `chmod 755` on project directory |
| 83 | fail2ban `logpath = /var/log/auth.log` — doesn't exist on Debian 13 | `backend = systemd` with `journalmatch` |
| 87 | `community.docker.docker_network` needs `python3-docker` | Added to common role base packages |
| 88 | `wg genkey` on controller — missing `wireguard-tools` | Pre-check task with clear error message and install instructions |
| 90 | `apt update` with `cache_valid_time: 3600` trusts stale the provider image cache — packages not found | Removed `cache_valid_time`; always refresh on first run |

### PowerDNS Deployment

| # | Issue | Fix |
|---|-------|-----|
| 91 | Schema init task silently skipped — `docker_container_exec` with YAML `>` folding + psql had parsing issues; condition evaluated wrong | Rewrote to use `bash -c` wrapper; inverted condition to check for `"1"` (schema exists) instead of empty string |
| 92 | `run_once: true` on zone/record creation tasks ran on first inventory host (ns1 = PG standby); all writes failed on read-only DB | Changed to `when: inventory_hostname == postgresql_primary_node` for all write operations |
| 93 | `powerdns_internal` network declared as compose-managed but pre-created by Traefik role; Docker Compose rejected mismatched labels | Changed to `external: true` in PowerDNS compose; Traefik role creates the network |

### Traefik & ACME (continued)

| # | Issue | Fix |
|---|-------|-----|
| 94 | `PDNS_API_KEY` empty in Traefik compose — PowerDNS role sets the key via `set_fact` at runtime, but Traefik role doesn't load it | Added task to load API key from `.generated_secrets/powerdns_api_key` in Traefik role |
| 95 | ACME on PG standby node — local PowerDNS can't write TXT challenge records (read-only PG) | Standby node's Traefik uses primary node's PowerDNS API via WireGuard IP |
| 96 | ACME `could not determine authoritative nameservers` — Traefik's propagation check failed to resolve NS chain | Added `dnschallenge.resolvers=8.8.8.8:53,1.1.1.1:53` to use public DNS for propagation checks |

### Zitadel

| # | Issue | Fix |
|---|-------|-----|
| 97 | Zitadel v2.65–v2.71 migration 34 creates `UNLOGGED` partitioned table — PostgreSQL 18 doesn't support this | Upgraded to Zitadel v4.12.3 which handles PG 18 correctly |
| 98 | `config.yaml` and `steps.yaml` deployed with mode `0600` — Zitadel container runs as non-root and can't read them | Changed to mode `0644` (same pattern as PowerDNS gotcha 71) |
| 99 | Admin password generated with `chars=ascii_letters,digits` — Zitadel requires at least one symbol | Changed to `chars=ascii_letters,digits,punctuation` |
| 100 | Docker healthcheck (`/app/zitadel ready`) fails during init/migration — Traefik permanently excludes container from routing | Removed Docker healthcheck (same pattern as gotcha 74) |
| 101 | Zitadel v4 listens on plain HTTP behind Traefik but defaults to expecting TLS; `h2c` backend scheme caused routing failures | Added `--tlsMode external` flag; removed `h2c` scheme from Traefik service label |
| 102 | Login V2 UI requires a Login Client service user + `ZITADEL_SERVICE_USER_TOKEN` env var — without it, `/ui/v2/login/` returns 404; catch-22: can't create the user without a working login | Disabled Login V2 (`DefaultInstance.Features.LoginV2.Required: false`); v1 login works out of the box |
| 103 | OIDC project search in all roles hardcoded project name `"Hosting Platform"` — user created `"Hosting Apps"` | Removed — automated OIDC app creation removed; OIDC configured manually post-deploy |
| 104 | OIDC app creation returned `409 Conflict` (already exists) on re-run — task failed instead of succeeding idempotently | Removed — automated OIDC app creation removed; OIDC configured manually post-deploy |

### NetBird

| # | Issue | Fix |
|---|-------|-----|
| 105 | NetBird v0.66+ uses embedded Dex IdP for local auth — config pointed `auth.issuer` to Zitadel, causing JWKS mismatch (tokens signed by Zitadel, validated against embedded Dex keys) | Changed `issuer` to `https://vpn.<domain>/oauth2` (embedded IdP endpoint); Zitadel added as external IdP via dashboard UI |
| 106 | `/oauth2` path missing from Traefik backend router — embedded Dex endpoint caught by dashboard nginx (priority 1) which returned HTML instead of OIDC JSON | Added `PathPrefix(\`/oauth2\`)` to the `netbird-backend` Traefik router rule |
| 107 | Dashboard `OidcTrustedDomains.js` template only includes management endpoint — OIDC service worker blocks callbacks from untrusted auth domain | Template needs auth authority domain added (ephemeral fix; permanent fix requires custom template in role) |
| 108 | Dashboard nginx `try_files $uri $uri.html $uri/ =404` — SPA callback routes `/nb-auth` and `/nb-silent-auth` have no static files; returns 404 on OIDC redirect back | Needs nginx config override to `try_files $uri $uri.html $uri/ /index.html` (ephemeral fix on container restart) **The override is inert:** it is mounted at `conf.d/default.conf`, but the image's `nginx.conf` only includes `http.d/*.conf` (verified on dashboard v2.90.5 and v2.94.0), so the image's own config is live and `/nb-auth` returns HTTP 404 carrying the dashboard app shell. Confirm a real browser login before changing either; replacing `http.d/default.conf` would drop the image's generated CSP and wasm locations. |
| 109 | `dnsDomain` missing from `config.yaml` — defaults to `netbird.selfhosted` instead of configured value | Added `dnsDomain: "{{ netbird_peer_dns_domain }}"` to config template; existing accounts need DB update (`settings_dns_domain`) |
| 110 | Zitadel access tokens are opaque by default — NetBird management server can't validate non-JWT tokens (`token is malformed: invalid number of segments`) | Set `accessTokenType: OIDC_TOKEN_TYPE_JWT` on the OIDC app via Zitadel API (only relevant if Zitadel is used as external IdP) |
| 111 | `idp.db` (embedded Dex user credentials) stored as SQLite in Docker volume — not replicated via PostgreSQL; logins fail on the node missing it | **Resolved**: `authStore` config (v0.66.1+) points embedded Dex at PostgreSQL HA cluster; `activityStore` also migrated. Dex uses lib/pq (no multi-host DSN) — same pattern as Gatus gotcha #119 |

### Portainer

| # | Issue | Fix |
|---|-------|-----|
| 112 | Docker healthcheck uses `wget` which doesn't exist in Portainer CE image — container permanently shows `unhealthy` | Removed Docker healthcheck (same pattern as gotcha 74) |
| 113 | Portainer admin creation times out after 5 minutes — instance locks and requires restart | Document in BOOTSTRAP.md; restart container to reset the window |
| 114 | Portainer bound to WireGuard IP only — not reachable via NetBird mesh | Changed to `0.0.0.0` binding; nftables FORWARD chain drops port 9000 from public interfaces (allows `wg0`, `wt0`, `lo` only) |

### DNS Failover

| # | Issue | Fix |
|---|-------|-----|
| 115 | `ifportup(443)` only checks if Traefik port is open — backend service (Zitadel, NetBird, Gatus) could be dead while Traefik serves 502s | Replaced with `ifurlup()` for service domains — checks actual health endpoints (`/debug/ready`, `/api/instance`, `/health`). Base domain keeps `ifportup(443)` since Traefik being up is the correct check |
| 116 | `selector='all'` round-robin returns both IPs equally — no primary/backup preference | Changed to priority groups `{ {ns1}, {ns2} }` — PowerDNS returns first group with a healthy member. `dns_failover_primary` (default: `ns1`) controls preference |
| 117 | Jinja2 `{{` conflicts with Lua table-of-tables syntax `{{'ip'}, {'ip'}}` | Use `{ {'ip'}, {'ip'} }` with spaces — Lua ignores whitespace in tables, Jinja2 only interprets `{{` (no space) as expression delimiter |

### Zitadel

| # | Issue | Fix |
|---|-------|-----|
| 118 | Zitadel connects to local `postgresql` (Docker DNS) — fails on standby node (read-only) | Multi-host `Host: postgresql,<peer_wg_ip>` + `PGTARGETSESSIONATTRS=read-write` env var; pgx skips read-only hosts |

### Gatus

| # | Issue | Fix |
|---|-------|-----|
| 119 | Gatus DSN uses single-host `@postgresql:5432` — fails on standby node (read-only) | Gatus uses `lib/pq` which doesn't support `target_session_attrs` or multi-host DSN; primary connects via Docker DNS, standby connects to primary via WireGuard IP |

### PowerDNS (continued)

| # | Issue | Fix |
|---|-------|-----|
| 120 | Schema check `WHERE table_name='domains'` matched `information_schema.domains` (PG built-in) — schema init skipped, PowerDNS gets "relation does not exist" | Added `table_schema='public'` filter to schema check query |
| 121 | `GRANT` statements in `init-schema.sql` only execute on first creation — skipped when schema check finds existing tables | Added unconditional `GRANT` task that runs every time |
| 122 | `docker cp` into PG container creates root-owned files in `/tmp` — `psql` can't read them (sticky bit) | Pipe SQL via `stdin` instead of file copy |
| 123 | `pda-legacy` ignores `PORT` env var — always listens on 8000, nginx proxied to 9191 | Hardcoded port 8000 in nginx upstream The image passes `BIND_ADDRESS` verbatim to gunicorn `--bind`; the compose file now sets `0.0.0.0:8000` explicitly and the unused `powerdns_admin_port` variable is gone. |
| 124 | `pda-legacy` ignores individual `SQLA_DB_*` env vars — falls back to SQLite | Use `SQLALCHEMY_DATABASE_URI` with full PostgreSQL connection string |
| 125 | PDA on standby node fails — writes to local read-only PG | Standby PDA connects to primary PG via WireGuard IP (same as Gatus) |
| 126 | `powerdns-nginx` healthcheck hits API endpoint requiring auth — always unhealthy | Changed healthcheck to `wget http://localhost:8081/` (root path, no auth needed) |

### Traefik & ACME (continued)

| # | Issue | Fix |
|---|-------|-----|
| 127 | ACME propagation check queries all authoritative NS servers — fails when ns2 DNS isn't running yet | Added `disablepropagationcheck=true` to Traefik ACME config. **Superseded by 165:** the check is on whenever every nameserver answers at deploy time, off only during a first build. |
| 128 | Stale `_acme-challenge` TXT records from failed attempts cause "Incorrect TXT record" errors | Clean up TXT records before retrying; records auto-managed by Traefik |

### Traefik Rate Limiting

| # | Issue | Fix |
|---|-------|-----|
| 129 | Rate limit middleware defined via Docker labels on Traefik container — Traefik doesn't read its own labels | Define middleware in `dynamic.yml` file provider; reference as `ratelimit@file` |

### DNS Failover

| # | Issue | Fix |
|---|-------|-----|
| 130 | LUA `ifportup()`/`ifurlup()` fails inside Docker — hairpin NAT prevents container from reaching host's own forwarded ports | Use static active-passive DNS (primary IP only); `dns_health_check_enabled` defaults to `false` |
| 131 | Active-passive DNS means single IP during normal operation — failover switches to surviving node | pg-role-watchdog detects role change and calls platform-dns-switch within 10s |

### Zitadel

| # | Issue | Fix |
|---|-------|-----|
| 132 | Auto-generated admin password with `punctuation` chars breaks YAML double-quote escaping in `steps.yaml` — Human user silently not created | Use `\| to_json` filter for password in template; append `!1Ax` suffix for complexity policy |
| 133 | `lookup('password')` writes base password to file but Jinja2 `+ '!1Ax'` suffix only exists in memory — secrets file has wrong password | Added separate `copy` task to persist full password (including suffix) to `.generated_secrets/` |

### NetBird

| # | Issue | Fix |
|---|-------|-----|
| 134 | External IdP (Zitadel OIDC) login creates new orphan account — NetBird matches by IdP user ID, not email | Must invite user via NetBird Team settings before OIDC login; or enable "Check authorization on authentication" in Zitadel project |
| 135 | `idp.db` sync via raw SSH from controller fails — controller not on WireGuard network | **Obsolete**: idp.db sync removed — embedded Dex now uses PostgreSQL HA via `authStore` config |
| 136 | **Split-signal mesh isolation** — after management container restart + DNS failover, NetBird peer clients reconnect to the standby's signal server while external peers stay on the primary's signal server. Signal state is per-instance (not replicated), so peers on different signal servers cannot exchange ICE offers. Symptoms: `SentOffer` count climbs to thousands, `RemoteOffer` stays near zero, peers stuck in `Connecting` forever. | `pg-role-watchdog.sh` now restarts `netbird.service` (peer client) on every role change. Hourly `netbird-signal-check.timer` compares actual signal connection IP against PG-derived primary IP and restarts on mismatch. The watchdog also restarts `netbird-server` (management container) on the standby, flushing stale external peer sessions. **Superseded 2026-07 by fencing (gotcha 149)**: netbird-server runs ONLY on the PG primary, so a second signal server no longer exists to split against. Peer-client restart on role change + hourly signal-check retained as defense in depth. |
| 148 | **External peers strand after every netbird-server restart** (gotcha #136 follow-on). NetBird signal-state is in-memory in netbird-server. Any restart wipes it — and netbird-server MUST restart on PG failover because both its connection pools (pgx + lib-pq via GORM) cache stale connections to the ex-primary for up to 60 minutes (`MaxConnLifetime`) with no `PrepareConn`/`BeforeAcquire` validation hooks (verified in v0.69.0 source `management/server/store/sql_store.go:62-147,2794-2835`). Empirically observed during 2026-04-25 destructive failover test: `ValidateConnect failed (read only connection)` in netbird-server logs, three external customer peers stranded for 3+ hours. **Affected events**: destructive failover test, server reboot, hardware outage, image upgrade, any container restart. **Local peers (ns1/ns2) recover** via the watchdog's `systemctl restart netbird`. **External peers (anything not ns1/ns2)** retain stale signal sessions and need manual `sudo netbird down && sudo netbird up` on each affected machine — there is no remote way to kick them. The watchdog now invokes `/usr/local/bin/netbird-peer-wakeup.sh` after every role change: pings each peer's NetBird IP from ns1/ns2 (forces an ICE offer from our side via signal — recovers ~50% of cases), then alerts via Gatus `NetBird-Mesh-Peers-Healthy` for any still-stale peers. **Operator runbook**: after any planned netbird-server restart, monitor the `NetBird-Mesh-Peers-Healthy` Gatus endpoint and notify owners of any flagged peers to bounce their daemon. **Update 2026-07 — three structural fixes shrink this class**: (1) netbird-server no longer restarts on PG failover — the watchdog fences it to the primary (gotcha 149) and it starts FRESH on the new primary after pgproxy retarget, so its pools cannot poison and signal state is only wiped when all clients must reconnect anyway; (2) pgproxy kills orphaned per-connection socat children on target change (with `fork`, children survive the parent kill and kept proxying pooled consumer connections to the read-only ex-primary — the original poisoning path); (3) peers run a client-side self-heal guard (`netbird-selfheal.timer`, deployed by the netbird_peer role; for unmanaged customer machines `scripts/` has per-platform variants — `netbird-selfheal-install.sh` for systemd Linux, `netbird-selfheal-install.ps1` for Windows Scheduled Task, `netbird-selfheal-docker.sh` for cron + containerized clients, `netbird-selfheal-compose.example.yml` for compose-only healthcheck+autoheal) that performs the `netbird down && up` cycle (or `docker restart`) automatically after ~6 min of management/signal disconnect — the only mechanism that recovers external peers after a hard primary failure. Wake-up ping + Gatus alert remain for unguarded peers; `netbird-peer-health.sh` now prefers the management API (`netbird_admin_pat`) for authoritative stranded-peer lists (`connected` + `last_seen` per peer). **Correction 2026-07-22**: the wedge is NOT version-bound — during the 2026-07-22 drill, 6 external peers including a **current 0.74.7 client** wedged permanently after a ~90s Traefik stop (clean connection-refused; signal/relay/p2p kept half-living while management never re-registered; DB showed stale `connected=true`). A client version floor is therefore hygiene, not a stranding fix — **the self-heal guard is the only effective protection for external peers**. Beware: `peer_status_connected` in the DB is not trustworthy after server restarts; use `peer_status_last_seen` to spot stranded peers. **Superseded — no per-peer Gatus check any more:** `NetBird-Mesh-Peers-Healthy` stayed red for weeks over switched-off laptops (a reachability sweep cannot tell "off" from "stranded") and was replaced by `NetBird-Connected` — each server's own client only (management + signal from `netbird status`). The wake-up pings still run but only log. Find stragglers in the dashboard's peer list or by `peer_status_last_seen`. |
| 149 | **netbird-server + netbird-proxy are intentionally STOPPED on the PG standby** (fencing). NetBird signal state is per-instance and in-memory — a standby that accepts client connections re-opens the split-signal trap (gotcha 136) for any client with stale DNS. A stopped container also drops the standby's Traefik netbird routes, so a stale client gets an immediate failure → redials → 30s-TTL DNS → primary. | Enforced by `enforce_netbird_fence()` in `pg-role-watchdog.sh` every cycle: stop on standby, start on primary AFTER pgproxy retarget (starting earlier would poison the activity-store pool via the stale pgproxy target). `docker start netbird-server` on the standby gets reverted within ~30s — self-healing, not a malfunction. Because of `restart: unless-stopped`, a fenced container stays stopped across reboots: ONLY the watchdog starts netbird-server on promotion. Deploy roles (netbird_management, netbird_proxy) and rolling-update.yml fence inline post-`compose up` to close the 30s window. Do not "fix" a stopped netbird-server/netbird-proxy without checking `pg_is_in_recovery()` first. Test suite asserts running-on-primary/stopped-on-standby. **Accepted trade-off**: on every failover there is a short window (bounded by the two nodes' uncoordinated 30s watchdog timers + the ~7s pgproxy retarget wait) with no netbird-server running anywhere — clients just retry and land on the new primary; this replaces the far worse silent split-signal stranding. **Residual closed by the fence sentinel (gotcha 150)**: the fenced standby also stops netbird-dashboard and runs the `netbird-fence` sentinel, whose TCP-passthrough-to-dead-port router closes vpn-domain connections mid-TLS — stale-DNS clients get a retryable transport error instead of the channel-pinning 404. |
| 150 | **Management-transport pinning (fully characterized 2026-07-22)** — the actual root cause of the "dangling client" phenomenon, version-INDEPENDENT (reproduced on client 0.74.7). If the management gRPC channel connects to a live-but-wrong HTTP endpoint (LB with valid TLS whose mgmt backend is absent → HTTP 404 → gRPC `Unimplemented`), the channel loops `state READY → RPC fails` forever: a 404 is a valid HTTP response over a healthy h2 transport, so no transport error ever occurs, the channel never re-resolves DNS and never redials. Controlled tests: clean RST outage → client retries ~60s and recovers ~30s after restore (NO bug); live-404 endpoint → **zero recovery in 30 min** after the fault cleared, while signal AND relay reconnected within seconds through the same hostname. Production: 6 external peers (0.66.2→0.74.7) pinned for 5.5h after a 90s Traefik stop + failover. | Three effective layers: (1) **the `netbird-fence` sentinel** (platform-side prevention, validated live): a busybox container run ONLY on the standby whose Traefik labels define a TCP router `HostSNI(vpn domain)` + `tls.passthrough` to a dead port — connections are closed mid-TLS-handshake (retryable transport error) instead of answered. CRITICAL detail: TLS termination beats TCP passthrough while ANY Host-matching HTTP router lives (priority does not help — observed), so the standby fence must also stop **netbird-dashboard**; ordering (sentinel up -> dashboard down -> proxy down -> server down last / reverse on promotion) keeps the SNI owned by a correct answerer or the sentinel at every instant. (2) the client-side self-heal guard (detects mgmt-disconnected >~6 min, forces `netbird down && up` = fresh channel + fresh DNS — proven instant remedy, also covers pre-existing pinned peers and unknown conditions); (3) the upstream fix (draft: `docs/upstream/netbird-management-transport-pinning.md`). NOT effective: client version floors (bug present in current client), plain container-stop fencing (Traefik/dashboard 404s and 502s all pin — any live HTTP answer keeps the transport healthy), wake-up pings (pinned peers have no signal session to nudge). Diagnosis marker: client log shows `management connection state READY` + `failed getting Management Service public key: ... Unimplemented ... 404` repeating; DB shows stale `connected=true` with frozen `peer_status_last_seen`. Repro harness: `/var/tmp/wedge-test4.sh` on ns2. **CRITICAL addendum (2026-07-22 failback)**: the sentinel only governs NEW dials — Traefik never terminates EXISTING h2 connections on router changes, and idleTimeout=0 keeps them alive forever, so already-connected clients stay pinned to the pre-transition router set regardless of fencing (observed: five peers, 6.7k requests/30min of Traefik-404s to the demoted node an hour after failback). The watchdog therefore kills all established :443 connections in Traefik's netns after every role transition (`nsenter -t <traefik pid> -n ss -K 'sport = :443'` — host ss cannot see container sockets, and unbracketed IPv6 `ss` filters silently match nothing). Server-side manual unpin for stuck peers: same command on the node they're pinned to. |
| 152 | **Self-heal guard was a silent no-op from day one** — its enrollment check tested `/etc/netbird/config.json`, but the client (profile-based layout, present since the Apr 2026 enrollment) stores config at `/var/lib/netbird/default.json`. The guard exited 0 on every run without logging, counters never incremented, and every "guard-equipped peers recover in ~6 min" assumption was untested fiction until the 2026-07-22 failback left both local clients pinned for 10+ minutes with the guard timer firing green. The netbird_peer role's enrollment `stat:` had the same single-path bug (would have re-enrolled enrolled peers if a setup key were passed). Root lesson: **a guard whose healthy path and whose early-exit path are both silent is unverifiable — and a behavioral test that fakes the environment (touched a fake config.json) validates the logic but not the deployment.** | Enrollment checks now match all known layouts (`/etc/netbird/config.json`, `/var/lib/netbird/default.json`, `/var/lib/netbird/config.json`) in the role template, the standalone installer, and the role's enrollment detection. Validated live: the fixed guard's first production firing recovered both failback-pinned clients. When touching guard-style scripts, verify on the real host that the check passes its gates (`bash -x`), not just that the timer is active. |
| 151 | **Live-standby WAL gap — not self-healing, and the alert never reached anyone.** Root cause: repmgr runs WITHOUT replication slots and `wal_keep_size` was the PostgreSQL default 0, so `max_slot_wal_keep_size` capped nothing and the primary kept no WAL for a disconnected standby — one clean primary restart (an OS reboot) recycled the segment the standby resumes from. The standby then retries `requested WAL segment ... has already been removed` every 5 s forever, keeps serving reads and silently falls behind (the entrypoint's auto-re-clone only fires when PG is stuck in STARTUP replay). It went unnoticed for 23 days: `PG-Standby-Streaming` had no Gatus external endpoint (every push 404'd, so the alert only reached the journal), and each 5 s reconnect attempt briefly read as `streaming`, resetting the failure counter. A failover in that window would have promoted a weeks-old copy. | `postgresql_wal_keep_size` (2GB; ALTER SYSTEM + reload BEFORE compose up, initdb conf for fresh clusters, clones inherit it). Watchdog: healthy only when the same receiver (standby) / sender (primary) pid streams on two consecutive cycles, state pushed to Gatus every cycle, `PG-Standby-Streaming` endpoint added. test-suite checks `wal_keep_size` on both nodes and fails on any Gatus-rejected alert push. Remedy for an existing gap: `docker stop postgresql`, wipe the `postgresql_postgresql_data` volume contents, `docker start postgresql` — the entrypoint's fresh-standby path clones from the primary (~400MB, ~20 s). Verify `pg_stat_wal_receiver` shows `streaming`. |
| 153 | **OpenZiti conflated its PREFERRED controller home with the node currently RUNNING the controller.** `openziti_primary_node` defaulted to `{{ dns_failover_primary }}`, but `dns_failover_primary` is a *runtime* value — site.yml's pre-flight sets it to whoever holds the PG primary, and RECOVERY tells you to override it during a rebuild. So a PG failover silently re-designated OpenZiti's preferred primary, templating `ziti-watchdog` into STANDBY mode on both nodes (failback can then never fire) and installing the standby DB-sync timer onto the real primary (found live on ns1 2026-07-23, pointed at ns2, self-skipping only because ns1's controller was up). Worse, the role's `Detect active controller node` task was a STUB returning the preferred primary, so rebuilding the *preferred primary* while the controller lived on the peer would have (a) re-run the PKI bootstrap on the empty node, minting a BRAND-NEW root CA that invalidates every enrolled router and identity, and (b) started a second controller = split-brain. | Split into two variables: `openziti_primary_node` = static preferred home (drives watchdog mode, DB-sync direction, DNS records — now defaults to `groups['dns_servers'] \| first`, NOT dns_failover_primary), and `_openziti_active_controller` = detected each run by probing both nodes' edge API over WireGuard (preferred wins when healthy, so steady state never flaps). Bootstrap/PKI-source/container-start/handlers all gate on the ACTIVE controller; PKI now syncs *from* it, so a rebuilt primary pulls the surviving CA instead of minting one. A hard guard refuses to bootstrap when the local CA is absent and the peer cannot be proven CA-free (`-e openziti_force_bootstrap=true` to override — greenfield only). The role also removes the stale standby DB-sync units from the preferred primary. **Sub-gotcha:** a delegated task's connection `vars:` are templated in the DELEGATE's context, so a plain `set_fact` is undefined there under `--limit` (`'_openziti_active_controller' is undefined`) — the old code only worked because it used a role default; publish the fact to the peer with `delegate_to` + `delegate_facts: true`. |
| 154 | **`host_vars/` silently outranked the role default, so the 2026-07-22 backup-path fix was completely inert for a day.** The audit rewrote `roles/backup/defaults/main.yml` to back up all of `/opt`, but `host_vars/ns1.yml` and `host_vars/ns2.yml` each contained `restic_backup_paths: "{{ nsN_backup_paths }}"`, and host_vars beat role defaults. Every snapshot — including the "verified" post-audit ones — still used the stale list: no `/opt/openziti` (ziti controller DB **and** PKI, which are NOT in PostgreSQL), no `/opt/traefik`, no `/opt/netbird-proxy`, plus the long-removed `/opt/postgresql/backups`. Caught only by an actual restore: `restore.sh files --include /opt/openziti` returned "Restored 0 files". | Removed the `restic_backup_paths` line from both host_vars files (kept the files as tombstones explaining why). Root lesson: **a backup is only verified by restoring from it.** Checking the config, the exit code, or even `restic ls` of paths you expect to be there does not prove a path was ever *submitted* — read the path list echoed in restic's own `restoring snapshot ... of [<paths>]` output. Re-run `deploy-backup.yml` after any path change; the script on the node is what runs, not the repo. |
| 155 | **A PG18 `pg_dumpall` restored into a postgres MISSING an extension silently drops whole databases after the failure point — psql does not stop.** Found during the 2026-07-25 isolated pgdump load-test: loading the cluster dump into a stock `postgres:18` (no `repmgr` extension) failed `CREATE EXTENSION repmgr`, so the following `COPY repmgr.events FROM stdin` had no target table; psql then reads the ~1500 COPY-data lines as SQL, and an unbalanced quote inside a repmgr *event message* swallowed the subsequent `CREATE DATABASE zitadel` — so **zitadel (the auth DB) was silently absent** while every other DB loaded with exact fidelity. Two compounding PG18 specifics: (a) `pg_dumpall` now wraps each DB section in `\restrict <token>`/`\unrestrict <token>` (psql hardening — blocks all backslash meta-commands except `\unrestrict` while restricted); (b) the official `postgres:18` image moved `PGDATA` to `/var/lib/postgresql/18/docker`, so mount the volume at the PARENT `/var/lib/postgresql`, not `…/data` (else the container exits on start). | Always restore the cluster dump into the SAME image production uses (`sourcemation/postgres-repmgr:5.5.0`, which has repmgr) — `restore.sh database --load` targets the live `postgresql` container, so real recovery is unaffected. But `restore.sh --load` pipes `psql` with no `ON_ERROR_STOP` and no post-load check, so a silent partial restore (missing extension, wrong image) would report success. **After any restore, verify per-database table counts** — a fresh cluster + `query_to_xml` count-all script is in the 2026-07-25 test (baseline had e.g. zitadel=149 tables/3794 rows, pdnsadmin≈1.39M rows). Recommended hardening (not yet done): have `restore.sh --load` assert the expected database list exists afterward and surface any psql errors. To inspect a cluster dump WITHOUT repmgr, strip the repmgr DB and all `\restrict`/`\unrestrict` lines first (`awk` filter in the test notes). |
| 156 | **ntfy has NO clustering, and a second live instance fails SILENTLY rather than loudly.** ntfy's subscriber registry is per-process and in-memory; the PostgreSQL backend (`database-url`, non-experimental since v2.27.0) is a message *cache* for `since=`/`poll=` replay, NOT a delivery bus. Two instances sharing one database therefore do not fan out to each other's subscribers. Because Traefik never terminates established connections on router changes and `idleTimeout=0` (gotcha 150), a client that lands on the standby gets a valid `200 OK` subscription stream that receives nothing — indefinitely. Worse than a plain outage: a `poll=1` probe against that same standby *succeeds* (it reads the shared cache), so naive health checks report green while live delivery is dead. | ntfy is deployed on both nodes but FENCED to the PG primary by `enforce_ntfy_fence()` in `pg-role-watchdog.sh.j2` — stopped on the standby, started on the new primary only *after* pgproxy is retargeted (same pool-poisoning constraint as gotcha 148). Fenced, the standby carries no ntfy router at all, so a stale client fails fast and re-resolves the 30s-TTL record; already-pinned connections are cut by the existing `:443` conn-kill sweep. ntfy is deliberately NOT in the watchdog's `docker restart` cascade — the fence already gives it a clean start post-retarget. It holds no durable in-memory state, so stop/start costs only a client reconnect (verified: a message published before a container restart is still readable after). `deploy-ntfy.yml`, `site.yml` and `rolling-update.yml` all re-place the fence inline after `compose up`, which starts it on both nodes. The test suite asserts running-on-primary/stopped-on-standby. |
| 157 | **`ntfy user hash` asks for the password AND a confirmation, so piping it once fails.** `echo "$pw" \| ntfy user hash` returns `confirm: password cannot be empty` and produces no hash — which, fed into a config template, silently yields a broken `auth-users` entry. The prompts go to **stderr** and the bare bcrypt hash to **stdout**. | Pipe the password twice and drop stderr: `printf '%s\n%s\n' "$pw" "$pw" \| docker run --rm -i binwiederhier/ntfy:vX user hash 2>/dev/null`. Related: declarative `auth-tokens` entries must match ntfy's own generator format **exactly — `tk_` + 29 lowercase-alphanumerics, 32 chars total** (verify with `ntfy token generate`). A malformed token does NOT degrade gracefully: **the server refuses to start**, logging `invalid auth-tokens: ... use 'ntfy token generate'` and exiting. Under fencing that means the watchdog restarts a container that dies every cycle, so a one-character typo in `ntfy_extra_tokens` takes ntfy down completely rather than just disabling that token. Gatus validates the same `tk_` prefix independently. The role asserts both the 32-char length and the 60-char bcrypt shape, and hashes ONCE into `.generated_secrets/ntfy_admin_password_hash` (bcrypt is salted; re-hashing every run would rewrite the config and bounce the container on every deploy). |
| 158 | **`sourcemation/postgres-repmgr:5.5.0` is a FLOATING tag that crosses PostgreSQL majors.** The publisher rebuilds `5.5.0` about every two weeks (dated siblings `5.5.0-YYYYMMDD` exist for each build) and installs whatever PG the build pins at the time: one rebuild moved it from PG 17.6 to 18.0, others moved 18.x minors. Under `pull: missing` a running node keeps the image it first pulled, so the two nodes can silently run different minors, and a node REBUILD pulls whatever the tag means that day — after a PG major release that is an image that cannot clone from the surviving primary or start on its data directory. | `postgresql_image` is pinned to a dated build (`5.5.0-YYYYMMDD`); read the PG version from the image config (`PG_VERSION` env) before choosing one. Changing the pin recreates the PG container on the next role run, so treat every pin change as a PG minor upgrade: standby first, switch over, then the old primary (`docs/UPGRADING.md`). Check `SELECT version()` on both nodes after any rebuild. |
| 159 | **Zitadel has no supported mixed-version window, and the playbooks upgrade one node at a time.** Both nodes run Zitadel against the same PG primary; `deploy-zitadel.yml` upgrades one node and then the other, and in `site.yml` the whole of phase 2 sits between them. Setup steps can rewrite eventstore internals (4.17's step 77 replaces `eventstore.commands_to_events` and changes the meaning of `projections.current_states.filter_offset`), which an older binary still running on the peer would misread — it can advance a projection cursor past events it never applied. Upstream's rollout is "run setup, then restart", and there is no downgrade path. | The zitadel role's "Version-change quiesce" first pulls the target image (a failed pull aborts while both nodes still serve), then — on the PG primary only — stops Zitadel on every OTHER node still running a different image before starting the target version locally. Peers already on the target are left alone; unreachable peers are skipped. Run from a standby while the primary is still on another image (lone `--limit` run, rebuild with a newer pin, stale `dns_failover_primary` after a failover) the play FAILS instead of stopping the serving instance (`-e zitadel_force_quiesce=true` overrides). The standby's instance stays down until its own run — invisible to clients under active-passive DNS. pg-role-watchdog's restart cascade `docker restart`s zitadel on a PG role change, which would revive a quiesced old instance — don't upgrade during cluster instability. Never use `rolling-update.yml` for a Zitadel version change (it reuses the existing compose file), and `pg_dump` the zitadel DB first — rollback is dump + old image. |
| 160 | **`set_fact` with `run_once: true` assigns the fact to EVERY host in the play.** test-suite recorded two cluster-level probes (TLS certs, OpenZiti Edge API) that way, which copied the first node's whole `_test_results` list onto the other node: every per-host result the second node had recorded before those tasks vanished from the summary, and the first node's results appeared twice. A standby-only failure in the DNS/TLS/PG/pgproxy/NetBird/backup checks could never surface. | Record such results with `when: inventory_hostname == ansible_play_batch \| first` instead of `run_once`. Never combine `run_once` with a `set_fact` that accumulates per-host state. |
| 161 | **Application deploy playbooks also redeploy Traefik and PostgreSQL.** `zitadel`, `gatus`, `ntfy` and `netbird_management` list `traefik` and `postgresql_repmgr` (plus `common`) as role dependencies, so `deploy-zitadel.yml` & co. apply any pending Traefik/PostgreSQL pin — and their plays run the primary first, recreating the PG primary before the standby and Traefik on one node mid-sequence. Observed during an upgrade run: a Zitadel deploy recreated Traefik and PostgreSQL on the primary before failing on its own task. | Upgrade PostgreSQL (standby first) and Traefik (one node at a time) BEFORE any application service (docs/UPGRADING.md order), so the dependency runs are no-ops. Check `meta/main.yml` before running a deploy playbook on its own. |
| 162 | **PostgreSQL logged the Zitadel DB password in plaintext on every Zitadel start.** `start-from-init` runs `CREATE USER "zitadel" WITH PASSWORD '...'` each time; on an existing cluster it fails with `42710` (Zitadel ignores that code), and PG's default `log_min_error_statement = error` writes the failing statement in full to the container log. Zitadel 4.17.0 checks `pg_roles` first (upstream #12538), so the 4.19.5 upgrade stopped it; the old lines went with the PG containers recreated during that deploy (restic saves `/opt`, not Docker's container logs). | Keep Zitadel at 4.17.0 or later. Any SQL that carries a secret must be guarded so it cannot fail (check `pg_roles` first, as the gatus/ntfy/powerdns/postgresql_repmgr user tasks do); a successful statement is not logged at `log_statement = none`. test-suite counts `PASSWORD '` lines in each node's PG log and fails on any. Rotate a password once it has reached a log: for Zitadel, put a new value in `.generated_secrets/zitadel_db_password` and run `deploy-zitadel.yml` — `roles/zitadel/tasks/db_password.yml` logs in with the file's value and, on "password authentication failed", sets the role's password (RECOVERY.md Scenario 14). Its ALTER session sets `log_min_error_statement = panic` first, so even a failing ALTER logs no statement. |
| 163 | **Editing a running container's json-file log in place breaks `docker logs --tail` and `-f`.** dockerd keeps the file's size in memory and reads `--tail` backwards, and follows, from that offset. Removing one line (same inode, `grep -v ... > tmp && cat tmp > log`) left it ~180 bytes past the real end: `--tail 2` returned nothing and `-f` delivered nothing new, while full reads and `--since` still worked. Writes kept landing at the real end (O_APPEND), so the file itself stayed intact. | Do not scrub log files of running containers — rotate the leaked secret instead (gotcha 162). If it has already happened: append one complete JSON log line of exactly the removed byte count to realign dockerd's count (verified: `--tail` and `-f` work again), or recreate the container. Check with `docker logs --tail 2 <c>` against the file's own tail. |
| 164 | **Uptime Kuma's data lives only on `uptime_kuma_node`, and a fresh instance is a public, unclaimed setup page.** The first install was set up, then lost when ns1 was re-imaged: backups then saved a fixed list of service folders without `/opt/uptime-kuma`, and the rebuild did not reinstall it. A later `site.yml` run (any service tag runs all of phase 2) installed an empty v2 that sat on its setup page on the public domain for two months; whoever finished it first would have owned it, with monitors that can reach services on `traefik_public`. Nothing noticed: no Gatus endpoint, no test. | The role pins SQLite (`UPTIME_KUMA_DB_TYPE`, so v2's database page never shows) and warns while the admin count is 0; test-suite fails on it; Gatus probes availability. After rebuilding that node, restore `/opt/uptime-kuma/data` from restic before the next nightly backup (docs/RECOVERY.md Scenario 3, pitfall 5). |
| 165 | **Wildcard renewals failed at random: the other node's PowerDNS served pre-write answers for the challenge name.** Both nodes read one database, but an API write clears only the cache of the node it went to. Any lookup of `_acme-challenge.<domain>` before or between the writes (Traefik's own SOA lookup to find the zone is enough, and it lands on either nameserver via 8.8.8.8/1.1.1.1) leaves the other node serving NXDOMAIN for up to `negquery-cache-ttl + cache-ttl` (60 + 20 s; measured 70-85 s), or the record with only the first of the two values (the apex and the wildcard share one TXT name; ~20 s). With the propagation check off, Let's Encrypt validated within seconds: `NXDOMAIN looking up TXT for _acme-challenge.<domain>`. With only the check on, it still failed: "During secondary validation: Incorrect TXT record ... found": the check passes per value, a validation resolver picked up the one-value record and kept it for the record TTL. Meanwhile six Gatus checks sat red on certificate age with no alert provider configured. | `propagation.delayBeforeChecks` = `traefik_acme_delay_before_checks` (90 s, must exceed those PowerDNS TTLs) before the first check, then the check against every authoritative nameserver (`PDNS_PROPAGATION_TIMEOUT` 300 s). The role turns the check off only while a nameserver does not answer `dig SOA @ansible_host` (first build: the primary's Traefik starts before the secondary's PowerDNS); test-suite fails on a Traefik left that way and on a certificate with under 28 days left. After a renewal, Gatus checks that run every 2 minutes kept reusing connections opened before it (Traefik `idleTimeout=0`) and reported the old certificate's expiry until Gatus restarted; fixed in 187. |
| 166 | **The image monitor pulled every running image's tag.** `image-monitor.sh` ran `docker pull` to "check" for updates, which moved the local tag: the next unrelated `docker compose up` recreated the container (a Gatus deploy recreated `pgproxy` on both nodes through the `postgresql_repmgr` dependency, dropping DB connections), and comparing the tag before and after the pull reported "up to date" from the day after on, while the old image kept running. Once a tag moves, `docker ps` shows the image ID and the old image loses its registry digest. | The monitor reads the registry digest with a manifest HEAD (anonymous token; no download, no Docker Hub rate-limit cost) and compares it with the running image's `RepoDigests`; it also reports containers whose local tag no longer names the running image ("next deploy recreates"). Never `docker pull` outside a deploy or upgrade. |
| 167 | **The weekly Docker cleanup deleted the fenced containers, so a failover had nothing to start.** `docker-cleanup.sh` ran `docker container prune --filter until=24h`, which removes EVERY stopped container created over a day ago — and the fences (gotchas 149, 150, 156) keep netbird-server/-proxy/-dashboard and ntfy stopped on the standby, and netbird-fence stopped on the primary, by design. On 2026-10-25 the cleanup removed all four from ns2 (and later their images). On 2026-11-04 a ~8-minute link loss between the nodes promoted ns2; its watchdog moved every service record to ns2 and then failed `docker start netbird-server` / `ntfy` ("No such container") every 30 s for three days: NetBird took no new connections, ntfy was down — so no alert reached anyone — and the stale clients kept on ns1's still-running server only by accident. The fresh standby later failed the same way to start its sentinel. | The cleanup prunes containers and networks with `--filter label!=com.docker.compose.project`: a stopped compose container is a desired state, and `network prune` would otherwise take the fenced container's network (no running member) so `docker start` fails anyway. The fences treat a container that its compose file defines but that no longer exists as something to recreate (`ensure_container`: `docker compose create --no-recreate <service>`, which pulls a missing image) and then start or keep it stopped in their own order. "Deployed" is now the compose file, not a container. |
| 168 | **No "missing container" test in the watchdog ever matched.** `docker inspect <absent> --format …` prints an EMPTY LINE and exits 1 (Docker 29), so `$(docker inspect … 2>/dev/null \|\| echo "missing")` is `"\nmissing"`, never `"missing"`. The "NetBird not deployed" early return could not fire, and the fences tried `docker start` on containers that did not exist. | `container_state <name>` strips whitespace and returns `missing` for an empty result. Any new `docker inspect` probe goes through it (or `docker container inspect … >/dev/null` for existence). |
| 169 | **Split-brain self-demotion stopped PostgreSQL but never restarted the container — the loser stayed down for days.** `self_demote()` runs inside `split_brain_watchdog`'s background subshell. Its `exit 1` ends only the subshell, and `REPMGRD_PID` there is the empty value from before repmgrd started, so repmgrd was never killed. PID 1 (the wrapper, `wait`ing on repmgrd) kept the container "Up (unhealthy)" with no server: Docker's restart policy never fired, and the documented ".demoted → restart → pg_rewind as standby" path never ran (2026-11-04, ns1: 66 h without a standby; `docker compose restart postgresql` then rejoined it in 30 s with pg_rewind). | `self_demote()` sends SIGTERM to `$$` — the MAIN shell's PID even in a subshell — so `shutdown_handler` kills repmgrd and exits and `unless-stopped` restarts the container into the standby path. Verified with the real function in the `postgres-repmgr` image (bash as PID 1): old code stays up with 0 restarts, new code restarts once and takes the `.demoted` branch. The fix needs a PostgreSQL container restart to take effect (the wrapper is read at start). |
| 170 | **A failover sent `monitor.<domain>` to the node without Uptime Kuma.** `platform-dns-switch` rewrote the Kuma record with every other service record, but Kuma runs on `uptime_kuma_node` only (gotcha 164) — no hot standby, no fence. After the 2026-11-04 failover it answered 404 for three days. | Kuma's record is pinned to `uptime_kuma_node`'s public addresses in every switch mode. |
| 171 | **Auto-failback is a forced promotion, not the coordinated switchover its header promised.** It calls `pg_promote()` on the preferred node while the peer is still primary, then restarts the peer's PostgreSQL over SSH so it rewinds. For a few seconds both nodes accept writes, and the peer's are rolled back. Its settling delay is 30 min (the header said 5). Holding it: `/etc/platform-maintenance-mode` on the preferred node (self-cleans after 24 h). | Header corrected. Replaced by a lossless failback, gotcha 178. |
| 172 | **`proxy.<domain>` and `*.proxy.<domain>` stayed on the deploy-time node.** netbird-proxy is fenced to the PG primary like netbird-server, but `netbird_proxy` wrote its records once from `dns_failover_primary` (the gotcha-153 runtime value) and `platform-dns-switch` never touched them. After the 2026-11-04 failover they kept pointing at ns1; the proxy there only kept working because ns1's watchdog skips every cycle while its PostgreSQL is unhealthy, and once ns1 rejoined as standby the fence stopped it. | Both names follow the serving node in `platform-dns-switch` (when `netbird_proxy_create_dns_records`). The switch runs its domain loop with `set -f`: the list now holds a wildcard name, which an unquoted `for … in $DOMAINS` would glob against the working directory. |
| 173 | **The watchdog's Gatus role checks flipped with every deploy made during a failover** (the gotcha-153 class again). Which node pushes `Role: Primary` (green when primary) and which `Role: Standby` was templated from `postgresql_primary_node` — which site.yml's pre-flight overrides to the CURRENT PG primary (and not even consistently per host). A `--tags maintenance` deploy while ns2 held the primary left both nodes pushing `Role: Standby`, so "the primary is not on its preferred node" could no longer show. | The block uses the static preferred node, `pg_preferred_primary` (default: `groups['dns_servers'] \| first`). Any template that means "preferred" must not read `postgresql_primary_node` or `dns_failover_primary`; both are runtime values. `pg-auto-failback.sh` read `dns_failover_primary` for its preferred node the same way; it uses `pg_preferred_primary` too. |
| 174 | **unattended-upgrades never installed a security update.** `50unattended-upgrades` used the Ubuntu-style `Allowed-Origins "${distro_id}:${distro_codename}-security"`, which becomes `o=Debian,a=trixie-security` and is compared against the *archive*. Debian's security archive is `stable-security` (the codename is `trixie-security`), so nothing matched. The timers ran twice a day and every run "succeeded" with "No packages found"; both nodes went months without OpenSSL, curl, zlib, xz or kernel fixes. | `Origins-Pattern "origin=Debian,codename=${distro_codename}-security,label=Debian-Security"`, as in Debian's own default. Prove an origin filter with `unattended-upgrade --dry-run -v` against what `apt-get -s upgrade` lists from `Debian-Security`, not with the timer state; test-suite's maintenance group does exactly that. |
| 175 | **The multi-pass transition sweep only ever made one pass** (gotcha 150 again). The follow-up passes sat at the end of `pg-role-watchdog.sh`, behind the `exit 0  # Everything already correct` of every steady-state cycle, and the cycles after a transition are exactly those. `/var/run/pg-transition-sweep` stayed at 2 after every transition. On the 2026-11-07 auto-failback, external peers redialed the demoted node through the NetBird client's own management-domain DNS cache (newer clients; it kept the old IP for ~5 min despite TTL 30), landed in the router-rebuild gap, and stayed pinned to its 404s with Management disconnected. | `transition_sweep()` runs from the steady-state exit as well as at the end, so a transition gets its three passes over three cycles. Check a sweep by its log line counting down to `0 passes left`, not by the first `Killed … connections`. |
| 176 | **A reboot of the standby re-pinned external peers.** After boot Traefik (`unless-stopped`) served `:443` about 20 s before the watchdog's first run started the `netbird-fence` sentinel (`restart: no`, deliberately watchdog-controlled). Peers whose NetBird DNS cache still named that node redialed into the gap and got 404s — the gotcha-150 pin. No sweep followed: the watchdog treated an empty `/var/run/pg-last-role` (tmpfs, so the first run since boot) as "no transition", on the theory that boot already breaks all connections. It does, but the redials come straight back. | The first run since boot arms the three-pass sweep without counting as a transition (no cascade, no client restart). The fence is enforced before the steady-state exit, so the passes run after the sentinel is up. |
| 177 | **Two OpenZiti controllers served for three days after a partition.** When the 2026-11-04 wg0 outage cut ns1 off, ns2's watchdog promoted its controller while ns1's kept running. Once wg0 was back, the standby branch saw the preferred primary healthy, reset its failure count and exited, and the preferred branch exited because its own controller was healthy: nothing ever stopped either, and each wrote its own DB. Two side bugs: a completed failback fell through into the self-heal, which recreated the controller just started (`LOCAL_RUNNING` held the value from before), and the peer's failure count, grown every cycle it served, let its next cycle promote it straight back while the failback started the local one. | Dual active is resolved by start time. The preferred primary wins unless it was offline when the standby promoted, which shows as its controller starting after the standby's; then its DB is the older one and it stands down, and the regular failback syncs the standby's DB back. Both nodes apply the rule to the same two `StartedAt`s and each only stops its own controller. The loser keeps the DB it wrote in `/var/lib/openziti/stood-down-*` (three newest). Start time is a proxy for "was offline": an uplink loss on ns1 with its controller still running counts as a partition (ns1 wins), and a restart of ns1's controller after ns2 promoted (crash, recreating deploy, reboot during the partition) counts as offline (ns2 wins, ns1's newer DB is archived). The failback exits instead of falling through, and zeroes the peer's failure count when it stops the peer. |
| 178 | **Every auto-failback bounced the new primary a minute later.** `pg_promote()` bypassed repmgr, so ns1's repmgrd stayed in standby mode. When ns2 came back as a standby, repmgrd took it for a cascading upstream, could not find a primary through it, and exited (`unable to connect to primary node`). The entrypoint waits on repmgrd, so the container went down with it: a second ~10 s write outage on top of gotcha 171's rolled-back writes. | The failback stops the peer's PostgreSQL over SSH and lets this node's repmgrd fail over to it, its normal path; then it starts the peer, which rejoins as standby. The clean shutdown streams the peer's WAL here first; the script reads the stopped peer's `pg_control` through a throwaway container and requires state `shut down` and this standby's received WAL past its shutdown checkpoint, so nothing is lost; writes stop for repmgrd's detection window (~75 s). It starts the peer again as primary when either check fails or no promotion comes within 240 s, and alerts critical when that start fails. |
| 179 | **The failover suite had blind spots.** (1) The Traefik drill had `run_once` next to `when: inventory_hostname == _test_node` (gotcha 49), so with ns2 as the PG primary Traefik was never stopped and the drill still passed. (2) The full-node recovery `compose up`ed every project, which started netbird-server on the standby and a second OpenZiti controller. (3) Without an API token it never looked at external NetBird peers, so the pins of gotchas 175 and 176 were only found by hand. | (1) `when` alone. (2) The recovery restarts only what a reboot would; NetBird and the OpenZiti controller are left to the watchdogs, and the suite asserts that the fence sentinel comes back. (3) The suite records the connected peers from the management store and requires each to be connected with a `last_seen` after the failover started (gotcha 148: `connected` alone goes stale), after the failover and again after the recovery. It also drills the gotcha-177 dual-active state. |
| 180 | **`ziti.<domain>` followed the PostgreSQL primary, the controller did not.** `platform-dns-switch` rewrote the OpenZiti record with every other service record, and the openziti role wrote it from `dns_failover_primary` (the PG primary). The controller fails over on its own (ziti-watchdog), and Traefik routes the name to a local controller only, so whenever the two sat on different nodes the public Edge API answered 404 (12 Gatus failures on 2026-11-07 while PG ran on ns2 and the controller on ns1). The "OpenZiti Console" check passed on that 404 (`[STATUS] < 500`), and the watchdog reported nothing outside its journal. | The record left `platform-dns-switch`'s list and the role. ziti-watchdog owns it: the node whose controller serves points it at itself every cycle when it differs (`platform-dns-switch primary-only --name`), and a node that stands down points it at the peer (A and AAAA). A standby that loses only the WireGuard path neither promotes nor claims the record while the preferred primary's controller answers through its Traefik on a public address: routers reach it there too, and two claimants would rewrite the record each cycle. The console check requires 200. Each watchdog cycle pushes `OpenZiti-Controller` to Gatus (red on a failover, two controllers or none), and transitions go through `platform_alert`. test-suite checks the record against the running controller, and that the Edge API answers at its record after the PG failover. |
| 181 | **The sweep's follow-up passes cut clients that had just reconnected.** The three passes of gotcha 175 kill every `:443` connection; on the new primary, the second and third cut the external peers that had redialed into the working management service after the first (21 connections at the third pass of the 2026-11-07 failback). | A pass first waits up to 20 s for the vpn SNI's final answer through the local Traefik: a gRPC response from `GetServerKey` on the primary (`application/grpc`, not the dashboard's `text/html` catch-all), the sentinel's closed handshake on the standby (curl exit 35 or 56; a refused connection or timeout is Traefik down, not the sentinel). With that answer, one kill leaves every client redialing into it and no follow-up runs; without it the passes count down as before. |
| 182 | **A failed `pg_dumpall` was saved as an empty snapshot under a green Backup-OK.** The dump was piped into `restic backup --stdin`; when PostgreSQL was down (ns1, 2026-11-05 and -06) restic stored a 0-byte `pg_dumpall.sql`, which also took that day's retention slot. The script logged the failure, ran the file backup and reported success. | `restic backup --stdin-from-command -- docker exec postgresql pg_dumpall` saves nothing when the dump exits non-zero. A failed or skipped dump fails Backup-OK (critical) after the file backup. `restore.sh latest-dump` prints the newest dump's age and size, and test-suite requires it to hold data and be under 26 h old. |
| 183 | **The split-brain watchdog never ran on a node that a failover had promoted.** `split_brain_watchdog` (layer 3) was started only in `start_as_primary`. A standby promoted by repmgrd becomes a primary without a restart, so on the normal failover path the node never checked for a second primary. In the 2026-11-08 WireGuard-only partition drill the standby promoted (promote-check tests internet access only, which both nodes kept), and after the partition healed both nodes stayed primary for 8 minutes, with DNS split between the two databases, until ns2 was demoted by hand (`.demoted` marker and a container restart, which rewound it onto ns1). Neither container had the watchdog running: ns1 itself had become primary through repmgrd the day before. | `start_as_standby` starts the watchdog as well; it only acts while its node is primary. test-suite requires the watchdog subshell (an `entrypoint-wrapper` process whose parent is PID 1) on both nodes. The wrapper is read when the container starts, so a running node picks the fix up at its next PostgreSQL restart. With it running, the node on the lower timeline demotes after a partition: the one that stayed primary, whose writes since the partition are rolled back. |
| 184 | **The OpenZiti edge router was unreachable from the internet, and fixing the firewall used to mean restarting Docker on both nodes.** The router runs with host networking and advertises the public IP on 3022 to clients, but the nftables input chain (policy drop) never had a rule for it: only Docker-*published* ports bypass the input chain (gotcha 1), so every client outside wg0/wt0 timed out from the day OpenZiti was added. Nothing noticed: the tests probed the Edge API over WireGuard and the router's health locally. Opening the port meant a template change, and the `reload nftables` handler restarted Docker because the file began with `flush ruleset`, which also wipes the tables Docker (ip/ip6 filter, nat, raw), fail2ban (`inet f2b-table`) and NetBird (`ip netbird`) keep. Restarting Docker restarts every container, PG primary included, on all targeted nodes at once; fail2ban's and NetBird's tables stayed gone even after it. | `tcp dport {{ openziti_router_port }} accept` on `dns_servers` when `openziti_enabled`. The link listener (6262) advertises the WireGuard IP and stays closed. The file now replaces only its own table (`table inet filter` + `delete table inet filter`, atomic), the template is validated with `nft -c` before install, and the handler only reloads (never `restarted`: the unit's ExecStop is `nft flush ruleset`). NetBird inserts `wt0` accept rules into `inet filter` at runtime; a reload drops them, which changes nothing because the file accepts `wt0` itself. A new host-network service needs its own input rule. test-suite: each node probes the other node's public edge port. |
| 185 | **A WireGuard-only partition promoted the standby: promote-check tested internet access, not whether the primary was down.** In the partition drill (all IPv4 between the nodes blocked, IPv6 intact) ns2 still reached 8.8.8.8, so promote-check passed and ns2 promoted while ns1 kept serving. With gotcha 183 fixed, the split-brain rule then demotes the lower timeline: ns1, the node that stayed primary, and its writes since the partition are rolled back. | The standby's `pg-role-watchdog` (host, 30 s timer) asks the peer's PowerDNS on its public IPv4 and IPv6 for a random name under the platform domain (`+norecurse`). PowerDNS reads through the peer's pgproxy and a random name misses every cache, so an authoritative NOERROR/NXDOMAIN means the peer's database serves. The watchdog writes the time into `/tmp/peer-db-serves-publicly` in the PG container, which has no IPv6, curl or dig; promote-check refuses while it is under 60 s old. repmgrd reruns the election every `election_rerun_interval` (15 s): a primary that really goes down answers SERVFAIL or nothing, the marker goes, and the next election promotes. While WireGuard alone is down the standby's PowerDNS cannot reach the primary's database and fails its queries; resolvers use the other nameserver. The wrapper writes promote-check when the container starts. test-suite checks that both containers' promote-check reads the marker and that the standby's is fresh. |
| 186 | **Clients still connected to the node without the OpenZiti controller got 404s.** Traefik's routes for `ziti.<domain>` came from the controller's and console's Docker labels, so only the node running those containers had them. A keep-alive connection opened before the controller moved (Gatus after a failback, until its connections were cut by hand), or a client with the old record cached, reached a Traefik with no route for the name. | The traefik role's `dynamic.yml` defines `ziti-api-ha` and `ziti-console-ha`, which outrank the label routers, with failover services: the local controller and console (health-checked by container name, `unhealthyInterval` 30 s), and while they are down the peer's over WireGuard (Edge API on the peer's WireGuard IP, the console now published there on `openziti_console_port`). The fallbacks dial containers, not the peer's Traefik, so two nodes without a controller cannot forward to each other. `X-Ziti-Local-Only: 1` on `/edge` selects the local controller only. The standby's ziti-watchdog sends it when it checks whether the preferred primary serves publicly; otherwise a preferred primary whose controller is down would answer from the standby's own. The common role's DOCKER-USER chain filters containers' outbound traffic as well, so its drop for 8441 (meant for public access to the published port) also cut the fallback; `-o wg0 -j RETURN` lets containers reach the peer. `dynamic.yml` is a single-file bind mount, so changing it restarts Traefik. test-suite: on each node the Edge API and console answer 200 through its own Traefik, and the local-only probe answers 200 only on the controller's node. |
| 187 | **Gatus's certificate checks went red at every renewal and stayed red after it.** Two causes. Gatus reuses its connection between checks, and a TLS connection keeps the certificate it was opened with, so after the renewal it went on reporting the old one's shrinking expiry until its container restarted (gotcha 165). And the limit was 720 h, exactly when Traefik starts to renew; Traefik looks once a day, so the checks turned red hours before the renewal. | Every HTTPS check sends `Connection: close`, so each one opens a new connection (reproduced with Gatus 5.37.0 against a server that swaps its certificate: without the header the old expiry stays, with it the next check sees the new one). The limit is 672 h (28 days), as in test-suite. A new HTTPS endpoint in `config.yaml.j2` needs both. |
| 188 | **NetBird 0.83 moved the connection state out of `peers`.** `peer_status_connected`, `_last_seen` and `_session_started_at` stay in the table but freeze at the upgrade, so a query on them keeps showing the peers of that moment as connected. The failover suite read them and would have reported peers as never coming back. | A peer is connected when its `peer_connections.instance_id` names a `management_instances` row with a heartbeat (`last_seen`) under 5 minutes old; `session_started_at` (Unix nanoseconds, needs `bigint`) says when its current stream began. The suite uses both. Where gotchas 148 and 150 name `peer_status_last_seen`, read these tables. |
| 189 | **The OpenZiti router logged `router.yaml.proto.gzip: permission denied` every 30 s, and both obvious fixes would have harmed failover.** The router saves its copy of the services and policies next to `router.yaml`, in a folder it may only read. Making that folder writable also lets it store the controller's current address (`endpoints.yml`), and after a failover it would keep dialing the dead node. Keeping the copy in another folder on disk lets it outlive a reboot: a router that starts with a copy at the controller's index gets no full refresh (seen with 1.6.23), and a promoted controller runs on an older synced DB. | `edge.db` points into `/openziti/router-data`, a tmpfs, so every router restart begins clean, as it did while saving failed. `/openziti/router` stays `root:2171`. The watchdog clears `endpoints.yml`; it used to clear `endpoints`, a name the router no longer uses. |
| 190 | **The test suite skipped every ntfy check without saying so.** They hung on `ntfy_enabled`, which only steers `site.yml` and was unset while ntfy ran on both nodes. | "Deployed" is the compose file on the node, as for the watchdog's fence. Tests should ask the node what runs there, not a variable. |
| 191 | **NetBird believed `X-Forwarded-For` from any sender.** `reverseProxy.trustedHTTPProxies` only says which hops to skip inside the header; who may send it is `trustedPeers`, and empty means `0.0.0.0/0` and `::/0` (the server warns at start). Port 80 of netbird-server is not published and Traefik replaces the header for outside clients, so only containers on its networks could forge a peer's recorded address. | `trustedPeers` holds Traefik's two fixed addresses. The server's socket shows Traefik as `::ffff:<IPv4>`; the plain IPv4 entry matches it (tested with the 0.85.2 binary). With a wrong address there every peer would be recorded with Traefik's address, so after a change compare `peers.location_connection_ip`. |
| 192 | **`deploy-backup.yml` stopped when the storage server's key was not on the control machine**, although both servers had it. | The role copies `restic_ssh_key_src` only when that file exists; otherwise the server keeps its key, and the SFTP test right after proves it works. It stops when neither side has a key (new server): `-e restic_ssh_key_src=/path/to/key`. |
| 193 | **With registration off in the login policy, `/ui/login/register/org` still let anyone create an organisation with its own administrator.** That page only follows the instance restriction `disallowPublicOrgRegistration`: on by default for new instances, unset on ones created earlier, and settable only through the admin API (`PUT /admin/v1/restrictions`), not in the console. | Zitadel's Traefik rule leaves the path out, so it answers 404. test-suite requires both sign-up pages closed (Zitadel answers 200 with an error page when registration is off, so it looks for the password field). An organisation's own login policy covers that organisation only; a further one inherits the instance default. |

---

## 6. Repository Structure

```
backbone/
├── AGENTS.md              # This file
├── README.md              # Project overview
├── scripts/                         # Client-side installers for unmanaged machines
│   ├── netbird-selfheal-install.sh  # Linux (systemd timer)
│   ├── netbird-selfheal-install.ps1 # Windows (Scheduled Task, SYSTEM)
│   ├── netbird-selfheal-docker.sh   # Containerized client, host cron + docker restart
│   ├── netbird-selfheal-compose.example.yml  # Compose-only: healthcheck + autoheal
│   └── ntfy-notify-install.ps1      # Windows desktop notifier (Scheduled Task, USER)
├── .gitignore
├── .pre-commit-config.yaml # Pre-commit hooks (gitleaks, yamllint, ansible-lint)
├── .github/
│   ├── pull_request_template.md
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
│       └── ansible-lint.yml  # CI: lint + syntax-check + secrets scan
├── ansible/
│   ├── ansible.cfg
│   ├── .ansible-lint        # ansible-lint config (matches CI)
│   ├── .yamllint            # yamllint config
│   ├── requirements.yml     # Ansible Galaxy collection dependencies
│   ├── README.md
│   ├── site.yml             # Main playbook (tagged plays)
│   ├── test-suite.yml       # System test suite (post-deploy verification)
│   ├── _ssh-keys.yml        # Shared SSH key generation pre-play (imported by all playbooks)
│   ├── deploy-*.yml         # Targeted playbooks
│   ├── inventory/
│   │   └── hosts.yml        # Server inventory (gitignored)
│   ├── .generated_secrets/  # Auto-generated passwords + SSH keys (gitignored)
│   │   └── ssh/             # Per-server ED25519 keypairs (ns1, ns1.pub, etc.)
│   ├── group_vars/
│   │   └── all.yml          # Global variables (gitignored)
│   ├── host_vars/
│   │   ├── ns1.yml
│   │   └── ns2.yml
│   └── roles/
│       ├── common/            # OS hardening, nftables, Docker, fail2ban
│       ├── wireguard/         # WireGuard infrastructure tunnel (zero-dep backbone)
│       ├── powerdns/          # PowerDNS (both nodes, shared PostgreSQL HA)
│       ├── traefik/           # Traefik v3.6 reverse proxy
│       ├── postgresql_repmgr/ # PostgreSQL 18 + repmgr HA
│       ├── netbird_management/# NetBird combined server (Zitadel auth)
│       ├── netbird_peer/      # NetBird peer enrollment
│       ├── zitadel/           # Zitadel IAM (OIDC/OAuth2, multi-tenant)
│       ├── gatus/             # Gatus monitoring (HA dashboard + alert receiver)
│       ├── ntfy/              # ntfy push notifications (PG backend, fenced to primary)
│       ├── portainer/         # Portainer CE Docker management (WireGuard-only)
│       └── backup/            # Restic backup (with logrotate + notifications)
└── docs/
    ├── BOOTSTRAP.md               # Fresh deployment procedure
    ├── RECOVERY.md                # Disaster recovery runbook
    ├── UPGRADING.md               # Version-change rules + runbook for the current pins
    └── DISPERSED_DNS_ARCHITECTURE.md
```

---

## 7. Tags

All plays and tasks are tagged for selective execution:

```bash
# Run only common (OS hardening, Docker)
ansible-playbook -i inventory/hosts.yml site.yml --tags common

# Run only Docker-related tasks within common
ansible-playbook -i inventory/hosts.yml site.yml --tags docker

# Run only firewall tasks
ansible-playbook -i inventory/hosts.yml site.yml --tags firewall

# Other available tags: traefik, postgresql, powerdns, dns,
#   netbird, netbird_management, netbird_peer, zitadel, gatus, ntfy,
#   portainer, backup, security, ssh, fail2ban, packages, maintenance
```

---

## 8. Testing

### System Test Suite (post-deploy)
```bash
# All non-destructive tests (DNS, TLS, PG, NetBird, Zitadel, OIDC, Gatus, Portainer, backup, maintenance)
ansible-playbook -i inventory/hosts.yml test-suite.yml

# Specific test groups
ansible-playbook -i inventory/hosts.yml test-suite.yml --tags dns
ansible-playbook -i inventory/hosts.yml test-suite.yml --tags postgresql
# Destructive failover tests (stops services temporarily, then restores)
ansible-playbook -i inventory/hosts.yml test-suite.yml --tags failover
```

Tags: `dns`, `tls`, `postgresql`, `netbird`, `zitadel`, `gatus`, `portainer`,
`backup`, `maintenance`, `cross_node`, `failover`

Prints a pass/fail summary table and exits non-zero on any failure (CI-compatible).

Failover tests (destructive, opt-in via `--tags failover`):
- DNS LUA failover — stops Traefik on the PG primary (whichever node that is), verifies
  `ifportup()` excludes dead node, restores
- PostgreSQL HA — stops primary, waits for repmgrd promotion, tests writes, verifies rejoin;
  the OpenZiti Edge API must still answer, from its own controller, at the node its record
  names (gotchas 180, 186)
- NetBird fencing (gotcha 149) — pre-flight asserts fence state + records the connected
  peers from the management store (`netbird` database, no API token); post-failover asserts
  netbird-server/netbird-proxy running on the NEW primary and stopped on the demoted node,
  no leaked pgproxy socat children to the demoted node, both local peer clients re-attached
  to the new primary's signal, and every pre-drill peer, external ones included, connected
  with a `last_seen` after the failover started (8 min ceiling) — again after the recovery
- Guard-less peer drill (optional) — pass `-e netbird_drill_guardless_peer_ip=100.x.y.z`
  (an external test peer WITHOUT the self-heal guard) to measure unguarded recovery time
  (15 min ceiling, reported in the summary)
- Zitadel IAM — stops Zitadel, verifies health on surviving node, restores
- Full node outage — stops all services on one node, verifies DNS/PG/Gatus on survivor,
  restarts what a reboot would (not NetBird or the OpenZiti controller, which the
  watchdogs place); the recovered standby must get its fence sentinel back with
  netbird-server down, NetBird API asserted via the primary
- OpenZiti dual active (gotcha 177) — starts a second controller on the standby while the
  preferred primary's serves; the standby must stand it down, keep its DB and resume
  db-sync, leaving one controller on the preferred primary

### Ansible Lint (CI)
```bash
ansible-lint -c ansible/.ansible-lint ansible/
```

### Molecule (local)
```bash
pip install molecule molecule-plugins[docker]
cd ansible/roles/common && molecule test
cd ansible/roles/postgresql_repmgr && molecule test
cd ansible/roles/backup && molecule test
```

### Pre-commit Hooks
```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

---

## 9. Do NOT

- Do not commit secrets, tokens, passwords, or IP addresses
- Do not use complex nftables NAT rules (gotcha 7)
- Do not use `bitnami/postgresql-repmgr` (removed from registries, gotcha 11)
- Do not hardcode `/usr/bin/repmgr` (wrong path, gotcha 41)
- Do not use `lookup('password', '/dev/null')` — secrets regenerate each run (gotcha 44)
- Do not use `latest` tags for Docker images (gotcha 47)
- Do not expose PostgreSQL on `0.0.0.0` — bind to WireGuard IP only (gotcha 43)
- Do not force-push to `main` without explicit user approval
- Do not use `pull: always` in docker_compose_v2 tasks — use `pull: missing` (wasteful re-downloads)
- Do not change the Zitadel masterkey after initialization — it cannot be rotated (encrypted data becomes inaccessible)
- Do not remove stale keys from `authorized_keys` during bootstrap — the bootstrapping SSH key and any provider-provisioned keys must remain as recovery fallbacks; per-server keys are added alongside existing keys (`exclusive: false`)
