---
title: "pldbgapi"
linkTitle: "pldbgapi"
description: "server-side support for debugging PL/pgSQL functions"
weight: 3050
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/pldebugger">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">EnterpriseDB/pldebugger</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/pldebugger</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pldebugger-1.11.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pldebugger-1.11.tar.gz</div>
    <div class="ext-card__desc">pldebugger-1.11.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pldebugger`**](/ext/e/pldbgapi) | `1.11` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license artistic20" href="/ext/license#artistic20">Artistic-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3050  | [**`pldbgapi`**](/ext/e/pldbgapi) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`plpgsql_check`](/ext/e/plpgsql_check) [`plprofiler`](/ext/e/plprofiler) [`pglinter`](/ext/e/pglinter) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`auto_explain`](/ext/e/auto_explain) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pg_show_plans`](/ext/e/pg_show_plans) [`pg_store_plans`](/ext/e/pg_store_plans) [`hypopg`](/ext/e/hypopg) [`index_advisor`](/ext/e/index_advisor) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.11` | {{< pgvers "19,18,17,16,15" >}} | `pldebugger` | - |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.11` | {{< pgvers "19,18,17,16,15" >}} | `pldebugger_$v` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.11` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pldebugger` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 4 | AVAIL PGDG 1.11 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 4 | AVAIL PGDG 1.11 4 |
