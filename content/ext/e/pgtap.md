---
title: "pgtap"
linkTitle: "pgtap"
description: "Unit testing for PostgreSQL"
weight: 3200
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/theory/pgtap">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">theory/pgtap</div>
    <div class="ext-card__desc">https://github.com/theory/pgtap</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgtap`**](/ext/e/pgtap) | `1.3.4` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3200  | [**`pgtap`**](/ext/e/pgtap) | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`plpgsql`](/ext/e/plpgsql) [`faker`](/ext/e/faker) [`dbt2`](/ext/e/dbt2) [`pg_mockable`](/ext/e/pg_mockable) [`pgsqlmock`](/ext/e/pgsqlmock) [`omni_test`](/ext/e/omni_test) [`random`](/ext/e/random) [`tsm_system_time`](/ext/e/tsm_system_time) [`tsm_system_rows`](/ext/e/tsm_system_rows) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`pgsqlmock`](/ext/e/pgsqlmock) |
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.3.4` | {{< pgvers "19,18,17,16,15" >}} | `pgtap` | `plpgsql` |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.3.4` | {{< pgvers "19,18,17,16,15" >}} | `pgtap_$v` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.3.4` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgtap` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 2 | AVAIL PGDG 1.3.4 2 | AVAIL PGDG 1.3.4 2 |
| el9.x86_64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 |
| el9.aarch64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 7 | AVAIL PGDG 1.3.4 7 |
| el10.x86_64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 |
| el10.aarch64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 | AVAIL PGDG 1.3.4 6 |
| d12.x86_64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| d12.aarch64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| d13.x86_64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| d13.aarch64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| u22.x86_64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| u22.aarch64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| u24.x86_64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| u24.aarch64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| u26.x86_64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
| u26.aarch64 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 | AVAIL PGDG 1.3.4 3 |
@ el9.x86_64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgtap_19-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgtap_19-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgtap_19-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgtap_19-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgtap_19-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgtap_19-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgtap_19-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgtap_19-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgtap_19-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgtap_19-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgtap_19-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pgtap_19 pgtap_19-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgtap_19-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d13.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg13+1_all.deb
@ u22.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u24.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u26.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.x86_64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.aarch64 19 postgresql-19-pgtap postgresql-19-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-19-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ el8.x86_64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgtap_18-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgtap_18-1.3.4-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 18 pgtap_18 pgtap_18-1.3.3-1PGDG.rhel8.noarch.rpm pgdg 1.3.3 117.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgtap_18-1.3.3-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgtap_18-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgtap_18-1.3.4-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pgtap_18 pgtap_18-1.3.3-1PGDG.rhel8.noarch.rpm pgdg 1.3.3 117.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgtap_18-1.3.3-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtap_18-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtap_18-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtap_18-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtap_18-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtap_18-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 18 pgtap_18 pgtap_18-1.3.3-1PGDG.rhel9.noarch.rpm pgdg 1.3.3 106.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgtap_18-1.3.3-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtap_18-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtap_18-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtap_18-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtap_18-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtap_18-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pgtap_18 pgtap_18-1.3.3-1PGDG.rhel9.noarch.rpm pgdg 1.3.3 106.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgtap_18-1.3.3-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtap_18-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtap_18-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtap_18-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtap_18-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtap_18-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 18 pgtap_18 pgtap_18-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 107.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgtap_18-1.3.3-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtap_18-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtap_18-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgtap_18 pgtap_18-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtap_18-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtap_18-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgtap_18 pgtap_18-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtap_18-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pgtap_18 pgtap_18-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 106.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgtap_18-1.3.3-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d13.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg13+1_all.deb
@ u22.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.x86_64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.aarch64 18 postgresql-18-pgtap postgresql-18-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-18-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ el8.x86_64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtap_17-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtap_17-1.3.4-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 17 pgtap_17 pgtap_17-1.3.3-1PGDG.rhel8.noarch.rpm pgdg 1.3.3 117.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgtap_17-1.3.3-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtap_17-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgtap_17-1.3.4-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtap_17-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtap_17-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtap_17-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtap_17-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtap_17-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 17 pgtap_17 pgtap_17-1.3.3-1PGDG.rhel9.noarch.rpm pgdg 1.3.3 106.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgtap_17-1.3.3-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtap_17-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtap_17-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtap_17-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtap_17-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtap_17-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pgtap_17 pgtap_17-1.3.3-1PGDG.rhel9.noarch.rpm pgdg 1.3.3 106.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgtap_17-1.3.3-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtap_17-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtap_17-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtap_17-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtap_17-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtap_17-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 17 pgtap_17 pgtap_17-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 107.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgtap_17-1.3.3-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtap_17-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtap_17-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgtap_17 pgtap_17-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtap_17-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtap_17-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgtap_17 pgtap_17-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtap_17-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pgtap_17 pgtap_17-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 106.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgtap_17-1.3.3-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d13.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg13+1_all.deb
@ u22.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 45.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 45.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.x86_64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.aarch64 17 postgresql-17-pgtap postgresql-17-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-17-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ el8.x86_64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtap_16-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtap_16-1.3.4-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 pgtap_16 pgtap_16-1.3.3-1PGDG.rhel8.noarch.rpm pgdg 1.3.3 117.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgtap_16-1.3.3-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtap_16-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgtap_16-1.3.4-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtap_16-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtap_16-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtap_16-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtap_16-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtap_16-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 pgtap_16 pgtap_16-1.3.1-1PGDG.rhel9.x86_64.rpm pgdg 1.3.1 109.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgtap_16-1.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtap_16-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtap_16-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtap_16-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtap_16-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtap_16-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pgtap_16 pgtap_16-1.3.3-1PGDG.rhel9.noarch.rpm pgdg 1.3.3 106.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtap_16-1.3.3-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pgtap_16 pgtap_16-1.3.1-1PGDG.rhel9.aarch64.rpm pgdg 1.3.1 109.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgtap_16-1.3.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtap_16-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtap_16-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtap_16-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtap_16-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtap_16-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 16 pgtap_16 pgtap_16-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 107.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgtap_16-1.3.3-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtap_16-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtap_16-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgtap_16 pgtap_16-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtap_16-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtap_16-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgtap_16 pgtap_16-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtap_16-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pgtap_16 pgtap_16-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 106.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgtap_16-1.3.3-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d13.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg13+1_all.deb
@ u22.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.x86_64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.aarch64 16 postgresql-16-pgtap postgresql-16-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-16-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ el8.x86_64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtap_15-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtap_15-1.3.4-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pgtap_15 pgtap_15-1.3.3-1PGDG.rhel8.noarch.rpm pgdg 1.3.3 117.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtap_15-1.3.3-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pgtap_15 pgtap_15-1.2.0-1.rhel8.noarch.rpm pgdg 1.2.0 113.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgtap_15-1.2.0-1.rhel8.noarch.rpm
@ el8.aarch64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel8.10.noarch.rpm pgdg 1.3.4 118.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtap_15-1.3.4-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel8.noarch.rpm pgdg 1.3.4 118.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgtap_15-1.3.4-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtap_15-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtap_15-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtap_15-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtap_15-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtap_15-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pgtap_15 pgtap_15-1.3.1-1PGDG.rhel9.x86_64.rpm pgdg 1.3.1 109.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgtap_15-1.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel9.9.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtap_15-1.3.4-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtap_15-1.3.4-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel9.7.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtap_15-1.3.4-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel9.8.noarch.rpm pgdg 1.3.4 106.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtap_15-1.3.4-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel9.noarch.rpm pgdg 1.3.4 106.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtap_15-1.3.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pgtap_15 pgtap_15-1.3.3-1PGDG.rhel9.noarch.rpm pgdg 1.3.3 106.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtap_15-1.3.3-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pgtap_15 pgtap_15-1.3.1-1PGDG.rhel9.aarch64.rpm pgdg 1.3.1 109.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgtap_15-1.3.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtap_15-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtap_15-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtap_15-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtap_15-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtap_15-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 15 pgtap_15 pgtap_15-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 107.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgtap_15-1.3.3-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel10.3.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtap_15-1.3.4-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtap_15-1.3.4-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgtap_15 pgtap_15-1.3.4-4PGDG.rhel10.1.noarch.rpm pgdg 1.3.4 107.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtap_15-1.3.4-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel10.2.noarch.rpm pgdg 1.3.4 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtap_15-1.3.4-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgtap_15 pgtap_15-1.3.4-1PGDG.rhel10.noarch.rpm pgdg 1.3.4 107.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtap_15-1.3.4-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pgtap_15 pgtap_15-1.3.3-1PGDG.rhel10.noarch.rpm pgdg 1.3.3 106.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgtap_15-1.3.3-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg12+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg12+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg12+2_all.deb
@ d12.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg12+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg12+1_all.deb
@ d13.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg13+1_all.deb pgdg 1.3.4 62.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg13+2_all.deb pgdg 1.3.4 62.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg13+2_all.deb
@ d13.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg13+1_all.deb pgdg 1.3.4 62.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg13+1_all.deb
@ u22.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg22.04+1_all.deb pgdg 1.3.4 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg22.04+2_all.deb pgdg 1.3.4 47.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg22.04+2_all.deb
@ u22.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg22.04+1_all.deb pgdg 1.3.4 46.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg22.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg24.04+1_all.deb pgdg 1.3.4 44.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg24.04+2_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg24.04+2_all.deb
@ u24.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg24.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg24.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.x86_64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-2.pgdg26.04+1_all.deb pgdg 1.3.4 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-2.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg26.04+2_all.deb pgdg 1.3.4 44.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg26.04+2_all.deb
@ u26.aarch64 15 postgresql-15-pgtap postgresql-15-pgtap_1.3.4-1.pgdg26.04+1_all.deb pgdg 1.3.4 44.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgtap/postgresql-15-pgtap_1.3.4-1.pgdg26.04+1_all.deb
{{< /pgext_matrix >}}


