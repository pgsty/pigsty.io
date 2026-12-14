---
title: Manage PostgreSQL Cron Jobs
linktitle: Crontab Admin
weight: 80
description: Configure crontab to schedule PostgreSQL backups, vacuum freeze, and bloat maintenance tasks
icon: fa-solid fa-clock-rotate-left
module: [PGSQL]
categories: [Task]
---

Pigsty uses crontab to schedule routine backups, transaction freezing, and reorganization of bloated tables and indexes.


## Quick Reference

| Operation                                       | Quick Command                        | Description                                       |
|:------------------------------------------------|:-------------------------------------|:--------------------------------------------------|
| [**Configure Cron Jobs**](#configure-cron-jobs) | `./pgsql.yml -t pg_crontab -l <cls>` | Apply pg_crontab config                           |
| [**View Cron Jobs**](#view-cron-jobs)           | `crontab -l`                         | View as postgres user                             |
| [**Physical Backup**](#pg-backup)               | `pg-backup [full\|diff\|incr]`       | Execute backup with pgBackRest                    |
| [**Transaction Freeze**](#pg-vacuum)            | `pg-vacuum [database...]`            | Freeze aging transactions, prevent XID wraparound |
| [**Bloat Maintenance**](#pg-repack)             | `pg-repack [database...]`            | Online reorganize bloated tables and indexes      |
{.full-width}

For other management tasks, see: [**Backup Management**](/docs/pgsql/backup/), [**Monitoring System**](/docs/pgsql/monitor/), [**HA Management**](/docs/pgsql/admin/patroni).


----------------

## Configure Cron Jobs

Use [**`pg_crontab`**](/docs/pgsql/param/#pg_crontab) to configure cron jobs for the PostgreSQL database superuser.
The [**`pg_dbsu`**](/docs/pgsql/param#pg_dbsu) parameter selects this user; the default is `postgres`.

**Example Configuration**

The following `pg-meta` configuration schedules a full backup daily at 1:00 AM.
The `pg-test` configuration schedules a full backup on Monday and incremental backups on other days.

```yaml
pg-meta:
  hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
  vars:
    pg_cluster: pg-meta
    pg_crontab:
      - '00 01 * * * /pg/bin/pg-backup full'
pg-test:
  hosts:
    10.10.10.11: { pg_seq: 1, pg_role: primary }
    10.10.10.12: { pg_seq: 2, pg_role: replica }
  vars:
    pg_cluster: pg-test
    pg_crontab:
      - '00 01 * * 1            /pg/bin/pg-backup full'
      - '00 01 * * 2,3,4,5,6,7  /pg/bin/pg-backup'
```

**Recommended Maintenance Schedule**

```yaml
pg_crontab:
  - '00 01 * * * /pg/bin/pg-backup full'    # Daily full backup at 1:00 AM
  - '00 03 * * 0 /pg/bin/pg-vacuum'         # Weekly vacuum freeze on Sunday at 3:00 AM
  - '00 04 * * 1 /pg/bin/pg-repack'         # Weekly repack on Monday at 4:00 AM
```

| Task        | Frequency      | Timing               | Description                                             |
|:------------|:---------------|:---------------------|:--------------------------------------------------------|
| `pg-backup` | Daily          | Early morning        | Full or incremental backup, depending on business needs |
| `pg-vacuum` | Weekly         | Sunday early morning | Freeze aging transactions, prevent XID wraparound       |
| `pg-repack` | Weekly/Monthly | Off-peak hours       | Reorganize bloated tables/indexes, reclaim space        |
{.full-width}

> [!NOTE] Primary Only Execution
> The `pg-backup`, `pg-vacuum`, and `pg-repack` scripts detect the current node role automatically.
> They run only on the primary. Replicas exit immediately.
> Thus, you can configure the same cron jobs on all nodes.
> After failover, the new primary automatically continues the scheduled maintenance tasks.


----------------

## Apply Cron Jobs

The `pg_crontab` task in [**`pgsql.yml`**](/docs/pgsql/playbook#pgsqlyml) writes cron jobs to the default location for the operating system:

- EL (RHEL/Rocky/Alma): `/var/spool/cron/postgres`
- Debian/Ubuntu: `/var/spool/cron/crontabs/postgres`

```bash {tab="Playbook" group="playbook-manual" value="playbook"}
./pgsql.yml -l pg-meta -t pg_crontab     # Apply pg_crontab config to specified cluster
./pgsql.yml -l 10.10.10.10 -t pg_crontab # Target specific host only
```

```bash {tab="Manual" value="manual"}
# Edit cron jobs as postgres user
sudo -u postgres crontab -e

# Or edit crontab file directly
sudo vi /var/spool/cron/postgres           # EL series
sudo vi /var/spool/cron/crontabs/postgres  # Debian/Ubuntu
```

A nonempty `pg_crontab` replaces the database OS user’s entire crontab. Setting `pg_crontab: []` skips this step and preserves existing jobs.


----------------

## View Cron Jobs

Execute the following command as the [**`pg_dbsu`**](/docs/pgsql/param#pg_dbsu) OS user to view cron jobs:

```bash
crontab -l

# Pigsty Managed Crontab for postgres
SHELL=/bin/bash
PATH=/usr/pgsql/bin:/pg/bin:/usr/local/bin:/usr/bin:/usr/sbin:/bin:/sbin
MAILTO=""
00 01 * * * /pg/bin/pg-backup full
```

For explanations of crontab syntax, see [Crontab Guru](https://crontab.guru/).


----------------

## pg-backup

`pg-backup` is the Pigsty physical backup script.
It uses [**pgBackRest**](https://pgbackrest.org/) and supports full, differential, and incremental backups.

**Basic Usage**

```bash
pg-backup                # Execute incremental backup (default), auto full if no existing full backup
pg-backup full           # Execute full backup
pg-backup diff           # Execute differential backup (based on most recent full backup)
pg-backup incr           # Execute incremental backup (based on most recent any backup)
```

**Backup Types**

| Type         | Parameter | Description                                                         |
|:-------------|:----------|:--------------------------------------------------------------------|
| Full Backup  | `full`    | Complete backup of all data, only this backup needed for recovery   |
| Differential | `diff`    | Backup changes since last full backup, recovery needs full + diff   |
| Incremental  | `incr`    | Backup changes since last any backup, recovery needs complete chain |
{.full-width}

**Execution Requirements**

- Script must run on **primary** as **postgres** user
- Script auto-detects current node role, exits (exit 1) when run on replica
- Auto-retrieves stanza name from `/etc/pgbackrest/pgbackrest.conf`

**Common Cron Configurations**

```yaml {tab="Daily Full" group="tabs-43c6c15f" value="daily-full"}
pg_crontab:
  - '00 01 * * * /pg/bin/pg-backup full'    # Daily full backup at 1:00 AM
```

```yaml {tab="Weekly Full + Daily Incr" value="weekly-full-daily-incr"}
pg_crontab:
  - '00 01 * * 1            /pg/bin/pg-backup full'  # Monday full backup
  - '00 01 * * 2,3,4,5,6,7  /pg/bin/pg-backup'       # Other days incremental
```

```yaml {tab="Weekly Full + Daily Diff" value="weekly-full-daily-diff"}
pg_crontab:
  - '00 01 * * 1            /pg/bin/pg-backup full'  # Monday full backup
  - '00 01 * * 2,3,4,5,6,7  /pg/bin/pg-backup diff'  # Other days differential
```

For more backup and recovery operations, see the [**Backup Management**](/docs/pgsql/backup/) section.


----------------

## pg-vacuum

`pg-vacuum` is the Pigsty transaction freeze script.
It runs `VACUUM FREEZE` to prevent database shutdown caused by transaction ID (XID) wraparound.

**Basic Usage**

```bash {tab="Basic" group="basic-options-manual-sql" value="basic"}
pg-vacuum                    # Freeze aging tables in all databases
pg-vacuum mydb               # Process specified database only
pg-vacuum mydb1 mydb2        # Process multiple databases
```

```bash {tab="Options" value="options"}
pg-vacuum -n mydb1 mydb2     # Preview work for both databases without running VACUUM
pg-vacuum -a 80000000 mydb   # Use custom age threshold (default 100M)
pg-vacuum -r 50 mydb         # Use custom aging ratio threshold (default 40%)
```

```sql {tab="Manual SQL" value="manual-sql"}
-- Execute VACUUM FREEZE on entire database
VACUUM FREEZE;

-- Execute VACUUM FREEZE on specific table
VACUUM FREEZE schema.table_name;
```

**Command Options**

| Option          | Description                                        | Default   |
|:----------------|:---------------------------------------------------|:----------|
| `-h, --help`    | Show help message                                  | -         |
| `-n, --dry-run` | Dry run mode, display only                         | false     |
| `-a, --age`     | Age threshold, tables exceeding need freeze        | 100000000 |
| `-r, --ratio`   | Aging ratio threshold, full freeze if exceeded (%) | 40        |
{.full-width}

**Logic**

1. Check the database `datfrozenxid` age. Skip the database if its age is below the threshold.
2. Calculate the aging page ratio: table pages above the age threshold as a percentage of all pages.
3. If the aging ratio exceeds 40%, run `VACUUM FREEZE ANALYZE` on the full database.
4. Otherwise, run `VACUUM FREEZE ANALYZE` only on tables above the age threshold.

Script sets `vacuum_cost_limit = 10000` and `vacuum_cost_delay = 1ms` to control I/O impact.

**Execution Requirements**

- Script must run on **primary** as **postgres** user
- Uses file lock `/tmp/pg-vacuum.lock` to prevent concurrent execution
- Auto-skips `template0`, `template1`, `postgres` system databases

**Common Cron Configuration**

```yaml
pg_crontab:
  - '00 03 * * 0 /pg/bin/pg-vacuum'     # Weekly Sunday at 3:00 AM
```


----------------

## pg-repack

`pg-repack` is the Pigsty bloat maintenance script.
It uses the [**pg_repack**](https://reorg.github.io/pg_repack/) extension to reorganize bloated tables and indexes online.

**Basic Usage**

```bash {tab="Basic" group="basic-options-manual" value="basic"}
pg-repack                    # Reorganize bloated tables and indexes in all databases
pg-repack mydb               # Reorganize specified database only
pg-repack mydb1 mydb2        # Reorganize multiple databases
```

```bash {tab="Options" value="options"}
pg-repack -n mydb            # Dry run mode, display only without executing
pg-repack -t mydb            # Reorganize tables only
pg-repack -i mydb            # Reorganize indexes only
pg-repack -T 30 -j 4 mydb    # Custom lock timeout (seconds) and parallelism
```

```bash {tab="Manual" value="manual"}
# Use pg_repack command directly to reorganize specific table
pg_repack dbname -t schema.table

# Use pg_repack command directly to reorganize specific index
pg_repack dbname -i schema.index
```

**Command Options**

| Option          | Description                 | Default |
|:----------------|:----------------------------|:--------|
| `-h, --help`    | Show help message           | -       |
| `-n, --dry-run` | Dry run mode, display only  | false   |
| `-t, --table`   | Reorganize tables only      | false   |
| `-i, --index`   | Reorganize indexes only     | false   |
| `-T, --timeout` | Lock wait timeout (seconds) | 10      |
| `-j, --jobs`    | Parallel jobs               | 2       |
{.full-width}

**Auto-Selection Thresholds**

Script auto-selects objects to reorganize based on table/index size and bloat ratio:

**Table Bloat Thresholds**

| Size Range  | Bloat Threshold | Max Count |
|:------------|:---------------:|:---------:|
| < 256MB     |      > 40%      |    64     |
| 256MB - 2GB |      > 30%      |    16     |
| 2GB - 8GB   |      > 20%      |     4     |
| 8GB - 64GB  |      > 15%      |     1     |
{.full-width}

**Index Bloat Thresholds**

| Size Range  | Bloat Threshold | Max Count |
|:------------|:---------------:|:---------:|
| < 128MB     |      > 40%      |    64     |
| 128MB - 1GB |      > 35%      |    16     |
| 1GB - 8GB   |      > 30%      |     4     |
| 8GB - 64GB  |      > 20%      |     1     |
{.full-width}

The script skips tables and indexes larger than 64GB and shows a warning.
Handle these objects manually.

**Execution Requirements**

- Script must run on **primary** as **postgres** user
- This script requires `pg_repack`. The default initialization creates it in `template1` except when `pg_mode: ivory` and `pg_version` is 19 or later.
- Requires `pg_table_bloat` and `pg_index_bloat` views in `monitor` schema
- Uses file lock `/tmp/pg-repack.lock` to prevent concurrent execution
- Auto-skips `template0`, `template1`, `postgres` system databases

> [!NOTE] Lock Waiting
> Normal reads and writes continue during reorganization.
> However, the **final switch** requires an AccessExclusive lock on the table, which blocks all access.
> For high-throughput workloads, run the script during off-peak hours or maintenance windows.

**Common Cron Configuration**

```yaml
pg_crontab:
  - '00 04 * * 1 /pg/bin/pg-repack'     # Weekly Monday at 4:00 AM
```

Use the [**PGCAT Database - Table Bloat**](https://demo.pigsty.io/ui/d/pgcat-database) panel to check database bloat.
Then select tables and indexes with high bloat for reorganization.

For more details see: [**Managing Relation Bloat**](https://vonng.com/pg/bloat/)


----------------

## Remove Cron Jobs

To clear the database OS user’s entire crontab, run the `pg_crontab` task in [`pgsql-rm.yml`](/docs/pgsql/playbook#pgsql-rmyml). The playbook aborts if `pg_safeguard` is `true`. To remove individual jobs, keep the other entries in `pg_crontab` and reapply the configuration.

```bash
./pgsql-rm.yml -l <cls> -t pg_crontab    # Remove cron jobs only
```


----------------

## Related Documentation

- [**Backup Management**](/docs/pgsql/backup/): PostgreSQL backup and recovery
- [**Monitoring System**](/docs/pgsql/monitor/): PostgreSQL monitoring and alerting
- [**Cluster Management**](/docs/pgsql/admin/cluster/): Cluster creation, scaling, and teardown
- [**Patroni Management**](/docs/pgsql/admin/patroni/): HA cluster management
