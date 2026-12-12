---
title: Declarative Recovery
linkTitle: Recovery
weight: 214
description: Declare the desired pg_pitr recovery target and let pgsql-pitr.yml or pig orchestrate the recovery workflow.
icon: fa-solid fa-rotate-left
module: [PGSQL]
categories: [Concept]
---

A backup must support recovery when an incident occurs. Traditional PITR requires connected manual steps: pause HA, stop PostgreSQL, prepare recovery settings, restore the backup, and replay WAL. Then validate the target, rebuild metadata, and start the cluster again.

Pigsty uses [**declarative configuration**](/docs/concept/iac/) for recovery. **Declare the recovery target**. The tools stop the cluster, restore data, replay WAL, and return control to the operator.


----------------

## Declare a Recovery Target

Set [**`pg_pitr`**](/docs/pgsql/backup/restore/) to describe the target. Run `pgsql-pitr.yml` to restore it. The most common form selects a specific time:

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "time": "2026-07-11 10:00:00+08", "action": "promote" }}'
```

Fields in this parameter define the [**six recovery target types**](/docs/concept/pitr/mechanism/#targets-where-replay-stops) and other recovery behavior:

```yaml
pg_pitr:
  time: "2026-07-11 10:00:00+08"
  action: pause
  replica: preserve
```

See [**Restore Operations**](/docs/pgsql/backup/restore/) for the complete field reference and examples.


----------------

## What the Playbook Does

Use the same plan for every member of the destination cluster. A full run executes three stages. Run them separately to inspect application records at the recovery point.

| Stage | Action |
|:---|:---|
| `down` | Pause HA and stop Patroni and PostgreSQL on every member |
| `pitr` | Select the starting backup and source timeline on the primary, restore by checksum, and replay WAL. An explicit target must be reached. Replicas using `delta` can start restoring in parallel |
| `up` | Finish recovery at the verified position, clear the destination’s old etcd metadata, return the primary to Patroni, and join replicas on the new timeline |
{.full-width}

An explicit target defaults to `action: pause`. Inspect the recovered data through the primary’s local socket in `/pg/tmp`. The `shutdown` action stops PostgreSQL at the target. The `promote` action promotes it there. The playbook checks the current attempt’s log and recovery state. Verify the business boundary before running `up`.

The default `replica: preserve` keeps replicas’ old data until `up`. With a compatible destination chain, replicas restore in parallel from one incremental backup on the recovered primary and verify streaming. Disabled archiving, a missing compatible chain, or an explicit `basebackup` policy uses a streaming base backup. With `backup: true`, the playbook checks that `<data>-backup` is unused before pausing Patroni. It moves the self-contained primary data directory during restore.


----------------

## Command-Line Recovery with `pig`

The [**`pig`**](https://pig.pgsty.com/docs/) CLI can perform single-instance PITR directly on a database node. It needs neither an administration node nor Ansible:

```bash
pig pitr -t "2026-07-11 10:00:00+08"    # Recover to a point in time
pig pitr --xid 250000 -X                # Stop before transaction 250000
pig pitr -d                             # Replay through continuously readable WAL
pig pitr -I --no-restart                # Prepare immediate recovery and leave PostgreSQL stopped
```

[**`pig pitr`**](https://pig.pgsty.com/pitr/) validates the target, stanza, and available backups. It stops Patroni and PostgreSQL, restores data, optionally starts PostgreSQL, and prints further instructions. For a Patroni-managed directory, Patroni stays stopped afterward. Validate the data, then run `pig pt start` to resume HA management. This workflow does not clear etcd, rebuild replicas, or automatically rejoin the cluster. Destructive forced shutdown requires explicit `--force-stop`.

[**`pig pb`**](https://pig.pgsty.com/pb/) wraps lower-level pgBackRest commands. `pb info` lists backups, `pb backup` creates them, and `pb restore` runs a raw restore. **`pig pb restore` refuses to run while Patroni manages the instance**. Patroni could otherwise restart PostgreSQL during restoration. For Patroni-managed instances, use `pig pitr` or `pgsql-pitr.yml`.


----------------

## In-Place and Clone Recovery

The same mechanism supports two different workflows:

| Dimension | **In-place recovery** | **Clone recovery** |
|:----------|:----------------------|:-------------------|
| Method | Roll the production cluster back | Restore a source backup into a different cluster |
| Downtime | Required during recovery | The source production cluster remains online |
| Effect | Discards all writes after the target | Does not affect the source; the destination is overwritten and can be retried |
| Best for | Whole-cluster corruption or disaster recovery | Recovering deleted objects, audit work, and recovery drills |
{.full-width .wide .expand}

For clone recovery, `cluster` names the **source backup stanza**. This example restores historical `pg-meta` data into `pg-test` while the source remains online:

```bash
./pgsql-pitr.yml -l pg-test -e '{"pg_pitr": { "cluster": "pg-meta", "time": "2026-07-11 10:00:00+08", "archive": false, "action": "promote" }}'
```

To recover a deleted table, exporting it from a clone and importing it into production is generally safer than restoring the whole cluster. See [**Clone a Database Cluster**](/docs/pgsql/backup/cluster/) for the complete workflow and cleanup.


----------------

## After Recovery

Check application rows on the primary and verify the timeline and streaming state on each member. A cross-cluster clone inherits the source database system identifier, so check the destination stanza first. Verify `archive_mode` and `archive_command`, then run `pgbackrest --stanza=<destination> check` and take a full backup on the destination primary. See [Post-Recovery](/docs/pgsql/backup/restore/#post-recovery) and [Post-Clone Cleanup](/docs/pgsql/backup/cluster/#post-clone-cleanup).

For choosing a recovery target during an incident, see [PITR Scenarios](/docs/concept/pitr/scenarios/).
