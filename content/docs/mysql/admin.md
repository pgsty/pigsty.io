---
title: Administration
weight: 5013
description: MySQL status checks, shortcuts, client access, configuration changes, automatic recovery, member replacement, physical restore, and outage recovery.
icon: fa-solid fa-wrench
module: [MYSQL]
categories: [Reference]
---

This page covers daily MYSQL operations. **Declare state in the inventory and converge it with playbooks.** Rerunning `./mysql.yml -l <cluster>` recovers an offline member, a complete outage with all three hosts reachable, or a dead member replaced at the same IP. Physical backup copy-back and incomplete outages with fewer than three reachable hosts require the manual procedures below.

--------

## Quick Reference

| Operation | Command |
|:---|:---|
| Deploy / converge / recover a cluster | `./mysql.yml -l <cluster>` |
| Preflight without changes | `./mysql.yml -l <cluster> --check` |
| Local root client shortcut | `my` (equivalent to `sudo mysql --defaults-extra-file=/etc/mysql/pigsty/root.cnf`) |
| AdminAPI cluster status (HA) | `mysh` (prints `dba.getCluster().status()` by default) |
| Inspect MGR topology | `my -e "SELECT MEMBER_HOST,MEMBER_STATE,MEMBER_ROLE FROM performance_schema.replication_group_members;"` |
| Trigger a backup | `sudo systemctl start mysql-backup` (only the writable primary executes it in HA) |
| Remove and destroy one member | `./mysql-rm.yml -l <IP> -e mysql_safeguard=false` (automatically switches primary first if needed) |
| Stop a cluster while retaining data | `./mysql-rm.yml -l <cluster> -e mysql_safeguard=false -e mysql_rm_data=false` |
| Destroy the entire cluster | `./mysql-rm.yml -l <cluster> -e mysql_safeguard=false` (always retains the backup directory) |
{.full-width}

--------

## Status Checks and Shortcuts

Installation deploys `/etc/profile.d/mysql.sh`, which provides `my` for all topologies and `mysh` on HA nodes. Credentials are stored under `/etc/mysql/pigsty/` and readable only by root. Examples use EL; on Debian/Ubuntu the MySQL service unit is `mysql`, not `mysqld`.

On any member, confirm services and topology:

```bash
systemctl status mysqld mysqlrouter mysqld_exporter mysql-backup.timer

my -e "
  SELECT MEMBER_HOST, MEMBER_STATE, MEMBER_ROLE, MEMBER_VERSION
  FROM performance_schema.replication_group_members ORDER BY MEMBER_HOST;"
```

A healthy three-node cluster shows three `ONLINE` rows and exactly one `PRIMARY`. Use `mysh` for the AdminAPI view, or call `mysqlsh --no-defaults` manually:

```bash
mysh

# Equivalent manual command: always pass --no-defaults when invoking mysqlsh directly
sudo mysqlsh --no-defaults --js -e '
shell.options.useWizards=false;
var pw = os.loadTextFile("/etc/mysql/pigsty/cluster-password").replace(/[\r\n]+$/, "");
shell.connect({user:"dbuser_cluster", password:pw, host:"127.0.0.1", port:3306,
  "ssl-mode":"VERIFY_CA", "ssl-ca":"/etc/pki/ca.crt"});
print(dba.getCluster().status());'
```

