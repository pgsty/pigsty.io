---
title: "pgtt"
linkTitle: "pgtt"
description: "Extension to add Global Temporary Tables feature to PostgreSQL"
weight: 9110
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/darold/pgtt">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">darold/pgtt</div>
    <div class="ext-card__desc">https://github.com/darold/pgtt</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgtt-4.6.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgtt-4.6.tar.gz</div>
    <div class="ext-card__desc">pgtt-4.6.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgtt`**](/ext/e/pgtt) | `4.6` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9110  | [**`pgtt`**](/ext/e/pgtt) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pgtt_schema` |
{.ext-table .wide .expand}

| **Related** | [`orafce`](/ext/e/orafce) [`db2fce`](/ext/e/db2fce) [`session_variable`](/ext/e/session_variable) [`pg_statement_rollback`](/ext/e/pg_statement_rollback) [`ivorysql_ora`](/ext/e/ivorysql_ora) [`db_migrator`](/ext/e/db_migrator) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> pkg 4.6; SQL 4.6.0.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.6` | {{< pgvers "19,18,17,16,15" >}} | `pgtt` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.6` | {{< pgvers "19,18,17,16,15" >}} | `pgtt_$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.6` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgtt` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.6 4 | AVAIL PGDG 4.6 7 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.6 4 | AVAIL PGDG 4.6 7 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 |
| el9.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 12 | AVAIL PGDG 4.6 14 | AVAIL PGDG 4.6 16 |
| el9.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 12 | AVAIL PGDG 4.6 14 | AVAIL PGDG 4.6 16 |
| el10.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 |
| el10.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 9 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 | AVAIL PGDG 4.6 11 |
| d12.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| d12.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| d13.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| d13.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u22.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u22.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u24.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u24.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u26.x86_64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
| u26.aarch64 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 | AVAIL PGDG 4.6 3 |
@ el9.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgtt_19-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgtt_19-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgtt_19-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgtt_19-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgtt_19-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgtt_19-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgtt_19-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgtt_19-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgtt_19-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgtt_19-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgtt_19-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgtt_19 pgtt_19-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgtt_19-4.6-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 65.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 65.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 65.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 66.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 66.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 65.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 65.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 65.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 61.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 61.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 61.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 59.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 59.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 59.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 59.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 59.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 59.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 59.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-pgtt postgresql-19-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 57.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-19-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgtt_18-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgtt_18-4.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 37.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 37.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtt_18-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 39.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 39.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 36.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 36.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtt_18-4.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 37.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtt_18-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 36.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgtt_18 pgtt_18-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtt_18-4.4-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 65.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 65.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 60.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 60.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 60.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 58.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 58.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 58.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 59.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 56.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 58.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 58.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-pgtt postgresql-18-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 56.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-18-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel8.x86_64.rpm pgdg 4.3 38.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel8.x86_64.rpm pgdg 4.0 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.0-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel8.x86_64.rpm pgdg 4.0 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtt_17-4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel8.aarch64.rpm pgdg 4.3 36.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel8.aarch64.rpm pgdg 4.0 35.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.0-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel8.aarch64.rpm pgdg 4.0 35.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtt_17-4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 40.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 40.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 37.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 37.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel9.x86_64.rpm pgdg 4.3 37.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel9.x86_64.rpm pgdg 4.0 36.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.0-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel9.x86_64.rpm pgdg 4.0 36.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtt_17-4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 39.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 39.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 36.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 36.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel9.aarch64.rpm pgdg 4.3 35.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.0-3PGDG.rhel9.aarch64.rpm pgdg 4.0 34.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.0-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgtt_17 pgtt_17-4.0-2PGDG.rhel9.aarch64.rpm pgdg 4.0 35.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtt_17-4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 37.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel10.x86_64.rpm pgdg 4.3 37.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgtt_17 pgtt_17-4.1-1PGDG.rhel10.x86_64.rpm pgdg 4.1 36.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtt_17-4.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 37.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.3-1PGDG.rhel10.aarch64.rpm pgdg 4.3 36.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgtt_17 pgtt_17-4.1-1PGDG.rhel10.aarch64.rpm pgdg 4.1 35.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtt_17-4.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 65.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 65.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 65.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 65.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 67.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 66.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 66.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 65.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 65.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 64.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 58.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 58.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 58.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 58.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 56.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-pgtt postgresql-17-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 56.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-17-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel8.x86_64.rpm pgdg 4.3 38.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel8.x86_64.rpm pgdg 4.0 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.0-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel8.x86_64.rpm pgdg 4.0 36.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 33.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel8.x86_64.rpm pgdg 3.0 33.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtt_16-3.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel8.aarch64.rpm pgdg 4.3 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel8.aarch64.rpm pgdg 4.0 35.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.0-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel8.aarch64.rpm pgdg 4.0 35.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel8.aarch64.rpm pgdg 3.0 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtt_16-3.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 40.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 37.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 37.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel9.x86_64.rpm pgdg 4.3 37.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel9.x86_64.rpm pgdg 4.0 36.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.0-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel9.x86_64.rpm pgdg 4.0 36.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 33.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel9.x86_64.rpm pgdg 3.0 33.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtt_16-3.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 39.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 39.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 36.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 36.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel9.aarch64.rpm pgdg 4.3 35.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.0-3PGDG.rhel9.aarch64.rpm pgdg 4.0 34.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.0-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-4.0-1PGDG.rhel9.aarch64.rpm pgdg 4.0 34.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgtt_16 pgtt_16-3.0-1PGDG.rhel9.aarch64.rpm pgdg 3.0 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtt_16-3.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 37.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel10.x86_64.rpm pgdg 4.3 37.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgtt_16 pgtt_16-4.1-1PGDG.rhel10.x86_64.rpm pgdg 4.1 36.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtt_16-4.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 37.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 37.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.3-1PGDG.rhel10.aarch64.rpm pgdg 4.3 36.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgtt_16 pgtt_16-4.1-1PGDG.rhel10.aarch64.rpm pgdg 4.1 35.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtt_16-4.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 65.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 65.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 67.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 67.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 66.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 65.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 65.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 65.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 58.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 58.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 58.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-pgtt postgresql-16-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 56.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-16-pgtt_4.6-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel8.10.x86_64.rpm pgdg 4.6 43.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6 42.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.5 39.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel8.x86_64.rpm pgdg 4.4 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel8.x86_64.rpm pgdg 4.3 38.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel8.x86_64.rpm pgdg 4.0 37.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.0-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel8.x86_64.rpm pgdg 4.0 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 34.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel8.x86_64.rpm pgdg 3.0 33.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-2.10-1.rhel8.x86_64.rpm pgdg 2.10 33.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-2.10-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgtt_15 pgtt_15-2.9-1.rhel8.x86_64.rpm pgdg 2.9 69.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtt_15-2.9-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6 41.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.5 38.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel8.aarch64.rpm pgdg 4.4 37.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel8.aarch64.rpm pgdg 4.3 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel8.aarch64.rpm pgdg 4.0 35.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.0-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel8.aarch64.rpm pgdg 4.0 35.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 32.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel8.aarch64.rpm pgdg 3.0 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-2.10-1.rhel8.aarch64.rpm pgdg 2.10 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-2.10-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgtt_15 pgtt_15-2.9-1.rhel8.aarch64.rpm pgdg 2.9 67.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtt_15-2.9-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.9.x86_64.rpm pgdg 4.6 42.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.8.x86_64.rpm pgdg 4.6 42.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.7.x86_64.rpm pgdg 4.6 42.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.8.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.7.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 4.5 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 4.5 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 4.4 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel9.x86_64.rpm pgdg 4.4 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel9.x86_64.rpm pgdg 4.3 38.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel9.x86_64.rpm pgdg 4.0 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.0-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel9.x86_64.rpm pgdg 4.0 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 34.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel9.x86_64.rpm pgdg 3.0 34.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-2.10-1.rhel9.x86_64.rpm pgdg 2.10 33.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-2.10-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgtt_15 pgtt_15-2.9-1.rhel9.x86_64.rpm pgdg 2.9 70.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtt_15-2.9-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.9.aarch64.rpm pgdg 4.6 41.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.8.aarch64.rpm pgdg 4.6 41.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel9.7.aarch64.rpm pgdg 4.6 41.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.8.aarch64.rpm pgdg 4.6 40.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel9.7.aarch64.rpm pgdg 4.6 40.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 4.5 37.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 4.5 37.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 4.4 37.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel9.aarch64.rpm pgdg 4.4 37.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel9.aarch64.rpm pgdg 4.3 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.0-3PGDG.rhel9.aarch64.rpm pgdg 4.0 35.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.0-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-4.0-1PGDG.rhel9.aarch64.rpm pgdg 4.0 35.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 32.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-3.0-1PGDG.rhel9.aarch64.rpm pgdg 3.0 32.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-2.10-1.rhel9.aarch64.rpm pgdg 2.10 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-2.10-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgtt_15 pgtt_15-2.9-1.rhel9.aarch64.rpm pgdg 2.9 69.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtt_15-2.9-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.3.x86_64.rpm pgdg 4.6 42.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.2.x86_64.rpm pgdg 4.6 42.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.1.x86_64.rpm pgdg 4.6 42.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.2.x86_64.rpm pgdg 4.6 41.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.1.x86_64.rpm pgdg 4.6 41.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 4.5 38.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 4.5 38.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 4.4 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel10.x86_64.rpm pgdg 4.4 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel10.x86_64.rpm pgdg 4.3 38.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgtt_15 pgtt_15-4.1-1PGDG.rhel10.x86_64.rpm pgdg 4.1 37.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtt_15-4.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.3.aarch64.rpm pgdg 4.6 41.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.2.aarch64.rpm pgdg 4.6 41.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-5PGDG.rhel10.1.aarch64.rpm pgdg 4.6 41.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.2.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.6-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6 40.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.5 38.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 4.4 37.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.4-1PGDG.rhel10.aarch64.rpm pgdg 4.4 37.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.3-1PGDG.rhel10.aarch64.rpm pgdg 4.3 37.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgtt_15 pgtt_15-4.1-1PGDG.rhel10.aarch64.rpm pgdg 4.1 36.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtt_15-4.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg12+1_amd64.deb pgdg 4.6 66.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+3_amd64.deb pgdg 4.6 66.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+2_amd64.deb pgdg 4.6 66.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg12+1_arm64.deb pgdg 4.6 64.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+3_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg12+2_arm64.deb pgdg 4.6 64.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg13+1_amd64.deb pgdg 4.6 66.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+3_amd64.deb pgdg 4.6 66.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+2_amd64.deb pgdg 4.6 66.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg13+1_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+3_arm64.deb pgdg 4.6 64.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg13+2_arm64.deb pgdg 4.6 64.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg22.04+1_amd64.deb pgdg 4.6 68.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+3_amd64.deb pgdg 4.6 67.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+2_amd64.deb pgdg 4.6 67.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg22.04+1_arm64.deb pgdg 4.6 65.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+3_arm64.deb pgdg 4.6 65.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg22.04+2_arm64.deb pgdg 4.6 65.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg24.04+1_amd64.deb pgdg 4.6 59.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+3_amd64.deb pgdg 4.6 59.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+2_amd64.deb pgdg 4.6 59.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg24.04+1_arm64.deb pgdg 4.6 57.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+3_arm64.deb pgdg 4.6 57.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg24.04+2_arm64.deb pgdg 4.6 57.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg26.04+1_amd64.deb pgdg 4.6 59.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+3_amd64.deb pgdg 4.6 59.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+2_amd64.deb pgdg 4.6 58.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-2.pgdg26.04+1_arm64.deb pgdg 4.6 57.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+3_arm64.deb pgdg 4.6 57.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-pgtt postgresql-15-pgtt_4.6-1.pgdg26.04+2_arm64.deb pgdg 4.6 57.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtt/postgresql-15-pgtt_4.6-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgtt` using `pig build`:

