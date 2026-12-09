---
title: "pre_prepare"
linkTitle: "pre_prepare"
description: "Pre Prepare your Statement server side"
weight: 5170
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/dimitri/preprepare">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">dimitri/preprepare</div>
    <div class="ext-card__desc">https://github.com/dimitri/preprepare</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/preprepare-0.10.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">preprepare-0.10.tar.gz</div>
    <div class="ext-card__desc">preprepare-0.10.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`preprepare`**](/ext/e/pre_prepare) | `0.10` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5170  | [**`pre_prepare`**](/ext/e/pre_prepare) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_hint_plan`](/ext/e/pg_hint_plan) [`plan_filter`](/ext/e/plan_filter) [`pg_query_rewrite`](/ext/e/pg_query_rewrite) [`hypopg`](/ext/e/hypopg) [`pg_qualstats`](/ext/e/pg_qualstats) [`index_advisor`](/ext/e/index_advisor) [`online_advisor`](/ext/e/online_advisor) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`pg_kpart`](/ext/e/pg_kpart) [`pg_fsql`](/ext/e/pg_fsql) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `0.10` | {{< pgvers "19,18,17,16,15" >}} | `preprepare` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.10` | {{< pgvers "19,18,17,16,15" >}} | `preprepare_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.10` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-preprepare` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 | AVAIL PIGSTY 0.9 1 |
| el9.x86_64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| el9.aarch64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| el10.x86_64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| el10.aarch64 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 | AVAIL PIGSTY 0.10 1 |
| d12.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| d12.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| d13.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| d13.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u22.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u22.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u24.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u24.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u26.x86_64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
| u26.aarch64 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 | AVAIL PGDG 0.10 3 |
@ el9.x86_64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/preprepare_19-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/preprepare_19-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/preprepare_19-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 preprepare_19 preprepare_19-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/preprepare_19-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 17.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 17.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 17.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 17.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-preprepare postgresql-19-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-19-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 preprepare_18 preprepare_18-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/preprepare_18-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 preprepare_18 preprepare_18-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/preprepare_18-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/preprepare_18-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/preprepare_18-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/preprepare_18-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 preprepare_18 preprepare_18-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/preprepare_18-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 17.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 17.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 17.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 17.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-preprepare postgresql-18-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-18-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 preprepare_17 preprepare_17-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/preprepare_17-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 preprepare_17 preprepare_17-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/preprepare_17-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/preprepare_17-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/preprepare_17-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/preprepare_17-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 preprepare_17 preprepare_17-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/preprepare_17-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 15.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-preprepare postgresql-17-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-17-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 preprepare_16 preprepare_16-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/preprepare_16-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 preprepare_16 preprepare_16-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/preprepare_16-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/preprepare_16-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/preprepare_16-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/preprepare_16-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 preprepare_16 preprepare_16-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/preprepare_16-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 15.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-preprepare postgresql-16-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-16-preprepare_0.9-10.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 preprepare_15 preprepare_15-0.9-3PGSTY.el8.x86_64.rpm pigsty 0.9 21.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/preprepare_15-0.9-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 preprepare_15 preprepare_15-0.9-3PGSTY.el8.aarch64.rpm pigsty 0.9 22.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/preprepare_15-0.9-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el9.x86_64.rpm pigsty 0.10 22.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/preprepare_15-0.10-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el9.aarch64.rpm pigsty 0.10 22.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/preprepare_15-0.10-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el10.x86_64.rpm pigsty 0.10 22.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/preprepare_15-0.10-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 preprepare_15 preprepare_15-0.10-1PGSTY.el10.aarch64.rpm pigsty 0.10 22.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/preprepare_15-0.10-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg12+1_amd64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+2_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg12+1_arm64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg12+1_arm64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg13+1_amd64.deb pgdg 0.10 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+2_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+1_amd64.deb pgdg 0.9 16.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg13+1_arm64.deb pgdg 0.10 16.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+2_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg13+1_arm64.deb pgdg 0.9 16.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg22.04+1_amd64.deb pgdg 0.10 17.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+2_amd64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+1_amd64.deb pgdg 0.9 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg22.04+1_arm64.deb pgdg 0.10 17.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+2_arm64.deb pgdg 0.9 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg22.04+1_arm64.deb pgdg 0.9 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg24.04+1_amd64.deb pgdg 0.10 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+2_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+1_amd64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg24.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg24.04+1_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg26.04+1_amd64.deb pgdg 0.10 15.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+2_amd64.deb pgdg 0.9 16.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+1_amd64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.10-1.pgdg26.04+1_arm64.deb pgdg 0.10 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+2_arm64.deb pgdg 0.9 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-preprepare postgresql-15-preprepare_0.9-10.pgdg26.04+1_arm64.deb pgdg 0.9 16.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/preprepare/postgresql-15-preprepare_0.9-10.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM packages for `preprepare` using `pig build`:

```bash
pig build pkg preprepare         # build RPM packages
```


## Install

You can install `preprepare` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install preprepare
```

