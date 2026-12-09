---
title: "pg_stat_ch"
linkTitle: "pg_stat_ch"
description: "Export PostgreSQL query telemetry to ClickHouse"
weight: 6020
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/ClickHouse/pg_stat_ch">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">ClickHouse/pg_stat_ch</div>
    <div class="ext-card__desc">https://github.com/ClickHouse/pg_stat_ch</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_stat_ch-0.4.3.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_stat_ch-0.4.3.tar.gz</div>
    <div class="ext-card__desc">pg_stat_ch-0.4.3.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_stat_ch`**](/ext/e/pg_stat_ch) | `0.4.3` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6020  | [**`pg_stat_ch`**](/ext/e/pg_stat_ch) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_clickhouse`](/ext/e/pg_clickhouse) [`pg_stat_monitor`](/ext/e/pg_stat_monitor) [`pgmonitor`](/ext/e/pgmonitor) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`pgsentinel`](/ext/e/pgsentinel) [`pgnodemx`](/ext/e/pgnodemx) [`pg_duckdb`](/ext/e/pg_duckdb) [`system_stats`](/ext/e/system_stats) [`pg_profile`](/ext/e/pg_profile) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 0.4; preload.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.3` | {{< pgvers "19,18,17,16" >}} | `pg_stat_ch` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.3` | {{< pgvers "19,18,17,16" >}} | `pg_stat_ch_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.3` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-stat-ch` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | AVAIL PIGSTY 0.4.3 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_stat_ch_19 pg_stat_ch_19-0.4.3-1PGSTY.el9.x86_64.rpm pigsty 0.4.3 6.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_stat_ch_19-0.4.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_stat_ch_19 pg_stat_ch_19-0.4.3-1PGSTY.el9.aarch64.rpm pigsty 0.4.3 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_stat_ch_19-0.4.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_stat_ch_19 pg_stat_ch_19-0.4.3-1PGSTY.el10.x86_64.rpm pigsty 0.4.3 6.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_stat_ch_19-0.4.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_stat_ch_19 pg_stat_ch_19-0.4.3-1PGSTY.el10.aarch64.rpm pigsty 0.4.3 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_stat_ch_19-0.4.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb pigsty 0.4.3 7.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb pigsty 0.4.3 6.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb pigsty 0.4.3 7.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb pigsty 0.4.3 6.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb pigsty 0.4.3 6.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb pigsty 0.4.3 5.6MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb pigsty 0.4.3 6.0MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb pigsty 0.4.3 5.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb pigsty 0.4.3 6.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-ch postgresql-19-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb pigsty 0.4.3 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-19-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_stat_ch_18 pg_stat_ch_18-0.4.0-2PGSTY.el8.x86_64.rpm pigsty 0.4.0 10.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_stat_ch_18-0.4.0-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_stat_ch_18 pg_stat_ch_18-0.4.0-2PGSTY.el8.aarch64.rpm pigsty 0.4.0 10.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_stat_ch_18-0.4.0-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_stat_ch_18 pg_stat_ch_18-0.4.3-1PGSTY.el9.x86_64.rpm pigsty 0.4.3 6.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_stat_ch_18-0.4.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_stat_ch_18 pg_stat_ch_18-0.4.3-1PGSTY.el9.aarch64.rpm pigsty 0.4.3 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_stat_ch_18-0.4.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_stat_ch_18 pg_stat_ch_18-0.4.3-1PGSTY.el10.x86_64.rpm pigsty 0.4.3 6.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_stat_ch_18-0.4.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_stat_ch_18 pg_stat_ch_18-0.4.3-1PGSTY.el10.aarch64.rpm pigsty 0.4.3 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_stat_ch_18-0.4.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb pigsty 0.4.3 7.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb pigsty 0.4.3 6.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb pigsty 0.4.3 7.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb pigsty 0.4.3 6.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb pigsty 0.4.3 6.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb pigsty 0.4.3 5.6MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb pigsty 0.4.3 6.0MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb pigsty 0.4.3 5.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb pigsty 0.4.3 6.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-ch postgresql-18-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb pigsty 0.4.3 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-18-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_stat_ch_17 pg_stat_ch_17-0.4.0-2PGSTY.el8.x86_64.rpm pigsty 0.4.0 10.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_stat_ch_17-0.4.0-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_stat_ch_17 pg_stat_ch_17-0.4.0-2PGSTY.el8.aarch64.rpm pigsty 0.4.0 10.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_stat_ch_17-0.4.0-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_stat_ch_17 pg_stat_ch_17-0.4.3-1PGSTY.el9.x86_64.rpm pigsty 0.4.3 6.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_stat_ch_17-0.4.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_stat_ch_17 pg_stat_ch_17-0.4.3-1PGSTY.el9.aarch64.rpm pigsty 0.4.3 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_stat_ch_17-0.4.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_stat_ch_17 pg_stat_ch_17-0.4.3-1PGSTY.el10.x86_64.rpm pigsty 0.4.3 6.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_stat_ch_17-0.4.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_stat_ch_17 pg_stat_ch_17-0.4.3-1PGSTY.el10.aarch64.rpm pigsty 0.4.3 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_stat_ch_17-0.4.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb pigsty 0.4.3 7.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb pigsty 0.4.3 6.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb pigsty 0.4.3 7.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb pigsty 0.4.3 6.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb pigsty 0.4.3 6.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb pigsty 0.4.3 5.6MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb pigsty 0.4.3 6.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb pigsty 0.4.3 5.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb pigsty 0.4.3 6.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-ch postgresql-17-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb pigsty 0.4.3 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-17-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_stat_ch_16 pg_stat_ch_16-0.4.0-2PGSTY.el8.x86_64.rpm pigsty 0.4.0 10.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_stat_ch_16-0.4.0-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_stat_ch_16 pg_stat_ch_16-0.4.0-2PGSTY.el8.aarch64.rpm pigsty 0.4.0 10.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_stat_ch_16-0.4.0-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_stat_ch_16 pg_stat_ch_16-0.4.3-1PGSTY.el9.x86_64.rpm pigsty 0.4.3 6.4MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_stat_ch_16-0.4.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_stat_ch_16 pg_stat_ch_16-0.4.3-1PGSTY.el9.aarch64.rpm pigsty 0.4.3 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_stat_ch_16-0.4.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_stat_ch_16 pg_stat_ch_16-0.4.3-1PGSTY.el10.x86_64.rpm pigsty 0.4.3 6.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_stat_ch_16-0.4.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_stat_ch_16 pg_stat_ch_16-0.4.3-1PGSTY.el10.aarch64.rpm pigsty 0.4.3 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_stat_ch_16-0.4.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb pigsty 0.4.3 7.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb pigsty 0.4.3 6.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb pigsty 0.4.3 7.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb pigsty 0.4.3 6.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb pigsty 0.4.3 6.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb pigsty 0.4.3 5.6MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb pigsty 0.4.3 6.0MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb pigsty 0.4.3 5.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb pigsty 0.4.3 6.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-ch postgresql-16-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb pigsty 0.4.3 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-stat-ch/postgresql-16-pg-stat-ch_0.4.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_stat_ch` using `pig build`:

