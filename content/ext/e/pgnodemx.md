---
title: "pgnodemx"
linkTitle: "pgnodemx"
description: "Capture node OS metrics via SQL queries"
weight: 6450
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgnodemx/pgnodemx">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgnodemx/pgnodemx</div>
    <div class="ext-card__desc">https://github.com/pgnodemx/pgnodemx</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgnodemx-2.0.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgnodemx-2.0.1.tar.gz</div>
    <div class="ext-card__desc">pgnodemx-2.0.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgnodemx`**](/ext/e/pgnodemx) | `2.0.1` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6450  | [**`pgnodemx`**](/ext/e/pgnodemx) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 6460  | [**`pg_proctab`**](/ext/e/pg_proctab) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`system_stats`](/ext/e/system_stats) [`pgmonitor`](/ext/e/pgmonitor) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pgsentinel`](/ext/e/pgsentinel) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pg_stat_kcache`](/ext/e/pg_stat_kcache) [`pgmeminfo`](/ext/e/pgmeminfo) [`pgbouncer_fdw`](/ext/e/pgbouncer_fdw) [`pgpool_adm`](/ext/e/pgpool_adm) [`pgexporter_ext`](/ext/e/pgexporter_ext) [`pg_statvfs`](/ext/e/pg_statvfs) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`pg_proctab`](/ext/e/pg_proctab) |
{.ext-table .ext-table--rel}


> Preload; Pigsty fixes unavailable cgroups.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgnodemx` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgnodemx_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgnodemx` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| el9.x86_64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| el9.aarch64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| el10.x86_64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| el10.aarch64 | AVAIL PIGSTY 2.0.1 1 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 | AVAIL PGDG 2.0.1 8 |
| d12.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| d12.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| d13.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| d13.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u22.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u22.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u24.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u24.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u26.x86_64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
| u26.aarch64 | AVAIL PGDG 2.0.1 2 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 | AVAIL PGDG 2.0.1 4 |
@ el9.x86_64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el9.x86_64.rpm pigsty 2.0.1 106.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgnodemx_19-2.0.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el9.aarch64.rpm pigsty 2.0.1 106.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgnodemx_19-2.0.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el10.x86_64.rpm pigsty 2.0.1 106.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgnodemx_19-2.0.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgnodemx_19 pgnodemx_19-2.0.1-2PGSTY.el10.aarch64.rpm pigsty 2.0.1 106.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgnodemx_19-2.0.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_amd64.deb pigsty 2.0.1 97.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_arm64.deb pigsty 2.0.1 96.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_amd64.deb pigsty 2.0.1 97.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 94.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_arm64.deb pigsty 2.0.1 96.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_amd64.deb pigsty 2.0.1 103.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_arm64.deb pigsty 2.0.1 103.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_amd64.deb pigsty 2.0.1 101.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_arm64.deb pigsty 2.0.1 101.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_amd64.deb pigsty 2.0.1 100.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgnodemx postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_arm64.deb pigsty 2.0.1 101.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-19-pgnodemx_2.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 105.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgnodemx_18-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 41.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgnodemx_18-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 46.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 104.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgnodemx_18-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 45.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 41.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgnodemx_18-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 47.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 47.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 47.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 105.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgnodemx_18-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 46.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 46.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 41.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgnodemx_18-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgnodemx_18-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 41.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 41.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgnodemx_18-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 47.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 105.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgnodemx_18-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 42.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 42.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgnodemx_18-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgnodemx_18-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 41.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgnodemx_18 pgnodemx_18-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgnodemx_18-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 94.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 83.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 94.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 83.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 95.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 94.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 89.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 94.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 93.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 88.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 87.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 93.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 87.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 93.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 87.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 93.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-18-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgnodemx postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 87.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-18-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 47.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 105.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgnodemx_17-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 41.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgnodemx_17-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 46.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 104.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgnodemx_17-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 45.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 41.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgnodemx_17-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 47.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 47.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 47.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgnodemx_17-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 46.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 41.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgnodemx_17-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgnodemx_17-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 41.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 41.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgnodemx_17-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 105.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgnodemx_17-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 46.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 42.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 42.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgnodemx_17-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgnodemx_17-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgnodemx_17 pgnodemx_17-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgnodemx_17-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 84.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 83.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 84.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 95.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 83.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 103.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 96.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 102.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 101.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 101.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 95.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 87.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 94.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 87.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 87.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 93.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-17-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgnodemx postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 87.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-17-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 47.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 105.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgnodemx_16-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 46.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 41.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgnodemx_16-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 46.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 104.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgnodemx_16-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 45.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 41.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgnodemx_16-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 47.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 47.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 47.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgnodemx_16-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 46.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 41.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgnodemx_16-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 46.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 105.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgnodemx_16-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 46.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 46.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 41.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 41.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgnodemx_16-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 47.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 105.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgnodemx_16-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 46.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 46.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 42.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 42.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgnodemx_16-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 46.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgnodemx_16-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 46.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 46.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 41.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgnodemx_16 pgnodemx_16-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgnodemx_16-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 83.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 84.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 94.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 83.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 103.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 103.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 96.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 101.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 101.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 101.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 95.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 94.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 87.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 93.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 93.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 87.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 87.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 93.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 93.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-16-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgnodemx postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 87.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-16-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 48.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el8.x86_64.rpm pigsty 2.0.1 106.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgnodemx_15-2.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0.1 48.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.7 43.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgnodemx_15-1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 47.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el8.aarch64.rpm pigsty 2.0.1 105.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgnodemx_15-2.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0.1 47.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.7 42.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgnodemx_15-1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.9.x86_64.rpm pgdg 2.0.1 49.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 49.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 49.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el9.x86_64.rpm pigsty 2.0.1 108.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgnodemx_15-2.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0.1 48.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0.1 48.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel9.8.x86_64.rpm pgdg 1.7 44.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-1.7-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.7 43.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgnodemx_15-1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.9.aarch64.rpm pgdg 2.0.1 49.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 49.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 49.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el9.aarch64.rpm pigsty 2.0.1 108.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgnodemx_15-2.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0.1 48.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0.1 48.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel9.8.aarch64.rpm pgdg 1.7 43.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-1.7-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.7 43.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgnodemx_15-1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.3.x86_64.rpm pgdg 2.0.1 49.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 49.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 49.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el10.x86_64.rpm pigsty 2.0.1 108.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgnodemx_15-2.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0.1 48.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0.1 48.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-2.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel10.2.x86_64.rpm pgdg 1.7 44.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-1.7-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel10.x86_64.rpm pgdg 1.7 44.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgnodemx_15-1.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.3.aarch64.rpm pgdg 2.0.1 49.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 49.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-2PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 49.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGSTY.el10.aarch64.rpm pigsty 2.0.1 108.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgnodemx_15-2.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0.1 48.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-2.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0.1 48.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-2.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-3PGDG.rhel10.2.aarch64.rpm pgdg 1.7 44.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-1.7-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgnodemx_15 pgnodemx_15-1.7-1PGDG.rhel10.aarch64.rpm pgdg 1.7 44.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgnodemx_15-1.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb pgdg 2.0.1 97.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb pgdg 2.0.1 96.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb pgdg 2.0.1 96.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb pigsty 1.7 85.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb pgdg 2.0.1 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb pgdg 2.0.1 95.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb pgdg 2.0.1 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb pigsty 1.7 84.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb pgdg 2.0.1 97.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb pgdg 2.0.1 96.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb pgdg 2.0.1 96.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb pigsty 1.7 85.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb pgdg 2.0.1 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb pgdg 2.0.1 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb pgdg 2.0.1 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb pigsty 1.7 84.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb pgdg 2.0.1 105.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb pgdg 2.0.1 104.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb pgdg 2.0.1 105.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb pigsty 1.7 98.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb pgdg 2.0.1 104.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb pgdg 2.0.1 104.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb pgdg 2.0.1 103.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb pigsty 1.7 97.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb pgdg 2.0.1 96.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb pgdg 2.0.1 96.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb pgdg 2.0.1 96.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~noble_amd64.deb pigsty 1.7 89.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb pgdg 2.0.1 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb pgdg 2.0.1 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb pgdg 2.0.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~noble_arm64.deb pigsty 1.7 89.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb pgdg 2.0.1 96.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb pgdg 2.0.1 96.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb pgdg 2.0.1 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb pigsty 1.7 89.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb pgdg 2.0.1 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb pgdg 2.0.1 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb pgdg 2.0.1 95.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgnodemx/postgresql-15-pgnodemx_2.0.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgnodemx postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb pigsty 1.7 89.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgnodemx/postgresql-15-pgnodemx_1.7-1PIGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgnodemx` using `pig build`:

