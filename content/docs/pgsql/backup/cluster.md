---
title: Clone a PG Cluster
weight: 1706
description: Restore one cluster's historical state into another for data recovery, restore drills, and forensic inspection.
icon: fa-solid fa-clone
categories: [Task]
---

Cloning restores production history into another cluster and leaves the production cluster unchanged.
This makes cloning a useful recovery method with less risk to production.
You can recover accidentally deleted data from the clone, validate backups in a drill, or inspect a historical state.
You can also reset a test environment to a production snapshot.

The target must have access to the source backup repository and use a compatible PostgreSQL major version.
Recovery may overwrite the target.
In a shared [Silo/S3 repository](/docs/pgsql/backup/repository/), a [stanza](/docs/pgsql/backup/mechanism/#stanza-the-clusters-backup-identity) isolates each cluster's backups.
Targets with the required credentials can access these backups.

> [!CAUTION] A clone overwrites the target cluster
> Inspect the target topology with `pig pg list <target-cluster>`.
> Verify the source stanza's recent backups and recovery window with `pgbackrest --stanza=pg-meta info`.
> Before the restore, have the operator confirm the exact source cluster, target cluster, and recovery point.
> Recovery overwrites existing data on the target.
> Production work requires a maintenance window and an independently verified backup.


--------

## Clone an Existing Cluster

Assume the four-node sandbox contains `pg-meta` and `pg-test`, sharing a Silo repository.
To reset `pg-test` to the end of the continuously readable WAL from `pg-meta`, point [`pg_pitr`](/docs/pgsql/backup/restore/#pitr-parameter-definition) to the `pg-meta` stanza:

```bash
pig pg list pg-test
# As postgres on a database node with access to the source repository
pgbackrest --stanza=pg-meta info
# Back on the controller
./pgsql-pitr.yml -l pg-test -e '{"pg_pitr": { "cluster": "pg-meta", "archive": false }}'
```

Add a recovery target to clone any state inside the recovery window.
For example, reset to 15:30 on December 26, 2025:

```bash
./pgsql-pitr.yml -l pg-test -e '{"pg_pitr": { "cluster": "pg-meta", "time": "2025-12-26 15:30:00+08", "archive": false, "action": "promote" }}'
```

These cross-cluster examples set `archive: false` to keep the exploratory recovery from archiving under the target stanza.
After Patroni takes control, complete the stanza and archive cleanup below.

The target may also be a newly initialized empty cluster, such as `pg-meta2`.
Use the normal [cluster creation](/docs/pgsql/admin/cluster/) procedure to create it.
Then perform cross-cluster PITR.

pgBackRest restore uses delta mode and rewrites only files that differ from the backup.
Repeated drills, or a target already synchronized through a [standby cluster](/docs/pgsql/config/cluster#standby-cluster), can therefore restore much faster than a first full restore.

For accidental deletion, validate the clone and use `pg_dump` to export only the affected tables or database back into production.
An in-place rollback of the entire production cluster should be the last resort, not the first response.


--------

## Post-Clone Cleanup

The inventory limit `-l pg-test` selects the cluster to overwrite. The `pg_pitr.cluster: pg-meta` and `pg_pitr.repo` settings select the recovery source. After Patroni takes over, ongoing backups and WAL archiving use the destination stanza `pg-test` in `/etc/pgbackrest/pgbackrest.conf`.

A clone inherits the source database system identifier. The destination’s old stanza can reject its WAL even after the primary accepts writes and replicas are streaming. On the destination primary, check the running instance as `postgres`. Verify that `archive_command` selects the destination stanza and inspect its database identifiers in the `db` history returned by `info --output=json`.

```bash
psql -X -c 'SELECT system_identifier FROM pg_control_system()'
psql -X -c 'SHOW archive_mode' -c 'SHOW archive_command'
pgbackrest --stanza=pg-test --output=json info
```

A clone used only for inspection can keep `archive: false`. For a destination that needs ongoing backups, configure its repository as described below.


--------

## Rebuild Backup Identity

If the old destination stanza belongs to another system identifier, retain the old repository. In the destination inventory, give the active `pgbackrest_repo` entry its own empty `path`. Use a POSIX directory writable by the database OS user or a separate object-store prefix. Apply the normal backup configuration to every destination member from the controller.

```bash
./pgsql.yml -i pigsty.yml -l pg-test -t pgbackrest_config
```

On the destination primary, initialize the stanza in the fresh location as `postgres`. A destination with an existing compatible stanza can proceed to the archive check.

```bash
pgbackrest --stanza=pg-test stanza-create
```

If the restore used `archive: false`, inspect `postgresql.auto.conf` on each member. On members with an `archive_mode = off` override, run `ALTER SYSTEM RESET archive_mode`. Confirm that archiving is enabled in the Patroni configuration and restart the affected members through Patroni in a maintenance window. Check `SHOW archive_mode` and `SHOW archive_command` again.

Verify WAL delivery to the destination stanza on the primary. Take a full backup and confirm its label. The source and old destination histories remain available under their respective retention policies.

```bash
pgbackrest --stanza=pg-test check
pgbackrest --stanza=pg-test --type=full backup
pgbackrest --stanza=pg-test info
```


--------

## Online Copies: Standby Clusters

A PITR clone is a static snapshot.
Use a streaming-replication [standby cluster](/docs/pgsql/config/cluster#standby-cluster) for an online copy that follows the source continuously.
Use a [delayed cluster](/docs/pgsql/config/cluster#delayed-cluster) for a fixed rollback window, such as one hour.

The three methods complement each other.
Standby clusters provide a live copy.
Delayed clusters preserve a fixed delay.
PITR clones provide any historical state inside the recovery window and do not require an existing online replica.


--------

## Restore Drills

A clone provides an end-to-end restore drill without changes to production.
It overwrites the designated drill target.
Run one quarterly and after major backup changes:

1. Select a point inside the production recovery window.
2. Restore it into the drill cluster and record elapsed time as the measured PITR RTO.
3. Validate integrity with authorized row-count checks, critical-table checks, and application connectivity.
4. Complete [post-clone cleanup](#post-clone-cleanup) and verify that the drill cluster can create a new backup.
5. Record timing, failures, and any difference between the runbook and reality.

See [Manual Recovery](/docs/pgsql/tutorial/pitr) for a sandbox exercise using the cluster playbook, or [Fork an Instance](/docs/pgsql/tutorial/pg-fork) for an XFS snapshot-based local test copy.