```bash
pig build pkg pg_stat_ch         # build RPM / DEB packages
```


## Install

You can install `pg_stat_ch` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_stat_ch
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_stat_ch -v 19  # PG 19
pig ext install -y pg_stat_ch -v 18  # PG 18
pig ext install -y pg_stat_ch -v 17  # PG 17
pig ext install -y pg_stat_ch -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_stat_ch_19       # PG 19
dnf install -y pg_stat_ch_18       # PG 18
dnf install -y pg_stat_ch_17       # PG 17
dnf install -y pg_stat_ch_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-stat-ch   # PG 19
apt install -y postgresql-18-pg-stat-ch   # PG 18
apt install -y postgresql-17-pg-stat-ch   # PG 17
apt install -y postgresql-16-pg-stat-ch   # PG 16
```


**Preload**:

```ini
shared_preload_libraries = 'pg_stat_ch'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_stat_ch";
```

## Usage

Sources:

- [PGXN metadata](https://api.pgxn.org/dist/pg_stat_ch/0.4.3/META.json)
- [Official README](https://api.pgxn.org/src/pg_stat_ch/pg_stat_ch-0.4.3/README.md)
- [Control file](https://api.pgxn.org/src/pg_stat_ch/pg_stat_ch-0.4.3/pg_stat_ch.control)
- [Installation guide](https://api.pgxn.org/src/pg_stat_ch/pg_stat_ch-0.4.3/INSTALL.md)

`pg_stat_ch` captures per-query PostgreSQL execution telemetry and exports raw events to ClickHouse through a shared-memory queue and background worker. The upstream project positions it as a raw-event alternative to `pg_stat_statements`, with aggregation and dashboards handled in ClickHouse instead of PostgreSQL.

```sql
CREATE EXTENSION pg_stat_ch;
```

### Required Setup

`pg_stat_ch` must be preloaded and pointed at a ClickHouse database:

```conf
shared_preload_libraries = 'pg_stat_ch'
track_io_timing = on

