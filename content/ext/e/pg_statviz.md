---
title: "pg_statviz"
linkTitle: "pg_statviz"
description: "Capture PostgreSQL statistics snapshots for time-series analysis and visualization"
weight: 6090
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/vyruss/pg_statviz">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">vyruss/pg_statviz</div>
    <div class="ext-card__desc">https://github.com/vyruss/pg_statviz</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_statviz-1.2.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_statviz-1.2.1.tar.gz</div>
    <div class="ext-card__desc">pg_statviz-1.2.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_statviz`**](/ext/e/pg_statviz) | `1.2` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6090  | [**`pg_statviz`**](/ext/e/pg_statviz) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pgstatviz` |
{.ext-table .wide .expand}

| **Related** | [`plpgsql`](/ext/e/plpgsql) [`pgmonitor`](/ext/e/pgmonitor) [`timescaledb`](/ext/e/timescaledb) [`pg_stl`](/ext/e/pg_stl) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> No CLI; excluded from default groups.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_statviz` | `plpgsql` |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_statviz_extension_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-statviz` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 3 | AVAIL PIGSTY 1.2.1 5 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 3 | AVAIL PIGSTY 1.2.1 5 |
| el9.x86_64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 8 | AVAIL PIGSTY 1.2.1 10 |
| el9.aarch64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 5 | AVAIL PIGSTY 1.2.1 8 | AVAIL PIGSTY 1.2.1 10 |
| el10.x86_64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 11 | AVAIL PIGSTY 1.2.1 8 | AVAIL PIGSTY 1.2.1 12 | AVAIL PIGSTY 1.2.1 12 |
| el10.aarch64 | AVAIL PIGSTY 1.2.1 4 | AVAIL PIGSTY 1.2.1 9 | AVAIL PIGSTY 1.2.1 7 | AVAIL PIGSTY 1.2.1 10 | AVAIL PIGSTY 1.2.1 10 |
| d12.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| d12.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| d13.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| d13.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u22.x86_64 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 |
| u22.aarch64 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 | AVAIL PIGSTY 1.2.1 1 |
| u24.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u24.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u26.x86_64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
| u26.aarch64 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 | AVAIL PGDG 1.2.1 3 |
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statviz_extension_19-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statviz_extension_19-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pg_statviz_extension_19 pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_statviz_extension_19-1.2-4PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 19 postgresql-19-statviz postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-19-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_statviz_extension_18-1.2.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statviz_extension_18-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_statviz_extension_18-1.2-3PGDG.rhel9.8.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.2.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-0.9-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 15.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statviz_extension_18-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_statviz_extension_18 pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_statviz_extension_18-0.9-1PGDG.rhel10.0.noarch.rpm
@ d12.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 18 postgresql-18-statviz postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-18-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_statviz_extension_17-1.2.1-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statviz_extension_17-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_statviz_extension_17-1.2-3PGDG.rhel9.8.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statviz_extension_17-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_statviz_extension_17 pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_statviz_extension_17-1.2-2PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 17 postgresql-17-statviz postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-17-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_statviz_extension_16-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_statviz_extension_16-0.6-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statviz_extension_16-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_statviz_extension_16-0.6-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.2.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 15.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statviz_extension_16-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 16 pg_statviz_extension_16 pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_statviz_extension_16-0.6-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 16 postgresql-16-statviz postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-16-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm pgdg 0.5 11.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm pgdg 0.4 11.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm pigsty 1.2.1 21.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_statviz_extension_15-1.2.1-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm pgdg 0.9 15.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm pgdg 0.6 11.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.6-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm pgdg 0.5 11.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.5-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm pgdg 0.4 11.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_statviz_extension_15-0.4-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm pgdg 0.5 11.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm pgdg 0.4 11.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm pigsty 1.2.1 21.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statviz_extension_15-1.2.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm pgdg 1.2 16.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-1.2-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm pgdg 0.9 14.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm pgdg 0.9 14.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel9.6.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm pgdg 0.6 11.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.6-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm pgdg 0.5 11.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.5-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm pgdg 0.4 11.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_statviz_extension_15-0.4-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.2.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 15.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.x86_64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm pigsty 1.2.1 21.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statviz_extension_15-1.2.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm pgdg 1.2 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm pgdg 1.2 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-1.2-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm pgdg 0.9 14.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-0.9-1PGDG.rhel10.0.noarch.rpm
@ el10.aarch64 15 pg_statviz_extension_15 pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm pgdg 0.6 12.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_statviz_extension_15-0.6-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+2_all.deb
@ d12.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg12+1_all.deb
@ d13.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+2_all.deb
@ d13.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg13+1_all.deb
@ u22.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb pigsty 1.2.1 13.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+2_all.deb
@ u24.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg24.04+1_all.deb
@ u26.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.x86_64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb pgdg 1.2.1 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-3.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb pgdg 1.2.1 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+2_all.deb
@ u26.aarch64 15 postgresql-15-statviz postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb pgdg 1.2.1 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-statviz/postgresql-15-statviz_1.2.1-1.pgdg26.04+1_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_statviz` using `pig build`:

```bash
pig build pkg pg_statviz         # build RPM / DEB packages
```


## Install

You can install `pg_statviz` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_statviz
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_statviz -v 19  # PG 19
pig ext install -y pg_statviz -v 18  # PG 18
pig ext install -y pg_statviz -v 17  # PG 17
pig ext install -y pg_statviz -v 16  # PG 16
pig ext install -y pg_statviz -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_statviz_extension_19       # PG 19
dnf install -y pg_statviz_extension_18       # PG 18
dnf install -y pg_statviz_extension_17       # PG 17
dnf install -y pg_statviz_extension_16       # PG 16
dnf install -y pg_statviz_extension_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-statviz   # PG 19
apt install -y postgresql-18-statviz   # PG 18
apt install -y postgresql-17-statviz   # PG 17
apt install -y postgresql-16-statviz   # PG 16
apt install -y postgresql-15-statviz   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_statviz" CASCADE;  -- requires: plpgsql
```

