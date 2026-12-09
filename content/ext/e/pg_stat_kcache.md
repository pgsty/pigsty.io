---
title: "pg_stat_kcache"
linkTitle: "pg_stat_kcache"
description: "Kernel statistics gathering"
weight: 6220
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/powa-team/pg_stat_kcache">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">powa-team/pg_stat_kcache</div>
    <div class="ext-card__desc">https://github.com/powa-team/pg_stat_kcache</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_stat_kcache`**](/ext/e/pg_stat_kcache) | `2.3.2` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6220  | [**`pg_stat_kcache`**](/ext/e/pg_stat_kcache) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pgnodemx`](/ext/e/pgnodemx) [`system_stats`](/ext/e/system_stats) [`pgmeminfo`](/ext/e/pgmeminfo) [`pgmonitor`](/ext/e/pgmonitor) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pgsentinel`](/ext/e/pgsentinel) [`pg_rusage`](/ext/e/pg_rusage) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG 2.3.2 covers listed EL/D/U x86_64/aarch64; requires pg_stat_statements and preload.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.3.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_stat_kcache` | `pg_stat_statements` |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.3.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_stat_kcache_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.3.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-stat-kcache` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 4 | AVAIL PGDG 2.3.2 6 | AVAIL PGDG 2.3.2 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 4 | AVAIL PGDG 2.3.2 6 | AVAIL PGDG 2.3.2 7 |
