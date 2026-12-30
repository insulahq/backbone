# Upgrading components

How version changes reach the nodes, the rules that keep an upgrade safe on
this two-node active-passive platform, and the runbook for the current set of
pinned versions.

## How versions are applied

- Every image and package version is pinned in a role's `defaults/main.yml`
  (`group_vars/all.yml` carries no version overrides). Changing a pin does
  nothing until that role runs again.
- Role deploys (`deploy-*.yml`, `site.yml`) template a new compose file and
  pull with `pull: missing`, so **running the deploy playbook after a pin
  change is the upgrade**.
- **Role dependencies redeploy shared services.** `zitadel`, `gatus`, `ntfy`
  and `netbird_management` declare `traefik` and `postgresql_repmgr` (plus
  `common`) in `meta/main.yml`, so `deploy-zitadel.yml`, `deploy-gatus.yml`,
  `deploy-ntfy.yml` and `deploy-netbird.yml` also apply any pending Traefik
  and PostgreSQL pin — on the primary first, breaking rules 3 and 5. Upgrade
  PostgreSQL and Traefik before any of those (the runbook order below), so
  the dependency runs find nothing to change.
- `rolling-update.yml` reuses the compose files already on the node and
  re-pulls the **same** tags (`pull: always`). It cannot change a pinned
  version, and it refuses `openziti` (its `compose up` would start a second
  controller on the standby).

## Rules

1. **Know the PG primary first.** On each node:
   `docker exec postgresql psql -U postgres -tAc 'SELECT pg_is_in_recovery()'`
   (`f` = primary). Playbooks order their plays by `dns_failover_primary` /
   `postgresql_primary_node`, which default to ns1 — after a failover, pass
   `-e dns_failover_primary=<primary> -e postgresql_primary_node=<primary>`.
2. **Application services: PG primary first.** Their migrations run wherever
   the new image starts first, and clients are served by the primary.
3. **PostgreSQL itself: standby first**, then the primary.
4. **One-way migrations need a dump first** (restic snapshots alone are a
   slow way back). Before upgrading Zitadel, PowerDNS-Admin, NetBird or ntfy, dump
   the affected databases on the primary:

   ```bash
   for db in zitadel pdnsadmin netbird netbird_dex netbird_events ntfy; do
     docker exec postgresql pg_dump -U postgres -Fc "$db" > "/root/pre-upgrade-$db-$(date +%F).dump"
   done
   ```

   Rollback = `pg_restore --clean` the dump and redeploy the old pin.
5. **Playbooks that run both nodes at once** (`deploy-powerdns.yml`,
   `deploy-traefik.yml`) restart the service on both nodes simultaneously —
   a DNS or HTTPS outage on both at the same moment. Run them with
   `--limit <standby>` then `--limit <primary>` instead.
6. Run `test-suite.yml` before (it must be green) and after each step, and
   take a fresh backup on both nodes before starting:
   `systemctl start restic-backup.service`.

## Runbook — current pins

Do the steps in this order and verify before moving on. Security urgency
sets the order of 1–2; PostgreSQL and Traefik come before the application
services because of the role dependencies above.

### 0. Pre-flight

- `test-suite.yml` green; note which node is the PG primary.
- `SELECT version();` on both nodes — record the running PostgreSQL minor.
- Fresh backups on both nodes, then the database dumps from rule 4.

### 1. PowerDNS 5.1.8 + PowerDNS-Admin v2026.08.1

