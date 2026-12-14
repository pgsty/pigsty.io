---
title: Manual PITR Drill
weight: 1706
description: Run, validate, and complete PostgreSQL point-in-time recovery in explicit stages inside an isolated sandbox.
icon: fa-solid fa-flask
categories: [Task]
aliases: [/docs/pgsql/tutorial/example/]
---

Run pgbench on the three-member `pg-test` cluster in a four-node sandbox. Create a named restore point, recover to it, and use the row count in `pgbench_history` to verify the boundary. Then check replication and archiving on the new timeline.

> [!CAUTION] This drill overwrites pg-test
> Select every member of `pg-test` in each stage. The destination goes offline during recovery and loses writes made after the restore point.


--------

## Prepare an Isolated Sandbox

Use a deployed four-node sandbox. The `ha/full` inventory defines the single-node `pg-meta` cluster, the three-member `pg-test` cluster, and a shared Silo backup repository. Run playbooks from `~/pigsty` on the controller. Run SQL, pgbench, and pgBackRest as `postgres` on the current `pg-test` primary. Confirm that the inventory primary is the Patroni leader.

```bash
cd ~/pigsty
pig pg list pg-test
./pgsql-pitr.yml -i pigsty.yml -l pg-test --list-hosts
```


--------

## Establish Recovery Evidence

On the target primary, create a fresh drill database, initialize pgbench, and take a full backup. Record its label from `info`.

```bash
createdb pitr_drill
pgbench -i -s 1 pitr_drill
pgbackrest --stanza=pg-test --type=full backup
pgbackrest --stanza=pg-test info
```

Run two batches of transactions and create a restore point between them. The `-n` option preserves history between runs. Use a unique restore point name for each drill.

```bash
pgbench -n -c 2 -t 100 pitr_drill
psql -X -d pitr_drill -c 'SELECT count(*) FROM pgbench_history'
psql -X -d pitr_drill -c "SELECT pg_create_restore_point('drill_after_200')"
pgbench -n -c 2 -t 150 pitr_drill
psql -X -d pitr_drill -c 'SELECT count(*) FROM pgbench_history'
psql -X -d postgres -c 'SELECT pg_switch_wal()'
pgbackrest --stanza=pg-test check
```

Confirm that both pgbench runs report zero failed transactions. The two counts should be **200** and **500**, respectively.


--------

## Declare the Recovery Task

Create `pitr.yml` on the controller. Replace `set` with the label of the full backup you just recorded. The primary pauses at the named restore point. Both replicas keep their original data until `up`.

```yaml
pg_pitr:
  set: "20261210-145322F"
  name: drill_after_200
  action: pause
  replica: preserve
```


--------

## Full Preflight

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml --list-tasks
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml --check
```

Check the three members, source stanza, backup label, restore point, and data directory. Check mode renders the plan. Physical restore and WAL replay run in the `pitr` stage.


--------

## Stage One: Stop

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml -t down
```

The playbook pauses HA and stops Patroni on replicas and then on the primary. Confirm that `systemctl is-active patroni` returns `inactive` on each member.


--------

## Stage Two: Restore and Validate

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml -t pitr
```

On the inventory primary, inspect the log for this recovery attempt, then query through the local socket.

```bash
tail -n 30 /pg/tmp/recovery.log
psql -X -h /pg/tmp -p 5432 -d pitr_drill -c \
  'SELECT pg_is_in_recovery(), pg_get_wal_replay_pause_state(), count(*) FROM pgbench_history'
```

Expect `t | paused | 200`. If the target is unreachable, check the archive and backup label, correct the cause, and rerun `pitr`. With `action: shutdown`, the primary stops at the target. Verify the target name and shutdown in this attempt’s log.


--------

## Promote and Stage Three: Rebuild HA

Once you have verified that the history table contains exactly 200 transactions, leave the primary paused. On the controller, run `up` with the same plan to finish recovery and hand the cluster back to Patroni.

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml -t up
pig pg list pg-test
```

The `up` stage finishes recovery at the verified position, clears the destination’s old etcd metadata, and confirms that the Patroni leader is writable. With a compatible backup chain, it takes one incremental backup on the new timeline. Both replicas restore from that label in parallel and join streaming replication.


--------

## Post-Recovery Acceptance

Run the first query on the primary and both replicas. Each should have exactly **200** rows. On the replicas, check the WAL receiver and its timeline.

```bash
psql -X -d pitr_drill -c 'SELECT count(*) FROM pgbench_history'
# Replicas only
psql -X -d postgres -c 'SELECT status, received_tli, latest_end_lsn FROM pg_stat_wal_receiver'
```

On the primary, check the state of both senders and the replay lag in bytes.

```bash
psql -X -d postgres -c '
  SELECT application_name, state, replay_lsn,
         pg_wal_lsn_diff(pg_current_wal_flush_lsn(), replay_lsn) AS lag_bytes
  FROM pg_stat_replication'
```

A receiver can report `streaming` while its sender on the primary still shows `catchup`. Repeat the query until both senders report `streaming` and the lag has narrowed. It should reach zero in an idle sandbox. Check that Patroni reports the same new timeline for all three members and that both `received_tli` values match it. If lag keeps growing, check the replication connections, archives, and replica logs.

Finally, check WAL archiving on the primary, take a new full backup, and verify the repository.

```bash
pgbackrest --stanza=pg-test check
pgbackrest --stanza=pg-test --type=full backup
pgbackrest --stanza=pg-test info
pgbackrest --stanza=pg-test verify
```


--------

## Multi-Node and Cross-Cluster Recovery

For an in-place restore with archiving enabled, set `replica: delta` on a replica to begin restoring it during `pitr`. This overwrites that replica’s old data. A replica with `basebackup` takes a streaming base backup during `up`. To explore a separate directory or port, set `data` and `port`, run through `pitr`, and inspect the result on `/pg/tmp` at that port. Patroni handoff requires its configured directory and port.

For a cross-cluster restore, `-l` selects the cluster to overwrite. `pg_pitr.cluster` and `repo` select the backup source. Ongoing archiving uses the destination stanza. Check the destination repository and establish its full backup as described in [Post-Clone Cleanup](/docs/pgsql/backup/cluster/#post-clone-cleanup).


--------

## Related

- [Complete Restore Operations Reference](/docs/pgsql/backup/restore/)
- [PITR Concepts and Target Semantics](/docs/concept/pitr/)
- [Backup Chains and Recovery Window](/docs/pgsql/backup/mechanism/)
- [Clone and Low-Level `pg-pitr`](/docs/pgsql/tutorial/pg-fork/)
- [`pig pitr`](https://pig.pgsty.com/pitr/)
