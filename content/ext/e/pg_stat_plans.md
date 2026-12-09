---
title: "pg_stat_plans"
linkTitle: "pg_stat_plans"
description: "Track per-plan call counts, execution times, and example EXPLAIN texts."
weight: 6050
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pganalyze/pg_stat_plans">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pganalyze/pg_stat_plans</div>
    <div class="ext-card__desc">https://github.com/pganalyze/pg_stat_plans</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_stat_plans-2.1.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_stat_plans-2.1.1.tar.gz</div>
    <div class="ext-card__desc">pg_stat_plans-2.1.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_stat_plans`**](/ext/e/pg_stat_plans) | `2.1.1` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6050  | [**`pg_stat_plans`**](/ext/e/pg_stat_plans) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_show_plans`](/ext/e/pg_show_plans) [`pg_store_plans`](/ext/e/pg_store_plans) [`auto_explain`](/ext/e/auto_explain) [`explain_ui`](/ext/e/explain_ui) [`pg_overexplain`](/ext/e/pg_overexplain) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pg_hint_plan`](/ext/e/pg_hint_plan) [`hypopg`](/ext/e/hypopg) [`pg_qualstats`](/ext/e/pg_qualstats) [`online_advisor`](/ext/e/online_advisor) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 2.1.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.1` | {{< pgvers "19,18,17,16" >}} | `pg_stat_plans` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.1` | {{< pgvers "19,18,17,16" >}} | `pg_stat_plans_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1.1` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-stat-plans` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| el9.x86_64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | N/A PGDG - 0 |
