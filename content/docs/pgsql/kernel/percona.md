---
title: Percona
weight: 2108
description: Percona Postgres distribution with TDE transparent encryption support
icon: fa-solid fa-lock
module: [PGSQL]
categories: [Concept]
---

[Percona Postgres](https://www.percona.com/postgresql/software/postgresql-distribution) is a patched Postgres kernel with [`pg_tde`](https://docs.percona.com/pg-tde/index.html) (Transparent Data Encryption) extension.

`fork/pgtde` defaults to Percona Server for PostgreSQL 19.0.1 (PG19 with `pg_tde` 2.3). Use `./configure -c fork/pgtde -v 18` for PG18, including on EL8. The `pgsql` repository module supplies the kernel and matching contrib packages under `/usr/pgtde-$v`. On PG18 the Percona distribution is 18.7.1. [Server versions](/docs/pgsql/kernel/#percona) · [pg_tde 2.3.0 manual](https://doc.pg.center/pg_tde/v2.3/)

- [Performance Test for Percona Transparent Data Encryption (TDE)](https://andreas.scherbaum.la/post/2025-06-30_performance-test-for-percona-transparent-data-encryption-tde/)


------

## Quick Start

[Install Pigsty](/docs/deploy/install/) on the admin node and select [`fork/pgtde`](/docs/conf/pgtde/) ([`conf/fork/pgtde.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgtde.yml)); `-c pgtde` and `-c fork/pgtde` are equivalent:

```bash
cd ~/pigsty
./configure -c fork/pgtde -g
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```

PostgreSQL now preloads `pg_tde`. New tables still default to `heap`. Follow the [single-node encryption guide](/docs/pgsql/admin/tde/) to run `vault.yml` and `pgsql-tde.yml`, then enable WAL encryption separately.

------

## Configuration

This example uses `cmdb.sql` to initialize an empty `meta` database. Remove [`baseline`](/docs/pgsql/config/db/#baseline) before updating an existing database to avoid recreating the `pigsty` and `pglog` schemas.

To deploy a Percona cluster, adjust these parameters:

```yaml
pg-meta:
  hosts:
    10.10.10.10: { pg_seq: 1, pg_role: primary }
  vars:
    pg_mode: pgtde
    pg_version: 19
    pg_cluster: pg-meta
    pg_users:
      - { name: dbuser_meta ,password: DBUser.Meta   ,pgbouncer: true ,roles: [dbrole_admin   ] ,comment: pgsql admin user }
      - { name: dbuser_view ,password: DBUser.Viewer ,pgbouncer: true ,roles: [dbrole_readonly] ,comment: read-only viewer  }
    pg_databases:
      - name: meta
        baseline: cmdb.sql
        comment: pigsty tde database
        schemas: [pigsty]
        extensions: [ vector, postgis, pg_tde ,pgaudit, { name: pg_stat_monitor, schema: monitor } ]
    pg_hba_rules:
      - { user: all ,db: all ,addr: intra ,auth: pwd ,title: 'everyone intranet access with password' ,order: 800 }
    pg_crontab: [ '00 01 * * * /pg/bin/pg-backup full' ] # Full backup at 1 AM daily

    # Percona PostgreSQL TDE kernel settings
    pg_packages: [ pgtde, pgsql-common ]
    pg_libs: 'pg_tde, pgaudit, pg_stat_statements, pg_stat_monitor, auto_explain'
```

Pigsty's `pgsql` repository module supplies the `pgtde` packages.
The legacy `percona` module is not required by this template.

Keep the principal key used for the backup. Patroni calls `/pg/bin/pg-tde-basebackup` to check `pg_tde.wal_requires_tde` and choose `fetch` or `stream`. The `pgtde` mode sets `checksum-page=n`. For encrypted WAL, protect the repository first and configure [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal). [Percona WAL encryption guide](https://docs.percona.com/pg-tde/wal-encryption.html) · [Restoring encrypted backups](https://docs.percona.com/pg-tde/how-to/restore-backups.html)


------

## Available Extensions

These examples come from an earlier PG18 package. [Query the target instance](/docs/pgsql/kernel/#extensions) for its installed versions.

| Extension | Version | Description |
|:----------|:--------|:------------|
| [address_standardizer](/ext/e/address_standardizer) | `3.5.7` | Parses an address into its elements. Usually supports address normalization for geocoding. |
| [address_standardizer_data_us](/ext/e/address_standardizer_data_us) | `3.5.7` | Address Standardizer US dataset example |
| [pg_repack](/ext/e/pg_repack) | `1.5.3` | Reorganize tables in PostgreSQL databases with minimal locks |
| [pg_stat_monitor](/ext/e/pg_stat_monitor) | `2.3.2` | Monitors PostgreSQL query performance. Based on the PostgreSQL contrib module pg_stat_statements. Provides aggregated statistics, client information, execution plans and plan details, and histogram information. |
| [pg_tde](/ext/e/pg_tde) | `2.2.1` | pg_tde access method |
| [pgaudit](/ext/e/pgaudit) | `18.0` | provides auditing functionality |
| [postgis](/ext/e/postgis) | `3.5.7` | PostGIS geometry and geography spatial types and functions |
| [postgis_raster](/ext/e/postgis_raster) | `3.5.7` | PostGIS raster types and functions |
| [postgis_sfcgal](/ext/e/postgis_sfcgal) | `3.5.7` | PostGIS SFCGAL functions |
| [postgis_tiger_geocoder](/ext/e/postgis_tiger_geocoder) | `3.5.7` | PostGIS tiger geocoder and reverse geocoder |
| [postgis_topology](/ext/e/postgis_topology) | `3.5.7` | PostGIS topology spatial types and functions |
| [set_user](/ext/e/set_user) | `4.2.0` | similar to SET ROLE but with added logging |
| [vector](/ext/e/vector) | `0.8.3` | vector data type and ivfflat and hnsw access methods |
{.full-width .wide .expand}

------

## Key Features

- **Transparent Data Encryption**: Provides data-at-rest encryption using the pg_tde extension
- **PostgreSQL versions**: PG19 or PG18, depending on the target platform
- **Enterprise Extensions**: Includes enterprise-grade features like pgaudit, pg_stat_monitor
- **Complete Ecosystem**: Supports popular extensions like pgvector, PostGIS

> **Note**: Currently in stable stage - thoroughly evaluate before production use.