Use [MySQL Overview](https://demo.pigsty.io/ui/d/mysql-overview) or `mysql:cls:health` for fleet status: 2 healthy, 1 degraded, 0 critical.


--------

## Client Access

Connect to an HA cluster through any member's Router or the node Layer 2 VIP. Router follows primary changes automatically:

```bash
# Read/write endpoint: any member IP or NODE VIP routes to the current primary
mysql -h <member-or-VIP> -P 6446 -u app -pDBUser.App --ssl-mode=VERIFY_CA --ssl-ca=/etc/pki/ca.crt app

# Read-only endpoint (round-robin over secondaries)
mysql -h <member-or-VIP> -P 6447 -u app -pDBUser.App --ssl-mode=VERIFY_CA --ssl-ca=/etc/pki/ca.crt app
```

Guidance:

- The server requires TLS and rejects plaintext. Client `PREFERRED` negotiates encryption automatically. Prefer explicit `VERIFY_CA` with the Pigsty CA; JDBC uses `sslMode=VERIFY_CA`.
- **Layer 2 VIP or multi-address DSN**: if the group's [`NODE`](/docs/node) module enables a VIP (`vip_enabled: true`, `vip_address`, `vip_vrid`), it floats among surviving nodes and is automatically added to TLS leaf certificate SANs. Clients can use `<vip>:6446` (RW) and `<vip>:6447` (RO). Without a VIP, configure a **multi-address DSN**, such as JDBC `jdbc:mysql://10.10.10.11:6446,10.10.10.12:6446,10.10.10.13:6446/app`;
- Standalone instances have no Router. Connect directly to `3306`.
- A partitioned or quorum-lost member makes its Router reject read/write and read-only connections. This prevents stale Router reads.

Measured write interruptions are approximately 3–4 seconds for graceful primary shutdown and 20 seconds for `kill -9` with default eviction. Secondary rolling restarts do not interrupt clients.


--------

## Manage Databases and Users

Edit `mysql_databases` / `mysql_users` in the inventory, then converge:

```bash
./mysql.yml -l my-test                      # full convergence; all members must be reachable
./mysql.yml -l my-test -t mysql_provision   # run the full provisioning phase (mysql_db, mysql_user, and mysql_platform_user are aliases of the same full phase)
```

HA object changes run only on the current primary and propagate through replication. During a single-node failure, `-t mysql_provision` / `-t mysql_db` / `-t mysql_user` can target surviving members with `-l`, provided the current `PRIMARY` is included. Declarations are additive: they do not drop databases/users or revoke grants. Perform those operations manually and update the inventory afterward.

--------

## Change Cluster Parameters

All tuning goes through [`mysql_parameters`](/docs/mysql/param#mysql_parameters):

```yaml
mysql_parameters:
  max_connections: 500
  long_query_time: 2
```

```bash
./mysql.yml -l my-test --check    # preview the pending change
./mysql.yml -l my-test            # apply with an orchestrated rolling restart
```

Rolling-restart semantics (verified by testing):

1. Validate rendered settings with `mysqld --validate-config`. Invalid options stop execution without changing the service.
2. Check health. **Fewer than three ONLINE members blocks rolling restarts.** Repair before changing configuration.
3. Restart secondaries one at a time, waiting for `ONLINE` after each. Restart the primary last.
4. Primary restart causes one automatic failover and a write pause of a few seconds. Schedule a change window if needed.

Standalone instances restart in place.


--------

## Switchover

Perform a planned switchover from any HA member with `mysh`:

```bash
mysh 'dba.getCluster().setPrimaryInstance("10.10.10.12:3306")'
```

Router follows the switch automatically. Rerun `./mysql.yml -l <cluster>` afterward to confirm convergence. Runtime primary placement is not declared state, so the playbook will not switch back to member 1.

--------

## Member Failures and Self-Healing

**Routine failover needs no manual intervention**: MGR elects a new primary within roughly 20 seconds after a primary crash, and Router reroutes traffic. systemd restarts the failed member, which rejoins automatically. For persistent failures:

| Symptom | Action |
|:---|:---|
| A member remains `OFFLINE` while its process runs but GR is stopped | Rerun `./mysql.yml -l <cluster>` for an incremental rejoin |
| A member repeatedly fails to join, logging `peers not configured` | Same: the converge pins `group_replication_group_seeds` back to the declared list |
| A member does not return after a network partition | Wait about 1 minute for reconnection, then rerun `./mysql.yml -l <cluster>` if needed |
| All three members are `OFFLINE` but hosts are reachable | Rerun `./mysql.yml -l <cluster>`; the highest-GTID member runs `rebootClusterFromCompleteOutage` automatically |
| All members are `OFFLINE` and some hosts are lost | Follow [Complete Outage Recovery](#recover-from-a-complete-outage) to restore quorum manually |
| A damaged host is replaced | Prepare a fresh machine at the same IP, run `./node.yml`, then `./mysql.yml -l <cluster>`; see [Replace a Failed Member](#replace-a-failed-member) |
{.full-width}

Matching alerts: `MySQLClusterDegraded` (WARN), `MySQLClusterDown` (CRIT), `MySQLDown` (CRIT).

--------

## Replace a Failed Member

**Permanent loss.** Isolate the old host and confirm that the other two members are healthy in the same group. Use a fresh host at the same IP, keep its original `mysql_seq` and start with an empty datadir and clean Router state. Skip `mysql-rm.yml` for a lost host. Run these commands on the control node.

```bash
./node.yml -l 10.10.10.13
./mysql.yml -l my-test --check
./mysql.yml -l my-test
```

The coordinator uses AdminAPI to recognize the fresh instance, remove the stale registration and clone data. Verify three `ONLINE` members, one PRIMARY, both Router ports, monitoring and backups. Clone time depends on data volume and bandwidth.

**Planned rebuild of an online member.** Confirm the target is `ONLINE`, the survivors are healthy and backups are recoverable. Select only the member to rebuild. A PRIMARY hands over before leaving. The second command removes that member’s data and managed configuration. The third clones it back from the cluster.

```bash
./mysql-rm.yml -l 10.10.10.13 --check -e mysql_safeguard=false
./mysql-rm.yml -l 10.10.10.13 -e mysql_safeguard=false
./mysql.yml -l my-test
```

Keep all three entries in the inventory. The module supports standalone and three-member deployments. A two-member inventory will fail validation.


--------

## Stop with Data Retained or Destroy a Cluster

Choose one operation per cluster. The default `mysql_safeguard=true` blocks removal. Verify inventory, recoverable backups and scope. Append `--check` to the selected command for a preview.

| Goal | Command | Local impact |
|:---|:---|:---|
| Stop the cluster | `./mysql-rm.yml -l my-test -e mysql_safeguard=false -e mysql_rm_data=false` | Unregister monitoring and stop services, retaining data and configuration |
| Destroy the cluster | `./mysql-rm.yml -l my-test -e mysql_safeguard=false` | Stop services and remove data, managed configuration and runtime state |
| Destroy and uninstall | Add `-e mysql_rm_pkg=true` to the preceding command | Also uninstall MySQL stack packages |
{.full-width .wide .expand}

After a stop with data retained, restore the cluster with `./mysql.yml -l my-test`. Detaching one HA member requires `mysql_rm_data=true`. The playbook always preserves `mysql_backup_dir`. It no longer uses `mysql_rm_confirm` or a retirement lock file.


--------

## Manage Backups

```bash
systemctl list-timers mysql-backup.timer          # next scheduled run
sudo systemctl start mysql-backup                 # trigger manually; only the writable HA primary runs it, replicas skip
journalctl -u mysql-backup --since today          # backup logs
```

Backup directory layout on the **current primary's** local disk, retaining the latest `mysql_backup_retention: 3` copies by default:

```text
/data/backups/mysql/<cluster>/
├── 20260729T053900Z/          # one prepared full backup (directly restorable)
│   ├── backup.ok              # commit marker: present only for fully successful backups
│   ├── backup.log             # XtraBackup output
│   └── ...                    # InnoDB data files
├── ...                        # retain the latest N backups according to mysql_backup_retention (default 3)
└── latest -> 20260729T053900Z # atomic pointer to the newest backup
```

Check backup freshness on **all HA members** because backups follow the primary:

```bash
ansible my-test -b -a 'ls -l /data/backups/mysql/my-test/latest'
```

A member that has never been primary may have no local `latest`. Check the backup ID and `source_uuid` in `backup.ok` and `full-prepared` in `xtrabackup_checkpoints`. Standalone uses `@@server_uuid` and HA uses `@@global.group_replication_group_name`. Retention applies per host and source. Review older backups without markers or with different UUIDs separately.

A successful backup updates `/var/lib/node_exporter/textfile/mysql.prom`. A first failure records a zero timestamp and later failures preserve the last success. Check `/var/lib/pigsty/mysql-backup/<UTC timestamp>.log` for backup or prepare failures. `mysql:cls:backup_time` takes the latest success across members. [`MySQLBackupStale`](/docs/mysql/monitor) fires when it is over 30 hours old for 5 minutes. Also check scrape targets and timers, since absent metrics cannot trigger this expression.


--------

## Restore from Physical Backup

> [!WARNING] Copy-back returns a standalone instance to the selected full backup
> This example restores `my-meta-1` on the same host while its source is still queryable and the managed configuration, credentials and original ownership marker are intact. Stop application writes and check the recovery point, credentials, free space and rollback window. Preserve the original datadir and a backup copy. For HA, first consider [member replacement](#replace-a-failed-member) or [complete outage recovery](#recover-from-a-complete-outage). Never overwrite three members with the same standalone datadir.

Run the following Bash script on the **database host**. Adjust `svc` (`mysql` on Debian / Ubuntu), datadir and backup path for the host. The example requires an ordinary datadir. Use a separate recovery plan for a mount point, symlink or missing ownership marker.

```bash
(
  set -euo pipefail
  svc=mysqld
  data=/data/mysql
  base=/data/backups/mysql/my-meta
  old="$data.pre-restore-$(date -u +%Y%m%dT%H%M%SZ)"
  client=(sudo mysql --defaults-extra-file=/etc/mysql/pigsty/root.cnf
          --protocol=socket --socket=/var/run/mysqld/mysqld.sock)
  test "$(sudo realpath -e "$data")" = "$data"
  if mountpoint -q "$data"; then exit 1; fi
  sudo test ! -e "$old"
  sudo test ! -L "$old"
  sudo test -s "$data/.pigsty-mysql-initialized"
  bk=$(sudo realpath -e "$base/latest")
  test "$(dirname "$bk")" = "$base"
  uuid=$("${client[@]}" -NBe 'SELECT @@server_uuid')
  sudo grep -Fxq "source_uuid $uuid" "$bk/backup.ok"
  sudo grep -Fxq "committed full backup $(basename "$bk")" "$bk/backup.ok"
  sudo grep -Eq '^backup_type[[:space:]]*=[[:space:]]*full-prepared$' "$bk/xtrabackup_checkpoints"

  sudo systemctl stop mysql-backup.timer
  test "$(systemctl is-active mysql-backup.service || true)" = inactive
  sudo systemctl stop "$svc"
  test "$(systemctl is-active "$svc" || true)" = inactive
  sudo mv -T "$data" "$old"
  sudo install -d -m 0750 -o mysql -g mysql "$data"
  sudo xtrabackup --no-defaults --copy-back --target-dir="$bk" --datadir="$data"
  sudo rm -f "$data/backup.ok" "$data/backup.log"
  sudo install -d -m 0750 -o mysql -g mysql "$data/binlog" "$data/tmp"
  sudo install -m 0600 -o mysql -g mysql "$old/.pigsty-mysql-initialized" "$data/.pigsty-mysql-initialized"
  sudo chown -R mysql:mysql "$data"
  if command -v restorecon >/dev/null; then sudo restorecon -RF "$data"; fi
  sudo systemctl start "$svc"
  "${client[@]}" -e 'SELECT @@server_uuid, @@gtid_executed; SHOW DATABASES;'
)
```

If a check or startup fails, stop and retain both directories for diagnosis. Never fabricate `.pigsty-mysql-initialized` to adopt unknown data. Verify application tables, key records and GTIDs. After successful validation, run the full playbook on the **control node** to restore the backup timer and check backups.

```bash
./mysql.yml -l my-meta
```

Copy-back can generate a new standalone `server_uuid`. When the UUID changes and backups are enabled, `--initial` creates a new baseline. Check the source and timestamp in `latest/backup.ok` and the status of `mysql-backup.timer` before reopening writes.


--------

## Recover from a Complete Outage

When all three members are `OFFLINE`, for example after a power outage or stopping with data retained, use the appropriate path:

### All Three Hosts Reachable: Automatic Recovery

When SSH and `mysqld` are reachable on all three members, run the playbook against the complete cluster:

```bash
./mysql.yml -l my-test
```

The playbook compares `@@gtid_executed` sets, selects the most advanced member, runs `dba.rebootClusterFromCompleteOutage("my-test")` with `force: false`, and incrementally rejoins remaining `OFFLINE` members.

### Some Hosts Lost: Manual Forced Recovery

If some hosts cannot start because of hardware failure, the playbook refuses automatic rebuilding to prevent split brain: an unreachable host may contain newer transactions. After accepting possible loss of unsynchronized transactions, select the most advanced surviving GTID set and rebuild manually:

```bash
# 1. Compare executed GTID sets on all survivors and select the most advanced, assumed here to be 10.10.10.12
ansible 10.10.10.11,10.10.10.12 -b -a "mysql --defaults-extra-file=/etc/mysql/pigsty/root.cnf -NBe 'SELECT @@gtid_executed'"

# 2. Rebuild quorum on that member with mysqlsh --no-defaults
sudo mysqlsh --no-defaults --js -e '
shell.options.useWizards=false;
var pw = os.loadTextFile("/etc/mysql/pigsty/cluster-password").replace(/[\r\n]+$/, "");
shell.connect({user:"dbuser_cluster", password:pw, host:"10.10.10.12", port:3306,
  "ssl-mode":"VERIFY_CA", "ssl-ca":"/etc/pki/ca.crt"});
var c = dba.rebootClusterFromCompleteOutage("my-test", {force: true});
print(c.status().defaultReplicaSet.status);'

# 3. Replace lost hosts at their original IPs, then run the full-cluster playbook to Clone back to three replicas
./node.yml  -l 10.10.10.13
./mysql.yml -l my-test
```

Notes:

- The cluster remains `super_read_only` and cannot accept writes until rebuilding completes;
- Default `sql_require_primary_key=ON` prevents tables without primary keys from blocking recovery.

--------

## Platform Password Boundaries

Operational boundaries for the three platform passwords (details: [Parameters](/docs/mysql/param#credentials)):

- `mysql_monitor_password`: Change inventory and rerun to rotate.
- `mysql_root_password`: Implicit resets are rejected. On the primary, manually run `ALTER USER 'root'@'localhost' IDENTIFIED BY '...';`. Then update inventory and rerun to refresh credential files.
- `mysql_cluster_password`: HA metadata and Router keyrings bind this password. Ordinary reruns reject rotation, and no automated HA rotation exists. If necessary, rotate manually through AdminAPI, synchronize all member credential files, then update inventory. Standalone instances rotate through inventory and rerun.