| el9.aarch64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | N/A PGDG - 0 |
| el10.x86_64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | N/A PGDG - 0 |
| el10.aarch64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | AVAIL PGDG 2.1.1 8 | N/A PGDG - 0 |
| d12.x86_64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| d12.aarch64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| d13.x86_64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| d13.aarch64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| u22.x86_64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| u22.aarch64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| u24.x86_64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| u24.aarch64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| u26.x86_64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
| u26.aarch64 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | AVAIL PGDG 2.1.1 3 | N/A PGDG - 0 |
@ el9.x86_64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel9.9.x86_64.rpm pgdg 2.1.1 44.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_plans_19-2.1.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.1.1 44.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_plans_19-2.1.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.1.1 44.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_stat_plans_19-2.1.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel9.9.aarch64.rpm pgdg 2.1.1 43.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_plans_19-2.1.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.1.1 43.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_plans_19-2.1.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.1.1 43.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_stat_plans_19-2.1.1-4PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel10.3.x86_64.rpm pgdg 2.1.1 45.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_plans_19-2.1.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.1.1 45.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_plans_19-2.1.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.1.1 45.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_stat_plans_19-2.1.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel10.3.aarch64.rpm pgdg 2.1.1 43.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_plans_19-2.1.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.1.1 43.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_plans_19-2.1.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_stat_plans_19 pg_stat_plans_19-2.1.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.1.1 43.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_stat_plans_19-2.1.1-4PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb pgdg 2.1.1 88.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb pgdg 2.1.1 88.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb pgdg 2.1.1 88.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb pgdg 2.1.1 85.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb pgdg 2.1.1 85.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb pgdg 2.1.1 85.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb pgdg 2.1.1 88.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb pgdg 2.1.1 88.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb pgdg 2.1.1 88.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb pgdg 2.1.1 85.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb pgdg 2.1.1 85.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb pgdg 2.1.1 85.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb pgdg 2.1.1 92.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb pgdg 2.1.1 92.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb pgdg 2.1.1 92.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb pgdg 2.1.1 89.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb pgdg 2.1.1 89.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb pgdg 2.1.1 89.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb pgdg 2.1.1 86.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb pgdg 2.1.1 86.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb pgdg 2.1.1 86.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb pgdg 2.1.1 83.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb pgdg 2.1.1 83.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb pgdg 2.1.1 83.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb pgdg 2.1.1 85.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb pgdg 2.1.1 85.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb pgdg 2.1.1 85.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb pgdg 2.1.1 83.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb pgdg 2.1.1 82.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-stat-plans postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb pgdg 2.1.1 82.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-19-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel8.10.x86_64.rpm pgdg 2.1.1 45.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_plans_18-2.1.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel8.10.x86_64.rpm pgdg 2.1.1 45.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_plans_18-2.1.1-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.0 44.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_stat_plans_18-2.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel8.10.aarch64.rpm pgdg 2.1.1 43.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_plans_18-2.1.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel8.10.aarch64.rpm pgdg 2.1.1 43.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_plans_18-2.1.1-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.0 42.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_stat_plans_18-2.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel9.9.x86_64.rpm pgdg 2.1.1 43.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.1.1 43.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.1.1 43.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel9.8.x86_64.rpm pgdg 2.1.1 43.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel9.7.x86_64.rpm pgdg 2.1.1 43.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.1-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.0 42.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.0 42.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.0 42.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_stat_plans_18-2.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel9.9.aarch64.rpm pgdg 2.1.1 42.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.1.1 42.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.1.1 42.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel9.8.aarch64.rpm pgdg 2.1.1 42.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel9.7.aarch64.rpm pgdg 2.1.1 42.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.1-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.0 41.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.0 41.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.0 41.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_stat_plans_18-2.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel10.3.x86_64.rpm pgdg 2.1.1 44.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.1.1 44.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.1.1 44.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel10.2.x86_64.rpm pgdg 2.1.1 44.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel10.1.x86_64.rpm pgdg 2.1.1 44.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.1-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.0 42.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.0 42.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.0 43.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_stat_plans_18-2.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel10.3.aarch64.rpm pgdg 2.1.1 43.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.1.1 43.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.1.1 43.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel10.2.aarch64.rpm pgdg 2.1.1 43.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.1-3PGDG.rhel10.1.aarch64.rpm pgdg 2.1.1 43.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.1-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.0 42.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.0 42.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_stat_plans_18 pg_stat_plans_18-2.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.0 42.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_stat_plans_18-2.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb pgdg 2.1.1 86.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb pgdg 2.1.1 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb pgdg 2.1.1 85.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb pgdg 2.1.1 83.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb pgdg 2.1.1 83.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb pgdg 2.1.1 83.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb pgdg 2.1.1 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb pgdg 2.1.1 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb pgdg 2.1.1 86.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb pgdg 2.1.1 83.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb pgdg 2.1.1 83.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb pgdg 2.1.1 83.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb pgdg 2.1.1 89.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb pgdg 2.1.1 89.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb pgdg 2.1.1 89.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb pgdg 2.1.1 86.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb pgdg 2.1.1 86.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb pgdg 2.1.1 86.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb pgdg 2.1.1 83.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb pgdg 2.1.1 83.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb pgdg 2.1.1 83.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb pgdg 2.1.1 81.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb pgdg 2.1.1 81.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb pgdg 2.1.1 81.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb pgdg 2.1.1 82.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb pgdg 2.1.1 82.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb pgdg 2.1.1 82.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb pgdg 2.1.1 80.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb pgdg 2.1.1 80.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-stat-plans postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb pgdg 2.1.1 80.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-18-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel8.10.x86_64.rpm pgdg 2.1.1 48.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_plans_17-2.1.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel8.10.x86_64.rpm pgdg 2.1.1 48.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_plans_17-2.1.1-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.0 47.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_stat_plans_17-2.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel8.10.aarch64.rpm pgdg 2.1.1 45.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_plans_17-2.1.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel8.10.aarch64.rpm pgdg 2.1.1 45.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_plans_17-2.1.1-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.0 45.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_stat_plans_17-2.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel9.9.x86_64.rpm pgdg 2.1.1 46.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.1.1 46.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.1.1 46.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel9.8.x86_64.rpm pgdg 2.1.1 46.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel9.7.x86_64.rpm pgdg 2.1.1 46.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.1-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.0 45.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.0 45.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.0 45.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_stat_plans_17-2.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel9.9.aarch64.rpm pgdg 2.1.1 45.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.1.1 45.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.1.1 45.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel9.8.aarch64.rpm pgdg 2.1.1 44.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel9.7.aarch64.rpm pgdg 2.1.1 44.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.1-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.0 43.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.0 43.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.0 43.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_stat_plans_17-2.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel10.3.x86_64.rpm pgdg 2.1.1 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.1.1 46.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.1.1 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel10.2.x86_64.rpm pgdg 2.1.1 46.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel10.1.x86_64.rpm pgdg 2.1.1 46.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.1-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.0 45.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.0 45.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.0 45.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_stat_plans_17-2.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel10.3.aarch64.rpm pgdg 2.1.1 45.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.1.1 45.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.1.1 45.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel10.2.aarch64.rpm pgdg 2.1.1 45.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.1-3PGDG.rhel10.1.aarch64.rpm pgdg 2.1.1 45.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.1-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.0 44.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.0 44.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_stat_plans_17 pg_stat_plans_17-2.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.0 44.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_stat_plans_17-2.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb pgdg 2.1.1 101.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb pgdg 2.1.1 101.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb pgdg 2.1.1 101.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb pgdg 2.1.1 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb pgdg 2.1.1 98.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb pgdg 2.1.1 98.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb pgdg 2.1.1 101.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb pgdg 2.1.1 101.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb pgdg 2.1.1 101.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb pgdg 2.1.1 98.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb pgdg 2.1.1 98.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb pgdg 2.1.1 98.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb pgdg 2.1.1 109.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb pgdg 2.1.1 109.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb pgdg 2.1.1 109.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb pgdg 2.1.1 106.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb pgdg 2.1.1 106.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb pgdg 2.1.1 106.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb pgdg 2.1.1 98.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb pgdg 2.1.1 98.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb pgdg 2.1.1 98.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb pgdg 2.1.1 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb pgdg 2.1.1 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb pgdg 2.1.1 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb pgdg 2.1.1 98.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb pgdg 2.1.1 98.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb pgdg 2.1.1 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb pgdg 2.1.1 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb pgdg 2.1.1 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-stat-plans postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb pgdg 2.1.1 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-17-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel8.10.x86_64.rpm pgdg 2.1.1 47.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_plans_16-2.1.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel8.10.x86_64.rpm pgdg 2.1.1 47.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_plans_16-2.1.1-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.0 46.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_stat_plans_16-2.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel8.10.aarch64.rpm pgdg 2.1.1 45.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_plans_16-2.1.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel8.10.aarch64.rpm pgdg 2.1.1 45.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_plans_16-2.1.1-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.0 44.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_stat_plans_16-2.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel9.9.x86_64.rpm pgdg 2.1.1 45.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel9.8.x86_64.rpm pgdg 2.1.1 45.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel9.7.x86_64.rpm pgdg 2.1.1 45.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel9.8.x86_64.rpm pgdg 2.1.1 45.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel9.7.x86_64.rpm pgdg 2.1.1 45.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.1-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.0 44.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.0 44.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.0 44.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_stat_plans_16-2.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel9.9.aarch64.rpm pgdg 2.1.1 44.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel9.8.aarch64.rpm pgdg 2.1.1 44.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel9.7.aarch64.rpm pgdg 2.1.1 44.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel9.8.aarch64.rpm pgdg 2.1.1 44.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel9.7.aarch64.rpm pgdg 2.1.1 44.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.1-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.0 43.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.0 43.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.0 43.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_stat_plans_16-2.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel10.3.x86_64.rpm pgdg 2.1.1 46.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel10.2.x86_64.rpm pgdg 2.1.1 46.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel10.1.x86_64.rpm pgdg 2.1.1 46.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel10.2.x86_64.rpm pgdg 2.1.1 46.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel10.1.x86_64.rpm pgdg 2.1.1 46.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.1-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.0 45.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.0 45.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.0 45.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_stat_plans_16-2.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel10.3.aarch64.rpm pgdg 2.1.1 44.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel10.2.aarch64.rpm pgdg 2.1.1 44.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-4PGDG.rhel10.1.aarch64.rpm pgdg 2.1.1 44.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel10.2.aarch64.rpm pgdg 2.1.1 44.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.1-3PGDG.rhel10.1.aarch64.rpm pgdg 2.1.1 44.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.1-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.0 43.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.0 43.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_stat_plans_16 pg_stat_plans_16-2.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.0 43.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_stat_plans_16-2.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb pgdg 2.1.1 100.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb pgdg 2.1.1 100.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb pgdg 2.1.1 100.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb pgdg 2.1.1 97.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb pgdg 2.1.1 97.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb pgdg 2.1.1 97.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb pgdg 2.1.1 100.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb pgdg 2.1.1 100.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb pgdg 2.1.1 100.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb pgdg 2.1.1 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb pgdg 2.1.1 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb pgdg 2.1.1 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb pgdg 2.1.1 107.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb pgdg 2.1.1 108.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb pgdg 2.1.1 107.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb pgdg 2.1.1 105.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb pgdg 2.1.1 105.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb pgdg 2.1.1 105.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb pgdg 2.1.1 98.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb pgdg 2.1.1 97.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb pgdg 2.1.1 97.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb pgdg 2.1.1 94.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb pgdg 2.1.1 94.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb pgdg 2.1.1 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb pgdg 2.1.1 97.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb pgdg 2.1.1 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb pgdg 2.1.1 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb pgdg 2.1.1 94.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb pgdg 2.1.1 94.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-stat-plans postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb pgdg 2.1.1 94.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-stat-plans/postgresql-16-pg-stat-plans_2.1.1-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_stat_plans` using `pig build`:

```bash
pig build pkg pg_stat_plans         # build RPM / DEB packages
```


## Install

You can install `pg_stat_plans` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_stat_plans
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_stat_plans -v 19  # PG 19
pig ext install -y pg_stat_plans -v 18  # PG 18
pig ext install -y pg_stat_plans -v 17  # PG 17
pig ext install -y pg_stat_plans -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_stat_plans_19       # PG 19
dnf install -y pg_stat_plans_18       # PG 18
dnf install -y pg_stat_plans_17       # PG 17
dnf install -y pg_stat_plans_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-stat-plans   # PG 19
apt install -y postgresql-18-pg-stat-plans   # PG 18
apt install -y postgresql-17-pg-stat-plans   # PG 17
apt install -y postgresql-16-pg-stat-plans   # PG 16
```


