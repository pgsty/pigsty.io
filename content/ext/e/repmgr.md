---
title: "repmgr"
linkTitle: "repmgr"
description: "Replication manager for PostgreSQL"
weight: 9710
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/repmgr">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">EnterpriseDB/repmgr</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/repmgr</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/repmgr-5.5.2.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">repmgr-5.5.2.tar.gz</div>
    <div class="ext-card__desc">repmgr-5.5.2.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`repmgr`**](/ext/e/repmgr) | `5.5.2` | <a class="ext-badge ext-badge--cate etl" href="/ext/cate/etl">ETL</a> | <a class="ext-badge ext-badge--license gpl30" href="/ext/license#gpl30">GPL-3.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9710  | [**`repmgr`**](/ext/e/repmgr) | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `repmgr` |
{.ext-table .wide .expand}

| **Related** | [`pg_failover_slots`](/ext/e/pg_failover_slots) [`bgw_replstatus`](/ext/e/bgw_replstatus) [`pgautofailover`](/ext/e/pgautofailover) [`pgpool_adm`](/ext/e/pgpool_adm) [`pglogical`](/ext/e/pglogical) [`pgactive`](/ext/e/pgactive) [`pglogical_ticker`](/ext/e/pglogical_ticker) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.5.2` | {{< pgvers "19,18,17,16,15" >}} | `repmgr` | - |
| [**RPM**](/ext/rpm#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.5.2` | {{< pgvers "19,18,17,16,15" >}} | `repmgr_$v` | - |
| [**DEB**](/ext/deb#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.5.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-repmgr` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 5 | AVAIL PGDG 5.5.2 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 5 | AVAIL PGDG 5.5.2 7 |
| el9.x86_64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 13 |
| el9.aarch64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 12 |
| el10.x86_64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 |
| el10.aarch64 | AVAIL PGDG 5.5.2 4 | AVAIL PGDG 5.5.2 11 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 | AVAIL PGDG 5.5.2 10 |
| d12.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| d12.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| d13.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| d13.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u22.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u22.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u24.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u24.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u26.x86_64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
| u26.aarch64 | AVAIL PGDG 5.5.1 4 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 | AVAIL PGDG 5.5.1 3 |
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 270.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/repmgr_19-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 270.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/repmgr_19-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 270.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/repmgr_19-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el9.x86_64.rpm pigsty 5.5.1 264.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/repmgr_19-5.5.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/repmgr_19-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/repmgr_19-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/repmgr_19-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el9.aarch64.rpm pigsty 5.5.1 255.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/repmgr_19-5.5.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/repmgr_19-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/repmgr_19-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/repmgr_19-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el10.x86_64.rpm pigsty 5.5.1 265.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/repmgr_19-5.5.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/repmgr_19-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/repmgr_19-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/repmgr_19-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 repmgr_19 repmgr_19-5.5.1-1PGSTY.el10.aarch64.rpm pigsty 5.5.1 256.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/repmgr_19-5.5.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 251.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 250.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 250.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_amd64.deb pigsty 5.5.1 259.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 226.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 226.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 226.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_arm64.deb pigsty 5.5.1 235.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 251.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 251.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 250.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~trixie_amd64.deb pigsty 5.5.1 259.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 226.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 226.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 225.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~trixie_arm64.deb pigsty 5.5.1 235.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 239.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 239.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 239.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~jammy_amd64.deb pigsty 5.5.1 262.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~jammy_arm64.deb pigsty 5.5.1 250.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 236.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 236.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 235.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~noble_amd64.deb pigsty 5.5.1 257.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 209.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 209.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 209.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~noble_arm64.deb pigsty 5.5.1 245.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 237.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 237.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 236.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~resolute_amd64.deb pigsty 5.5.1 258.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-repmgr postgresql-19-repmgr_5.5.1-1PGSTY~resolute_arm64.deb pigsty 5.5.1 247.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/r/repmgr/postgresql-19-repmgr_5.5.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 299.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.0 295.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/repmgr_18-5.5.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 289.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.0 285.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/repmgr_18-5.5.0-6PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 269.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 269.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 269.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 268.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 266.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.0 266.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.6.x86_64.rpm pgdg 5.5.0 267.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/repmgr_18-5.5.0-6PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 261.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 261.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 260.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.0 260.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDG.rhel9.6.aarch64.rpm pgdg 5.5.0 260.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/repmgr_18-5.5.0-6PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 271.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 269.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.1.x86_64.rpm pgdg 5.5.0 269.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.0-6PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.0.x86_64.rpm pgdg 5.5.0 270.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/repmgr_18-5.5.0-6PGDGrhel10.0.x86_64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 263.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 263.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 263.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 262.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.1.aarch64.rpm pgdg 5.5.0 261.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.0-6PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 18 repmgr_18 repmgr_18-5.5.0-6PGDGrhel10.0.aarch64.rpm pgdg 5.5.0 261.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/repmgr_18-5.5.0-6PGDGrhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 248.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 248.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 247.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 226.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 226.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 226.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 248.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 248.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 247.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 225.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 225.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 225.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 235.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-repmgr postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 209.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-18-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 299.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 298.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel8.x86_64.rpm pgdg 5.5.0 295.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/repmgr_17-5.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 289.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 288.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel8.aarch64.rpm pgdg 5.5.0 285.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/repmgr_17-5.5.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 269.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 269.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 269.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 266.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel9.x86_64.rpm pgdg 5.5.0 267.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/repmgr_17-5.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 261.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 260.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 repmgr_17 repmgr_17-5.5.0-1PGDG.rhel9.aarch64.rpm pgdg 5.5.0 261.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/repmgr_17-5.5.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 271.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 270.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 repmgr_17 repmgr_17-5.5.0-3PGDG.rhel10.x86_64.rpm pgdg 5.5.0 270.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/repmgr_17-5.5.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 262.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 repmgr_17 repmgr_17-5.5.0-3PGDG.rhel10.aarch64.rpm pgdg 5.5.0 261.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/repmgr_17-5.5.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 248.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 248.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 247.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 226.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 226.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 226.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 248.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 248.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 248.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 226.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 226.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 225.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 237.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 237.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 213.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 213.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 233.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 234.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 211.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-repmgr postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 210.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-17-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 296.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 295.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 295.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel8.x86_64.rpm pgdg 5.5.0 293.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel8.x86_64.rpm pgdg 5.4.1 291.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/repmgr_16-5.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 286.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 285.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 285.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel8.aarch64.rpm pgdg 5.5.0 282.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel8.aarch64.rpm pgdg 5.4.1 280.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/repmgr_16-5.4.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 269.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 269.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 269.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 268.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 268.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 266.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel9.x86_64.rpm pgdg 5.5.0 268.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel9.x86_64.rpm pgdg 5.4.1 266.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/repmgr_16-5.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 262.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 262.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 262.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 261.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 262.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 260.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.5.0-1PGDG.rhel9.aarch64.rpm pgdg 5.5.0 261.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 repmgr_16 repmgr_16-5.4.1-1PGDG.rhel9.aarch64.rpm pgdg 5.4.1 261.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/repmgr_16-5.4.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 271.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 269.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 repmgr_16 repmgr_16-5.5.0-3PGDG.rhel10.x86_64.rpm pgdg 5.5.0 270.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/repmgr_16-5.5.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 263.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 262.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 262.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 repmgr_16 repmgr_16-5.5.0-3PGDG.rhel10.aarch64.rpm pgdg 5.5.0 261.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/repmgr_16-5.5.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 246.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 246.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 245.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 225.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 224.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 224.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 246.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 246.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 245.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 223.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 223.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 223.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 235.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 235.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 234.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 211.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 210.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 231.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 231.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 230.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 206.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 207.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 206.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 209.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 209.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-repmgr postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-16-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.2 295.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 294.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 5.5.1 294.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel8.x86_64.rpm pgdg 5.5.0 291.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel8.x86_64.rpm pgdg 5.4.1 290.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.4.0-1.rhel8.x86_64.rpm pgdg 5.4.0 289.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.4.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 repmgr_15 repmgr_15-5.3.3-1.rhel8.x86_64.rpm pgdg 5.3.3 286.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/repmgr_15-5.3.3-1.rhel8.x86_64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.2 286.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 285.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 5.5.1 284.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel8.aarch64.rpm pgdg 5.5.0 282.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel8.aarch64.rpm pgdg 5.4.1 280.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.4.0-1.rhel8.aarch64.rpm pgdg 5.4.0 280.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.4.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 repmgr_15 repmgr_15-5.3.3-1.rhel8.aarch64.rpm pgdg 5.3.3 276.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/repmgr_15-5.3.3-1.rhel8.aarch64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.9.x86_64.rpm pgdg 5.5.2 271.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.2-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.2 271.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.2 271.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 5.5.1 270.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 270.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 270.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 5.5.1 270.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 5.5.1 270.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.0 268.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel9.x86_64.rpm pgdg 5.5.0 270.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel9.x86_64.rpm pgdg 5.4.1 268.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.4.0-1.rhel9.x86_64.rpm pgdg 5.4.0 268.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.4.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 repmgr_15 repmgr_15-5.3.3-1.rhel9.x86_64.rpm pgdg 5.3.3 266.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/repmgr_15-5.3.3-1.rhel9.x86_64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.9.aarch64.rpm pgdg 5.5.2 264.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.2-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.2 264.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.2 264.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 5.5.1 263.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 263.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 263.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 5.5.1 263.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 5.5.1 263.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.0 261.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.5.0-1PGDG.rhel9.aarch64.rpm pgdg 5.5.0 263.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.4.1-1PGDG.rhel9.aarch64.rpm pgdg 5.4.1 263.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 repmgr_15 repmgr_15-5.4.0-1.rhel9.aarch64.rpm pgdg 5.4.0 262.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/repmgr_15-5.4.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.3.x86_64.rpm pgdg 5.5.2 272.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.2-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.2 272.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.2 272.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 5.5.1 272.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 272.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 272.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 5.5.1 271.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 5.5.1 271.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.0 270.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 repmgr_15 repmgr_15-5.5.0-3PGDG.rhel10.x86_64.rpm pgdg 5.5.0 270.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/repmgr_15-5.5.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.3.aarch64.rpm pgdg 5.5.2 264.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.2-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.2 264.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.2-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.2 264.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 5.5.1 263.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 263.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 263.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 5.5.1 263.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 5.5.1 263.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.0-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.0 261.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 repmgr_15 repmgr_15-5.5.0-3PGDG.rhel10.aarch64.rpm pgdg 5.5.0 262.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/repmgr_15-5.5.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg12+1_amd64.deb pgdg 5.5.1 245.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg12+1_amd64.deb pgdg 5.5.1 245.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg12+1_amd64.deb pgdg 5.5.1 244.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg12+1_arm64.deb pgdg 5.5.1 223.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg12+1_arm64.deb pgdg 5.5.1 223.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg12+1_arm64.deb pgdg 5.5.1 222.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg13+1_amd64.deb pgdg 5.5.1 245.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg13+1_amd64.deb pgdg 5.5.1 245.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg13+1_amd64.deb pgdg 5.5.1 244.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg13+1_arm64.deb pgdg 5.5.1 223.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg13+1_arm64.deb pgdg 5.5.1 223.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg13+1_arm64.deb pgdg 5.5.1 222.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb pgdg 5.5.1 236.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb pgdg 5.5.1 235.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb pgdg 5.5.1 212.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb pgdg 5.5.1 211.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb pgdg 5.5.1 232.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb pgdg 5.5.1 231.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb pgdg 5.5.1 207.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb pgdg 5.5.1 208.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb pgdg 5.5.1 232.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb pgdg 5.5.1 231.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-repmgr postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb pgdg 5.5.1 207.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/r/repmgr/postgresql-15-repmgr_5.5.1-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `repmgr` using `pig build`:

```bash
pig build pkg repmgr         # build RPM / DEB packages
```


## Install

You can install `repmgr` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install repmgr
```

```bash {tab="pig" value="pig"}
pig ext install -y repmgr -v 19  # PG 19
pig ext install -y repmgr -v 18  # PG 18
pig ext install -y repmgr -v 17  # PG 17
pig ext install -y repmgr -v 16  # PG 16
pig ext install -y repmgr -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y repmgr_19       # PG 19
dnf install -y repmgr_18       # PG 18
dnf install -y repmgr_17       # PG 17
dnf install -y repmgr_16       # PG 16
dnf install -y repmgr_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-repmgr   # PG 19
apt install -y postgresql-18-repmgr   # PG 18
apt install -y postgresql-17-repmgr   # PG 17
apt install -y postgresql-16-repmgr   # PG 16
apt install -y postgresql-15-repmgr   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'repmgr'
```


**Create Extension**:

```sql
CREATE EXTENSION "repmgr";
```

## Usage

Sources:

- [README v5.5.2](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/README.md)
- [Control](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/repmgr.control)
- [SQL 5.5](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/repmgr--5.5.sql)
- [Quickstart](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/doc/quickstart.xml)
- [repmgrd configuration](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/doc/repmgrd-configuration.xml)
- [Upgrade guide](https://github.com/EnterpriseDB/repmgr/blob/v5.5.2/doc/upgrading-repmgr.xml)
- [5.5.2 release](https://github.com/EnterpriseDB/repmgr/releases/tag/v5.5.2)

`repmgr` manages PostgreSQL physical replication, monitoring and failover. Release 5.5.2 supports PostgreSQL 13–19 and retains SQL extension version 5.5. It further fixes SSH-command and configuration-value escaping; include these command-injection fixes in upgrade planning. Use the same repmgr release on all cluster nodes.

### Enabling

Use a dedicated metadata database and management role, with replication connections and the required SSH access configured. The upstream quickstart uses a superuser role; a normal role needs `--superuser` for privileged operations. Run the following SQL in the metadata database with sufficient privileges:

```sql
CREATE EXTENSION repmgr;
```

### Configuration

Create `repmgr.conf` on each node:

```ini
node_id=1
node_name='node1'
conninfo='host=node1 dbname=repmgr user=repmgr'
data_directory='/var/lib/postgresql/data'
```

### Register Primary

```bash
repmgr -f /etc/repmgr.conf primary register
```

### Clone and Register Standby

```bash
# Clone from primary
repmgr -h primary-host -U repmgr -d repmgr -f /etc/repmgr.conf standby clone

# Start the standby
pg_ctl -D /var/lib/postgresql/data start

# Register the standby
repmgr -f /etc/repmgr.conf standby register
```

### Monitoring

```bash
# Show cluster status
repmgr -f /etc/repmgr.conf cluster show

# Show replication status
repmgr -f /etc/repmgr.conf node status
```

### Manual Switchover

Promote a standby to primary (planned switchover):

```bash
repmgr -f /etc/repmgr.conf standby switchover
```

### Automatic Failover with repmgrd

Before using `repmgrd`, configure this on each node and restart PostgreSQL:

```ini
shared_preload_libraries = 'repmgr'
```

Start the repmgr daemon on each node:

```bash
repmgrd -f /etc/repmgr.conf
```

Configure failover in `repmgr.conf`:

```ini
failover='automatic'
promote_command='repmgr standby promote -f /etc/repmgr.conf'
follow_command='repmgr standby follow -f /etc/repmgr.conf --upstream-node-id=%n'
```

### Key Commands

- `repmgr primary register` - register a primary node
- `repmgr standby clone` - clone a standby from primary
- `repmgr standby register` - register a standby node
- `repmgr standby promote` - promote standby to primary
- `repmgr standby follow` - follow a new primary
- `repmgr standby switchover` - planned switchover
- `repmgr cluster show` - display cluster status
- `repmgr cluster event` - show cluster events
- `repmgr node check` - health check a node

### 5.5.2 Upgrade

Pause or stop automatic failover as directed by the upgrade guide, update the programs on each node, then restart a running `repmgrd` and check cluster status. Both 5.5.0 and 5.5.2 use SQL version `5.5`; do not request a nonexistent SQL version 5.5.2. Follow the appropriate extension upgrade chain when coming from an older SQL version.
