---
title: "dbt2"
linkTitle: "dbt2"
description: "OSDL-DBT-2 test kit"
weight: 3220
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/osdldbt/dbt2">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">osdldbt/dbt2</div>
    <div class="ext-card__desc">https://github.com/osdldbt/dbt2</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/dbt2-0.62.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">dbt2-0.62.0.tar.gz</div>
    <div class="ext-card__desc">dbt2-0.62.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`dbt2`**](/ext/e/dbt2) | `0.62.0` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license artistic20" href="/ext/license#artistic20">Artistic-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3220  | [**`dbt2`**](/ext/e/dbt2) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`faker`](/ext/e/faker) [`pg_mockable`](/ext/e/pg_mockable) [`pgtap`](/ext/e/pgtap) [`pgsqlmock`](/ext/e/pgsqlmock) [`omni_test`](/ext/e/omni_test) [`random`](/ext/e/random) [`tsm_system_time`](/ext/e/tsm_system_time) [`tsm_system_rows`](/ext/e/tsm_system_rows) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Stored functions only.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `0.62.0` | {{< pgvers "19,18,17,16,15" >}} | `dbt2` | - |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.62.0` | {{< pgvers "19,18,17,16,15" >}} | `dbt2-pg$v-extensions` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.62.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-dbt2` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 6 |