## Install

You can install `pgtap` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgtap
```

```bash {tab="pig" value="pig"}
pig ext install -y pgtap -v 19  # PG 19
pig ext install -y pgtap -v 18  # PG 18
pig ext install -y pgtap -v 17  # PG 17
pig ext install -y pgtap -v 16  # PG 16
pig ext install -y pgtap -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgtap_19       # PG 19
dnf install -y pgtap_18       # PG 18
dnf install -y pgtap_17       # PG 17
dnf install -y pgtap_16       # PG 16
dnf install -y pgtap_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgtap   # PG 19
apt install -y postgresql-18-pgtap   # PG 18
apt install -y postgresql-17-pgtap   # PG 17
apt install -y postgresql-16-pgtap   # PG 16
apt install -y postgresql-15-pgtap   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgtap" CASCADE;  -- requires: plpgsql
```

## Usage

Sources:

- [v1.3.4 README](https://github.com/theory/pgtap/blob/v1.3.4/README.md)
- [v1.3.4 release history](https://github.com/theory/pgtap/blob/v1.3.4/Changes)
- [Control file](https://github.com/theory/pgtap/blob/v1.3.4/pgtap.control)
- [SQL definitions](https://github.com/theory/pgtap/blob/v1.3.4/sql/pgtap.sql.in)

`pgtap` is a unit testing framework for PostgreSQL that produces TAP (Test Anything Protocol) output, providing hundreds of assertion functions for testing database objects and query results.

```sql
CREATE EXTENSION pgtap;
```

### Test Structure

```sql
BEGIN;
SELECT plan(3);  -- declare how many tests to run