```bash {tab="pig" value="pig"}
pig ext install -y preprepare -v 19  # PG 19
pig ext install -y preprepare -v 18  # PG 18
pig ext install -y preprepare -v 17  # PG 17
pig ext install -y preprepare -v 16  # PG 16
pig ext install -y preprepare -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y preprepare_19       # PG 19
dnf install -y preprepare_18       # PG 18
dnf install -y preprepare_17       # PG 17
dnf install -y preprepare_16       # PG 16
dnf install -y preprepare_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-preprepare   # PG 19
apt install -y postgresql-18-preprepare   # PG 18
apt install -y postgresql-17-preprepare   # PG 17
apt install -y postgresql-16-preprepare   # PG 16
apt install -y postgresql-15-preprepare   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pre_prepare";
```

## Usage

Sources:

- [README](https://github.com/dimitri/preprepare/blob/v0.10/README.asciidoc)
- [Control](https://github.com/dimitri/preprepare/blob/v0.10/pre_prepare.control)
- [SQL](https://github.com/dimitri/preprepare/blob/v0.10/pre_prepare.sql)
- [C source](https://github.com/dimitri/preprepare/blob/v0.10/pre_prepare.c)
- [Makefile](https://github.com/dimitri/preprepare/blob/v0.10/Makefile)
- [v0.10 release](https://github.com/dimitri/preprepare/releases/tag/v0.10)

`pre_prepare` prepares server-side SQL statements so clients can reuse them with `EXECUTE`. Upstream release 0.10 retains SQL extension version 0.4 and removes support for PostgreSQL older than 9.2. Prepared statements belong to each backend session.

### Setup

Create the extension as a superuser. Ordinary explicit calls need no preload or restart. Create the statement table and grant each intended caller permission to read it; its rows contain complete `PREPARE` statements.

```sql
CREATE EXTENSION pre_prepare;
CREATE SCHEMA preprepare;
CREATE TABLE preprepare.statements (name text PRIMARY KEY, statement text);
INSERT INTO preprepare.statements VALUES ('test', 'prepare test as select 1');
SET preprepare.relation = 'preprepare.statements';
SELECT prepare_all();
EXECUTE test;
```

### Functions

**`prepare_all()`** -- Prepare all statements from the configured relation:

```sql
SELECT prepare_all();
```

**`prepare_all('schema.table')`** -- Prepare statements from a specific table:

```sql
SELECT prepare_all('public.expensive_planning');
```

**`discard()`** -- Like `DISCARD ALL` but without `DEALLOCATE ALL` (preserves prepared statements):

```sql
SELECT discard();
```

### With PgBouncer

Set `connect_query` to auto-prepare on each server connection:

```ini
[databases]
foo = port=5432 connect_query='SELECT prepare_all();'
```

Avoid using `DISCARD ALL` as your `reset_query` (it would deallocate the prepared statements).

### Optional Connection Initialization

To prepare statements when a backend connects, configure `local_preload_libraries` with `pre_prepare`, set `preprepare.relation`, and enable `preprepare.at_init`. Preserve existing library entries. Reload configuration; the behavior applies to new sessions. This is optional and is not a requirement for explicit `prepare_all` calls.

An invalid stored statement during initialization can cause a FATAL connection error. Disable `preprepare.at_init` and reload before retrying. Limit writes to the statement table to trusted maintainers: preparation runs with the connecting role, and SQL is taken directly from that table. `discard` preserves prepared statements but still resets other session state; verify pooler behavior before using it as a reset command.