| el9.x86_64 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 7 | AVAIL PGDG 0.62.0 8 | AVAIL PGDG 0.62.0 10 | AVAIL PGDG 0.62.0 14 |
| el9.aarch64 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 7 | AVAIL PGDG 0.62.0 8 | AVAIL PGDG 0.62.0 10 | AVAIL PGDG 0.62.0 14 |
| el10.x86_64 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 7 | AVAIL PGDG 0.62.0 8 | AVAIL PGDG 0.62.0 8 | AVAIL PGDG 0.62.0 8 |
| el10.aarch64 | AVAIL PGDG 0.62.0 3 | AVAIL PGDG 0.62.0 7 | AVAIL PGDG 0.62.0 8 | AVAIL PGDG 0.62.0 8 | AVAIL PGDG 0.62.0 8 |
| d12.x86_64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 | AVAIL PIGSTY 0.62.0 1 |
@ el9.x86_64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 32.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm pgdg 0.62.0 32.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 dbt2-pg19-extensions dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/dbt2-pg19-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb pigsty 0.62.0 55.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb pigsty 0.62.0 54.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~trixie_amd64.deb pigsty 0.62.0 55.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~trixie_arm64.deb pigsty 0.62.0 54.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~jammy_amd64.deb pigsty 0.62.0 59.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~jammy_arm64.deb pigsty 0.62.0 59.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~noble_amd64.deb pigsty 0.62.0 58.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~noble_arm64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~resolute_amd64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-dbt2 postgresql-19-dbt2_0.62.0-1PGSTY~resolute_arm64.deb pigsty 0.62.0 56.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-19-dbt2_0.62.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-1PIGSTY.el8.x86_64.rpm pigsty 0.61.7 29.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/dbt2-pg18-extensions-0.61.7-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-1PIGSTY.el8.aarch64.rpm pigsty 0.61.7 28.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/dbt2-pg18-extensions-0.61.7-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm pgdg 0.61.7 30.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/dbt2-pg18-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm pgdg 0.61.7 29.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/dbt2-pg18-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm pgdg 0.61.7 29.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/dbt2-pg18-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm pgdg 0.61.7 29.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/dbt2-pg18-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm pgdg 0.61.7 30.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/dbt2-pg18-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm pgdg 0.61.7 30.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/dbt2-pg18-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm pgdg 0.62.0 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/dbt2-pg18-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/dbt2-pg18-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm pgdg 0.61.7 30.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/dbt2-pg18-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 dbt2-pg18-extensions dbt2-pg18-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm pgdg 0.61.7 30.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/dbt2-pg18-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb pigsty 0.62.0 55.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb pigsty 0.62.0 54.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~trixie_amd64.deb pigsty 0.62.0 55.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~trixie_arm64.deb pigsty 0.62.0 54.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~jammy_amd64.deb pigsty 0.62.0 59.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~jammy_arm64.deb pigsty 0.62.0 59.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~noble_amd64.deb pigsty 0.62.0 58.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~noble_arm64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~resolute_amd64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-dbt2 postgresql-18-dbt2_0.62.0-1PGSTY~resolute_arm64.deb pigsty 0.62.0 56.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-18-dbt2_0.62.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-1PIGSTY.el8.x86_64.rpm pigsty 0.61.7 29.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/dbt2-pg17-extensions-0.61.7-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-1PIGSTY.el8.aarch64.rpm pigsty 0.61.7 28.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/dbt2-pg17-extensions-0.61.7-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm pgdg 0.61.7 30.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm pgdg 0.61.7 29.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.6-2PGDG.rhel9.x86_64.rpm pgdg 0.61.6 30.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/dbt2-pg17-extensions-0.61.6-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm pgdg 0.61.7 29.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm pgdg 0.61.7 29.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.6-2PGDG.rhel9.aarch64.rpm pgdg 0.61.6 29.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/dbt2-pg17-extensions-0.61.6-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 32.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm pgdg 0.61.7 30.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm pgdg 0.61.7 30.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.6-2PGDG.rhel10.x86_64.rpm pgdg 0.61.6 30.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/dbt2-pg17-extensions-0.61.6-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm pgdg 0.61.7 30.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm pgdg 0.61.7 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 dbt2-pg17-extensions dbt2-pg17-extensions-0.61.6-2PGDG.rhel10.aarch64.rpm pgdg 0.61.6 30.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/dbt2-pg17-extensions-0.61.6-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb pigsty 0.62.0 55.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb pigsty 0.62.0 54.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~trixie_amd64.deb pigsty 0.62.0 55.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~trixie_arm64.deb pigsty 0.62.0 54.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~jammy_amd64.deb pigsty 0.62.0 75.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~jammy_arm64.deb pigsty 0.62.0 75.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~noble_amd64.deb pigsty 0.62.0 58.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~noble_arm64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~resolute_amd64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-dbt2 postgresql-17-dbt2_0.62.0-1PGSTY~resolute_arm64.deb pigsty 0.62.0 56.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-17-dbt2_0.62.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.53.7-1PGDG.rhel8.x86_64.rpm pgdg 0.53.7 29.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/dbt2-pg16-extensions-0.53.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.53.7-1PGDG.rhel8.aarch64.rpm pgdg 0.53.7 29.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/dbt2-pg16-extensions-0.53.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm pgdg 0.61.7 30.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm pgdg 0.61.7 29.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.6-2PGDG.rhel9.x86_64.rpm pgdg 0.61.6 30.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.61.6-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.53.7-1PGDG.rhel9.x86_64.rpm pgdg 0.53.7 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.53.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.53.6-1PGDG.rhel9.x86_64.rpm pgdg 0.53.6 30.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/dbt2-pg16-extensions-0.53.6-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm pgdg 0.61.7 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm pgdg 0.61.7 29.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.6-2PGDG.rhel9.aarch64.rpm pgdg 0.61.6 29.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.61.6-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.53.7-1PGDG.rhel9.aarch64.rpm pgdg 0.53.7 30.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.53.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.53.6-1PGDG.rhel9.aarch64.rpm pgdg 0.53.6 29.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/dbt2-pg16-extensions-0.53.6-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm pgdg 0.61.7 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm pgdg 0.61.7 30.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.6-2PGDG.rhel10.x86_64.rpm pgdg 0.61.6 30.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/dbt2-pg16-extensions-0.61.6-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm pgdg 0.62.0 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm pgdg 0.61.7 30.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm pgdg 0.61.7 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 dbt2-pg16-extensions dbt2-pg16-extensions-0.61.6-2PGDG.rhel10.aarch64.rpm pgdg 0.61.6 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/dbt2-pg16-extensions-0.61.6-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb pigsty 0.62.0 55.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb pigsty 0.62.0 54.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~trixie_amd64.deb pigsty 0.62.0 55.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~trixie_arm64.deb pigsty 0.62.0 54.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~jammy_amd64.deb pigsty 0.62.0 74.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~jammy_arm64.deb pigsty 0.62.0 73.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~noble_amd64.deb pigsty 0.62.0 58.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~noble_arm64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~resolute_amd64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-dbt2 postgresql-16-dbt2_0.62.0-1PGSTY~resolute_arm64.deb pigsty 0.62.0 56.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-16-dbt2_0.62.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.7-1PGDG.rhel8.x86_64.rpm pgdg 0.53.7 29.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/dbt2-pg15-extensions-0.53.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.4-1PGDG.rhel8.x86_64.rpm pgdg 0.53.4 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/dbt2-pg15-extensions-0.53.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.50.1-1.rhel8.x86_64.rpm pgdg 0.50.1 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/dbt2-pg15-extensions-0.50.1-1.rhel8.x86_64.rpm
@ el8.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.49.1-1.rhel8.x86_64.rpm pgdg 0.49.1 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/dbt2-pg15-extensions-0.49.1-1.rhel8.x86_64.rpm
@ el8.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.48.7-1.rhel8.x86_64.rpm pgdg 0.48.7 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/dbt2-pg15-extensions-0.48.7-1.rhel8.x86_64.rpm
@ el8.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.7-1PGDG.rhel8.aarch64.rpm pgdg 0.53.7 29.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/dbt2-pg15-extensions-0.53.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.4-1PGDG.rhel8.aarch64.rpm pgdg 0.53.4 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/dbt2-pg15-extensions-0.53.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.50.1-1.rhel8.aarch64.rpm pgdg 0.50.1 29.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/dbt2-pg15-extensions-0.50.1-1.rhel8.aarch64.rpm
@ el8.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.49.1-1.rhel8.aarch64.rpm pgdg 0.49.1 29.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/dbt2-pg15-extensions-0.49.1-1.rhel8.aarch64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.62.0 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm pgdg 0.61.7 30.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.61.7-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm pgdg 0.61.7 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.61.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.6-2PGDG.rhel9.x86_64.rpm pgdg 0.61.6 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.61.6-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.7-1PGDG.rhel9.x86_64.rpm pgdg 0.53.7 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.53.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.4-1PGDG.rhel9.x86_64.rpm pgdg 0.53.4 30.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.53.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.50.1-1.rhel9.x86_64.rpm pgdg 0.50.1 30.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.50.1-1.rhel9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.49.1-1.rhel9.x86_64.rpm pgdg 0.49.1 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.49.1-1.rhel9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.48.7-1.rhel9.x86_64.rpm pgdg 0.48.7 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.48.7-1.rhel9.x86_64.rpm
@ el9.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.48.3-2.rhel9.x86_64.rpm pgdg 0.48.3 29.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/dbt2-pg15-extensions-0.48.3-2.rhel9.x86_64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.62.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm pgdg 0.61.7 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.61.7-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm pgdg 0.61.7 29.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.61.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.6-2PGDG.rhel9.aarch64.rpm pgdg 0.61.6 29.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.61.6-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.7-1PGDG.rhel9.aarch64.rpm pgdg 0.53.7 29.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.53.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.53.4-1PGDG.rhel9.aarch64.rpm pgdg 0.53.4 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.53.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.50.1-1.rhel9.aarch64.rpm pgdg 0.50.1 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.50.1-1.rhel9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.49.1-1.rhel9.aarch64.rpm pgdg 0.49.1 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.49.1-1.rhel9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.48.7-1.rhel9.aarch64.rpm pgdg 0.48.7 29.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.48.7-1.rhel9.aarch64.rpm
@ el9.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.48.3-2.rhel9.aarch64.rpm pgdg 0.48.3 29.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/dbt2-pg15-extensions-0.48.3-2.rhel9.aarch64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 32.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.62.0 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm pgdg 0.61.7 30.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.61.7-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm pgdg 0.61.7 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.61.7-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.6-2PGDG.rhel10.x86_64.rpm pgdg 0.61.6 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/dbt2-pg15-extensions-0.61.6-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.62.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.62.0 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.62.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm pgdg 0.61.7 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.61.7-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm pgdg 0.61.7 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.61.7-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 dbt2-pg15-extensions dbt2-pg15-extensions-0.61.6-2PGDG.rhel10.aarch64.rpm pgdg 0.61.6 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/dbt2-pg15-extensions-0.61.6-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb pigsty 0.62.0 55.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb pigsty 0.62.0 54.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~trixie_amd64.deb pigsty 0.62.0 55.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~trixie_arm64.deb pigsty 0.62.0 54.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~jammy_amd64.deb pigsty 0.62.0 74.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~jammy_arm64.deb pigsty 0.62.0 73.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~noble_amd64.deb pigsty 0.62.0 58.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~noble_arm64.deb pigsty 0.62.0 57.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~resolute_amd64.deb pigsty 0.62.0 57.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-dbt2 postgresql-15-dbt2_0.62.0-1PGSTY~resolute_arm64.deb pigsty 0.62.0 56.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/dbt2-extensions/postgresql-15-dbt2_0.62.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `dbt2` using `pig build`:

