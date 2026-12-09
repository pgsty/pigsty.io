---
title: "pgsentinel"
linkTitle: "pgsentinel"
description: "active session history"
weight: 6410
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgsentinel/pgsentinel">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgsentinel/pgsentinel</div>
    <div class="ext-card__desc">https://github.com/pgsentinel/pgsentinel</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgsentinel-1.5.2.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgsentinel-1.5.2.tar.gz</div>
    <div class="ext-card__desc">pgsentinel-1.5.2.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgsentinel`**](/ext/e/pgsentinel) | `1.5.2` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6410  | [**`pgsentinel`**](/ext/e/pgsentinel) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pg_profile`](/ext/e/pg_profile) [`pg_stat_monitor`](/ext/e/pg_stat_monitor) [`pg_wait_sampling`](/ext/e/pg_wait_sampling) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pgmonitor`](/ext/e/pgmonitor) [`system_stats`](/ext/e/system_stats) [`pgnodemx`](/ext/e/pgnodemx) [`powa`](/ext/e/powa) [`pg_stat_statements`](/ext/e/pg_stat_statements) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload with pg_stat_statements.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pgsentinel` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pgsentinel_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgsentinel` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.5.2 5 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.5.2 5 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 | AVAIL PGDG 1.5.2 6 |
| el9.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| el9.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| el10.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| el10.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 12 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 | AVAIL PGDG 1.5.2 13 |
| d12.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d12.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d13.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d13.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u22.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u22.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u24.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u24.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u26.x86_64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u26.aarch64 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
@ el9.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgsentinel_19-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgsentinel_19 pgsentinel_19-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgsentinel_19-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 47.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 47.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 50.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 50.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 47.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pgsentinel postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-19-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 23.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 26.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 26.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 23.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 23.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 25.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 25.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 24.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsentinel_18-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsentinel_18 pgsentinel_18-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsentinel_18-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 50.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 50.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgsentinel postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-18-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 23.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsentinel_17-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 24.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsentinel_17-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 26.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 26.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 24.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsentinel_17-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 23.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 24.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 23.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsentinel_17-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 25.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 25.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 24.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel10.x86_64.rpm pgdg 1.2.0 24.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsentinel_17-1.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgsentinel_17 pgsentinel_17-1.2.0-1PGDG.rhel10.aarch64.rpm pgdg 1.2.0 23.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsentinel_17-1.2.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 59.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 58.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 57.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgsentinel postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-17-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 23.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsentinel_16-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 23.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsentinel_16-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 26.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 26.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 24.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsentinel_16-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 23.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 24.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 23.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsentinel_16-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 25.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 25.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 24.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel10.x86_64.rpm pgdg 1.2.0 24.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsentinel_16-1.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 27.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgsentinel_16 pgsentinel_16-1.2.0-1PGDG.rhel10.aarch64.rpm pgdg 1.2.0 23.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsentinel_16-1.2.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 59.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 58.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 57.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgsentinel postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-16-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.2 28.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 26.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 24.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.3.1 24.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 23.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsentinel_15-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 27.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.2 26.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 25.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 23.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.3.1 23.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 22.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsentinel_15-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.2 29.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 29.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 29.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.2 28.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.2 28.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 27.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 27.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.1 25.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.4.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 25.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.6.x86_64.rpm pgdg 1.4.0 25.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.3.1 24.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.6.x86_64.rpm pgdg 1.3.1 24.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 24.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsentinel_15-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.2 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.2 27.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 26.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 26.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.1 24.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.4.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 24.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel9.6.aarch64.rpm pgdg 1.4.0 24.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.3.1 24.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel9.6.aarch64.rpm pgdg 1.3.1 24.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 23.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsentinel_15-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.2 28.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.2 28.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.1 26.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.4.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 25.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.0.x86_64.rpm pgdg 1.4.0 26.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.4.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.3.1 25.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.0.x86_64.rpm pgdg 1.3.1 25.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.3.1-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel10.x86_64.rpm pgdg 1.2.0 24.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsentinel_15-1.2.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.2 28.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 26.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 26.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.1 24.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.4.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 24.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.4.0-1PGDG.rhel10.0.aarch64.rpm pgdg 1.4.0 24.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.4.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.3.1 24.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.3.1-1PGDG.rhel10.0.aarch64.rpm pgdg 1.3.1 24.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.3.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgsentinel_15 pgsentinel_15-1.2.0-1PGDG.rhel10.aarch64.rpm pgdg 1.2.0 23.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsentinel_15-1.2.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 49.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 49.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 48.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 58.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 58.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 49.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 49.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 49.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 48.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgsentinel postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 48.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsentinel/postgresql-15-pgsentinel_1.5.2-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgsentinel` using `pig build`:

```bash
pig build pkg pgsentinel         # build RPM / DEB packages
```


## Install

