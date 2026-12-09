---
title: "hypopg"
linkTitle: "hypopg"
description: "Hypothetical indexes for PostgreSQL"
weight: 2790
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/HypoPG/hypopg">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">HypoPG/hypopg</div>
    <div class="ext-card__desc">https://github.com/HypoPG/hypopg</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`hypopg`**](/ext/e/hypopg) | `1.4.5` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2790  | [**`hypopg`**](/ext/e/hypopg) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`online_advisor`](/ext/e/online_advisor) [`pg_qualstats`](/ext/e/pg_qualstats) [`index_advisor`](/ext/e/index_advisor) [`pg_hint_plan`](/ext/e/pg_hint_plan) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`plan_filter`](/ext/e/plan_filter) [`pg_track_optimizer`](/ext/e/pg_track_optimizer) [`pg_strom`](/ext/e/pg_strom) [`pg_orca`](/ext/e/pg_orca) [`pg_regresql`](/ext/e/pg_regresql) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`index_advisor`](/ext/e/index_advisor) |
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.5` | {{< pgvers "19,18,17,16,15" >}} | `hypopg` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.5` | {{< pgvers "19,18,17,16,15" >}} | `hypopg_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-hypopg` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 7 | AVAIL PGDG 1.4.6 8 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 6 | AVAIL PGDG 1.4.6 7 | AVAIL PGDG 1.4.6 8 |
| el9.x86_64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 13 | AVAIL PGDG 1.4.6 14 |
| el9.aarch64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 13 | AVAIL PGDG 1.4.6 14 |
| el10.x86_64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 |
| el10.aarch64 | AVAIL PGDG 1.4.6 4 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 | AVAIL PGDG 1.4.6 12 |
| d12.x86_64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| d12.aarch64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| d13.x86_64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| d13.aarch64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| u22.x86_64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| u22.aarch64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| u24.x86_64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| u24.aarch64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| u26.x86_64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
| u26.aarch64 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 | AVAIL PGDG 1.4.5 3 |
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/hypopg_19-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/hypopg_19-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/hypopg_19-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 hypopg_19 hypopg_19-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/hypopg_19-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 63.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg12+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg12+1_arm64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg13+1_amd64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg13+1_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 65.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 65.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb pgdg 1.4.5 65.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 65.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 65.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb pgdg 1.4.5 65.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-hypopg postgresql-19-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-19-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 34.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel8.x86_64.rpm pgdg 1.4.2 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hypopg_18-1.4.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 36.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel8.aarch64.rpm pgdg 1.4.2 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hypopg_18-1.4.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 33.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 33.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 33.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 29.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel9.x86_64.rpm pgdg 1.4.2 29.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hypopg_18-1.4.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 34.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 34.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 31.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 31.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 31.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel9.aarch64.rpm pgdg 1.4.2 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hypopg_18-1.4.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 33.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 33.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 30.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 30.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 30.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel10.x86_64.rpm pgdg 1.4.2 30.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hypopg_18-1.4.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 36.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 36.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 35.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 35.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hypopg_18 hypopg_18-1.4.2-1PGDG.rhel10.aarch64.rpm pgdg 1.4.2 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hypopg_18-1.4.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg12+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg12+1_arm64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg13+1_amd64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg13+1_arm64.deb pgdg 1.4.5 64.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 65.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 65.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb pgdg 1.4.5 65.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 65.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 65.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb pgdg 1.4.5 65.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-hypopg postgresql-18-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-18-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 34.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel8.x86_64.rpm pgdg 1.4.1 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hypopg_17-1.4.1-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 35.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel8.aarch64.rpm pgdg 1.4.1 30.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hypopg_17-1.4.1-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 34.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 33.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 33.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 29.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel9.x86_64.rpm pgdg 1.4.1 29.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hypopg_17-1.4.1-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 34.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 34.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 34.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 34.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 31.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 31.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hypopg_17 hypopg_17-1.4.1-2PGDG.rhel9.aarch64.rpm pgdg 1.4.1 30.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hypopg_17-1.4.1-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 33.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 33.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 30.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 30.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 30.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hypopg_17 hypopg_17-1.4.1-3PGDG.rhel10.x86_64.rpm pgdg 1.4.1 30.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hypopg_17-1.4.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 35.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 35.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 35.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hypopg_17 hypopg_17-1.4.1-3PGDG.rhel10.aarch64.rpm pgdg 1.4.1 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hypopg_17-1.4.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 63.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg12+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg12+1_arm64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg13+1_amd64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg13+1_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 78.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 78.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb pgdg 1.4.5 78.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 78.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-hypopg postgresql-17-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-17-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 35.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 30.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel8.x86_64.rpm pgdg 1.4.0 29.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hypopg_16-1.4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel8.aarch64.rpm pgdg 1.4.0 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hypopg_16-1.4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 34.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 33.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 33.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 33.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 33.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 28.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel9.x86_64.rpm pgdg 1.4.0 28.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hypopg_16-1.4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 36.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 35.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 34.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 34.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 34.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 34.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 31.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 31.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 hypopg_16 hypopg_16-1.4.0-2PGDG.rhel9.aarch64.rpm pgdg 1.4.0 29.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hypopg_16-1.4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 35.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 34.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 34.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 34.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 33.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 33.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 30.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hypopg_16 hypopg_16-1.4.1-3PGDG.rhel10.x86_64.rpm pgdg 1.4.1 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hypopg_16-1.4.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 36.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 35.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 35.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 35.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 35.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hypopg_16 hypopg_16-1.4.1-3PGDG.rhel10.aarch64.rpm pgdg 1.4.1 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hypopg_16-1.4.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 64.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 63.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg12+1_amd64.deb pgdg 1.4.5 63.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 63.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 63.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg12+1_arm64.deb pgdg 1.4.5 63.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 63.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 63.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg13+1_amd64.deb pgdg 1.4.5 63.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg13+1_arm64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 78.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 78.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb pgdg 1.4.5 78.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 78.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb pgdg 1.4.5 63.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb pgdg 1.4.5 63.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 62.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb pgdg 1.4.5 62.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 62.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-hypopg postgresql-16-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb pgdg 1.4.5 62.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-16-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.6 36.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 36.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.5-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.5 35.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.4 35.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.3 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.4.0-1.rhel8.x86_64.rpm pgdg 1.4.0 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.4.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 hypopg_15 hypopg_15-1.3.1-1.rhel8.x86_64.rpm pgdg 1.3.1 74.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hypopg_15-1.3.1-1.rhel8.x86_64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.6 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.5-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.5 36.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.4 35.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.3 32.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.4.0-1.rhel8.aarch64.rpm pgdg 1.4.0 30.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.4.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 hypopg_15 hypopg_15-1.3.1-1.rhel8.aarch64.rpm pgdg 1.3.1 74.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hypopg_15-1.3.1-1.rhel8.aarch64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.4.6 35.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.9.x86_64.rpm pgdg 1.4.5 34.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 34.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.5 34.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.5 34.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.4 34.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.4 34.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.3 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.3-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.3 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.3-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.4.2 30.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.4.0-1.rhel9.x86_64.rpm pgdg 1.4.0 29.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.4.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 hypopg_15 hypopg_15-1.3.1-1.rhel9.x86_64.rpm pgdg 1.3.1 75.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hypopg_15-1.3.1-1.rhel9.x86_64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.4.6 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.6-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.9.aarch64.rpm pgdg 1.4.5 36.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 36.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 36.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.5 36.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.5 36.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.4 35.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.4 35.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.3 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.3-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.3 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.3-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.4.2 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 31.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.4.0-1.rhel9.aarch64.rpm pgdg 1.4.0 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.4.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 hypopg_15 hypopg_15-1.3.1-1.rhel9.aarch64.rpm pgdg 1.3.1 76.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hypopg_15-1.3.1-1.rhel9.aarch64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.4.6 36.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.3.x86_64.rpm pgdg 1.4.5 35.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 35.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 35.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.5 35.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.5 35.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.4 34.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.4 34.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.3 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.3-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.3 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.3-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.4.2 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hypopg_15 hypopg_15-1.4.1-3PGDG.rhel10.x86_64.rpm pgdg 1.4.1 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hypopg_15-1.4.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.4.6 37.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.6-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.3.aarch64.rpm pgdg 1.4.5 36.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 36.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-2PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.5 36.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.5 36.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.4 36.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.4 36.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.3 33.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.3-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.3 33.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.3-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.4.2 32.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hypopg_15 hypopg_15-1.4.1-3PGDG.rhel10.aarch64.rpm pgdg 1.4.1 32.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hypopg_15-1.4.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg12+1_amd64.deb pgdg 1.4.5 64.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg12+2_amd64.deb pgdg 1.4.5 64.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg12+1_amd64.deb pgdg 1.4.5 64.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg12+1_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg12+2_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg12+1_arm64.deb pgdg 1.4.5 64.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg13+1_amd64.deb pgdg 1.4.5 64.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg13+2_amd64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg13+1_amd64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg13+1_arm64.deb pgdg 1.4.5 64.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg13+2_arm64.deb pgdg 1.4.5 64.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg13+1_arm64.deb pgdg 1.4.5 64.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb pgdg 1.4.5 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb pgdg 1.4.5 78.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb pgdg 1.4.5 78.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb pgdg 1.4.5 78.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb pgdg 1.4.5 78.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb pgdg 1.4.5 64.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb pgdg 1.4.5 64.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb pgdg 1.4.5 63.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb pgdg 1.4.5 63.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb pgdg 1.4.5 63.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb pgdg 1.4.5 63.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb pgdg 1.4.5 63.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-hypopg postgresql-15-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb pgdg 1.4.5 63.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/hypopg/postgresql-15-hypopg_1.4.5-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## Install