```bash
pig build pkg pgtt         # build RPM / DEB packages
```


## Install

You can install `pgtt` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgtt
```

```bash {tab="pig" value="pig"}
pig ext install -y pgtt -v 19  # PG 19
pig ext install -y pgtt -v 18  # PG 18
pig ext install -y pgtt -v 17  # PG 17
pig ext install -y pgtt -v 16  # PG 16
pig ext install -y pgtt -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgtt_19       # PG 19
dnf install -y pgtt_18       # PG 18
dnf install -y pgtt_17       # PG 17
dnf install -y pgtt_16       # PG 16
dnf install -y pgtt_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgtt   # PG 19
apt install -y postgresql-18-pgtt   # PG 18
apt install -y postgresql-17-pgtt   # PG 17
apt install -y postgresql-16-pgtt   # PG 16
apt install -y postgresql-15-pgtt   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pgtt'
```


**Create Extension**:

```sql
CREATE EXTENSION "pgtt";
```




## Usage

> [pgtt: Extension to add Global Temporary Tables feature to PostgreSQL](https://github.com/darold/pgtt)

### Creating a Global Temporary Table

```sql
CREATE EXTENSION pgtt;

-- ON COMMIT PRESERVE ROWS: data persists across transactions within a session
CREATE GLOBAL TEMPORARY TABLE test_gtt (
    id integer,
    lbl text
) ON COMMIT PRESERVE ROWS;