You can install `pgsentinel` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgsentinel
```

```bash {tab="pig" value="pig"}
pig ext install -y pgsentinel -v 19  # PG 19
pig ext install -y pgsentinel -v 18  # PG 18
pig ext install -y pgsentinel -v 17  # PG 17
pig ext install -y pgsentinel -v 16  # PG 16
pig ext install -y pgsentinel -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgsentinel_19       # PG 19
dnf install -y pgsentinel_18       # PG 18
dnf install -y pgsentinel_17       # PG 17
dnf install -y pgsentinel_16       # PG 16
dnf install -y pgsentinel_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgsentinel   # PG 19
apt install -y postgresql-18-pgsentinel   # PG 18
apt install -y postgresql-17-pgsentinel   # PG 17
apt install -y postgresql-16-pgsentinel   # PG 16
apt install -y postgresql-15-pgsentinel   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pgsentinel'
```


**Create Extension**:

```sql
CREATE EXTENSION "pgsentinel";
```

## Usage

Sources:

- [v1.5.2 README](https://github.com/pgsentinel/pgsentinel/blob/v1.5.2/README.md)
- [v1.5.2 release](https://github.com/pgsentinel/pgsentinel/releases/tag/v1.5.2)
- [1.5.1 to 1.5.2 SQL](https://github.com/pgsentinel/pgsentinel/blob/v1.5.2/src/pgsentinel--1.5.1--1.5.2.sql)
- [v1.5.2 control file](https://github.com/pgsentinel/pgsentinel/blob/v1.5.2/src/pgsentinel.control)

`pgsentinel` 1.5.2 records active session history by sampling `pg_stat_activity` at regular intervals and linking activity with `pg_stat_statements` query statistics. It keeps recent samples in shared-memory ring buffers managed by a background worker. Version 1.5.2 hardens the worker search path, schema-qualifies its queries, and bounds `ProcEntryArray` sizing.

```ini
shared_preload_libraries = 'pg_stat_statements,pgsentinel'
pg_stat_statements.track = all
pgsentinel.db_name = 'postgres'
```

Restart PostgreSQL, then enable both extensions in the database used by the worker:

```sql
CREATE EXTENSION pg_stat_statements;
CREATE EXTENSION pgsentinel;
```

### Active Session History

```sql
SELECT ash_time, datname, usename, pid, state,
       wait_event_type, wait_event, query, queryid
FROM pg_active_session_history
ORDER BY ash_time DESC;
```

Key columns beyond `pg_stat_activity`:

| Column | Description |
|--------|-------------|
| `ash_time` | Sampling timestamp |
| `top_level_query` | Top-level statement (for PL/pgSQL) |
| `query` | Statement with actual parameter values |
| `cmdtype` | Statement type: SELECT, UPDATE, INSERT, DELETE, UTILITY, UNKNOWN, NOTHING |
| `queryid` | Links to `pg_stat_statements` |
| `blockers` | Number of blocking processes |
| `blockerpid` | PID of a blocking process |
| `blocker_state` | State of the blocker |

### Query Statistics History

When enabled, pgsentinel also samples `pg_stat_statements` concurrently:

```sql
SELECT ash_time, queryid, calls, total_exec_time, rows,
       shared_blks_hit, shared_blks_read
FROM pg_stat_statements_history
ORDER BY ash_time DESC;
```

### Example: Wait Analysis

```sql
-- Top wait events in the last hour
SELECT wait_event_type, wait_event, count(*)
FROM pg_active_session_history
WHERE ash_time > now() - interval '1 hour'
  AND wait_event IS NOT NULL
GROUP BY 1, 2
ORDER BY 3 DESC;

-- Blocking analysis
SELECT blockerpid, blocker_state, count(*)
FROM pg_active_session_history
WHERE blockers > 0
GROUP BY 1, 2
ORDER BY 3 DESC;
```

### Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `pgsentinel_ash.sampling_period` | 1 | Sampling period in seconds |
| `pgsentinel_ash.max_entries` | 1000 | Ring buffer size for ASH |
| `pgsentinel.db_name` | `postgres` | Database for worker connection |
| `pgsentinel_ash.track_idle_trans` | `false` | Track idle-in-transaction sessions |
| `pgsentinel_pgssh.max_entries` | 1000 | Ring buffer for pg_stat_statements history |
| `pgsentinel_pgssh.enable` | `false` | Enable pg_stat_statements history |
{.wide .expand}

### Version and Privilege Changes

Version 1.5.0 separates `queryid` from `nested_queryid`: on PostgreSQL 16 and later the former comes from the activity query identifier, while the latter identifies the inner parsed statement; they match on older versions. The upgrade recreates the history view, so inspect dependent views and grants first.

Version 1.5.2 keeps the 1.5.1 privilege hardening and also tightens worker search-path handling, query qualification, and `ProcEntryArray` sizing. Apply the SQL upgrade after installing the new files, and grant access only to roles that need it:

```sql
ALTER EXTENSION pgsentinel UPDATE TO '1.5.2';
```

History remains in finite shared-memory ring buffers; export it for long-term retention. Sampled query text can contain sensitive values, so review access to history views as well. Upstream CI covers PostgreSQL 10–19.