## Usage

Sources:

- [pg_statviz v1.2.1 release](https://github.com/vyruss/pg_statviz/releases/tag/v1.2.1)
- [pg_statviz v1.2.1 README](https://github.com/vyruss/pg_statviz/blob/v1.2.1/README.md)
- [pg_statviz v1.2 installation SQL](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pg_statviz--1.2.sql)
- [pg_statviz v1.1 to v1.2 upgrade SQL](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pg_statviz--1.1--1.2.sql)
- [pg_statviz v1.2 control file](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pg_statviz.control)
- [pg_statviz v1.2 metadata](https://github.com/vyruss/pg_statviz/blob/v1.2.1/META.json)
- [pg_statviz v1.2.1 Python package metadata](https://github.com/vyruss/pg_statviz/blob/v1.2.1/pyproject.toml)
- [pg_statviz v1.2.1 AI provider implementation](https://github.com/vyruss/pg_statviz/blob/v1.2.1/src/pg_statviz/libs/ai.py)
- [Official PGXN v1.2.0 distribution](https://pgxn.org/dist/pg_statviz/1.2.0/README.html)

`pg_statviz` v1.2 (distributed by PGXN as 1.2.0) is a pure SQL and PL/pgSQL statistics snapshot extension plus a separately installed Python visualization utility. The extension stores cumulative and dynamic PostgreSQL statistics in the fixed `pgstatviz` schema; the utility reads a selected time range and generates charts or optional AI-assisted HTML reports. It requires PostgreSQL 13 or later and supports PostgreSQL through version 19, needs no `shared_preload_libraries`, and does not require a restart. The utility requires Python 3.11 or later.

### Capture and Retain Snapshots

Have an administrator install the extension, then let a dedicated collection role inherit `pg_monitor` and schedule `pgstatviz.snapshot()` with cron or another external job runner.

```sql
CREATE EXTENSION pg_statviz;

GRANT pg_monitor TO stats_collector;

SELECT pgstatviz.snapshot();

DELETE FROM pgstatviz.snapshots
WHERE snapshot_tstamp < CURRENT_DATE - 90;
```

Deleting parent rows cascades to the associated samples. `pgstatviz.delete_snapshots()` instead truncates the complete history. Pick an interval and retention window based on the shortest event worth observing and the resulting table growth; raw PostgreSQL counters are cumulative and can reset independently, so analyze timestamped deltas rather than treating stored values as rates.

### Stored Data and Version Boundaries

The main relations are `pgstatviz.snapshots`, `pgstatviz.blocking`, `pgstatviz.buf`, `pgstatviz.conf`, `pgstatviz.conn`, `pgstatviz.db`, `pgstatviz.io`, `pgstatviz.lock`, `pgstatviz.repl`, `pgstatviz.slru`, `pgstatviz.wait`, and `pgstatviz.wal`. Samples include configuration values, connection user names and ages, replication application and slot names, waits, blocking and ordinary locks, I/O, database counters, and WAL counters. Protect the tables, dumps, charts, and reports as operational data.

Configuration is stored only when it changes, so `pgstatviz.conf` need not contain one row for every snapshot. `pg_stat_wal` data is collected on PostgreSQL 14 and later; `pg_stat_io` data is collected on PostgreSQL 16 and later, with PostgreSQL 18's byte-based fields handled separately. Version 1.2 also records PostgreSQL 19's `wal_fpi_bytes` and captures the new PostgreSQL 18/19 I/O-worker, effective-WAL-level, and autovacuum-scoring settings when those settings exist. On older supported versions the tables remain part of the schema, but unavailable collectors and settings are skipped.

The extension marks its snapshot tables for extension-aware dumps. This allows history to be moved with `pg_dump`, but retention and backup size still need deliberate limits.

### Visualize a Time Range

Install the utility separately and pass normal libpq connection options. The `analyze` command runs every analysis module; individual modules such as `blocking`, `conn`, `io`, `wait`, and `wal` can be selected when a narrower report is sufficient. The v1.2 `blocking` module summarizes blocked and blocking session counts by lock type using snapshots built from `pg_blocking_pids()`; it therefore includes soft blocks as well as hard lock conflicts.

```bash
pip install pg_statviz

pg_statviz analyze \
  -h /var/run/postgresql -d mydb -U stats_reader \
  -D 2026-08-01T00:00 2026-08-02T00:00 \
  -O /srv/pg_statviz/reports
```

Restrict database credentials and report-directory access. A visualization role needs read access to the captured schema but does not need permission to collect or delete snapshots.

### Privilege Boundary

The v1.2 installation SQL grants every member of `pg_monitor` schema usage, function execution, and `SELECT`, `INSERT`, `DELETE`, and `TRUNCATE` on all `pgstatviz` tables. Consequently, membership allows both snapshot collection and complete history removal through `pgstatviz.delete_snapshots()`; it is not a read-only visualization role.

If collection, visualization, and retention administration must be separated, revise the default grants after installation and grant only the required functions and table privileges to dedicated roles. Recheck those grants after an extension update.

### Upgrade to v1.2

After installing the v1.2 extension files, upgrade each database that already has `pg_statviz` installed:

```sql
ALTER EXTENSION pg_statviz UPDATE TO '1.2';
```

The v1.1-to-v1.2 migration adds `pgstatviz.blocking`, adds `pgstatviz.wal.wal_fpi_bytes`, replaces the snapshot functions, grants `pg_monitor` access to the new table, and marks it for extension-aware dumps. Replacing package files alone does not apply these database changes. Back up operational history and account for the added table and column before upgrading any external report or restore workflow that assumes the v1.1 schema.

### Optional AI and Cloud Data Review

Normal chart generation makes no LLM request. AI mode requires the optional `pg_statviz[ai]` dependencies and an explicit `--ai` flag. Claude is the default cloud provider and reads `ANTHROPIC_API_KEY`; Gemini reads `GOOGLE_API_KEY`; OpenAI or an OpenAI-compatible endpoint reads `OPENAI_API_KEY` and can be redirected with `OPENAI_BASE_URL`; `--ai local` uses a local Ollama service. The current defaults are `claude-sonnet-5`, `gemini-3.7-flash`, `gpt-5.6-luna`, and `gemma4:e4b`; `OPENAI_MODEL` overrides the OpenAI-compatible model. These are implementation defaults, not a guarantee that a provider account or local runtime will continue to offer them.

```bash
pip install 'pg_statviz[ai]'

pg_statviz analyze \
  -h /var/run/postgresql -d mydb -U stats_reader \
  -D 2026-08-01T00:00 2026-08-02T00:00 \
  -O /srv/pg_statviz/reports \
  --ai gemini
```

For a cloud provider, the request can include chart images and summarized series together with the captured PostgreSQL version, primary/standby role, hostname, relevant configuration values, deterministic findings, user or role names, and replication identifiers. Treat that as an explicit operational-data export: review provider retention and regional policy, minimize the selected time range, secure generated HTML and PNG files, and use an approved outbound path. The prompt's data envelopes reduce prompt-injection risk but do not provide confidentiality, authorization, or a substitute for provider governance.

### 1.2.1 Companion-Utility Fix

Source tag 1.2.1 retains SQL/control version 1.2 and Python package metadata version 1.2. Its only code change relative to 1.2 is the local Ollama client compatibility fix: the utility omits the `think` argument for ollama-python below 0.5.0 or when version metadata is unavailable. Installing the updated utility addresses that failure; an additional SQL extension update beyond 1.2 is not required.