pg_stat_ch.clickhouse_host = 'localhost'
pg_stat_ch.clickhouse_port = 9000
pg_stat_ch.clickhouse_database = 'pg_stat_ch'
pg_stat_ch.clickhouse_use_tls = on
pg_stat_ch.clickhouse_skip_tls_verify = off
```

The README lists PostgreSQL 16–18 as fully supported, while this release adds PostgreSQL 19 to its development configuration. Distribution `0.4.3` retains SQL/control version `0.4`. Preload changes require a server restart; create the extension as a superuser after the library has loaded.

### SQL API

- `pg_stat_ch_version()` returns the extension version.
- `pg_stat_ch_stats()` exposes queue and exporter counters.
- `pg_stat_ch_reset()` clears queue counters.
- `pg_stat_ch_flush()` triggers an immediate export flush.

```sql
SELECT pg_stat_ch_version();
SELECT * FROM pg_stat_ch_stats();
SELECT pg_stat_ch_flush();
```

### Important GUCs

- `pg_stat_ch.enabled` toggles collection.
- `pg_stat_ch.queue_capacity` and `pg_stat_ch.string_area_size` size the shared-memory buffers.
- `pg_stat_ch.flush_interval_ms` and `pg_stat_ch.batch_max` control exporter cadence and batch size.
- `pg_stat_ch.log_min_elevel` controls which errors are captured.

### What Gets Captured

- Query timing, row counts, buffer usage, WAL usage, and CPU time.
- DML, DDL, and utility statements.
- SQLSTATE and error levels.
- JIT metrics on PostgreSQL 15+.
- Parallel worker stats on PostgreSQL 18+.
- Application name, client IP, and query text up to the upstream truncation limit.

Release `0.3.6` replaces the normalize cache with a queryId-keyed LRU cache and replaces the OpenTelemetry SDK with a direct-protobuf exporter plus sampling support. Existing SQL usage remains centered on the event tables, summary views, and reset/version helper functions above.

### Distribution 0.4.3

The `0.4.3` README raises the default `pg_stat_ch.queue_capacity` to `131072`, sets `flush_interval_ms` to `500`, and caps `batch_max` at the queue capacity. Manual ClickHouse setup now creates the `pg_stat_ch` database and applies the Goose migrations. Queries use the `ts` column for the recent-event window.

### Caveats

- The design intentionally drops events on queue overflow instead of blocking the foreground query path.
- ClickHouse schema creation is a required part of setup; upstream quickstart scripts preload it automatically, but manual deployments must load the schema separately.
- Distribution 0.4.3 fixes error-capture crashes, allocation bounds, string splitting and queue-lock cleanup. SQL version 0.4 alone does not identify these binary fixes; replace the matching library and restart preloaded servers.