| el9.x86_64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 7 | AVAIL PGDG 2.3.2 8 | AVAIL PGDG 2.3.2 10 | AVAIL PGDG 2.3.2 11 |
| el9.aarch64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 7 | AVAIL PGDG 2.3.2 8 | AVAIL PGDG 2.3.2 10 | AVAIL PGDG 2.3.2 11 |
| el10.x86_64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 7 | AVAIL PGDG 2.3.2 8 | AVAIL PGDG 2.3.2 8 | AVAIL PGDG 2.3.2 8 |
| el10.aarch64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 7 | AVAIL PGDG 2.3.2 8 | AVAIL PGDG 2.3.2 8 | AVAIL PGDG 2.3.2 8 |
| d12.x86_64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| d12.aarch64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| d13.x86_64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| d13.aarch64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| u22.x86_64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| u22.aarch64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| u24.x86_64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| u24.aarch64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| u26.x86_64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
| u26.aarch64 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 | AVAIL PGDG 2.3.2 3 |
@ el9.x86_64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel9.9.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_kcache_19-2.3.2-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_kcache_19-2.3.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_kcache_19-2.3.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel9.9.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_kcache_19-2.3.2-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_kcache_19-2.3.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_kcache_19-2.3.2-7PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel10.3.x86_64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_kcache_19-2.3.2-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_kcache_19-2.3.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_kcache_19-2.3.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel10.3.aarch64.rpm pgdg 2.3.2 28.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_kcache_19-2.3.2-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_kcache_19-2.3.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_stat_kcache_19 pg_stat_kcache_19-2.3.2-7PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_kcache_19-2.3.2-7PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb pgdg 2.3.2 37.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb pgdg 2.3.2 37.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb pgdg 2.3.2 37.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb pgdg 2.3.2 37.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb pgdg 2.3.2 37.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb pgdg 2.3.2 37.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb pgdg 2.3.2 37.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb pgdg 2.3.2 37.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb pgdg 2.3.2 36.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb pgdg 2.3.2 36.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb pgdg 2.3.2 36.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb pgdg 2.3.2 35.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb pgdg 2.3.2 35.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb pgdg 2.3.2 35.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb pgdg 2.3.2 35.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb pgdg 2.3.2 35.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb pgdg 2.3.2 35.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb pgdg 2.3.2 35.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb pgdg 2.3.2 35.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb pgdg 2.3.2 35.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb pgdg 2.3.2 35.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb pgdg 2.3.2 34.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb pgdg 2.3.2 34.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-kcache postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb pgdg 2.3.2 34.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-19-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_kcache_18-2.3.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_kcache_18-2.3.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 27.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_kcache_18-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 29.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_kcache_18-2.3.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 28.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_kcache_18-2.3.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_kcache_18-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel9.9.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_kcache_18-2.3.2-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_kcache_18-2.3.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_kcache_18-2.3.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_kcache_18-2.3.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_kcache_18-2.3.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.1 26.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_kcache_18-2.3.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 26.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_kcache_18-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel9.9.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_kcache_18-2.3.2-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_kcache_18-2.3.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_kcache_18-2.3.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_kcache_18-2.3.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_kcache_18-2.3.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_kcache_18-2.3.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 26.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_kcache_18-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel10.3.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_kcache_18-2.3.2-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_kcache_18-2.3.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_kcache_18-2.3.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_kcache_18-2.3.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 27.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_kcache_18-2.3.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_kcache_18-2.3.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-1PGDG.rhel10.x86_64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_kcache_18-2.3.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel10.3.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_kcache_18-2.3.2-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_kcache_18-2.3.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-7PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_kcache_18-2.3.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_kcache_18-2.3.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_kcache_18-2.3.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.1 27.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_kcache_18-2.3.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_kcache_18 pg_stat_kcache_18-2.3.1-1PGDG.rhel10.aarch64.rpm pgdg 2.3.1 27.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_kcache_18-2.3.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb pgdg 2.3.2 37.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb pgdg 2.3.2 36.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb pgdg 2.3.2 36.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb pgdg 2.3.2 37.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb pgdg 2.3.2 36.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb pgdg 2.3.2 35.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb pgdg 2.3.2 35.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb pgdg 2.3.2 35.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb pgdg 2.3.2 35.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb pgdg 2.3.2 35.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb pgdg 2.3.2 35.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb pgdg 2.3.2 34.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb pgdg 2.3.2 34.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb pgdg 2.3.2 35.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb pgdg 2.3.2 34.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb pgdg 2.3.2 34.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb pgdg 2.3.2 34.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb pgdg 2.3.2 34.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-kcache postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb pgdg 2.3.2 34.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-18-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_kcache_17-2.3.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_kcache_17-2.3.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 27.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_kcache_17-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.0-1PGDG.rhel8.x86_64.rpm pgdg 2.3.0 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_kcache_17-2.3.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 29.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_kcache_17-2.3.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 29.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_kcache_17-2.3.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 27.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_kcache_17-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.0-1PGDG.rhel8.aarch64.rpm pgdg 2.3.0 27.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_kcache_17-2.3.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel9.9.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.2-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.1 26.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 26.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.0-1PGDG.rhel9.x86_64.rpm pgdg 2.3.0 26.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_kcache_17-2.3.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel9.9.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.2-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 26.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.0-1PGDG.rhel9.aarch64.rpm pgdg 2.3.0 26.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_kcache_17-2.3.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel10.3.x86_64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.2-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-1PGDG.rhel10.x86_64.rpm pgdg 2.3.1 27.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.0-2PGDG.rhel10.x86_64.rpm pgdg 2.3.0 26.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_kcache_17-2.3.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel10.3.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.2-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-7PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.1 27.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.1-1PGDG.rhel10.aarch64.rpm pgdg 2.3.1 27.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pg_stat_kcache_17 pg_stat_kcache_17-2.3.0-2PGDG.rhel10.aarch64.rpm pgdg 2.3.0 27.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_kcache_17-2.3.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb pgdg 2.3.2 37.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb pgdg 2.3.2 36.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb pgdg 2.3.2 36.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb pgdg 2.3.2 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb pgdg 2.3.2 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb pgdg 2.3.2 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb pgdg 2.3.2 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb pgdg 2.3.2 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb pgdg 2.3.2 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb pgdg 2.3.2 35.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb pgdg 2.3.2 34.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb pgdg 2.3.2 34.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb pgdg 2.3.2 35.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb pgdg 2.3.2 34.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb pgdg 2.3.2 34.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-kcache postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb pgdg 2.3.2 34.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-17-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_kcache_16-2.3.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_kcache_16-2.3.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 27.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_kcache_16-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.0-1PGDG.rhel8.x86_64.rpm pgdg 2.3.0 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_kcache_16-2.3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.3-1PGDG.rhel8.x86_64.rpm pgdg 2.2.3 26.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_kcache_16-2.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.2-1PGDG.rhel8.x86_64.rpm pgdg 2.2.2 26.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_kcache_16-2.2.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 29.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_kcache_16-2.3.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 29.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_kcache_16-2.3.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 27.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_kcache_16-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.0-1PGDG.rhel8.aarch64.rpm pgdg 2.3.0 27.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_kcache_16-2.3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.3-1PGDG.rhel8.aarch64.rpm pgdg 2.2.3 26.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_kcache_16-2.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.2-1PGDG.rhel8.aarch64.rpm pgdg 2.2.2 26.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_kcache_16-2.2.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel9.9.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.2-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.1 26.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 26.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.0-1PGDG.rhel9.x86_64.rpm pgdg 2.3.0 26.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.3-1PGDG.rhel9.x86_64.rpm pgdg 2.2.3 25.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.2-1PGDG.rhel9.x86_64.rpm pgdg 2.2.2 25.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_kcache_16-2.2.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel9.9.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.2-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 26.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.0-1PGDG.rhel9.aarch64.rpm pgdg 2.3.0 26.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.3-1PGDG.rhel9.aarch64.rpm pgdg 2.2.3 25.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.2.2-1PGDG.rhel9.aarch64.rpm pgdg 2.2.2 25.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_kcache_16-2.2.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel10.3.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.2-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-1PGDG.rhel10.x86_64.rpm pgdg 2.3.1 27.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.0-2PGDG.rhel10.x86_64.rpm pgdg 2.3.0 26.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_kcache_16-2.3.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel10.3.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.2-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-7PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.1 27.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.1-1PGDG.rhel10.aarch64.rpm pgdg 2.3.1 27.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_stat_kcache_16 pg_stat_kcache_16-2.3.0-2PGDG.rhel10.aarch64.rpm pgdg 2.3.0 27.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_kcache_16-2.3.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb pgdg 2.3.2 37.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb pgdg 2.3.2 36.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb pgdg 2.3.2 36.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb pgdg 2.3.2 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb pgdg 2.3.2 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb pgdg 2.3.2 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb pgdg 2.3.2 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb pgdg 2.3.2 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb pgdg 2.3.2 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb pgdg 2.3.2 35.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb pgdg 2.3.2 34.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb pgdg 2.3.2 34.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb pgdg 2.3.2 35.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb pgdg 2.3.2 35.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb pgdg 2.3.2 34.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb pgdg 2.3.2 34.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-kcache postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb pgdg 2.3.2 34.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-16-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_kcache_15-2.3.2-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel8.10.x86_64.rpm pgdg 2.3.2 29.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_kcache_15-2.3.2-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_kcache_15-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.0-1PGDG.rhel8.x86_64.rpm pgdg 2.3.0 27.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_kcache_15-2.3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.3-1PGDG.rhel8.x86_64.rpm pgdg 2.2.3 26.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_kcache_15-2.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.2-1PGDG.rhel8.x86_64.rpm pgdg 2.2.2 26.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_kcache_15-2.2.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.1-2.rhel8.x86_64.rpm pgdg 2.2.1 47.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_stat_kcache_15-2.2.1-2.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 29.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_kcache_15-2.3.2-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel8.10.aarch64.rpm pgdg 2.3.2 29.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_kcache_15-2.3.2-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_kcache_15-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.0-1PGDG.rhel8.aarch64.rpm pgdg 2.3.0 27.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_kcache_15-2.3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.3-1PGDG.rhel8.aarch64.rpm pgdg 2.2.3 26.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_kcache_15-2.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.2-1PGDG.rhel8.aarch64.rpm pgdg 2.2.2 26.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_kcache_15-2.2.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.1-2.rhel8.aarch64.rpm pgdg 2.2.1 46.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_stat_kcache_15-2.2.1-2.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel9.9.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.2-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.2-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.2-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel9.8.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel9.7.x86_64.rpm pgdg 2.3.2 27.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.2-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.1 26.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 26.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.0-1PGDG.rhel9.x86_64.rpm pgdg 2.3.0 26.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.3-1PGDG.rhel9.x86_64.rpm pgdg 2.2.3 25.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.2-1PGDG.rhel9.x86_64.rpm pgdg 2.2.2 25.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.2.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.1-2.rhel9.x86_64.rpm pgdg 2.2.1 47.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_stat_kcache_15-2.2.1-2.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel9.9.aarch64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.2-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.2-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 28.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.2-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel9.8.aarch64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel9.7.aarch64.rpm pgdg 2.3.2 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.2-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.1 26.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 26.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.0-1PGDG.rhel9.aarch64.rpm pgdg 2.3.0 26.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.3-1PGDG.rhel9.aarch64.rpm pgdg 2.2.3 25.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.2-1PGDG.rhel9.aarch64.rpm pgdg 2.2.2 25.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.2.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.2.1-2.rhel9.aarch64.rpm pgdg 2.2.1 46.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_stat_kcache_15-2.2.1-2.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel10.3.x86_64.rpm pgdg 2.3.2 28.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.2-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 28.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.2-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 28.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.2-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel10.2.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel10.1.x86_64.rpm pgdg 2.3.2 27.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.2-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.1 27.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-1PGDG.rhel10.x86_64.rpm pgdg 2.3.1 27.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.0-2PGDG.rhel10.x86_64.rpm pgdg 2.3.0 26.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_stat_kcache_15-2.3.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel10.3.aarch64.rpm pgdg 2.3.2 28.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.2-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.2-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-7PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.2-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel10.2.aarch64.rpm pgdg 2.3.2 28.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.2-6PGDG.rhel10.1.aarch64.rpm pgdg 2.3.2 28.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.2-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.1 27.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.1-1PGDG.rhel10.aarch64.rpm pgdg 2.3.1 27.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_stat_kcache_15 pg_stat_kcache_15-2.3.0-2PGDG.rhel10.aarch64.rpm pgdg 2.3.0 27.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_stat_kcache_15-2.3.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb pgdg 2.3.2 37.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb pgdg 2.3.2 36.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb pgdg 2.3.2 36.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb pgdg 2.3.2 37.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb pgdg 2.3.2 37.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb pgdg 2.3.2 37.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb pgdg 2.3.2 36.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb pgdg 2.3.2 39.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb pgdg 2.3.2 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb pgdg 2.3.2 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb pgdg 2.3.2 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb pgdg 2.3.2 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb pgdg 2.3.2 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb pgdg 2.3.2 35.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb pgdg 2.3.2 35.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb pgdg 2.3.2 35.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb pgdg 2.3.2 35.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb pgdg 2.3.2 34.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb pgdg 2.3.2 35.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb pgdg 2.3.2 35.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb pgdg 2.3.2 35.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb pgdg 2.3.2 34.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb pgdg 2.3.2 34.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-stat-kcache postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb pgdg 2.3.2 34.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-kcache/postgresql-15-pg-stat-kcache_2.3.2-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## Install