| el9.x86_64 | AVAIL PIGSTY 1.11 4 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 9 | AVAIL PGDG 1.11 9 |
| el9.aarch64 | AVAIL PIGSTY 1.11 4 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 9 | AVAIL PGDG 1.11 9 |
| el10.x86_64 | AVAIL PIGSTY 1.11 4 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 |
| el10.aarch64 | AVAIL PIGSTY 1.11 4 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 | AVAIL PGDG 1.11 8 |
| d12.x86_64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| d12.aarch64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| d13.x86_64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| d13.aarch64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| u22.x86_64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| u22.aarch64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| u24.x86_64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| u24.aarch64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| u26.x86_64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
| u26.aarch64 | AVAIL PGDG 1.11 2 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 | AVAIL PGDG 1.11 3 |
@ el9.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGSTY.el9.x86_64.rpm pigsty 1.11 82.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pldebugger_19-1.11-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel9.9.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pldebugger_19-1.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel9.8.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pldebugger_19-1.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel9.7.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pldebugger_19-1.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGSTY.el9.aarch64.rpm pigsty 1.11 81.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pldebugger_19-1.11-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel9.9.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pldebugger_19-1.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel9.8.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pldebugger_19-1.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel9.7.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pldebugger_19-1.11-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGSTY.el10.x86_64.rpm pigsty 1.11 82.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pldebugger_19-1.11-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel10.3.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pldebugger_19-1.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pldebugger_19-1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel10.1.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pldebugger_19-1.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGSTY.el10.aarch64.rpm pigsty 1.11 81.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pldebugger_19-1.11-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel10.3.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pldebugger_19-1.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pldebugger_19-1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pldebugger_19 pldebugger_19-1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 1.11 38.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pldebugger_19-1.11-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg12+1_amd64.deb pgdg 1.11 72.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~bookworm_amd64.deb pigsty 1.11 70.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg12+1_arm64.deb pgdg 1.11 70.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~bookworm_arm64.deb pigsty 1.11 69.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg13+1_amd64.deb pgdg 1.11 72.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~trixie_amd64.deb pigsty 1.11 71.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg13+1_arm64.deb pgdg 1.11 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~trixie_arm64.deb pigsty 1.11 70.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg22.04+1_amd64.deb pgdg 1.11 73.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~jammy_amd64.deb pigsty 1.11 75.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg22.04+1_arm64.deb pgdg 1.11 72.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~jammy_arm64.deb pigsty 1.11 75.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg24.04+1_amd64.deb pgdg 1.11 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~noble_amd64.deb pigsty 1.11 73.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg24.04+1_arm64.deb pgdg 1.11 69.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~noble_arm64.deb pigsty 1.11 72.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg26.04+1_amd64.deb pgdg 1.11 70.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~resolute_amd64.deb pigsty 1.11 73.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1.pgdg26.04+1_arm64.deb pgdg 1.11 69.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pldebugger postgresql-19-pldebugger_1.11-1PGSTY~resolute_arm64.deb pigsty 1.11 72.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pldebugger/postgresql-19-pldebugger_1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel8.10.x86_64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pldebugger_18-1.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel8.10.x86_64.rpm pgdg 1.10 39.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pldebugger_18-1.10-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pldebugger_18 pldebugger_18-1.9-1PGDG.rhel8.x86_64.rpm pgdg 1.9 38.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pldebugger_18-1.9-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel8.10.aarch64.rpm pgdg 1.11 40.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pldebugger_18-1.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel8.10.aarch64.rpm pgdg 1.10 38.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pldebugger_18-1.10-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pldebugger_18 pldebugger_18-1.9-1PGDG.rhel8.aarch64.rpm pgdg 1.9 37.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pldebugger_18-1.9-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel9.9.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel9.8.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel9.7.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel9.9.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.10-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel9.8.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.10-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel9.7.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.10-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.10-1PGDG.rhel9.8.x86_64.rpm pgdg 1.10 37.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pldebugger_18 pldebugger_18-1.9-1PGDG.rhel9.x86_64.rpm pgdg 1.9 36.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pldebugger_18-1.9-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel9.9.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel9.8.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel9.7.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel9.9.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.10-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel9.8.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.10-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel9.7.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.10-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.10-1PGDG.rhel9.8.aarch64.rpm pgdg 1.10 36.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pldebugger_18 pldebugger_18-1.9-1PGDG.rhel9.aarch64.rpm pgdg 1.9 36.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pldebugger_18-1.9-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel10.3.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel10.1.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel10.3.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.10-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel10.2.x86_64.rpm pgdg 1.10 37.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.10-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel10.1.x86_64.rpm pgdg 1.10 37.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.10-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.10-1PGDG.rhel10.2.x86_64.rpm pgdg 1.10 37.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pldebugger_18 pldebugger_18-1.9-1PGDG.rhel10.x86_64.rpm pgdg 1.9 37.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pldebugger_18-1.9-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel10.3.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 1.11 38.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 1.11 38.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel10.3.aarch64.rpm pgdg 1.10 37.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.10-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel10.2.aarch64.rpm pgdg 1.10 37.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.10-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.10-5PGDG.rhel10.1.aarch64.rpm pgdg 1.10 37.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.10-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.10-1PGDG.rhel10.2.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.10-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pldebugger_18 pldebugger_18-1.9-1PGDG.rhel10.aarch64.rpm pgdg 1.9 37.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pldebugger_18-1.9-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg12+1_amd64.deb pgdg 1.11 72.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg12+2_amd64.deb pgdg 1.10 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg12+1_amd64.deb pgdg 1.10 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg12+1_arm64.deb pgdg 1.11 70.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg12+2_arm64.deb pgdg 1.10 70.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg12+1_arm64.deb pgdg 1.10 70.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg13+1_amd64.deb pgdg 1.11 72.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg13+2_amd64.deb pgdg 1.10 71.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg13+1_amd64.deb pgdg 1.10 72.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg13+1_arm64.deb pgdg 1.11 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg13+2_arm64.deb pgdg 1.10 70.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg13+1_arm64.deb pgdg 1.10 70.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg22.04+1_amd64.deb pgdg 1.11 73.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg22.04+2_amd64.deb pgdg 1.10 72.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg22.04+1_amd64.deb pgdg 1.10 72.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg22.04+1_arm64.deb pgdg 1.11 72.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg22.04+2_arm64.deb pgdg 1.10 71.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg22.04+1_arm64.deb pgdg 1.10 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg24.04+1_amd64.deb pgdg 1.11 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg24.04+2_amd64.deb pgdg 1.10 70.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg24.04+1_amd64.deb pgdg 1.10 70.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg24.04+1_arm64.deb pgdg 1.11 69.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg24.04+2_arm64.deb pgdg 1.10 68.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg24.04+1_arm64.deb pgdg 1.10 68.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg26.04+1_amd64.deb pgdg 1.11 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg26.04+2_amd64.deb pgdg 1.10 70.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg26.04+1_amd64.deb pgdg 1.10 70.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.11-1.pgdg26.04+1_arm64.deb pgdg 1.11 69.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg26.04+2_arm64.deb pgdg 1.10 68.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pldebugger postgresql-18-pldebugger_1.10-1.pgdg26.04+1_arm64.deb pgdg 1.10 68.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-18-pldebugger_1.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel8.10.x86_64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pldebugger_17-1.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel8.10.x86_64.rpm pgdg 1.10 39.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pldebugger_17-1.10-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pldebugger_17 pldebugger_17-1.8-1PGDG.rhel8.x86_64.rpm pgdg 1.8 38.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pldebugger_17-1.8-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel8.10.aarch64.rpm pgdg 1.11 40.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pldebugger_17-1.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel8.10.aarch64.rpm pgdg 1.10 38.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pldebugger_17-1.10-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pldebugger_17 pldebugger_17-1.8-1PGDG.rhel8.aarch64.rpm pgdg 1.8 37.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pldebugger_17-1.8-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel9.9.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel9.8.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel9.7.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel9.9.x86_64.rpm pgdg 1.10 37.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.10-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel9.8.x86_64.rpm pgdg 1.10 37.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.10-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel9.7.x86_64.rpm pgdg 1.10 37.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.10-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.10-1PGDG.rhel9.8.x86_64.rpm pgdg 1.10 37.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pldebugger_17 pldebugger_17-1.8-1PGDG.rhel9.x86_64.rpm pgdg 1.8 37.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pldebugger_17-1.8-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel9.9.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel9.8.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel9.7.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel9.9.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.10-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel9.8.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.10-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel9.7.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.10-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.10-1PGDG.rhel9.8.aarch64.rpm pgdg 1.10 36.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pldebugger_17 pldebugger_17-1.8-1PGDG.rhel9.aarch64.rpm pgdg 1.8 36.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pldebugger_17-1.8-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel10.3.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel10.1.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel10.3.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.10-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel10.2.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.10-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel10.1.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.10-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.10-1PGDG.rhel10.2.x86_64.rpm pgdg 1.10 37.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pldebugger_17 pldebugger_17-1.8-3PGDG.rhel10.x86_64.rpm pgdg 1.8 37.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pldebugger_17-1.8-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel10.3.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel10.3.aarch64.rpm pgdg 1.10 37.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.10-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel10.2.aarch64.rpm pgdg 1.10 37.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.10-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.10-5PGDG.rhel10.1.aarch64.rpm pgdg 1.10 37.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.10-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.10-1PGDG.rhel10.2.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.10-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pldebugger_17 pldebugger_17-1.8-3PGDG.rhel10.aarch64.rpm pgdg 1.8 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pldebugger_17-1.8-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg12+1_amd64.deb pgdg 1.11 72.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg12+2_amd64.deb pgdg 1.10 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg12+1_amd64.deb pgdg 1.10 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg12+1_arm64.deb pgdg 1.11 70.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg12+2_arm64.deb pgdg 1.10 70.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg12+1_arm64.deb pgdg 1.10 70.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg13+1_amd64.deb pgdg 1.11 72.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg13+2_amd64.deb pgdg 1.10 71.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg13+1_amd64.deb pgdg 1.10 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg13+1_arm64.deb pgdg 1.11 71.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg13+2_arm64.deb pgdg 1.10 70.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg13+1_arm64.deb pgdg 1.10 70.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg22.04+1_amd64.deb pgdg 1.11 84.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg22.04+2_amd64.deb pgdg 1.10 82.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg22.04+1_amd64.deb pgdg 1.10 83.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg22.04+1_arm64.deb pgdg 1.11 82.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg22.04+2_arm64.deb pgdg 1.10 81.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg22.04+1_arm64.deb pgdg 1.10 81.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg24.04+1_amd64.deb pgdg 1.11 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg24.04+2_amd64.deb pgdg 1.10 70.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg24.04+1_amd64.deb pgdg 1.10 70.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg24.04+1_arm64.deb pgdg 1.11 69.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg24.04+2_arm64.deb pgdg 1.10 68.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg24.04+1_arm64.deb pgdg 1.10 68.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg26.04+1_amd64.deb pgdg 1.11 71.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg26.04+2_amd64.deb pgdg 1.10 70.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg26.04+1_amd64.deb pgdg 1.10 70.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.11-1.pgdg26.04+1_arm64.deb pgdg 1.11 69.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg26.04+2_arm64.deb pgdg 1.10 68.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pldebugger postgresql-17-pldebugger_1.10-1.pgdg26.04+1_arm64.deb pgdg 1.10 68.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-17-pldebugger_1.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel8.10.x86_64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pldebugger_16-1.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel8.10.x86_64.rpm pgdg 1.10 39.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pldebugger_16-1.10-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pldebugger_16 pldebugger_16-1.8-1PGDG.rhel8.x86_64.rpm pgdg 1.8 38.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pldebugger_16-1.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pldebugger_16 pldebugger_16-1.5-3PGDG.rhel8.x86_64.rpm pgdg 1.5 38.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pldebugger_16-1.5-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel8.10.aarch64.rpm pgdg 1.11 40.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pldebugger_16-1.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel8.10.aarch64.rpm pgdg 1.10 38.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pldebugger_16-1.10-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pldebugger_16 pldebugger_16-1.8-1PGDG.rhel8.aarch64.rpm pgdg 1.8 37.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pldebugger_16-1.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pldebugger_16 pldebugger_16-1.5-3PGDG.rhel8.aarch64.rpm pgdg 1.5 37.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pldebugger_16-1.5-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel9.9.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel9.8.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel9.7.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel9.9.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.10-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel9.8.x86_64.rpm pgdg 1.10 37.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.10-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel9.7.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.10-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.10-1PGDG.rhel9.8.x86_64.rpm pgdg 1.10 37.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.8-1PGDG.rhel9.x86_64.rpm pgdg 1.8 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pldebugger_16 pldebugger_16-1.5-3PGDG.rhel9.x86_64.rpm pgdg 1.5 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pldebugger_16-1.5-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel9.9.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel9.8.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel9.7.aarch64.rpm pgdg 1.11 38.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel9.9.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.10-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel9.8.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.10-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel9.7.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.10-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.10-1PGDG.rhel9.8.aarch64.rpm pgdg 1.10 36.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.8-1PGDG.rhel9.aarch64.rpm pgdg 1.8 36.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pldebugger_16 pldebugger_16-1.5-3PGDG.rhel9.aarch64.rpm pgdg 1.5 35.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pldebugger_16-1.5-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel10.3.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 1.11 38.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel10.1.x86_64.rpm pgdg 1.11 39.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel10.3.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.10-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel10.2.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.10-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel10.1.x86_64.rpm pgdg 1.10 37.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.10-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.10-1PGDG.rhel10.2.x86_64.rpm pgdg 1.10 37.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pldebugger_16 pldebugger_16-1.8-3PGDG.rhel10.x86_64.rpm pgdg 1.8 37.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pldebugger_16-1.8-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel10.3.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 1.11 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel10.3.aarch64.rpm pgdg 1.10 37.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.10-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel10.2.aarch64.rpm pgdg 1.10 37.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.10-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.10-5PGDG.rhel10.1.aarch64.rpm pgdg 1.10 37.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.10-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.10-1PGDG.rhel10.2.aarch64.rpm pgdg 1.10 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.10-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pldebugger_16 pldebugger_16-1.8-3PGDG.rhel10.aarch64.rpm pgdg 1.8 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pldebugger_16-1.8-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg12+1_amd64.deb pgdg 1.11 72.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg12+2_amd64.deb pgdg 1.10 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg12+1_amd64.deb pgdg 1.10 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg12+1_arm64.deb pgdg 1.11 70.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg12+2_arm64.deb pgdg 1.10 70.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg12+1_arm64.deb pgdg 1.10 70.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg13+1_amd64.deb pgdg 1.11 72.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg13+2_amd64.deb pgdg 1.10 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg13+1_amd64.deb pgdg 1.10 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg13+1_arm64.deb pgdg 1.11 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg13+2_arm64.deb pgdg 1.10 70.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg13+1_arm64.deb pgdg 1.10 70.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg22.04+1_amd64.deb pgdg 1.11 83.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg22.04+2_amd64.deb pgdg 1.10 82.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg22.04+1_amd64.deb pgdg 1.10 82.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg22.04+1_arm64.deb pgdg 1.11 82.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg22.04+2_arm64.deb pgdg 1.10 81.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg22.04+1_arm64.deb pgdg 1.10 81.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg24.04+1_amd64.deb pgdg 1.11 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg24.04+2_amd64.deb pgdg 1.10 70.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg24.04+1_amd64.deb pgdg 1.10 70.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg24.04+1_arm64.deb pgdg 1.11 69.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg24.04+2_arm64.deb pgdg 1.10 68.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg24.04+1_arm64.deb pgdg 1.10 68.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg26.04+1_amd64.deb pgdg 1.11 71.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg26.04+2_amd64.deb pgdg 1.10 70.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg26.04+1_amd64.deb pgdg 1.10 70.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.11-1.pgdg26.04+1_arm64.deb pgdg 1.11 69.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg26.04+2_arm64.deb pgdg 1.10 68.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pldebugger postgresql-16-pldebugger_1.10-1.pgdg26.04+1_arm64.deb pgdg 1.10 68.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-16-pldebugger_1.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel8.10.x86_64.rpm pgdg 1.11 41.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pldebugger_15-1.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel8.10.x86_64.rpm pgdg 1.10 40.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pldebugger_15-1.10-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pldebugger_15 pldebugger_15-1.8-1PGDG.rhel8.x86_64.rpm pgdg 1.8 39.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pldebugger_15-1.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pldebugger_15 pldebugger_15-1.5-1.rhel8.x86_64.rpm pgdg 1.5 96.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pldebugger_15-1.5-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel8.10.aarch64.rpm pgdg 1.11 40.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pldebugger_15-1.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel8.10.aarch64.rpm pgdg 1.10 39.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pldebugger_15-1.10-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pldebugger_15 pldebugger_15-1.8-1PGDG.rhel8.aarch64.rpm pgdg 1.8 38.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pldebugger_15-1.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pldebugger_15 pldebugger_15-1.5-1.rhel8.aarch64.rpm pgdg 1.5 95.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pldebugger_15-1.5-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel9.9.x86_64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel9.8.x86_64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel9.7.x86_64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel9.9.x86_64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.10-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel9.8.x86_64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.10-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel9.7.x86_64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.10-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.10-1PGDG.rhel9.8.x86_64.rpm pgdg 1.10 39.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.8-1PGDG.rhel9.x86_64.rpm pgdg 1.8 39.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pldebugger_15 pldebugger_15-1.5-1.rhel9.x86_64.rpm pgdg 1.5 98.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pldebugger_15-1.5-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel9.9.aarch64.rpm pgdg 1.11 40.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel9.8.aarch64.rpm pgdg 1.11 40.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel9.7.aarch64.rpm pgdg 1.11 40.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel9.9.aarch64.rpm pgdg 1.10 39.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.10-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel9.8.aarch64.rpm pgdg 1.10 39.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.10-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel9.7.aarch64.rpm pgdg 1.10 39.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.10-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.10-1PGDG.rhel9.8.aarch64.rpm pgdg 1.10 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.8-1PGDG.rhel9.aarch64.rpm pgdg 1.8 38.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pldebugger_15 pldebugger_15-1.5-1.rhel9.aarch64.rpm pgdg 1.5 97.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pldebugger_15-1.5-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel10.3.x86_64.rpm pgdg 1.11 41.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 1.11 41.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel10.1.x86_64.rpm pgdg 1.11 41.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel10.3.x86_64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.10-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel10.2.x86_64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.10-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel10.1.x86_64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.10-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.10-1PGDG.rhel10.2.x86_64.rpm pgdg 1.10 39.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pldebugger_15 pldebugger_15-1.8-3PGDG.rhel10.x86_64.rpm pgdg 1.8 39.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pldebugger_15-1.8-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel10.3.aarch64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 1.11 41.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 1.11 41.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel10.3.aarch64.rpm pgdg 1.10 39.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.10-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel10.2.aarch64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.10-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.10-5PGDG.rhel10.1.aarch64.rpm pgdg 1.10 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.10-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.10-1PGDG.rhel10.2.aarch64.rpm pgdg 1.10 39.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.10-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pldebugger_15 pldebugger_15-1.8-3PGDG.rhel10.aarch64.rpm pgdg 1.8 39.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pldebugger_15-1.8-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg12+1_amd64.deb pgdg 1.11 72.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg12+2_amd64.deb pgdg 1.10 72.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg12+1_amd64.deb pgdg 1.10 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg12+1_arm64.deb pgdg 1.11 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg12+2_arm64.deb pgdg 1.10 70.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg12+1_arm64.deb pgdg 1.10 70.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg13+1_amd64.deb pgdg 1.11 73.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg13+2_amd64.deb pgdg 1.10 72.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg13+1_amd64.deb pgdg 1.10 72.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg13+1_arm64.deb pgdg 1.11 72.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg13+2_arm64.deb pgdg 1.10 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg13+1_arm64.deb pgdg 1.10 71.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg22.04+1_amd64.deb pgdg 1.11 84.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg22.04+2_amd64.deb pgdg 1.10 83.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg22.04+1_amd64.deb pgdg 1.10 84.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg22.04+1_arm64.deb pgdg 1.11 83.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg22.04+2_arm64.deb pgdg 1.10 82.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg22.04+1_arm64.deb pgdg 1.10 82.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg24.04+1_amd64.deb pgdg 1.11 72.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg24.04+2_amd64.deb pgdg 1.10 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg24.04+1_amd64.deb pgdg 1.10 72.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg24.04+1_arm64.deb pgdg 1.11 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg24.04+2_arm64.deb pgdg 1.10 70.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg24.04+1_arm64.deb pgdg 1.10 70.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg26.04+1_amd64.deb pgdg 1.11 72.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg26.04+2_amd64.deb pgdg 1.10 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg26.04+1_amd64.deb pgdg 1.10 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.11-1.pgdg26.04+1_arm64.deb pgdg 1.11 70.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg26.04+2_arm64.deb pgdg 1.10 69.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pldebugger postgresql-15-pldebugger_1.10-1.pgdg26.04+1_arm64.deb pgdg 1.10 70.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pldebugger/postgresql-15-pldebugger_1.10-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pldebugger` using `pig build`:

```bash
pig build pkg pldebugger         # build RPM / DEB packages
```


## Install

You can install `pldebugger` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pldebugger
```