You can install `hypopg` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install hypopg
```

```bash {tab="pig" value="pig"}
pig ext install -y hypopg -v 19  # PG 19
pig ext install -y hypopg -v 18  # PG 18
pig ext install -y hypopg -v 17  # PG 17
pig ext install -y hypopg -v 16  # PG 16
pig ext install -y hypopg -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y hypopg_19       # PG 19
dnf install -y hypopg_18       # PG 18
dnf install -y hypopg_17       # PG 17
dnf install -y hypopg_16       # PG 16
dnf install -y hypopg_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-hypopg   # PG 19
apt install -y postgresql-18-hypopg   # PG 18
apt install -y postgresql-17-hypopg   # PG 17
apt install -y postgresql-16-hypopg   # PG 16
apt install -y postgresql-15-hypopg   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "hypopg";
```

## Usage

Sources:

- [hypopg--1.4.5--1.4.6.sql](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/hypopg--1.4.5--1.4.6.sql)
- [HypoPG SQL](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/hypopg--1.4.6.sql)
- [README.md](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/README.md)
- [hypopg.control](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/hypopg.control)
- [CHANGELOG.md](https://api.pgxn.org/src/hypopg/hypopg-1.4.6/CHANGELOG.md)


HypoPG lets you create hypothetical (virtual) indexes that exist only in the current session and are considered by `EXPLAIN` (without `ANALYZE`) for query planning. This enables testing the impact of indexes without the cost of actually creating them.

### Functions

| Function | Description |
|----------|-------------|
| `hypopg_create_index(query text)` | Create a hypothetical index using CREATE INDEX syntax |
| `hypopg_list_indexes` | List all hypothetical indexes in the session |
| `hypopg_drop_index(oid)` | Drop a specific hypothetical index by OID |
| `hypopg_reset()` | Drop all hypothetical indexes |
| `hypopg()` | Return hypothetical indexes in pg_index-like format |

### Workflow

Create a test table and check the baseline plan:

```sql
CREATE EXTENSION hypopg;
CREATE TABLE hypo AS SELECT id, 'line ' || id AS val FROM generate_series(1, 10000) id;
ANALYZE hypo;
EXPLAIN SELECT * FROM hypo WHERE id = 1;
-- Seq Scan on hypo (cost=0.00..170.00 rows=1 width=15)
```

Create a hypothetical index:

```sql
SELECT * FROM hypopg_create_index('CREATE INDEX ON hypo (id)');
--  indexrelid |      indexname
-- ------------+----------------------
--       13543 | <13543>btree_hypo_id
```

Check the plan with the hypothetical index:

```sql
EXPLAIN SELECT * FROM hypo WHERE id = 1;
-- Index Scan using <13543>btree_hypo_id on hypo (cost=0.04..8.06 rows=1 width=15)
```

List and manage hypothetical indexes:

```sql
SELECT * FROM hypopg_list_indexes;
SELECT * FROM hypopg_drop_index(13543);
SELECT * FROM hypopg_reset();
```

### Limitations

- Only `EXPLAIN` without `ANALYZE` will consider hypothetical indexes
- Hypothetical indexes exist only in the current backend session
- Other concurrent connections are not affected
- Index names and some CREATE INDEX options are ignored


### 1.4.4 and Upgrade Boundaries

Upstream 1.4.4 fixes hypothetical index naming for large OIDs, dependent-object invalidation, INCLUDE-column limits and failed EXPLAIN state, with additional PostgreSQL 19 compatibility fixes. Hypothetical indexes remain local to one backend and affect EXPLAIN without ANALYZE. Use the versioned SQL upgrade path for the installed version. Reconnect or reset the backend to discard hypothetical state. This upstream release does not assert a matching packaged build.

### 1.4.5 Fixes

HypoPG 1.4.5 fixes hypothetical-index estimates and crashes involving relation identifiers. The distribution contains a SQL upgrade path from 1.4.4. Keep hypothetical state and EXPLAIN tests in one backend, without ANALYZE.

### Upgrade to 1.4.6

With 1.4.6, `DISCARD ALL` also clears the current session's hypothetical indexes. The release fixes size estimation and access checks. Install matching library and SQL files, reconnect sessions using the previous library and apply `ALTER EXTENSION hypopg UPDATE TO '1.4.6'` from 1.4.5. Confirm the packaged version before using this path.
