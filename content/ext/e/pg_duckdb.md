---
title: "pg_duckdb"
linkTitle: "pg_duckdb"
description: "DuckDB Embedded in Postgres"
weight: 2430
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/duckdb/pg_duckdb">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">duckdb/pg_duckdb</div>
    <div class="ext-card__desc">https://github.com/duckdb/pg_duckdb</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_duckdb-1.2.3.tar.gz curl-8.23.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_duckdb-1.2.3.tar.gz curl-8.23.0.tar.gz</div>
    <div class="ext-card__desc">pg_duckdb-1.2.3.tar.gz curl-8.23.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_duckdb`**](/ext/e/pg_duckdb) | `1.2.3` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2430  | [**`pg_duckdb`**](/ext/e/pg_duckdb) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `duckdb` |
{.ext-table .wide .expand}

| **Related** | [`pg_mooncake`](/ext/e/pg_mooncake) [`pg_ducklake`](/ext/e/pg_ducklake) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`pg_parquet`](/ext/e/pg_parquet) [`pg_lake`](/ext/e/pg_lake) [`pg_clickhouse`](/ext/e/pg_clickhouse) [`aws_s3`](/ext/e/aws_s3) [`file_fdw`](/ext/e/file_fdw) [`pg_bulkload`](/ext/e/pg_bulkload) [`columnar`](/ext/e/columnar) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`pg_mooncake`](/ext/e/pg_mooncake) |
{.ext-table .ext-table--rel}


> Embeds DuckDB 2.0.1. Preload required. Conflicts with duckdb_fdw.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_duckdb` | - |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_duckdb_$v` | - |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-duckdb` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el9.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el9.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el10.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| el10.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d12.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d12.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d13.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| d13.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u22.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u22.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u24.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u24.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u26.x86_64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
| u26.aarch64 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 | AVAIL PIGSTY 1.2.3 1 |
@ el9.x86_64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 26.9MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_duckdb_19-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.7MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_duckdb_19-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_duckdb_19-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_duckdb_19 pg_duckdb_19-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_duckdb_19-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 22.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 22.7MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 20.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-duckdb postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-19-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_duckdb_18 pg_duckdb_18-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.8MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_duckdb_18-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_duckdb_18 pg_duckdb_18-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.3MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_duckdb_18-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 26.9MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_duckdb_18-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_duckdb_18-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_duckdb_18-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_duckdb_18 pg_duckdb_18-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_duckdb_18-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 22.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 22.7MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 20.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-duckdb postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-18-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_duckdb_17 pg_duckdb_17-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_duckdb_17-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_duckdb_17 pg_duckdb_17-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.3MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_duckdb_17-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 27.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_duckdb_17-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_duckdb_17-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_duckdb_17-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_duckdb_17 pg_duckdb_17-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_duckdb_17-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 21.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 23.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 21.5MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-duckdb postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-17-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_duckdb_16 pg_duckdb_16-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_duckdb_16-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_duckdb_16 pg_duckdb_16-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.2MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_duckdb_16-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 27.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_duckdb_16-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_duckdb_16-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 28.0MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_duckdb_16-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_duckdb_16 pg_duckdb_16-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_duckdb_16-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 21.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 23.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 21.5MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-duckdb postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-16-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_duckdb_15 pg_duckdb_15-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 24.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_duckdb_15-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_duckdb_15 pg_duckdb_15-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 21.2MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_duckdb_15-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el9.x86_64.rpm pigsty 1.2.3 27.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_duckdb_15-1.2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el9.aarch64.rpm pigsty 1.2.3 24.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_duckdb_15-1.2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el10.x86_64.rpm pigsty 1.2.3 27.9MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_duckdb_15-1.2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_duckdb_15 pg_duckdb_15-1.2.3-1PGSTY.el10.aarch64.rpm pigsty 1.2.3 25.7MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_duckdb_15-1.2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb pigsty 1.2.3 21.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb pigsty 1.2.3 18.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb pigsty 1.2.3 21.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb pigsty 1.2.3 19.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb pigsty 1.2.3 23.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb pigsty 1.2.3 21.5MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb pigsty 1.2.3 22.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb pigsty 1.2.3 21.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb pigsty 1.2.3 23.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-duckdb postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb pigsty 1.2.3 22.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-duckdb/postgresql-15-pg-duckdb_1.2.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_duckdb` using `pig build`:

```bash
pig build pkg pg_duckdb         # build RPM / DEB packages
```


## Install

You can install `pg_duckdb` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_duckdb
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_duckdb -v 19  # PG 19
pig ext install -y pg_duckdb -v 18  # PG 18
pig ext install -y pg_duckdb -v 17  # PG 17
pig ext install -y pg_duckdb -v 16  # PG 16
pig ext install -y pg_duckdb -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_duckdb_19       # PG 19
dnf install -y pg_duckdb_18       # PG 18
dnf install -y pg_duckdb_17       # PG 17
dnf install -y pg_duckdb_16       # PG 16
dnf install -y pg_duckdb_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-duckdb   # PG 19
apt install -y postgresql-18-pg-duckdb   # PG 18
apt install -y postgresql-17-pg-duckdb   # PG 17
apt install -y postgresql-16-pg-duckdb   # PG 16
apt install -y postgresql-15-pg-duckdb   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_duckdb'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_duckdb";
```