```bash
pig build pkg dbt2         # build RPM / DEB packages
```


## Install

You can install `dbt2` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install dbt2
```

```bash {tab="pig" value="pig"}
pig ext install -y dbt2 -v 19  # PG 19
pig ext install -y dbt2 -v 18  # PG 18
pig ext install -y dbt2 -v 17  # PG 17
pig ext install -y dbt2 -v 16  # PG 16
pig ext install -y dbt2 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y dbt2-pg19-extensions       # PG 19
dnf install -y dbt2-pg18-extensions       # PG 18
dnf install -y dbt2-pg17-extensions       # PG 17
dnf install -y dbt2-pg16-extensions       # PG 16
dnf install -y dbt2-pg15-extensions       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-dbt2   # PG 19
apt install -y postgresql-18-dbt2   # PG 18
apt install -y postgresql-17-dbt2   # PG 17
apt install -y postgresql-16-dbt2   # PG 16
apt install -y postgresql-15-dbt2   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "dbt2";
```




## Usage

> [dbt2: OSDL-DBT-2 test kit](https://github.com/osdldbt/dbt2)

`dbt2` is a TPC-C benchmark implementation for PostgreSQL. The extension provides stored procedures that implement the five standard TPC-C transaction types.

```sql
CREATE EXTENSION dbt2;
```

### TPC-C Transaction Types

The extension provides stored procedures for the five standard TPC-C transactions:

- **New Order**: Creates a new order with multiple line items, updating stock levels
- **Payment**: Processes a customer payment, updating warehouse and district balances
- **Order Status**: Retrieves the status of a customer's most recent order
- **Delivery**: Processes pending orders for delivery across all districts
- **Stock Level**: Checks the count of recently sold items with low stock

### Benchmark Workflow

The `dbt2` system consists of:

1. **Database extension** (`dbt2`): Stored procedures for TPC-C transactions
2. **Data loader**: Populates the benchmark tables with TPC-C data
3. **Driver**: Generates transaction workloads simulating terminal users
4. **Client**: Manages connections between the driver and database

### Running Benchmarks

The benchmark is typically run using the `dbt2` command-line tools (separate from the extension):

```bash
# Build the benchmark database
dbt2 build --dbms pgsql --warehouses 10

# Run the benchmark
dbt2 run --dbms pgsql --warehouses 10 --duration 300 --connections 10

# Generate report
dbt2 report --dbms pgsql
```

### TPC-C Schema

The benchmark uses these standard tables: `warehouse`, `district`, `customer`, `history`, `new_order`, `orders`, `order_line`, `item`, and `stock`.

Refer to the `doc/` directory in the repository for detailed configuration and tuning options.