Security: denial of service through the built-in web server. PowerDNS-Admin
stays on 2026.08.1: 2026.11.3 cannot create users on PostgreSQL (upstream
#1987, #1988).

```bash
ansible-playbook -i inventory/hosts.yml deploy-powerdns.yml --limit <primary>
ansible-playbook -i inventory/hosts.yml deploy-powerdns.yml --limit <standby>
```

- One node at a time (rule 5), PG primary first (rule 2): PowerDNS-Admin
  runs on both nodes against one `pdnsadmin` DB, and the first node to start
  the new image migrates it.

- PowerDNS-Admin runs `flask db upgrade` on start (one-way Alembic
  migrations, including a foreign-key rewrite on the large `history`
  table). Check `docker logs powerdns-admin` for a clean upgrade and that the
  container turns `healthy` (healthcheck is now `curl …/healthcheck`).
- Verify: `dig @<node> <domain> SOA` on both nodes, PowerDNS-Admin login.
- Rollback: PowerDNS → 5.1.5 (no schema change).

### 2. OpenZiti 1.6.23 + console (ZAC) 4.5.5

Security: router enrollment signs only the router's own identity. The console
stays on 4.5.5: 4.6 replaced its server, so take it as a step of its own.

```bash
ansible-playbook -i inventory/hosts.yml deploy-openziti.yml
```

- Never via `rolling-update.yml` (now refused).
- Verify: `test-suite.yml --tags openziti`, console login, routers online.
- Rollback: 1.6.21 (DB schema unchanged within 1.6.x).

### 3. PostgreSQL 18.7 + repmgr 5.5.1 (maintenance window)

Recreates `postgresql`, so writes blip on the primary and Zitadel answers 412
for about 30 s. Security: 52 fixes since 18.6.

```bash
# standby first; wait until it streams again before touching the primary.
# Do this BEFORE Zitadel/Gatus/ntfy/NetBird — their role dependencies would
# otherwise recreate PostgreSQL on the primary first.
ansible-playbook -i inventory/hosts.yml deploy-postgresql.yml --limit <standby> -e postgresql_primary_node=<primary>
docker exec postgresql psql -U postgres -c 'SELECT client_addr, state FROM pg_stat_replication'   # on the primary
ansible-playbook -i inventory/hosts.yml deploy-postgresql.yml --limit <primary> -e postgresql_primary_node=<primary>
```

- The primary's container restart normally completes inside repmgrd's 60 s
  failover debounce. If a failover does happen, auto-failback returns the
  primary role afterwards.
- No replication slots are used, so `wal_keep_size` is the only WAL the
  primary keeps for the standby across its restart (gotcha 151). The role sets
  it before recreating the container; confirm `SHOW wal_keep_size` is not `0`
  on the primary before its run, and that the standby streams again after it.
- After both nodes: `SELECT version();` → 18.7 on both; then check GIN
  `reltuples` (18.6 release note — a parallel GIN build could store Infinity
  or NaN, which stops autovacuum on that table) in every database, and
  `ANALYZE` any table it lists with a non-sane value:

  ```bash
  for db in $(docker exec postgresql psql -U postgres -tAc "SELECT datname FROM pg_database WHERE datallowconn AND datname <> 'template1'"); do
    docker exec postgresql psql -U postgres -d "$db" -tAc \
      "SELECT '$db', t.oid::regclass, t.reltuples FROM pg_class t JOIN pg_index i ON t.oid = i.indrelid JOIN pg_class ic ON i.indexrelid = ic.oid WHERE t.relhasindex AND ic.relam = 2742"
  done
  ```

- The other 18.6 / 18.2 migration notes (logical-decoding output plugins,
  pgcrypto PGP ciphers, btree_gist / ltree reindexing) apply only to features
  this platform does not use.
- Rollback: the previous dated tag (any 18.x minor runs on the same data
  directory).

### 4. Traefik v3.7.23

```bash
ansible-playbook -i inventory/hosts.yml deploy-traefik.yml --limit <standby>
ansible-playbook -i inventory/hosts.yml deploy-traefik.yml --limit <primary>
```

- A Traefik restart on the primary closes every client connection; NetBird
  peers redial (clean resets recover in ~30 s). Check the peer list in the
  NetBird dashboard afterwards.

### 5. Zitadel v4.23.2

Security: account takeover and escalation to administrator.

```bash
ansible-playbook -i inventory/hosts.yml deploy-zitadel.yml -e dns_failover_primary=<primary>
```

- On the primary the role pulls the new image, stops the standby's
  old-version Zitadel (gotcha 159), then runs its setup steps. Expect a
  short login outage while the primary's instance runs setup; the standby
  comes back on its own run. Started from a standby by mistake (wrong
  `dns_failover_primary`), the play fails rather than stop the serving
  instance.
- Don't start this during cluster instability: a PG role change mid-upgrade
  makes the watchdog `docker restart` the quiesced old instance.
- Verify: `https://<zitadel_domain>/debug/ready` → 200, console login,
  `test-suite.yml --tags zitadel`.
- Rollback: restore the `zitadel` dump + `v4.19.5` on both nodes (no
  downgrade path otherwise).

### 6. Gatus v5.38.0, Portainer 2.45.6, Uptime Kuma 2.5.13, ntfy v2.38.4, restic 0.20.0

```bash
ansible-playbook -i inventory/hosts.yml deploy-gatus.yml
ansible-playbook -i inventory/hosts.yml deploy-portainer.yml
ansible-playbook -i inventory/hosts.yml deploy-uptime-kuma.yml
ansible-playbook -i inventory/hosts.yml deploy-ntfy.yml
ansible-playbook -i inventory/hosts.yml deploy-backup.yml
```

- Portainer backs up its own DB before migrating (rollback: previous tag).
- ntfy migrates its user store. Rollback: restore the `ntfy` dump + v2.32.0.
- Uptime Kuma and Portainer roll back with a copy of their data directory taken
  before the deploy.
- `deploy-gatus.yml` used to recreate PostgreSQL on both nodes at the end of
  every run; that obsolete step is gone.

### 7. NetBird 0.85.2 (server, reverse proxy, dashboard v2.103.1, clients)

Needs Traefik 3.7.17 or later first (step 4). **Do not take 0.81.x or 0.86.x** —
see `netbird_management` defaults.

```bash
# server: PG primary first (migrations run where the new image starts)
ansible-playbook -i inventory/hosts.yml deploy-netbird.yml -e dns_failover_primary=<primary>
# reverse proxy right after — rolling-update never touches it, and
# server/proxy version skew has broken the proxy before
ansible-playbook -i inventory/hosts.yml deploy-netbird-proxy.yml -e dns_failover_primary=<primary>
# managed clients (incl. ns1/ns2): installs 0.85.2 and holds it
ansible-playbook -i inventory/hosts.yml deploy-netbird-peers.yml
```

- If you reach the nodes or your workstation through NetBird, run the rollback
  from a unit on the primary itself (`systemd-run`), not from your session.
- A server restart wipes in-memory signal state (gotcha 148): check the
  dashboard's peer list, or `peer_connections` joined to
  `management_instances` in the `netbird` DB (gotcha 188);
  peers without the self-heal guard may need `netbird down && netbird up`.
  `NetBird-Connected` in Gatus covers only the servers' own clients.
- Unmanaged peers: 0.78 to 0.86 clients work with this server. The Android app
  can stay disconnected after a server restart until it is switched off and on
  (netbirdio/android-client #276).
- Check the dashboard login callback (`/nb-auth`). The repo's nginx override
  is mounted at `conf.d/default.conf`, which the image's `nginx.conf` does not
  include (only `http.d/*.conf` — the same on v2.90.5 and v2.94.0), so the
  image's own config serves `/nb-auth` as HTTP 404 with the dashboard app
  shell, before and after this upgrade. Confirm with a real browser login.
- Peers re-converge after the managed clients restart: expect 0/8 for a few
  minutes (3–4.5 min observed) before 7/8.
- Check the self-heal guard on one managed peer: `bash -x
  /usr/local/bin/netbird-selfheal.sh` (client 0.78+ refuses `netbird up` as
  root when the active profile belongs to another user; the guard must still
  reach its remedy).
- Rollback: hold the watchdog (`flock /var/run/pg-role-watchdog.lock`), restore
  the three netbird dumps into fresh databases + 0.80.0 / v2.94.0, clients
  `netbird=0.80.0`.

### 8. Afterwards

- Full `test-suite.yml`.
- Update the version tables in `AGENTS.md`, `README.md` and `ROADMAP.md` if
  any pin was changed during the run.
