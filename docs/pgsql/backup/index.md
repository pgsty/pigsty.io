# Backup & Restore

> Configure repositories and policies, manage pgBackRest backups, and perform point-in-time recovery safely.

---

LLMS index: [llms.txt](/llms.txt)

---

Pigsty uses [pgBackRest](https://doc.pg.center/pgbackrest/v2.60/) for PostgreSQL backups.
It supports full, differential, and incremental backups, parallel processing, encryption, and [Silo](/docs/minio/)/S3 object storage.
By default, Pigsty configures backup and WAL archiving for every [PGSQL](/docs/pgsql/) cluster.

This chapter is the operational manual for backup configuration, management, recovery, and drills.
For design concepts and tradeoffs, see [Point-in-Time Recovery](/docs/concept/pitr/).

All backup and recovery operations call pgBackRest.
Pigsty provides these wrapper layers:

| Layer | Interface | Form | Scope |
|:------|:----------|:-----|:------|
| Cluster orchestration | [`pg_pitr`](/docs/pgsql/backup/restore/#pitr-parameter-definition) + `pgsql-pitr.yml` | Ansible playbook | HA, etcd, and multi-node recovery |
| Instance orchestration | [`pig pitr`](https://pig.pgsty.com/pitr/) | CLI | Local-node recovery without the admin node |
| Command primitives | [`pig pb`](https://pig.pgsty.com/pb/), `pb`, and `pg-backup` | pgBackRest wrappers | Backup, inspection, expiry, and unmanaged restore |
| Engine | [`pgbackrest`](https://doc.pg.center/pgbackrest/v2.60/) | Native CLI | Underlying backup, archive, and restore engine |
{.full-width .wide}

| Section | Content |
|:--------|:--------|
| [Mechanism](/docs/pgsql/backup/mechanism/) | Stanzas, repositories, retention, timelines, and Pigsty wrapper mapping |
| [Policy](/docs/pgsql/backup/policy/) | Scheduling, recovery windows, and storage planning |
| [Repository](/docs/pgsql/backup/repository/) | Local, Silo, and external S3 repositories; encryption, versioning, and locking |
| [Administration](/docs/pgsql/backup/admin/) | Backup commands, inspection, expiration, and stanza management |
| [Restore](/docs/pgsql/backup/restore/) | Recovery targets, staged PITR, and complete parameter reference |
| [Clone](/docs/pgsql/backup/cluster/) | Restore production history into another cluster and perform drills |
| [Tutorial](/docs/pgsql/tutorial/pitr/) | A sandbox restore using pgBackRest primitives |
{.full-width}

> [!WARNING] Disclaimer
> Pigsty makes every effort to provide a reliable PITR solution. It accepts no liability for data loss caused by restore operations.
> If you need assistance, consider [professional services](/docs/about/service/).

> [!CAUTION] Recovery overwrites target data
> Before PITR, inspect `pig pg list <target-cluster>` and `pig pb info`.
> Verify a recent usable backup and its recovery window.
> Have the operator state the exact target cluster and recovery point.
> Then run the target-scoped `./pgsql-pitr.yml -l <target-cluster> ...` command.
> `pgsql-pitr.yml` prints a plan but does not pause for approval.
> Production recovery also requires a maintenance window and an independently verified backup.


--------

## Quick Start

1. [Design a backup policy](/docs/pgsql/backup/policy/): declare scheduled backups in `pg_crontab` and select a repository with `pgbackrest_repo`.
2. [Manage backups](/docs/pgsql/backup/admin/): run `pg-backup` and inspect recovery coverage with `pb info`.
3. [Perform recovery](/docs/pgsql/backup/restore/): declare `pg_pitr`, then run `pgsql-pitr.yml`.

```yaml title="Full backup every day at 01:00"
pg_crontab: [ '00 01 * * * /pg/bin/pg-backup full' ]
```

```bash title="Recover to a point in time"
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "time": "2025-07-13 10:00:00+00", "action": "promote" }}'
```

---

Section pages:

- [Backup Mechanism](/docs/pgsql/backup/mechanism/): pgBackRest concepts—stanzas, repositories, backup chains, retention, and timelines—and how Pigsty maps parameters to commands.
- [Backup Policy](/docs/pgsql/backup/policy/): Choose a backup schedule, estimate the recovery window and peak repository size, and apply retention changes.
- [Backup Repository](/docs/pgsql/backup/repository/): Configure local, Silo, and external S3 backup repositories, including retention, encryption, versioning, and Object Lock.
- [Admin Commands](/docs/pgsql/backup/admin/): Backup administration reference covering setup and removal, manual backups, inspection, expiration, stanza management, logs, and alternative tools.
- [Restore Operations](/docs/pgsql/backup/restore/): Perform PITR with pgsql-pitr.yml, pig pitr, or pig pb restore; select targets, run stages, and verify the result.
- [Clone a PG Cluster](/docs/pgsql/backup/cluster/): Restore one cluster's historical state into another for data recovery, restore drills, and forensic inspection.
