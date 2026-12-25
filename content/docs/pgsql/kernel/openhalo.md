---
title: openHalo
weight: 2110
description: MySQL wire-protocol compatibility on PostgreSQL 19
icon: fa-solid fa-sync
module: [PGSQL]
categories: [Concept]
---

OpenHalo 19 runs PostgreSQL 19.0 with a matching `aux_mysql` 2.0 extension for the MySQL wire protocol and SQL dialect. Pigsty provides the `openhalo-19` alias on EL 9/10, Debian 12/13, and Ubuntu 22.04/24.04/26.04 for x86_64 and aarch64.

The `openhalodb-14` package reports `openHalo 14.18` in SQL. The current template requires PG19. [Server versions](/docs/pgsql/kernel/#openhalo) · [OpenHalo 19.0.0 manual](https://doc.pg.center/openhalo/v19.0/)

## Quick Start

From the v4.7.0 source directory, generate and review the [`fork/halo` inventory](/docs/conf/mysql/), then deploy:

```bash
./configure -g -c fork/halo
./deploy.yml
```

## Cluster Config

The template installs `openhalodb-19` under `/usr/halo-19`, preloads `aux_mysql`, and creates the extension in the `postgres` database.

```yaml
pg_mode: mysql
pg_version: 19
pg_packages: [ openhalo-19, pgsql-common ]
pg_libs: 'aux_mysql, pg_stat_statements, auto_explain'
pg_databases:
  - { name: postgres, extensions: [aux_mysql] }
```

## Usage

PostgreSQL clients use port `5432`. MySQL clients use port `3306` and connect to the `postgres` database, where a MySQL database name maps to a PostgreSQL schema. Connect with the credentials for a user in your inventory:

### Client Access

```bash
psql -h 10.10.10.10 -U dbuser_meta -d meta
mysql -h 10.10.10.10 -P 3306 -u dbuser_meta -p
```

## Compatibility Parameters

The listener is enabled by default (`mysql.listener_on`). `mysql.port` defaults to `3306` and `mysql.listen_addresses` inherits PostgreSQL’s `listen_addresses`. Restart the server after changing these listener settings. `mysql.database` defaults to `postgres`. The template creates `aux_mysql` there so ordinary database users can connect over the MySQL protocol.

## Patch Notes

Run `SHOW openhalo.version` over PostgreSQL or `SELECT @@version_comment` over MySQL to verify the running OpenHalo 19.0.0 server. `mysql.halo_mysql_version` independently controls the MySQL compatibility version advertised to clients.

## Available Extensions

OpenHalo 19 implements the protocol and MySQL semantics in `aux_mysql`. Install the kernel and extension together, and rebuild and validate third-party C extensions against the matching OpenHalo headers. The [OpenHalo 19.0.0 manual](https://github.com/pgsty/openhalo/blob/v19.0.0/contrib/aux_mysql/README.md) documents listener settings and client compatibility.
