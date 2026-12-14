---
title: Restore Operations
description: Perform PITR with pgsql-pitr.yml, pig pitr, or pig pb restore; select targets, run stages, and verify the result.
icon: fa-solid fa-rotate-left
weight: 1705
categories: [Task]
---

Pigsty provides three restore interfaces.
They use the [same parameter semantics](/docs/pgsql/backup/mechanism/#parameter-mapping) for different scopes:

| Entry point | Use case | What it controls |
|:------------|:---------|:-----------------|
| [`pgsql-pitr.yml`](#quick-start) | Production cluster recovery | HA pause, multiple nodes, etcd cleanup, restore, and restart |
| [`pig pitr`](#single-instance-pig-pitr) | A local database node | Single-instance orchestration without the admin node |
| [`pig pb restore`](#primitive-pig-pb-restore) | An instance not managed by Patroni | A direct pgBackRest restore wrapper |
{.full-width}

For a sandbox drill, see [Manual Recovery](/docs/pgsql/tutorial/pitr).
To recover into another cluster without changes to production, see [Clone a PG Cluster](/docs/pgsql/backup/cluster/).

> [!CAUTION] PITR overwrites the target cluster
> `pgsql-pitr.yml` pauses HA and stops Patroni/PostgreSQL.
> It restores the target data directory with `pgbackrest --delta restore`.
> It then deletes the target cluster's etcd prefix and rebuilds HA.
> The playbook prints the plan and proceeds immediately.
> Before a real restore, inspect the topology with `pig pg list <target-cluster>`.
> Verify a recent usable backup and recovery window with `pig pb info`.
> Have the operator state and confirm the exact target cluster and recovery point.
> For production recovery, schedule a maintenance window and retain an independently verified backup.


--------

## Quick Start

`pgsql-pitr.yml` verifies an explicit recovery target before returning control to Patroni. If the target is unreachable, the cluster stays in maintenance. To check application data before reopening writes, pause at the target in the [staged procedure](#step-by-step-execution).

To roll `pg-meta` back to an earlier time, declare [`pg_pitr`](#pitr-parameter-definition):

```yaml
pg-meta:
  hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
  vars:
    pg_cluster: pg-meta
    pg_pitr: { time: '2025-07-13 10:00:00+00', action: promote }
```

Before recovery, verify the same target with these checks, then run the playbook:

```bash
pig pg list pg-meta
pig pb info
./pgsql-pitr.yml -l pg-meta
```

You can pass the same object temporarily on the command line:

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "time": "2025-07-13 10:00:00+00", "action": "promote" }}'
```

> [!NOTE] Use valid JSON for command-line variables
> For an inline JSON object passed with `-e`, quote keys and string values, for example `{"pg_pitr": {"time": "...", "archive": true}}`.
> Booleans are not quoted. Invalid quoting can fail parsing or silently produce the wrong value.

The playbook pauses HA, stops every member, restores files by checksum on the inventory primary, and replays WAL. An unreachable explicit target fails recovery and leaves the cluster in maintenance. To inspect rows before handoff, use `action: pause` with [step-by-step execution](#step-by-step-execution).


--------

## Recovery Targets

`pg_pitr` supports [six recovery target forms](/docs/concept/pitr/mechanism/#targets-where-replay-stops).
The four target values are mutually exclusive.

```yaml {tab="default/latest"}
pg_pitr: { }  # Replay to the end of continuously readable WAL
```

```yaml {tab="time"}
pg_pitr: { time: "2025-07-13 10:00:00+00" }
```

```yaml {tab="lsn"}
pg_pitr: { lsn: "0/4001C80" }
```

```yaml {tab="xid"}
pg_pitr: { xid: "250000" }
```

```yaml {tab="name"}
pg_pitr: { name: "some_restore_point" }
```

```yaml {tab="immediate"}
pg_pitr: { type: "immediate" }
```

With no target, PostgreSQL replays WAL as long as it can read consecutive records. A gap after consistency can end recovery successfully even when later segments exist. Specify a known LSN or named restore point if recovery must reach a business milestone. `immediate` stops when the selected backup first becomes consistent.

### Recover by Time

Use a valid PostgreSQL [`TIMESTAMP`](https://www.postgresql.org/docs/current/datatype-datetime.html#DATATYPE-DATETIME-INPUT-TIME-STAMPS).
We strongly recommend an explicit time zone:

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "time": "2025-07-13 10:00:00+00", "action": "promote" }}'
```

### Recover by Name

Create an unambiguous marker before a risky change with [`pg_create_restore_point`](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-CONTROL):

```sql
SELECT pg_create_restore_point('before_migration');
```

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "name": "before_migration", "action": "promote" }}'
```

### Recover by Transaction ID

If monitoring or the CSVLOG `TXID` field identifies the offending transaction, use `exclusive` to stop before that transaction:

`xid` must be a decimal integer from `1` to `4294967295`. Use a quoted string such as `"250000"` without leading zeros, a sign, or a decimal point.

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "xid": "250000", "exclusive": true, "action": "promote" }}'
```

### Recover by LSN

An [LSN](https://www.postgresql.org/docs/current/datatype-pg-lsn.html) identifies a position in the WAL stream.
Pigsty's PG LSN dashboard panel also shows it. Use two groups of one to eight hexadecimal digits separated by `/`. Both cases are valid. Omit spaces and other characters.
If the required position is on a particular timeline, set `timeline`.
The default is `latest`.

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "lsn": "0/4001C80", "timeline": "1", "action": "promote" }}'
```

> [!NOTE] Inclusive and exclusive targets
> Targets are inclusive by default, so recovery replays the target transaction.
> With `xid: "250000", exclusive: true`, replay stops before that transaction commits. Other transactions are retained according to the order of commit records in WAL.
> It applies only to `time`, `xid`, and `lsn`.
> It maps to PostgreSQL's [`recovery_target_inclusive`](https://www.postgresql.org/docs/current/runtime-config-wal.html#RECOVERY-TARGET-INCLUSIVE).


--------

## Recovery Source

By default, recovery uses the target cluster's own backup.
Use these three fields to select another source:

- `cluster`: the source stanza, including another cluster in a shared repository
- `repo`: a temporary repository definition in the same format as a [`pgbackrest_repo`](/docs/pgsql/param#pgbackrest_repo) entry
- `set` selects the starting backup label. pgBackRest can choose a suitable backup for `time` and `lsn`. For `name`, `xid`, or an older branch, select a backup shown by `pgbackrest info` that completed before the target on its history. Pin `timeline` when needed.

For example, recover `pg-meta2` from `pg-meta`:

```bash
./pgsql-pitr.yml -l pg-meta2 -e '{"pg_pitr": { "cluster": "pg-meta", "archive": false }}'
./pgsql-pitr.yml -l pg-meta2 -e '{"pg_pitr": { "cluster": "pg-meta", "time": "2025-07-14 08:00:00+00", "archive": false, "action": "promote" }}'
```


--------

## Step-by-Step Execution

On the controller, save the target in `pitr.yml`. Use that file for all three stages and select every member of the destination cluster with `-l`.

```yaml
pg_pitr:
  time: "2025-07-13 10:00:00+00"
  action: pause
  replica: preserve
```

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml --list-hosts
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml --check
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t down
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t pitr
```

The `down` stage stops Patroni and PostgreSQL on all members. The `pitr` stage starts a pgBackRest restore on the primary, reads the selected backup label, determines the timeline, and uses the same backup on replicas restoring in parallel.

If the primary restore exits unsuccessfully before the label is read, the playbook reports the exit code and any `ERROR:` or `PITR:` messages in the log. It also stops if it cannot establish a unique backup label. Check the source repository, backup set, and target. Correct the problem and rerun `pitr` before running `up`.

An explicit target defaults to pause. On the primary, inspect this attempt’s log, replay state, and application rows as `postgres`.

```bash
tail -n 30 /pg/tmp/recovery.log
psql -X -h /pg/tmp -p 5432 -d postgres -c \
  'SELECT pg_is_in_recovery(), pg_get_wal_replay_pause_state(), pg_last_wal_replay_lsn()'
```

With `action: shutdown`, the instance stops at the target. Check the target and shutdown records in this attempt’s log. If you chose the wrong target, update the plan and repeat `pitr`. After verification, leave the primary in its recovered state and run the handoff on the controller. Let `up` finish recovery. Do not call `pg_wal_replay_resume()` or promote the primary manually.

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t up
```

The `up` stage finishes recovery at the verified target, promotes the primary as needed, clears the destination’s old etcd metadata, and starts Patroni. It waits for Patroni’s `/primary` endpoint to return 200 and confirms over a local SQL connection that PostgreSQL has left recovery and `transaction_read_only` is `off`. The primary’s restored directory and port must match its Patroni configuration.

Choose the replica policy per member.

| `replica` | During `pitr` | During `up` |
|:---|:---|:---|
| `preserve` (default) | Keep existing data | Restore by checksum from the new timeline when a compatible backup chain exists |
| `delta` | For an in-place restore with archiving enabled, restore the same source backup in parallel with the primary. For an explicit target, replay to it and stop | Use the same new-timeline backup as `preserve` |
| `basebackup` | Keep existing data | Take a streaming base backup from the recovered primary |
{.full-width}

With a compatible chain, the new primary takes **one** incremental backup for all replicas using the repository. Replicas restore in parallel. The playbook verifies streaming and replay on the new timeline. Retrying `up` for the same recovery reuses the published backup and skips completed replica clones.

With archiving disabled or no compatible destination backup chain, replicas use streaming base backups. If the repository is unavailable or a backup already published for this recovery is missing, the playbook fails. Check repository access, retention, and backup labels. An exploratory restore to another primary directory or port leaves replicas untouched during `pitr`.


### Mix replica strategies

In the `pg-test` cluster from `ha/full`, the primary and both replicas must share the same backup source and target. Save this as `pitr-hosts.yml` and replace the addresses, backup label, and restore point. The replica at `10.10.10.12` starts restoring during `pitr`. The replica at `10.10.10.13` keeps its original data until `up` takes a streaming base backup.

```yaml
all:
  hosts:
    10.10.10.11:
      pg_pitr: &plan { set: "20261210-145322F", name: drill_after_200, action: pause }
    10.10.10.12:
      pg_pitr: { <<: *plan, replica: delta }
    10.10.10.13:
      pg_pitr: { <<: *plan, replica: basebackup }
```

Load this file as a second inventory. Omit `-e @pitr.yml` because a global `pg_pitr` extra variable overrides the host settings. Confirm that only these three members are selected, then follow the staged procedure above. Keep both `-i` options and the same `-l` for every stage.

```bash
./pgsql-pitr.yml -i pigsty.yml -i pitr-hosts.yml -l pg-test --list-hosts --list-tasks
./pgsql-pitr.yml -i pigsty.yml -i pitr-hosts.yml -l pg-test --check
```


--------

## PITR Parameter Definition

This example selects a time target. Choose at most one of `name`, `xid`, `lsn`, and `time`.

```yaml
pg_pitr:
  cluster: pg-meta                 # Source stanza, defaults to the destination pg_cluster
  time: "2025-07-13 10:00:00+00"   # Alternatively choose name, xid, lsn, or type: immediate alone
  set: latest                      # Starting backup label, pgBackRest can select one for time or lsn
  timeline: latest                 # Target timeline, or specify its number
  exclusive: false                 # Applies to time, xid, and lsn
  action: pause                    # Explicit targets accept pause, promote, or shutdown
  replica: preserve                # preserve, delta, or basebackup
  repo_shared: false               # Set true for the same POSIX repository mounted at the same path on all members
  archive: true                    # Preserve archiving settings, use false for an exploratory restore
  backup: false                    # Move self-contained primary PGDATA to an unused <data>-backup path
  db_include: []                   # Databases to include in a selective restore
  db_exclude: []                   # Databases to exclude
  link_map: {}                     # PGDATA symlink mappings such as pg_wal
  process: 4                       # Restore parallelism, defaults to the node CPU count
  repo: {}                         # Temporary source repository, defaults to pgbackrest_repo[pgbackrest_method]
  data: /pg/data                   # Restore directory, defaults to pg_data
  port: 5432                       # Restore port, defaults to pg_port
```

With `backup: true`, the playbook checks `<data>-backup` on the inventory primary **before pausing Patroni or stopping services**. If the path exists, `down` stops there. Separate `-t pitr` and `-t backup` runs repeat this check. The move takes place during restore and covers only a self-contained primary data directory. Back up external WAL, tablespaces, and mounts separately.

To keep both the previous copy and the current directory, check available space and rename the previous copy first. If you can overwrite the current directory, set `backup: false` to retry in place with `--delta`. The existing `<data>-backup` stays intact.

Replicas access a node-local POSIX repository on the primary over pgBackRest SSH and access object storage directly.

[Parameter mapping](/docs/pgsql/backup/mechanism/#parameter-mapping)


--------

## Single Instance: `pig pitr`

[`pig pitr`](https://pig.pgsty.com/pitr/) performs a local-node procedure without Ansible.
It validates the target, stanza, and backup, then stops Patroni/PostgreSQL and restores the data.
It can optionally start PostgreSQL.
It then prints instructions for the next steps.

```bash
pig pitr -t "2025-07-13 10:00:00+00"    # Recover to a point in time
pig pitr --xid 250000 -X                # Recover to before transaction 250000
pig pitr --name before_migration        # Recover to a named restore point
pig pitr -d                             # Replay to the end of continuously readable WAL
pig pitr -I --no-restart                # Restore for immediate recovery and leave PostgreSQL stopped
pig pitr -t "..." --plan                # Print the execution plan without making changes
```

Use `-b/--set` for a backup set, `-T/--target-timeline` for a timeline, and `--target-action` for the action after recovery reaches the target.
For a side restore, use `-D/--data` with `--no-restart`.
The command normally attempts a fast stop and aborts if that fails.
Only explicit `--force-stop` permits immediate shutdown and a kill fallback.

For managed PGDATA, the command leaves Patroni stopped.
Validate the instance before `pig pt start`.
The command does not remove etcd metadata, rebuild replicas, or rejoin the instance to an HA cluster.


--------

## Primitive: `pig pb restore`

Use [`pig pb restore`](https://pig.pgsty.com/pb/#pb-restore) for an instance that Patroni does not manage, or that you deliberately removed from management.
The command directly wraps `pgbackrest restore`.
It validates the environment and requires PostgreSQL to be stopped.
It then shows the plan and asks for confirmation.

```bash
pig pb restore --time "2025-07-13 10:00"
pig pb restore --set 20250715-013657F
pig pb restore -d
```

It rejects a live Patroni-managed target because Patroni could restart a partially restored instance.
It also rejects any running PostgreSQL target.
Arguments after `--`, such as `--tablespace-map` or `--link-all`, pass through to pgBackRest.
You cannot override wrapped options, such as target, stanza, and repository, after `--`.


--------

## Post-Recovery

Verify application data, the Patroni leader, and each replica’s timeline and replication state. After a cross-cluster restore, check the destination stanza against the recovered system identifier. If you used `archive: false`, follow [Post-Clone Cleanup](/docs/pgsql/backup/cluster/#post-clone-cleanup) to enable archiving on the destination.

On the destination primary, run the following as `postgres` using the destination cluster name in place of `pg-meta`. The `check` command exercises WAL archiving. The full backup establishes a starting point on the new timeline.

```bash
pgbackrest --stanza=pg-meta check
pgbackrest --stanza=pg-meta --type=full backup
pgbackrest --stanza=pg-meta info
```
