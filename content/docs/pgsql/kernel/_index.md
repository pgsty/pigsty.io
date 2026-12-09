---
title: PG Kernels
weight: 2200
description: How to use PostgreSQL kernel forks in Pigsty, such as Citus, Babelfish, IvorySQL, PolarDB, and more.
icon: fas fa-heart
module: [PGSQL]
categories: [Reference, Concept]
---

In Pigsty, you can replace the native PostgreSQL kernel with a variant that provides specialized features.

Pigsty supports multiple PostgreSQL kernels and compatibility branches within one operational framework.
These kernels provide compatibility layers, multi-master replication, graph queries, MPP warehousing, transparent encryption, and other features.

The level of Pigsty integration differs between kernels.
PostgreSQL, Citus, Babelfish, IvorySQL, PolarDB, AgensGraph, and pgEdge have defined templates and configuration procedures.
Cloudberry and Greenplum usually use `gpsql` mode.
For their MPP initialization and scale-out operations, upstream tools remain the preferred method.

| Kernel                                          | Key Feature                           | Description                                   |
|:------------------------------------------------|:--------------------------------------|:----------------------------------------------|
| [**PostgreSQL**](/docs/pgsql)                   | **Native kernel, full extension set** | Vanilla PostgreSQL with {{< param pgext_count >}} extensions        |
| [**Supabase**](/docs/pgsql/kernel/supabase)     | **Backend as a Service**              | PostgreSQL-based BaaS, Firebase alternative   |
| [**Citus**](/docs/pgsql/kernel/citus)           | **Horizontal scaling**                | Distributed PostgreSQL via native extension   |
| [**Babelfish**](/docs/pgsql/kernel/babelfish)   | **SQL Server compatible**             | SQL Server wire-protocol compatibility (PG17/18) |
| [**IvorySQL**](/docs/pgsql/kernel/ivorysql)     | **Oracle compatible**                 | Oracle syntax and PL/SQL compatibility        |
| [**OpenHalo**](/docs/pgsql/kernel/openhalo)     | **MySQL compatible**                  | MySQL wire-protocol compatibility             |
| [**Percona**](/docs/pgsql/kernel/percona)       | **Transparent data encryption**       | Percona distribution with pg_tde              |
| [**DocumentDB**](/docs/pgsql/kernel/documentdb) | **MongoDB compatibility** | DocumentDB and FerretDB provide the MongoDB wire protocol |
| [**OrioleDB**](/docs/pgsql/kernel/orioledb)     | **OLTP optimization**                 | UNDO-based storage engine with index-organized tables and S3 support                   |
| [**PolarDB**](/docs/pgsql/kernel/polardb)       | **Aurora-style RAC**                  | RAC, China-local compliance scenario          |
| [**Cloudberry**](/docs/pgsql/kernel/cloudberry) | **Open-source MPP warehouse**         | Cloudberry integrated through `gpsql` mode    |
| [**AgensGraph**](/docs/pgsql/kernel/agensgraph) | **Property graph + Cypher**           | Graph query capability inside PostgreSQL      |
| [**pgEdge**](/docs/pgsql/kernel/pgedge)         | **Spock multi-master replication**    | Distributed PostgreSQL for edge scenarios     |
{.full-width .wide .expand}

![PostgreSQL forks and compatible kernels](/img/pigsty/pg-forks.webp)

## Versions

Each template selects a PostgreSQL major and kernel package alias. The target repository determines the patch version. The table lists kernel baselines. Query the instance for installed versions and extensions.

Check the target instance's version and available extensions:

```sql
SELECT version();
SELECT count(*) FROM pg_available_extensions;
SELECT name, default_version, installed_version
FROM pg_available_extensions ORDER BY name;
```

| Kernel | Debian / Ubuntu | EL |
|:-------|:----------------|:---|
| [**PostgreSQL / Citus**](/docs/pgsql/kernel/citus) | Native PostgreSQL, PG18 baseline `18.7`; verify with `SELECT version()` | Native PostgreSQL, PG18 baseline `18.7`; verify with `SELECT version()` |
| [**IvorySQL**](/docs/pgsql/kernel/ivorysql) | `IvorySQL 6.0`, based on `PostgreSQL 19.0` | `IvorySQL 6.0`, based on `PostgreSQL 19.0` |
| [**Babelfish**](/docs/pgsql/kernel/babelfish) | `Babelfish 6.2.0`, supports PG17 / `PostgreSQL 18.6` | `Babelfish 6.2.0`, supports PG17 / `PostgreSQL 18.6` |
| [**PolarDB**](/docs/pgsql/kernel/polardb) | `PostgreSQL 17.10 (PolarDB 17.10.1.0 build accf02e2) on x86_64-linux-gnu` | `PostgreSQL 17.10 (PolarDB 17.10.1.0 build accf02e2) on x86_64-linux-gnu` |
| [**Percona**](/docs/pgsql/kernel/percona) | Percona Server for PostgreSQL 19.0.1 · `pg_tde` 2.3 | Percona Server for PostgreSQL 19.0.1 · `pg_tde` 2.3 (use PG18 on EL8) |
| [**OrioleDB**](/docs/pgsql/kernel/orioledb) | `OrioleDB 1.10.3`, based on `PostgreSQL 18.6` | `OrioleDB 1.10.3`, based on `PostgreSQL 18.6` |
| [**OpenHalo**](/docs/pgsql/kernel/openhalo) | OpenHalo 19.0.0 · PostgreSQL 19.0 · `aux_mysql` 2.0 | OpenHalo 19.0.0 · PostgreSQL 19.0 · `aux_mysql` 2.0 (EL9/10) |
| [**DocumentDB**](/docs/pgsql/kernel/documentdb) | Native PostgreSQL, PG18 baseline `18.7`; verify with `SELECT version()` | Native PostgreSQL, PG18 baseline `18.7`; verify with `SELECT version()` |
| [**AgensGraph**](/docs/pgsql/kernel/agensgraph) | `AgensGraph 2.18.6.1`, based on `PostgreSQL 18.6` | `AgensGraph 2.18.6.1`, based on `PostgreSQL 18.6` |
| [**pgEdge**](/docs/pgsql/kernel/pgedge) | `pgEdge 18.6-3PGSTY`, based on `PostgreSQL 18.6`, with `Spock 5.0.13` | `pgEdge 18.6-3PGSTY`, based on `PostgreSQL 18.6`, with `Spock 5.0.13` |
| [**Cloudberry**](/docs/pgsql/kernel/cloudberry) |  | `PostgreSQL 14.4 (Apache Cloudberry 2.0.0-incubating build 1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 11.5.0 20240719 (Red Hat 11.5.0-11), 64-bit` |
{.full-width .wide .expand}