**Preload**:

```ini
shared_preload_libraries = '$libdir/pg_stat_plans'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_stat_plans";
```

## Usage

Sources:

- [2.1.1 README](https://github.com/pganalyze/pg_stat_plans/blob/v2.1.1/README.md)
- [2.1.1 changelog](https://github.com/pganalyze/pg_stat_plans/blob/v2.1.1/CHANGELOG.md)
- [SQL2.1 upgrade](https://github.com/pganalyze/pg_stat_plans/blob/v2.1.1/pg_stat_plans--2.0--2.1.sql)
- [Visibility checks](https://github.com/pganalyze/pg_stat_plans/blob/v2.1.1/pg_stat_plans.c)

`pg_stat_plans` tracks aggregate statistics for PostgreSQL plan shapes. It hashes planned query trees into plan IDs, stores example `EXPLAIN` text in shared memory, and helps identify when the same query ID is executed with different plans.

### Enable

`pg_stat_plans` requires PostgreSQL 16 or newer and must be loaded at server start:

```conf
shared_preload_libraries = 'pg_stat_plans'
pg_stat_plans.compress = 'zstd'
```

```sql
CREATE EXTENSION pg_stat_plans;
```

Restart after changing the preload list. Using `pg_stat_statements` alongside it is recommended so plan IDs can be correlated with query text. Optional zstd compression requires a build with zstd support.

### Query Plans

```sql
SELECT *
FROM pg_stat_plans;
```

The view exposes `userid`, `dbid`, `toplevel`, `queryid`, `planid`, `calls`, `total_exec_time`, `plan`, and `plan_advice`. To omit stored plan text for lighter queries:

```sql
SELECT *
FROM pg_stat_plans(false);
```

Group by `queryid` to see multiple plan shapes chosen for one normalized query:

```sql
SELECT queryid, planid, calls, total_exec_time / NULLIF(calls, 0) AS avg_exec_time
FROM pg_stat_plans(false)
ORDER BY queryid, avg_exec_time DESC;
```

### Running Queries

On PostgreSQL 18 and newer, `pg_stat_plans_activity` can show plan IDs and example plans for currently running queries:

```sql
SELECT *
FROM pg_stat_plans_activity;
```

### Reset And Configure

```sql
SELECT pg_stat_plans_reset();
```

Important settings include `pg_stat_plans.max`, `pg_stat_plans.max_size`, `pg_stat_plans.max_plan_memory`, `pg_stat_plans.track`, `pg_stat_plans.compress`, and `pg_stat_plans.plan_advice`.

### Notes

Statistics use PostgreSQL's cumulative statistics system, so counters are flushed at transaction end and may be delayed. Plan IDs describe plan shape and can change when partitions, casts, or expression details change.

### Version, Memory and Visibility

Release 2.1.1 uses SQL extension version 2.1. After installing new files and reloading the library at restart, update existing SQL objects with `ALTER EXTENSION pg_stat_plans UPDATE`. The 2.1 upgrade drops and recreates the function and views; dependent user objects can prevent the update.

`pg_stat_plans.max_plan_memory` limits total plan-text storage. A full memory budget or oversized plan text can leave the text empty while counters remain tracked. `pg_stat_plans.plan_advice` requires PostgreSQL 19 or later and `pg_plan_advice` in the preload list.

Plan text and query IDs for other users require superuser access or `pg_read_all_stats`; otherwise only the caller's own query details are shown. The reset function is not granted to PUBLIC. Collected plan text can contain sensitive constants; restrict monitoring privileges accordingly.