-- ON COMMIT DELETE ROWS: data is deleted at transaction commit
CREATE GLOBAL TEMPORARY TABLE session_data (
    id integer,
    value text
) ON COMMIT DELETE ROWS;
```

The `GLOBAL` keyword can also be used as a comment to avoid warnings:

```sql
CREATE /*GLOBAL*/ TEMPORARY TABLE test_gtt (
    LIKE other_table INCLUDING DEFAULTS INCLUDING CONSTRAINTS INCLUDING INDEXES
) ON COMMIT PRESERVE ROWS;
```

### CREATE AS Form

```sql
CREATE /*GLOBAL*/ TEMPORARY TABLE gtt_copy
AS SELECT * FROM source_table WITH DATA;
```

### Using Global Temporary Tables

```sql
INSERT INTO test_gtt VALUES (1, 'one'), (2, 'two');
SELECT * FROM test_gtt;  -- visible only in current session
```

### Creating Indexes

```sql
CREATE INDEX ON test_gtt (id);
```

### Constraints

All constraints except FOREIGN KEYS are supported:

```sql
CREATE GLOBAL TEMPORARY TABLE t2 (
    c1 serial PRIMARY KEY,
    c2 VARCHAR(50) UNIQUE NOT NULL,
    c3 boolean DEFAULT false
);
```

### Dropping

```sql
DROP TABLE test_gtt;  -- can be dropped even while used by other sessions
```

### Configuration

```sql
SET pgtt.enabled TO off;   -- disable GTT rerouting
SET pgtt.enabled TO on;    -- re-enable GTT rerouting
```

### Key Behaviors

- GTT content is session-local; other sessions cannot see your data
- The table structure is persistent (visible to all users), but data is per-session
- Requires loading via `session_preload_libraries = 'pgtt'`
- Partitioning is not supported on GTTs
