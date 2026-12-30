# Disaster Recovery Runbook

**Last Updated:** 2026-04-06
**Audience:** Operators responding to infrastructure failures

---

## Quick Reference

| # | Scenario | Recovery | RTO | RPO |
|---|----------|----------|-----|-----|
| 1 | [Single node down (other healthy)](#scenario-1-single-node-down) | Automatic | ~80s | 0 |
| 2 | [PostgreSQL failover](#scenario-2-postgresql-failover) | Automatic | ~80s | 0 |
| 3 | [Node replacement (new server)](#scenario-3-node-replacement) | Manual | ~30 min | 0 |
| 4 | [Both nodes down simultaneously](#scenario-4-both-nodes-down) | Manual | 1-2 hours | Up to 24h |
| 5 | [Both down, standby boots first](#scenario-5-standby-boots-first) | Auto (300s) | ~5 min | 0 |
| 6 | [PG container crash (not node)](#scenario-6-pg-container-crash) | Automatic | 10-20s | 0 |
| 7 | [WAL gap (standby fell behind)](#scenario-7-wal-gap) | Automatic | 60-300s | 0 |
| 8 | [Split-brain PostgreSQL](#scenario-8-split-brain) | Automatic | 30-45s | Diverged writes lost |
| 9 | [NetBird mesh broken](#scenario-9-netbird-mesh-broken) | Manual | 5-10 min | N/A |
| 10 | [Database-only restore](#scenario-10-database-only-restore) | Manual | 10-30 min | Up to 24h |
| 11 | [Backup repository issues](#scenario-11-backup-issues) | Manual | Varies | Previous backup |
| 12 | [Control machine lost](#scenario-12-control-machine-lost) | Manual | 1-4 hours | 0 (if servers up) |
| 13 | [OpenZiti controller down](#scenario-13-openziti-controller-down) | Automatic | ~90s | 0 (DB synced) |
| 14 | [Zitadel DB password exposed](#scenario-14-zitadel-db-password-exposed) | Manual (one deploy) | ~5 min | N/A |

---

## Prerequisites

Before any recovery, ensure you have:

1. SSH root access to surviving server(s) or provider console access
2. Ansible control machine with the repo checked out
3. Access to `ansible/group_vars/all.yml` and `ansible/inventory/hosts.yml`
4. Restic password (stored in `ansible/.generated_secrets/restic_password`)
5. Backup server credentials (SFTP or S3)

> **CRITICAL:** Back up `.generated_secrets/` offline. See [Offline Secrets Procedure](#offline-secrets-procedure).

---

## Scenario 1: Single Node Down

**Symptoms:** One server unreachable, DNS still resolving via the other.

**What happens automatically:**
1. repmgrd on the surviving standby detects primary failure (~60s)
2. `promote-check.sh` validates external connectivity (prevents false promotion)
3. Standby promotes to primary
4. `pg-role-watchdog` (within 10s) detects role change → updates pgproxy → restarts services → switches DNS

**Impact during recovery:**
- DNS: Other node continues serving (both are authoritative NS)
- PostgreSQL: Write unavailability for ~80s (detection + promotion + DNS switch)
- Services: Brief restart on the surviving node (PowerDNS, Zitadel, Gatus).
  NetBird management (`netbird-server` + `netbird-proxy`) is *fenced* — it runs only on the
  PG primary, so on promotion the watchdog starts it fresh on the surviving node (gotcha 149).
  On the standby, both containers being **stopped is expected** — do not start them manually.
- NetBird external peers: clients with the self-heal guard (`netbird-selfheal.timer`)
  reconnect automatically within ~6 min of a hard failover; unguarded clients recover via
  their own reconnect logic or a manual `netbird down && netbird up` (find
  stragglers in the NetBird dashboard's peer list; the `NetBird-Connected` Gatus
  endpoint covers only the servers' own clients)
- OpenZiti: Router on surviving node stays healthy. If controller was on the failed node,
  the watchdog on the surviving node promotes itself (~90s). Routers reconnect via
  `127.0.0.1` (host network). Edge API and ZAC console resume on the surviving node.

**When the failed node returns:**
The entrypoint automatically detects the role change, uses `pg_rewind` to rejoin as standby, and resumes streaming replication. No manual action needed.

```bash
# Verify automatic recovery
ssh root@<SURVIVING_IP> "docker exec postgresql repmgr cluster show"

# If auto-rejoin fails after node returns:
cd ansible
ansible-playbook -i inventory/hosts.yml deploy-postgresql.yml --limit <RECOVERED_NODE>
```

---

## Scenario 2: PostgreSQL Failover

**Symptoms:** repmgrd promoted standby to primary. Services may show brief errors.

**Verification:**
```bash
# Check roles on both nodes
ssh root@<NS1_IP> "docker exec postgresql repmgr cluster show"
ssh root@<NS2_IP> "docker exec postgresql repmgr cluster show"

# Check repmgr events
ssh root@<NEW_PRIMARY_IP> "docker exec postgresql repmgr cluster event --limit=10"

# Check watchdog handled DNS switch
ssh root@<NEW_PRIMARY_IP> "journalctl -u pg-role-watchdog --since '5 minutes ago' --no-pager"
```

**After old primary recovers:** Automatic — entrypoint uses `pg_rewind` or full re-clone.

```bash
# Force rejoin if automatic fails:
ssh root@<OLD_PRIMARY_IP> "cd /opt/postgresql && docker compose restart postgresql"
# Monitor: docker logs -f postgresql
```

---

## Scenario 3: Node Replacement (New Server)

**Symptoms:** Server is permanently dead. Provider has provisioned a new Debian 13 server.

**Timeline: ~30 minutes, zero downtime for users.**

### Step 1: Update inventory (2 min)

Edit `ansible/inventory/hosts.yml` — change the dead node's `ansible_host` to the new IP.
If the new server has a different IPv6, update `public_ipv6` too.

> WireGuard IP (`10.100.0.x`) and hostname stay the same.

### Step 2: Update DNS glue records (5 min)

At your domain registrar, update the NS glue record for the dead node to the new IP.
Propagation takes up to 48h but the surviving node serves DNS throughout.

### Step 3: Update WireGuard on surviving node (if IP changed)

```bash
# Only needed if the new server has a DIFFERENT public IP
ansible-playbook -i inventory/hosts.yml deploy-wireguard.yml --limit <SURVIVING_NODE>
```

This updates the surviving node's WireGuard config with the new server's endpoint IP.

### Step 4: Deploy to the new server (~15 min)

```bash
cd ansible
ansible-playbook -i inventory/hosts.yml site.yml --limit <NEW_NODE> \
  -e "ansible_ssh_private_key_file=$HOME/hosting-platform.key"
```

This runs the full stack: OS hardening → WireGuard → PostgreSQL (auto-clones from primary) → all services.

### Step 5: Re-enroll NetBird peer (5 min)

```bash
# Create a new setup key in the NetBird dashboard (vpn.<domain>)
ansible-playbook -i inventory/hosts.yml deploy-netbird-peers.yml --limit <NEW_NODE>
```

### Step 6: Verify

```bash
ansible-playbook -i inventory/hosts.yml test-suite.yml
```

**What you DON'T need to do:**
- No database restore (PG auto-clones from surviving primary)
- No DNS zone recreation (replicated via PG)
- No certificate transfer (Traefik re-issues via ACME)
- No WireGuard key regeneration (reuses existing keys from `.generated_secrets/`)
- No OpenZiti PKI restore (the survivor holds a full copy — see 3b)

### Scenario 3b: the dead node is the PRIMARY (PG primary / OpenZiti controller)

Everything above still applies, but the node you are rebuilding is the one the
cluster normally takes its state *from*. Two extra rules:

**1. Rebuild it as a standby. Do not tell Ansible it is still the primary.**
The pre-flight primary auto-detect respects `--limit`, so with `--limit ns1` it
only queries the (absent) ns1, finds no primary, and falls back to the
configured default — pointing the whole run at the dead node (pitfall 1c).
Pass the *surviving* node explicitly:

```bash
ansible-playbook -i inventory/hosts.yml site.yml --limit <NEW_NODE> \
  -e postgresql_primary_node=<SURVIVOR> \
  -e dns_failover_primary=<SURVIVOR>
```

PostgreSQL then clones from the survivor, and the new node comes up as a
streaming standby. repmgr's auto-failback returns the primary role afterwards.

**2. Do NOT override `openziti_primary_node`.** It is the *preferred* home and
must keep naming the node being rebuilt, so `ziti-watchdog` is templated into
primary/failback mode there. Where the controller is running *right now* is
detected at run time (`_openziti_active_controller`), which is what makes the
rebuild safe:

- PKI is synced **from the surviving controller** — the survivor holds a full
  copy of the CA, so nothing is restored from backup.
- The PKI bootstrap is skipped, so no new root CA is minted.
- Only the router starts on the new node; the live controller on the survivor
  is not duplicated (no split-brain).
- Once the new node is healthy, `ziti-watchdog` fails the controller back on its
  own (after the settling period, and the 2h fresh-install grace).

> Before 2026-07-23 `openziti_primary_node` defaulted to `dns_failover_primary`,
> so the override in rule 1 silently flipped it — which templated *both* nodes'
> watchdogs into standby mode and installed the standby DB-sync timer onto the
> real primary. If you are running an older checkout, this is the trap.

**If the role refuses to bootstrap the PKI**, it means the new node has no local
CA and the survivor could not be proven to have one either:

```
Local OpenZiti PKI is absent on <NODE> and this run would bootstrap a
BRAND-NEW root CA, invalidating every enrolled router and identity.
```

Do not force past it. Either bring the survivor's controller up so the PKI can
be synced, or restore the PKI from backup onto the new node and re-run:

```bash
ssh root@<NEW_NODE> "/etc/restic/restore.sh files --include /opt/openziti --target /root/ziti-restore"
ssh root@<NEW_NODE> "cp -a /root/ziti-restore/opt/openziti/pki /opt/openziti/"
```

`-e openziti_force_bootstrap=true` exists only for a genuine greenfield build
where no PKI survives anywhere. It invalidates every enrolled identity.

### Known pitfalls (surfaced by 2026-04-23 and 2026-04-24 node-replacement drills)

1. **SSH host key on the surviving node.** ~~After re-imaging, the peer gets a new SSH host key.~~ Now handled automatically: the `postgresql_repmgr` role refreshes `/root/.ssh/known_hosts` on **every** `dns_server` via `delegate_to` + `run_once`, regardless of `--limit` scope. Previously the refresh only ran on the `--limit` host, leaving the other node with a stale peer key and breaking `openziti PKI rsync`.

1b. **Include BOTH SSH keys when re-imaging** (Ansible `delegate_to` + `--limit` gotcha). If you pass `-e ansible_ssh_private_key_file=~/hosting-platform.key` on the CLI, that override is global and applies to `delegate_to: peer` tasks too — the peer rejects because the bootstrap key isn't in its authorized_keys. Fix: in your cloud-init / provider console, install BOTH pubkeys on the fresh node:
   ```bash
   cat ~/hosting-platform.key.pub                                           # bootstrap key (same on both nodes)
   cat ansible/.generated_secrets/ssh/<NEW_NODE>.pub                        # per-server key
   ```
   Both go into `/root/.ssh/authorized_keys`. Then run `site.yml --limit <NEW_NODE>` **without** `-e ansible_ssh_private_key_file=...`. Ansible uses each host's configured per-server key (set in `group_vars/all.yml`), and `delegate_to: peer` works because the peer accepts its own per-server key.

1c. **Pass the actual primary explicitly under `--limit`** (primary auto-detect gotcha). The pre-flight `Auto-detect PostgreSQL primary` task respects `--limit`, so with `--limit NEW_NODE` it queries only the standby, sees no primary, and keeps the default `postgresql_primary_node: ns1`. Downstream tasks (e.g. NetBird DNS domain UPDATE) then try to write against local PG which is read-only → task fails. Always pass both overrides explicitly when using `--limit` during node replacement:
   ```bash
   ansible-playbook site.yml --limit <NEW_NODE> \
     -e postgresql_primary_node=<SURVIVING_NODE> \
     -e dns_failover_primary=<SURVIVING_NODE>
   ```

1e. **Portainer 2.39+ admin init requires a setup token** (X-Setup-Token from the
   container logs) — the role reads it automatically now. Portainer also locks the
   init endpoint ~5 min after first start; if the image pull ate the window (init
   fails / admin-check returns 303), `docker restart portainer` and re-run
   `deploy-portainer.yml --limit <NEW_NODE>` promptly.

1f. **NetBird auto-enroll can race the unenrolled daemon's login-retry loop**
   (server rejects a valid key as "invalid setup-key"). The role now quiesces with
   `netbird down` before enrolling. Also: **delete the dead node's stale peer in
   the NetBird dashboard BEFORE enrolling** — otherwise the new peer gets a
   suffixed name (e.g. `ns2-121-186`) from the collision, and remember one-off
   setup keys are consumed by a failed-but-accepted attempt's retry semantics —
   have a spare.

1d. **Manually refresh surviving node's known_hosts for NEW_NODE's new SSH host key.** The `postgresql_repmgr` role's `Refresh peer SSH host key` task runs on the `--limit` host only — the surviving node isn't in scope and keeps the pre-re-image entry. Fix before `site.yml`:
   ```bash
   ansible <SURVIVING_NODE> -m shell -a \
     'ssh-keygen -R <NEW_NODE_WG_IP> -f /root/.ssh/known_hosts 2>/dev/null || true; \
      ssh-keyscan -t ed25519 <NEW_NODE_WG_IP> >> /root/.ssh/known_hosts'
   ```
   Otherwise `openziti PKI rsync` (delegated to surviving node) fails with "REMOTE HOST IDENTIFICATION HAS CHANGED" or "No ED25519 host key is known".

2. **Zitadel DB password may not be in `.generated_secrets/`.** The role fails fast when `.generated_secrets/zitadel_db_password` is missing. Either recover the value from the surviving node:
   ```bash
   # On surviving node (ns1):
   grep '^      Password:' /opt/zitadel/config.yaml | head -1 | sed 's/^ *Password: *//;s/"//g'
   # Then on controller:
   printf '%s' '<THE_PASSWORD>' > ansible/.generated_secrets/zitadel_db_password
   chmod 600 ansible/.generated_secrets/zitadel_db_password
   ```
   or put a new value there ([Scenario 14](#scenario-14-zitadel-db-password-exposed)): the zitadel role sets the PG role's password from the file on every deploy. The masterkey has no such way out — it must be recovered.

3. **NetBird peer enrollment is manual.** `deploy-netbird-peers.yml` installs the client but does not auto-enroll. Create a setup key in the dashboard, then on the new node:
   ```bash
   netbird up --setup-key <KEY> --management-url https://vpn.<domain> --hostname <HOSTNAME>
   ```

4. **`--start-at-task` resume is dangerous.** If `site.yml` fails mid-run, resume with a full re-run of `site.yml --limit NEW_NODE` instead of `--start-at-task=...`. Skipping earlier systemd unit installs leaves the node half-provisioned (OpenZiti standby timers were missed in the drill using `--start-at-task`).

5. **Uptime Kuma's data exists only on its own node and in that node's backups** (`uptime_kuma_node`, default the first DNS server; gotcha 164). On that node `site.yml` starts an EMPTY instance, whose public page lets whoever opens it first create the admin (the role prints a warning). Restore the data right after `site.yml` and before the next nightly backup, which would make the empty instance `latest`:
   ```bash
   ssh root@<NEW_NODE> "/etc/restic/restore.sh files --include /opt/uptime-kuma/data --target /root/kuma-restore"
   ssh root@<NEW_NODE> "cd /opt/uptime-kuma && docker compose stop && mv data data.empty \
     && cp -a /root/kuma-restore/opt/uptime-kuma/data data && docker compose up -d"
   ```
   Then log in with the existing admin; `test-suite.yml --tags uptime-kuma` checks that it exists.

---

## Scenario 4: Both Nodes Down

**Symptoms:** Both servers unreachable. Total outage.

### If servers can be rebooted (not lost)

Boot either node. If the **old primary** boots first, it starts normally. If the **standby** boots first, see [Scenario 5](#scenario-5-standby-boots-first).

### If both servers are permanently lost

1. Provision two new Debian 13 servers (different locations)
2. Update `inventory/hosts.yml` with new IPs
3. If IPs changed, update NS glue records at your registrar
4. Follow [docs/BOOTSTRAP.md](BOOTSTRAP.md) for fresh deployment
5. Restore database from backup:

```bash
# On the new primary, after PostgreSQL is running:
/etc/restic/restore.sh database --load
```

6. Re-create NetBird setup key (old ones are invalidated)
7. Verify: `ansible-playbook -i inventory/hosts.yml test-suite.yml`

**RPO:** Up to 24 hours (daily backup). Streaming replication data between the last backup and the failure is lost.

---

## Scenario 5: Standby Boots First (Primary Gone)

**Symptoms:** After a dual outage, the standby boots but the primary never comes back.

**What happens automatically:**
1. Entrypoint detects it was a standby, tries to reach the primary
2. Waits up to 300s (5 minutes) for the primary to appear
3. After timeout: **self-promotes** to primary
4. Watchdog switches DNS to this node

**No manual action needed.** Monitor via:
```bash
ssh root@<BOOTED_NODE> "docker logs -f postgresql 2>&1 | grep -E 'SELF-PROMOTING|RESOLVED|ready to accept'"
```

---

## Scenario 6: PG Container Crash (Not Full Node)

**Symptoms:** PostgreSQL container restarted but node is healthy.

**What happens automatically:**
1. Docker restarts the container (`unless-stopped` policy)
2. Entrypoint re-runs: detects role from peer, starts correctly
3. If restart completes within 60s, no failover (repmgrd reconnect window)
4. If restart takes >60s, standby promotes (same as Scenario 1)

Typically recovers in 10-20s with no failover.

---

## Scenario 7: WAL Gap (Standby Fell Behind)

**Symptoms:** Standby was offline too long, primary's `max_slot_wal_keep_size` removed WAL segments.

**What happens automatically:**
1. On standby restart, PG tries to stream missing WAL → fails
2. **During startup:** If PG gets stuck in replay for >90s, entrypoint detects the "has already been removed" error and auto-re-clones from primary
3. **After startup:** If WAL receiver drops after PG is running, the entrypoint's WAL health check detects the gap and auto-re-clones

```bash
# Monitor re-clone progress:
ssh root@<STANDBY> "docker logs -f postgresql 2>&1 | grep -E 'Re-clone|standby clone|streaming'"
```

**Manual fix if auto-recovery fails:**
```bash
ssh root@<STANDBY> "cd /opt/postgresql && docker compose stop postgresql && \
  docker volume rm postgresql_postgresql_data && docker compose up -d postgresql"
```

---

## Scenario 8: Split-Brain PostgreSQL

**Symptoms:** Both nodes think they are primary.

**What happens automatically:**
The `split_brain_watchdog` (runs every 15s on primary) detects dual-primary via peer query. Resolution:
- Higher timeline wins (was promoted more recently)
- Same timeline: `REPMGR_INITIAL_ROLE` is the deterministic tiebreaker
- Loser self-demotes: writes `.demoted` marker → container restarts as standby → `pg_rewind`

```bash
# Check if already auto-resolved:
ssh root@<NODE> "docker logs postgresql 2>&1 | grep -E 'SPLIT-BRAIN|SELF-DEMOTING'"

# Manual resolution if watchdog hasn't acted:
# 1. Identify which node has fewer/older writes
ssh root@<NS1> "docker exec postgresql psql -U postgres -tc 'SELECT timeline_id FROM pg_control_checkpoint()'"
ssh root@<NS2> "docker exec postgresql psql -U postgres -tc 'SELECT timeline_id FROM pg_control_checkpoint()'"

# 2. Demote the lower-timeline node
ssh root@<DEMOTE_NODE> "cd /opt/postgresql && docker compose restart postgresql"
```

> **Data impact:** Writes to the demoted node since divergence are lost (`pg_rewind` rolls them back). The window is typically <60s.

**The loser self-demoted but is still down** (`SELF-DEMOTING` in its log, container
`Up (unhealthy)`, `pg_ctl status` = no server running): before the gotcha-169 fix the
container never restarted after self-demotion. The `.demoted` marker is still in `$PGDATA`,
so a restart takes the standby path with `pg_rewind`:

```bash
# Optional: keep the loser's diverged writes for later inspection (server is stopped)
ssh root@<DEMOTED_NODE> "tar -C /var/lib/docker/volumes/postgresql_postgresql_data/_data -czf /root/pg-split-brain.tar.gz ."
ssh root@<DEMOTED_NODE> "docker compose -f /opt/postgresql/docker-compose.yml restart postgresql"
# Expect: "Found demotion marker" → "pg_rewind succeeded" → "WAL streaming confirmed"
```

Then check the services the fences move with the primary (NetBird, ntfy): on the
primary they must be running, on the standby `netbird-fence` must be running. A
container a fence needs that is missing is recreated by the watchdog (gotcha 167).

---

## Scenario 9: NetBird Mesh Broken

**Symptoms:** Servers can't reach each other via NetBird IPs (`100.x.x.x`). Public IPs still work.

> **No impact on core infrastructure.** WireGuard (`wg0`) is independent of NetBird (`wt0`). PostgreSQL replication, PowerDNS API, and all inter-node communication use WireGuard.

```bash
# 1. Check status
ssh root@<NODE> "netbird status"

# 2. Reconnect
ssh root@<NODE> "netbird down && netbird up"

# 3. Re-enroll if needed
ansible-playbook -i inventory/hosts.yml deploy-netbird-peers.yml --limit <NODE>
```

> **Fencing (gotcha 149):** `netbird-server`/`netbird-proxy` stopped on the PG **standby**
> is intentional, not a fault — the watchdog reverts manual starts within ~30s. Check
> `docker exec postgresql psql -U postgres -tAc "SELECT pg_is_in_recovery();"` before
> concluding the management stack is broken. It must be running on the **primary** only.

> **Stranded external peers** (customer machines stuck after failover): peers with the
> self-heal guard recover automatically. For machines without it, install the guard once
> while the mesh is healthy so this never needs manual action again — per platform
> (all in `scripts/` at https://github.com/insulahq/backbone):
> Linux `sudo ./netbird-selfheal-install.sh` · Windows (elevated)
> `powershell -ExecutionPolicy Bypass -File netbird-selfheal-install.ps1` ·
> Docker clients `netbird-selfheal-docker.sh` via cron, or the
> healthcheck+autoheal pattern in `netbird-selfheal-compose.example.yml`.

---

## Scenario 10: Database-Only Restore

**Symptoms:** Data corruption, accidental deletion, or need to rollback.

PostgreSQL is backed up via `pg_dumpall` piped to restic stdin, tagged `pgdump`.

```bash
# List available database snapshots
ssh root@<NODE> "/etc/restic/restore.sh list"

# Extract and load on the primary node
ssh root@<PRIMARY> "/etc/restic/restore.sh database --load"

# Or extract only (review before loading)
ssh root@<NODE> "/etc/restic/restore.sh database"
# Then manually: docker exec -i postgresql psql -U postgres < /root/pg-restore-*/pg_dumpall.sql

# Ansible playbook (remote)
ansible-playbook -i inventory/hosts.yml restore.yml --limit <PRIMARY> --tags database
```

> **WARNING:** `pg_dumpall --load` overwrites ALL databases. The standby will automatically re-sync via streaming replication after the primary is updated.

---

## Scenario 11: Backup Issues

### Backup failures
```bash
# Check logs
ssh root@<NODE> "journalctl -u restic-backup.service --since '24 hours ago'"

# Run manually
ssh root@<NODE> "/etc/restic/backup.sh"

# Check repo integrity
ssh root@<NODE> "/etc/restic/restore.sh list"
```

### Restic password lost
The password is stored in:
- `ansible/.generated_secrets/restic_password` (control machine)
- `/etc/restic/password` (on each server)

If ALL copies are lost, existing backups are **permanently inaccessible**. You must wipe the repo and start fresh:
```bash
# Nuclear option — destroys all existing backups
ssh root@<NODE> "rm -rf /var/cache/restic/*"
ssh root@<NODE> "systemctl start restic-backup.service"  # Re-initializes
```

---

## Scenario 12: Control Machine Lost

**Symptoms:** The Ansible control machine is dead. Servers are still running.

**Immediate impact:** None — servers run independently.

**To regain management access:**

1. Set up a new control machine with Ansible + this repo
2. Recover `.generated_secrets/` from your offline backup (see [Offline Secrets Procedure](#offline-secrets-procedure))
3. If no offline backup exists, recover from a running server:

```bash
# The restic password is on every server
ssh root@<ANY_NODE> "cat /etc/restic/password"

# Service configs (containing all passwords) are under /opt
ssh root@<ANY_NODE> "cat /opt/zitadel/config.yaml"     # Zitadel passwords
ssh root@<ANY_NODE> "cat /opt/powerdns/pdns.conf"       # PowerDNS API key
ssh root@<ANY_NODE> "cat /opt/netbird/config.yaml"      # NetBird secrets
ssh root@<ANY_NODE> "cat /etc/wireguard/wg0.conf"       # WireGuard keys

# Reconstruct group_vars/all.yml from these values + the example file
```

4. Recreate `inventory/hosts.yml` from the example + known server IPs
5. Test access: `ansible all -i inventory/hosts.yml -m ping`

---

## Verification Checklist

After any recovery, run the automated test suite:

```bash
# Full validation (87 tests)
ansible-playbook -i inventory/hosts.yml test-suite.yml

# Failover-specific (21 tests including pre/post-flight)
ansible-playbook -i inventory/hosts.yml test-suite.yml --tags failover
```

Or verify manually:
```bash
# PostgreSQL cluster
ssh root@<PRIMARY> "docker exec postgresql repmgr cluster show"

# DNS (from any external resolver)
dig @<NS1_IP> <DOMAIN> SOA +short
dig @<NS2_IP> <DOMAIN> SOA +short

# WireGuard tunnel
ssh root@<NS1> "ping -c 3 10.100.0.2"

# TLS certificates
curl -I https://vpn.<DOMAIN>

# Backup timer
ssh root@<NODE> "systemctl status restic-backup.timer"
```

---

## Scenario 13: OpenZiti Controller Down

**Symptoms:** ZAC console unreachable, tunneler clients can't authenticate, Gatus reports "OpenZiti Edge API" down.

**What happens automatically:**
1. The `ziti-watchdog` on the standby node detects the controller is unreachable (3 cycles x 30s = ~90s)
2. Watchdog promotes itself: starts controller + console from synced DB copy
3. Clears router endpoints cache and restarts local router
4. Router reconnects to local controller via `127.0.0.1:8440`

**Verify promotion:**
```bash
# On surviving node
docker ps --filter name=ziti-controller  # Should be running
docker logs ziti-controller --tail 5     # Should show startup
journalctl -u ziti-watchdog.service -n 20  # Should show "FAILOVER COMPLETE"
```

**If watchdog did NOT promote (e.g., both nodes were down):**
```bash
# On the preferred primary, manually start
cd /opt/openziti
docker compose up -d --force-recreate ziti-controller ziti-console
rm -f /opt/openziti/router/endpoints.yml
docker compose restart ziti-router
```

**After the failed node returns:**
The watchdog on the preferred primary will detect the controller running on the peer. After a 10-minute settling period, it performs automatic failback: stops peer controller, syncs latest DB, starts locally.

**OpenZiti PKI:**
If the PKI directory (`/opt/openziti/pki/`) is lost on both nodes, a full re-bootstrap is required:
```bash
ansible-playbook -i inventory/hosts.yml deploy-openziti.yml
```
This regenerates all certificates and re-enrolls routers. Existing enrolled tunneler identities will need re-enrollment.

---

## Scenario 14: Zitadel DB Password Exposed

**Symptoms:** the `zitadel` PostgreSQL role's password showed up somewhere it should not (a log, a transcript, a screen share), or it is due for rotation.

The file `ansible/.generated_secrets/zitadel_db_password` is authoritative. On every run the zitadel role logs in as `zitadel` with the file's value and, if PostgreSQL answers "password authentication failed", sets the role's password from the file (`roles/zitadel/tasks/db_password.yml`). It connects the way Zitadel does — local node, then the peer, read-write only — so it always reaches the primary.

1. Replace the file's content with a new value, generated the way `setup.sh` does (32 alphanumeric characters; see its `zitadel_db_password` block). Keep the file mode `0600`.
2. Deploy, primary first (the playbook's default order):
   ```bash
   cd ansible
   ansible-playbook -i inventory/hosts.yml deploy-zitadel.yml
   ```
   The first play changes the role's password and recreates Zitadel with the new config. In between (~20-30 s) the primary's Zitadel keeps its open DB connections but cannot open new ones; the standby's Zitadel cannot open new ones until the second play recreates it, which clients do not see.
3. Verify:
   ```bash
   ansible-playbook -i inventory/hosts.yml test-suite.yml --tags zitadel,postgresql
   ```
   The `postgresql` tests include a check that no PG log line carries a `PASSWORD '...'` clause.

Do not scrub a leaked line out of a running container's log file — Docker tracks the file's size in memory, and editing it in place breaks `docker logs --tail` and `-f` for that container (gotcha 163). Rotate instead; the old lines go when the container is next recreated or its log rotates.

---

## Offline Secrets Procedure

**CRITICAL:** `ansible/.generated_secrets/` lives ONLY on the Ansible control machine. It contains secrets that CANNOT be regenerated:

| Secret | Why it's critical |
|--------|------------------|
| `restic_password` | Without it, all backups are permanently inaccessible |
| `zitadel_masterkey` | Immutable after first Zitadel init — cannot be changed |
| `ssh/{ns1,ns2}` | Per-server SSH keypairs for Ansible access |
| `wireguard/{ns1,ns2}.key` | WireGuard tunnel private keys |
| All other passwords | Database credentials, API keys, etc. |

### Back up after every `setup.sh` run:

```bash
# Encrypted archive to USB or safe location
cd ansible
tar czf - .generated_secrets/ group_vars/all.yml inventory/hosts.yml | \
  gpg --symmetric --cipher-algo AES256 \
  -o hosting-platform-secrets-$(date +%Y%m%d).gpg

# Store the GPG passphrase separately (password manager, physical safe)
```

### Recovery without offline backup:

If the control machine is lost but at least one server is running, see [Scenario 12](#scenario-12-control-machine-lost) — all secrets can be reconstructed from the running server's config files.

---

## Emergency Contacts

| Resource | Access |
|----------|--------|
| Cloud provider console | `<PROVIDER_CONSOLE_URL>` |
| Backup server panel | `<PROVIDER_PANEL_URL>` |
| Restic password | `ansible/.generated_secrets/restic_password` |
| All generated secrets | `ansible/.generated_secrets/` |
| Offline backup | `<LOCATION_OF_GPG_ARCHIVE>` |
