---
title: "pg_mooncake"
linkTitle: "pg_mooncake"
description: "Read-only columnstore mirrors of PostgreSQL tables"
weight: 2440
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgsty/pg_mooncake">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgsty/pg_mooncake</div>
    <div class="ext-card__desc">https://github.com/pgsty/pg_mooncake</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_mooncake-0.3.5-source.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_mooncake-0.3.5-source.tar.gz</div>
    <div class="ext-card__desc">pg_mooncake-0.3.5-source.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_mooncake`**](/ext/e/pg_mooncake) | `0.3.5` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2440  | [**`pg_mooncake`**](/ext/e/pg_mooncake) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_ducklake`](/ext/e/pg_ducklake) [`columnar`](/ext/e/columnar) [`citus_columnar`](/ext/e/citus_columnar) [`pg_lake`](/ext/e/pg_lake) [`pg_parquet`](/ext/e/pg_parquet) [`orioledb`](/ext/e/orioledb) [`storage_engine`](/ext/e/storage_engine) [`pg_sorted_heap`](/ext/e/pg_sorted_heap) [`duckdb_fdw`](/ext/e/duckdb_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires pg_duckdb ≥1.2.3 and scanner 0.0.6.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.5` | {{< pgvers "19,18,17,16,15" >}} | `pg_mooncake` | `pg_duckdb` |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.5` | {{< pgvers "19,18,17,16,15" >}} | `pg_mooncake_$v` | `pg_duckdb_$v` |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-mooncake` | `postgresql-$v-pg-duckdb` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el9.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| el9.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| el10.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| el10.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d12.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d12.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d13.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| d13.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u22.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u22.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u24.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u24.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u26.x86_64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
| u26.aarch64 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 | AVAIL PIGSTY 0.3.5 1 |
@ el9.x86_64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_mooncake_19-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_mooncake_19-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_mooncake_19-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_mooncake_19 pg_mooncake_19-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_mooncake_19-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-mooncake postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-19-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_mooncake_18 pg_mooncake_18-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 16.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_mooncake_18-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_mooncake_18 pg_mooncake_18-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_mooncake_18-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_mooncake_18-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_mooncake_18-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_mooncake_18-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_mooncake_18 pg_mooncake_18-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_mooncake_18-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-mooncake postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-18-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_mooncake_17 pg_mooncake_17-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 19.0MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_mooncake_17-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_mooncake_17 pg_mooncake_17-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_mooncake_17-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_mooncake_17-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_mooncake_17-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_mooncake_17-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_mooncake_17 pg_mooncake_17-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_mooncake_17-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-mooncake postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-17-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_mooncake_16 pg_mooncake_16-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 16.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_mooncake_16-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_mooncake_16 pg_mooncake_16-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_mooncake_16-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_mooncake_16-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_mooncake_16-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_mooncake_16-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_mooncake_16 pg_mooncake_16-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_mooncake_16-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-mooncake postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-16-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_mooncake_15 pg_mooncake_15-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 16.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_mooncake_15-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_mooncake_15 pg_mooncake_15-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 14.7MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_mooncake_15-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el9.x86_64.rpm pigsty 0.3.5 14.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_mooncake_15-0.3.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el9.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_mooncake_15-0.3.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el10.x86_64.rpm pigsty 0.3.5 14.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_mooncake_15-0.3.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_mooncake_15 pg_mooncake_15-0.3.5-1PGSTY.el10.aarch64.rpm pigsty 0.3.5 14.2MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_mooncake_15-0.3.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb pigsty 0.3.5 13.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb pigsty 0.3.5 11.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb pigsty 0.3.5 13.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb pigsty 0.3.5 13.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb pigsty 0.3.5 13.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-mooncake postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb pigsty 0.3.5 13.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-mooncake/postgresql-15-pg-mooncake_0.3.5-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_mooncake` using `pig build`:

```bash
pig build pkg pg_mooncake         # build RPM / DEB packages
```


## Install

You can install `pg_mooncake` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_mooncake
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_mooncake -v 19  # PG 19
pig ext install -y pg_mooncake -v 18  # PG 18
pig ext install -y pg_mooncake -v 17  # PG 17
pig ext install -y pg_mooncake -v 16  # PG 16
pig ext install -y pg_mooncake -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_mooncake_19       # PG 19
dnf install -y pg_mooncake_18       # PG 18
dnf install -y pg_mooncake_17       # PG 17
dnf install -y pg_mooncake_16       # PG 16
dnf install -y pg_mooncake_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-mooncake   # PG 19
apt install -y postgresql-18-pg-mooncake   # PG 18
apt install -y postgresql-17-pg-mooncake   # PG 17
apt install -y postgresql-16-pg-mooncake   # PG 16
apt install -y postgresql-15-pg-mooncake   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_duckdb, pg_mooncake'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_mooncake" CASCADE;  -- requires: pg_duckdb
```

## Usage

Sources:

- [PGSTY pg_mooncake](https://github.com/pgsty/pg_mooncake)
- [pg_duckdb 1.2.3](https://github.com/duckdb/pg_duckdb/blob/v1.2.3/sql/pg_duckdb--1.2.2--1.2.3.sql)
- [0.3.4 setup and upgrades](https://github.com/pgsty/pg_mooncake/blob/v0.3.4/README.md)
- [0.3.4 SQL procedures](https://github.com/pgsty/pg_mooncake/blob/v0.3.4/src/functions.rs)
- [0.3.4 dependency guard](https://github.com/pgsty/pg_mooncake/blob/v0.3.4/src/sql/bootstrap.sql)
- [0.3.4 release](https://github.com/pgsty/pg_mooncake/releases/tag/v0.3.4)

`pg_mooncake` maintains read-only columnstore mirrors of PostgreSQL tables through logical replication into Arrow and Parquet/Iceberg storage. The local PGSTY 0.3.5 candidate supports PostgreSQL 15–19 and requires `pg_duckdb` 1.2.3 or later with scanner 0.0.6. Match the scanner to the platform and embedded DuckDB version. The reference build uses DuckDB 2.0.1. The linked 0.3.4 release describes the previous public version.

### Configure and Enable

An administrator must retain existing preload entries, add both libraries in this order and restart PostgreSQL:

```ini
shared_preload_libraries = 'pg_duckdb,pg_mooncake'
wal_level = logical
duckdb.allow_unsigned_extensions = true
mooncake.extension_repository = '/usr/pgsql-17/share/extension/pg_mooncake'
```

Use the absolute directory from the target server's `pg_config --sharedir`, followed by `/extension/pg_mooncake`; the example is an EL PostgreSQL 17 path. The local scanner works with community extensions disabled. Install using a superuser in a fresh session:

```sql
CREATE EXTENSION pg_mooncake CASCADE;
```

The dependency version is checked. Configure enough replication slots, WAL senders and workers. Source connections need authentication, table access and replication/publication privileges.

### Mirror and Inspect

Run mirror creation as a standalone command in a writable session, after source DDL commits:

```sql
CREATE TABLE trades (id bigint PRIMARY KEY, symbol text, price real);
CALL mooncake.create_table('trades_analytics', 'trades');
INSERT INTO trades VALUES (1, 'AMZN', 207), (2, 'AMZN', 210);
SELECT symbol, avg(price) FROM trades_analytics GROUP BY symbol;
SELECT * FROM mooncake.list_tables();
CALL mooncake.create_snapshot('trades_analytics');
CALL mooncake.optimize_table('trades_analytics', 'full');
```

Write to the source table; the mirror is not writable. Use the `src_uri` argument for a remote source. Fresh reads and snapshots use the source server's WAL position. External Iceberg readers see published snapshots, while local queries can also see buffered data.

### Durability and Upgrades

The 0.3.5 package includes direct upgrades from 0.3.0 through 0.3.4. Complete the 0.3.0 WAL precautions below before switching binaries. Back up the databases and mirror storage. Install the matching packages, check `mooncake.extension_repository` and restart PostgreSQL. Update older `pg_duckdb` installations in each database, then refresh scanner 0.0.6 in each cache once sessions using the old scanner have exited. Skip the first statement when the dependency is already at 1.2.3 or a newer compatible version.

```sql
ALTER EXTENSION pg_duckdb UPDATE TO '1.2.3';
SELECT duckdb.raw_query(format('FORCE INSTALL mooncake FROM %L', current_setting('mooncake.extension_repository')));
```

Reconnect before updating the mirror extension and checking both SQL versions.

```sql
ALTER EXTENSION pg_mooncake UPDATE TO '0.3.5';
SELECT extname, extversion FROM pg_extension WHERE extname IN ('pg_mooncake', 'pg_duckdb');
```

Take a fresh snapshot of every mirror before using it for backup or migration. From the WAL-based 0.3.0, first stop source writers, compare every mirror against its source, and verify snapshots under the old binaries. Stop PostgreSQL cleanly and preserve complete storage backups and the old `_wal` offline before starting the new worker. Follow the tagged per-database procedure; a new snapshot cannot recover old WAL already lost. Rebuild unverifiable mirrors from authoritative sources.

### Storage and Lifecycle

For physical backups or streaming standbys, set `mooncake.data_directory` outside `PGDATA` before creating mirrors, give each instance private storage and back it up separately. Logical dumps do not preserve Moonlink data or replication state. Protect source connection strings and metadata files.

Before renaming or dropping a database with mirrors, drop its mirrors, commit and run `SELECT mooncake._reconcile_drops()` while the worker is available. Existing leaf partitions receive full replica identity during setup; later partition changes require separate handling. Monitor slot lag and retained WAL, and verify cleanup before discarding source data.

### Exporting rows in 0.3.5

The local candidate supports direct `COPY TO` from a mirror. Restore exported rows into a writable table with compatible columns. Mirrors reject `COPY FROM`. For disaster recovery, restore the sources and recreate the mirrors.

```sql
COPY trades_analytics (id, symbol, price) TO STDOUT WITH (FORMAT csv, HEADER);
```