SELECT ok(1 = 1, 'one equals one');
SELECT is(1 + 1, 2, 'addition works');
SELECT isnt(1, 2, 'one is not two');

SELECT * FROM finish();
ROLLBACK;
```

Use `no_plan()` when the test count is not known in advance:

```sql
BEGIN;
SELECT * FROM no_plan();
SELECT ok(2 > 1, 'comparison works');
SELECT * FROM finish();
ROLLBACK;
```

### Basic Assertions

```sql
SELECT ok(expression, description);           -- boolean test
SELECT is(got, expected, description);         -- equality test
SELECT isnt(got, unexpected, description);     -- inequality test
SELECT matches(value, regex, description);     -- regex match
```

### Schema Testing

```sql
SELECT has_table('users');
SELECT has_table('myschema', 'users', 'users table exists');
SELECT has_column('users', 'email');
SELECT col_type_is('users', 'email', 'text');
SELECT col_not_null('users', 'id');
SELECT col_has_default('users', 'created_at');
SELECT has_function('calculate_total');
SELECT has_function('calculate_total', ARRAY['integer', 'numeric']);
SELECT has_index('users', 'users_email_idx');
SELECT has_pk('users');
SELECT has_fk('orders');
```

### Error Testing

```sql
SELECT lives_ok('INSERT INTO t(id) VALUES (1)', 'insert succeeds');
SELECT throws_ok(
  'SELECT 1/0',
  '22012',          -- SQLSTATE for division by zero
  'division by zero'
);
```

### Query Result Testing

```sql
-- Compare ordered result sets
SELECT results_eq(
  'SELECT * FROM active_users()',
  'SELECT * FROM users WHERE active',
  'active_users returns correct rows'
);

-- Compare unordered result sets
SELECT set_eq(
  'SELECT * FROM active_ids()',
  ARRAY[2, 3, 4, 5]
);

-- Check query returns no rows
SELECT is_empty('SELECT * FROM users WHERE id = -1');

-- Compare bag (multiset) results
SELECT bag_eq(
  'SELECT color FROM items',
  $$VALUES ('red'), ('blue'), ('red')$$
);
```

### Running Tests with pg_prove

```bash
pg_prove -d mydb tests/*.sql
pg_prove -d mydb --ext .sql --recurse tests/
```

### xUnit Style

```sql
CREATE FUNCTION test_my_feature() RETURNS SETOF text AS $$
BEGIN
  RETURN NEXT ok(1 = 1, 'basic check');
  RETURN NEXT is(abs(-1), 1, 'absolute value works');
END;
$$ LANGUAGE plpgsql;

SELECT * FROM runtests('test_my_feature');
```

### Version 1.3.4 and Test Boundaries

Version 1.3.4 adds `index_is_partial()` and name/name overloads of `has_composite()` and `hasnt_composite()`, and repairs several older upgrade paths. Install the matching scripts before `ALTER EXTENSION pgtap UPDATE TO '1.3.4'`. The control file requires `plpgsql`, sets `superuser = false`, and permits relocation; shared preload is unnecessary. A role still needs CREATE on the database and suitable privileges for the objects a test exercises.

Run tests against disposable fixtures or an isolated test database. Transaction rollback does not undo external actions performed by the functions being tested. The pg_prove client must be installed separately; extension installation alone does not provide that runner.
