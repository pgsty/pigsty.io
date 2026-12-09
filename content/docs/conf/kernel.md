---
title: demo/kernel
weight: 1035
description: Ten-node PostgreSQL kernel matrix demo configuration
icon: fa-solid fa-microchip
categories: [Reference]
---

The `demo/kernel` template demonstrates the PostgreSQL kernels and compatible branches that Pigsty supports.
Use it to validate features and compare kernel behavior.
Do not use this demonstration template for production.


--------

## Overview

- Config Name: `demo/kernel`
- Node Count: 10 nodes, with one node also hosting INFRA/ETCD and `pg-citus`
- Description: PostgreSQL kernel matrix demo covering Citus, IvorySQL, Babelfish, PolarDB, Percona TDE, OrioleDB, OpenHalo, DocumentDB, AgensGraph, and pgEdge
- OS Distro: depends on actual package support for each kernel
- OS Arch: depends on actual package support for each kernel
- Related: [`pgsql`](/docs/conf/pgsql/), [`mssql`](/docs/conf/mssql/), [`mongo`](/docs/conf/mongo/)

Usage:

```bash
./configure -c demo/kernel
```

> Note: This is a fixed-IP demo template. Adjust node addresses for your actual environment after generation.


--------

## Content

Source: [`pigsty/conf/demo/kernel.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/kernel.yml)

{{< include file="yaml/demo/kernel.yml" code=true lang="yaml" >}}


--------

## Explanation

This template uses single-node clusters to show the minimum viable configuration for different kernels:

- `pg-citus`: PostgreSQL 19 + Citus (set this cluster’s `pg_version` to `18` on EL8)
- `pg-ivory`: IvorySQL 6.0 (PostgreSQL 19)
- `pg-mssql`: Babelfish (PostgreSQL 18)
- `pg-polar`: PolarDB for PostgreSQL, compatible with PostgreSQL 17
- `pg-tde`: Percona PostgreSQL 19 with `pg_tde` (use PG18 on EL8)
- `pg-oriole`: OrioleDB with PostgreSQL 16, 17, and 18 support. The current demonstration defaults to PG18.
- `pg-mysql`: OpenHalo (PostgreSQL 19)
- `pg-mongo`: DocumentDB backend for PostgreSQL Mongo mode, default PostgreSQL 18
- `pg-agens`: AgensGraph 2.18, compatible with PostgreSQL 18
- `pg-edge`: pgEdge, compatible with PostgreSQL 18

**Notes**:
- Package support varies by kernel, OS, and architecture. Confirm the target repository is available before deployment.
- This template has permissive access rules for demonstrations.
  For production, use a dedicated kernel template and restrict HBA and password policies.