```bash {tab="pig" value="pig"}
pig ext install -y pldebugger -v 19  # PG 19
pig ext install -y pldebugger -v 18  # PG 18
pig ext install -y pldebugger -v 17  # PG 17
pig ext install -y pldebugger -v 16  # PG 16
pig ext install -y pldebugger -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pldebugger_19       # PG 19
dnf install -y pldebugger_18       # PG 18
dnf install -y pldebugger_17       # PG 17
dnf install -y pldebugger_16       # PG 16
dnf install -y pldebugger_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pldebugger   # PG 19
apt install -y postgresql-18-pldebugger   # PG 18
apt install -y postgresql-17-pldebugger   # PG 17
apt install -y postgresql-16-pldebugger   # PG 16
apt install -y postgresql-15-pldebugger   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = '$libdir/plugin_debugger'
```


**Create Extension**:

```sql
CREATE EXTENSION "pldbgapi";
```




## Usage

Sources: [repo README](https://github.com/EnterpriseDB/pldebugger), [v1.10 release](https://github.com/EnterpriseDB/pldebugger/releases/tag/v1.10), [extension control](https://github.com/EnterpriseDB/pldebugger/blob/master/pldbgapi.control)

`pldbgapi` provides a server-side API for interactive debugging of PL/pgSQL functions. It is typically used through a GUI client such as **pgAdmin**.

```sql
CREATE EXTENSION pldbgapi;
```

### Debugging with pgAdmin

The primary way to use the debugger is through pgAdmin's graphical interface:

- **Direct Debugging**: Right-click a function and select "Debug" to execute and step through it immediately
- **Global Breakpoints**: Select "Set Global Breakpoint" on a function, then wait for another session (e.g., a web application) to call that function -- the debugger will intercept the call and allow in-context debugging

### Debugging Capabilities

When connected through a debug client, you can:

- **Set breakpoints** on specific lines in PL/pgSQL functions
- **Step through** code line by line (step into, step over, step out)
- **Inspect variables** and their current values at each step
- **View the call stack** for nested function calls
- **Continue execution** to the next breakpoint

### Architecture

The debugging system has three components:

1. **Client GUI** (pgAdmin) -- displays source code, variables, and stack
2. **Target Backend** -- the session executing the PL/pgSQL code being debugged
3. **Debugging Proxy** -- coordinates between the client and target via a dedicated connection

### Supported Languages

The debugger works with PL/pgSQL functions and procedures. It requires the `pldbgapi` extension to be created in each database where debugging is needed.

### Caveats

- The package name is `pldebugger`, while the extension created in SQL is `pldbgapi`; the catalog tracks package version `1.10` for PostgreSQL 14 through 18.
- The v1.10 upstream release is a PostgreSQL compatibility update and does not document a new user-facing SQL API or debugging workflow.
- Upstream troubleshooting says `shared_preload_libraries = '$libdir/plugin_debugger'` must be configured and PostgreSQL restarted. Missing or incorrect preload prevents global breakpoints and can also prevent `pldbgapi` SQL from loading on some platforms.
