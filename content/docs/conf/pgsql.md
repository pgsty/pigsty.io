---
title: pgsql
weight: 410
description: Native PostgreSQL with PG18 by default and PG19 in the stable repositories
icon: fa-brands fa-linux
categories: [Reference]
---

`fork/pgsql` uses native PostgreSQL and defaults to PG18. The package aliases cover PG15–18 on EL8 and PG15–19 on the other supported platforms. See the [`pg19` template](/docs/conf/pg19/) for a single-node PG19 example.

--------

## Overview

- Config name: `pgsql` (explicit path: `fork/pgsql`)
- Node Count: Single node
- Description: Native PostgreSQL kernel configuration template
- OS Distro: `el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`
- Related: [`meta`](/docs/conf/meta/)

Usage:

```bash
./configure -c pgsql [-i <primary_ip>]
```

To specify a non-default PostgreSQL version (e.g., 16):

```bash
./configure -c pgsql -v 16
```


--------

## Content

Source: [`pigsty/conf/fork/pgsql.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgsql.yml)

{{< include file="yaml/fork/pgsql.yml" code=true lang="yaml" >}}

--------

## Explanation

**Version Support**:
- PostgreSQL 18 (default)
- PostgreSQL 17, 16, 15 (`fork/pgsql` enables `timescaledb` and supports PG 15–18 directly, not PG 19; use `./configure -c pg19` for PostgreSQL 19)

**Use Cases**:
- Running native PostgreSQL with `postgis`, `timescaledb`, `pgvector`, and `pg_wait_sampling` preconfigured
- Need the widest extension support
- Standard production deployment or kernel comparison against other `fork/` templates

**Differences from `meta`**:
- `fork/pgsql` installs and preloads `timescaledb` and `pg_wait_sampling` (`pg_libs: 'timescaledb, pg_stat_statements, auto_explain, pg_wait_sampling'`) and creates `timescaledb` in the `meta` database; `meta` installs only `postgis` and `pgvector`
- Because it enables `timescaledb`, `fork/pgsql` supports PostgreSQL 15–18 (not PG 19; use [`pg19`](/docs/conf/pg19/) for PG 19)
- `fork/pgsql` omits the `app` (Docker / pgAdmin) group and extra demo defaults from `meta`, focusing on a baseline native PostgreSQL kernel setup