## Usage

Sources:

- [README.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/README.md)
- [pg_duckdb.control](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/pg_duckdb.control)
- [sql/pg_duckdb--1.2.2--1.2.3.sql](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/sql/pg_duckdb--1.2.2--1.2.3.sql)
- [docs/settings.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/settings.md)
- [docs/foreign_tables.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/foreign_tables.md)
- [docs/transactions.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/transactions.md)
- [docs/gotchas_and_syntax.md](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/docs/gotchas_and_syntax.md)

`pg_duckdb` 1.2.3 embeds DuckDB 2.0.1 for analytical queries over PostgreSQL tables and external files. Install files matching the server major; upstream provides PostgreSQL 14–19 support. It requires cluster preload and is not relocatable.

### Enable and Query

Add the library to the existing setting and restart PostgreSQL:

```ini
shared_preload_libraries = 'pg_duckdb'
```

As a superuser, install it and inspect a representative query:

```sql
CREATE EXTENSION pg_duckdb;
CREATE TABLE orders (category text, amount numeric);
INSERT INTO orders VALUES ('a', 10), ('a', 20), ('b', 5);
SET duckdb.force_execution = true;
EXPLAIN SELECT category, sum(amount) FROM orders GROUP BY category;
SELECT category, sum(amount) FROM orders GROUP BY category;
SET duckdb.force_execution = false;
```

DuckDB-only functions and remote operations can select DuckDB automatically. `read_parquet`, `read_csv` and `read_json` read external files; `duckdb.create_simple_secret` configures storage credentials.

### Foreign Tables in 1.2.3

The SQL upgrade creates a `duckdb` foreign server and grants its usage to PUBLIC. Read-only foreign tables support Parquet, CSV and JSON, with a required location and optional format/reader options:

```sql
CREATE FOREIGN TABLE external_orders (
  category text,
  amount double precision
) SERVER duckdb OPTIONS (location 's3://example-bucket/orders.parquet');
SELECT * FROM external_orders;
```

An empty column list requests schema inference and accesses the location during creation; explicitly declared columns avoid that inference access. File access and secrets are resolved for the querying role. SQL table privileges alone do not grant remote credentials. Restrict both database privileges and the external storage permissions.

### Configuration and Boundaries

`duckdb.postgres_role` controls who may execute DuckDB and manage its secrets; by default only superusers may do so. Local filesystem access also depends on PostgreSQL server-file roles and DuckDB settings. Grant membership deliberately and keep secrets out of shared query history.

`duckdb.async_threads` controls asynchronous I/O separately from worker threads: the default is -1 and zero disables its pool. `duckdb.ieee_floating_point_ops` defaults to false. On PostgreSQL 15 and later, the reserved settings prefix rejects unknown DuckDB settings; obsolete startup options can prevent a session from starting.

A transaction must not write both PostgreSQL and DuckDB tables or mix DDL for both engines. Keep `duckdb.unsafe_allow_mixed_transactions` disabled; partial commits can otherwise break consistency. DuckDB execution inside PostgreSQL functions remains disabled by default because its unsafe mode can crash.

### Upgrade

Install matching libraries, follow preload restart requirements, then update the extension in each database. Version 1.2.3 renames the type `duckdb.json` to `duckdb.any_json`; review dependent SQL. An existing foreign server named `duckdb` blocks the upgrade: resolve that name conflict before running the SQL update. Package availability and upstream release availability are separate.