```bash
pig build pkg pgnodemx         # build RPM / DEB packages
```


## Install

You can install `pgnodemx` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgnodemx
```

```bash {tab="pig" value="pig"}
pig ext install -y pgnodemx -v 19  # PG 19
pig ext install -y pgnodemx -v 18  # PG 18
pig ext install -y pgnodemx -v 17  # PG 17
pig ext install -y pgnodemx -v 16  # PG 16
pig ext install -y pgnodemx -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgnodemx_19       # PG 19
dnf install -y pgnodemx_18       # PG 18
dnf install -y pgnodemx_17       # PG 17
dnf install -y pgnodemx_16       # PG 16
dnf install -y pgnodemx_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgnodemx   # PG 19
apt install -y postgresql-18-pgnodemx   # PG 18
apt install -y postgresql-17-pgnodemx   # PG 17
apt install -y postgresql-16-pgnodemx   # PG 16
apt install -y postgresql-15-pgnodemx   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pgnodemx'
```


**Create Extension**:

```sql
CREATE EXTENSION "pgnodemx";
```

## Usage

Sources:

- [2.0.1 usage and configuration](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/README.md)
- [SQL control file](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/pgnodemx.control)
- [SQL functions and permissions](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/pgnodemx--2.0.sql)
- [Startup settings](https://github.com/pgnodemx/pgnodemx/blob/v2.0.1/pgnodemx.c)

`pgnodemx` exposes operating-system metrics to SQL on PostgreSQL 10 and later. Package 2.0.1 installs SQL version 2.0. The Linux metrics reflect the files and namespaces visible to the PostgreSQL server process.

### Enable and read metrics

Add `pgnodemx` to the existing `shared_preload_libraries` list and restart PostgreSQL. As a superuser, create the extension in each database where it will be used. Grant monitoring roles membership in `pg_monitor` only if they should be able to read host metrics.

```ini
shared_preload_libraries = 'pgnodemx'
```

```sql
CREATE EXTENSION pgnodemx;
SELECT cgroup_mode(), current_setting('pgnodemx.cgroup_enabled');
SELECT * FROM proc_loadavg();
SELECT * FROM proc_meminfo();
```

### cgroups and other data sources

On cgroup v2, the following queries show the controller paths, current memory use and per-key memory statistics. Check the mode before choosing files. Missing controller delegation can disable cgroup metrics while the other data sources remain usable.

```sql
SELECT controller, path FROM cgroup_path();
SELECT cgroup_scalar_bigint('memory.current');
SELECT * FROM cgroup_setof_kv('memory.stat');
```

- `proc_diskstats`, `proc_network_stats` and `proc_pid_stat` expose system and PostgreSQL process counters from `/proc`.
- `fsinfo` reports filesystem statistics. `envvar_text` reads an environment variable of the server process.
- `pgnodemx.containerized` normally uses automatic detection. `pgnodemx.cgrouproot` defaults to `/sys/fs/cgroup`. Kubernetes Downward API access uses `pgnodemx.kdapi_path` (default `/etc/podinfo`). If the directory is inaccessible, the extension disables that data source.
- Optional cgroup v2 subtree management is beta. It requires delegated controllers and `pgnodemx.subtree_enabled` at startup. `set_subtree` changes the calling backend's assignment and requires an explicit execute grant for ordinary roles.