You can install `pg_stat_kcache` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_stat_kcache
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_stat_kcache -v 19  # PG 19
pig ext install -y pg_stat_kcache -v 18  # PG 18
pig ext install -y pg_stat_kcache -v 17  # PG 17
pig ext install -y pg_stat_kcache -v 16  # PG 16
pig ext install -y pg_stat_kcache -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_stat_kcache_19       # PG 19
dnf install -y pg_stat_kcache_18       # PG 18
dnf install -y pg_stat_kcache_17       # PG 17
dnf install -y pg_stat_kcache_16       # PG 16
dnf install -y pg_stat_kcache_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-stat-kcache   # PG 19
apt install -y postgresql-18-pg-stat-kcache   # PG 18
apt install -y postgresql-17-pg-stat-kcache   # PG 17
apt install -y postgresql-16-pg-stat-kcache   # PG 16
apt install -y postgresql-15-pg-stat-kcache   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_stat_statements, pg_stat_kcache'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_stat_kcache" CASCADE;  -- requires: pg_stat_statements
```

## Usage

Sources:

- [v2.3.2 release](https://github.com/powa-team/pg_stat_kcache/releases/tag/REL2_3_2)
- [Official README](https://github.com/powa-team/pg_stat_kcache)
- [Extension control file](https://github.com/powa-team/pg_stat_kcache/blob/master/pg_stat_kcache.control)

`pg_stat_kcache` 2.3.2 gathers statistics about real reads and writes done by the filesystem layer, as well as CPU usage per query. It requires `pg_stat_statements`; this release adds PostgreSQL 19 compatibility and fixes installation on RHEL-family systems.

### Views

**`pg_stat_kcache`** -- aggregated per-database statistics:

| Column | Type | Description |
|--------|------|-------------|
| `datname` | name | Database name |
| `exec_user_time` | double precision | User CPU time executing statements (seconds) |
| `exec_system_time` | double precision | System CPU time executing statements (seconds) |
| `exec_reads` | bigint | Bytes read by filesystem layer |
| `exec_reads_blks` | bigint | 8K blocks read by filesystem layer |
| `exec_writes` | bigint | Bytes written by filesystem layer |
| `exec_writes_blks` | bigint | 8K blocks written by filesystem layer |
| `plan_user_time` | double precision | User CPU time planning (if tracking enabled) |
| `plan_system_time` | double precision | System CPU time planning (if tracking enabled) |

**`pg_stat_kcache_detail`** -- per-query statistics including query text, role, and database.

### Functions

```sql
-- Reset all collected statistics
SELECT pg_stat_kcache_reset();
```

### Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `pg_stat_kcache.linux_hz` | -1 | Linux CONFIG_HZ (auto-detected) |
| `pg_stat_kcache.track` | `top` | Track: `top`, `all`, or `none` |
| `pg_stat_kcache.track_planning` | `off` | Track planning statistics (PG 13+) |

### Example

```sql
SELECT datname, exec_user_time, exec_system_time, exec_reads, exec_writes
FROM pg_stat_kcache;

SELECT query, exec_user_time, exec_system_time, exec_reads
FROM pg_stat_kcache_detail
ORDER BY exec_user_time DESC
LIMIT 10;
```
