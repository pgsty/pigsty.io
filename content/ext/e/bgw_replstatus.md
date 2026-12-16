---
title: "bgw_replstatus"
linkTitle: "bgw_replstatus"
description: "Small PostgreSQL background worker to report whether a node is a replication master or standby"
weight: 6510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/mhagander/bgw_replstatus">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">mhagander/bgw_replstatus</div>
    <div class="ext-card__desc">https://github.com/mhagander/bgw_replstatus</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`bgw_replstatus`**](/ext/e/bgw_replstatus) | `1.0.8` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6510  | [**`bgw_replstatus`**](/ext/e/bgw_replstatus) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`repmgr`](/ext/e/repmgr) [`pg_failover_slots`](/ext/e/pg_failover_slots) [`pgautofailover`](/ext/e/pgautofailover) [`pgpool_adm`](/ext/e/pgpool_adm) [`pglogical`](/ext/e/pglogical) [`pgactive`](/ext/e/pgactive) [`pglogical_ticker`](/ext/e/pglogical_ticker) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.8` | {{< pgvers "19,18,17,16,15" >}} | `bgw_replstatus` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.8` | {{< pgvers "19,18,17,16,15" >}} | `bgw_replstatus_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.8` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-bgw-replstatus` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.0.8 2 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.0.8 2 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| el9.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 6 | AVAIL PGDG 1.0.8 7 | AVAIL PGDG 1.0.8 6 |
| el9.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 6 | AVAIL PGDG 1.0.8 6 | AVAIL PGDG 1.0.8 6 |
| el10.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 |
| el10.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 | AVAIL PGDG 1.0.8 5 |
| d12.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| d12.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| d13.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| d13.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u22.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u22.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u24.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u24.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u26.x86_64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
| u26.aarch64 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 | AVAIL PGDG 1.0.8 3 |
@ el9.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 bgw_replstatus_19 bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/bgw_replstatus_19-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-bgw-replstatus postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-19-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/bgw_replstatus_18-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/bgw_replstatus_18-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/bgw_replstatus_18-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 14.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/bgw_replstatus_18-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/bgw_replstatus_18-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 bgw_replstatus_18 bgw_replstatus_18-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/bgw_replstatus_18-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-bgw-replstatus postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-18-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/bgw_replstatus_17-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel8.x86_64.rpm pgdg 1.0.6 15.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/bgw_replstatus_17-1.0.6-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/bgw_replstatus_17-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel8.aarch64.rpm pgdg 1.0.6 15.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/bgw_replstatus_17-1.0.6-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel9.x86_64.rpm pgdg 1.0.6 13.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/bgw_replstatus_17-1.0.6-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 15.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.6-4PGDG.rhel9.aarch64.rpm pgdg 1.0.6 13.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/bgw_replstatus_17-1.0.6-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/bgw_replstatus_17-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 bgw_replstatus_17 bgw_replstatus_17-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/bgw_replstatus_17-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-bgw-replstatus postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-17-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/bgw_replstatus_16-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel8.1.x86_64.rpm pgdg 1.0.6 15.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/bgw_replstatus_16-1.0.6-2.rhel8.1.x86_64.rpm
@ el8.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/bgw_replstatus_16-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel8.1.aarch64.rpm pgdg 1.0.6 15.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/bgw_replstatus_16-1.0.6-2.rhel8.1.aarch64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-3PGDG.rhel9.x86_64.rpm pgdg 1.0.6 13.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.6-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel9.1.x86_64.rpm pgdg 1.0.6 13.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/bgw_replstatus_16-1.0.6-2.rhel9.1.x86_64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 14.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.6-2.rhel9.1.aarch64.rpm pgdg 1.0.6 13.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/bgw_replstatus_16-1.0.6-2.rhel9.1.aarch64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/bgw_replstatus_16-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 bgw_replstatus_16 bgw_replstatus_16-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/bgw_replstatus_16-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 15.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-bgw-replstatus postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-16-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.x86_64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel8.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/bgw_replstatus_15-1.0.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel8.x86_64.rpm pgdg 1.0.6 15.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/bgw_replstatus_15-1.0.6-1.rhel8.x86_64.rpm
@ el8.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.aarch64.rpm pgdg 1.0.8 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel8.aarch64.rpm pgdg 1.0.8 15.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/bgw_replstatus_15-1.0.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel8.aarch64.rpm pgdg 1.0.6 15.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/bgw_replstatus_15-1.0.6-1.rhel8.aarch64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.x86_64.rpm pgdg 1.0.8 16.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel9.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel9.x86_64.rpm pgdg 1.0.6 15.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/bgw_replstatus_15-1.0.6-1.rhel9.x86_64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.aarch64.rpm pgdg 1.0.8 15.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.8 15.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel9.aarch64.rpm pgdg 1.0.8 15.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.6-1.rhel9.aarch64.rpm pgdg 1.0.6 14.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/bgw_replstatus_15-1.0.6-1.rhel9.aarch64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.x86_64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.8 15.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel10.x86_64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/bgw_replstatus_15-1.0.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.aarch64.rpm pgdg 1.0.8 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.8 15.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 bgw_replstatus_15 bgw_replstatus_15-1.0.8-1PGDG.rhel10.aarch64.rpm pgdg 1.0.8 15.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/bgw_replstatus_15-1.0.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb pgdg 1.0.8 15.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb pgdg 1.0.8 15.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb pgdg 1.0.8 15.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb pgdg 1.0.8 15.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb pgdg 1.0.8 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb pgdg 1.0.8 14.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb pgdg 1.0.8 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb pgdg 1.0.8 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb pgdg 1.0.8 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-bgw-replstatus postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb pgdg 1.0.8 15.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/b/bgw-replstatus/postgresql-15-bgw-replstatus_1.0.8-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## Install

You can install `bgw_replstatus` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install bgw_replstatus
```

```bash {tab="pig" value="pig"}
pig ext install -y bgw_replstatus -v 19  # PG 19
pig ext install -y bgw_replstatus -v 18  # PG 18
pig ext install -y bgw_replstatus -v 17  # PG 17
pig ext install -y bgw_replstatus -v 16  # PG 16
pig ext install -y bgw_replstatus -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y bgw_replstatus_19       # PG 19
dnf install -y bgw_replstatus_18       # PG 18
dnf install -y bgw_replstatus_17       # PG 17
dnf install -y bgw_replstatus_16       # PG 16
dnf install -y bgw_replstatus_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-bgw-replstatus   # PG 19
apt install -y postgresql-18-bgw-replstatus   # PG 18
apt install -y postgresql-17-bgw-replstatus   # PG 17
apt install -y postgresql-16-bgw-replstatus   # PG 16
apt install -y postgresql-15-bgw-replstatus   # PG 15
```


Follow the usage guide to load or enable this extension and check whether a restart is required.





## Usage

> [bgw_replstatus: lightweight replication status checker for load balancers](https://github.com/mhagander/bgw_replstatus)

bgw_replstatus is a background worker that listens on a TCP port and immediately reports whether the node is a `MASTER` or `STANDBY`. Designed for load balancer health checks without requiring a full PostgreSQL connection.

### How It Works

Any TCP connection to the configured port receives an immediate text response (`MASTER` or `STANDBY`) and the connection is closed. No request is needed.

### Quick Test

```bash
nc localhost 5400
# Output: MASTER (or STANDBY)
```

### HAProxy Configuration Example

```haproxy
frontend test
    bind 127.0.0.1:5999
    default_backend pgcluster

backend pgcluster
    mode tcp
    option tcp-check
    tcp-check expect string MASTER
    server s1 127.0.0.1:5500 check port 5400
    server s2 127.0.0.1:5501 check port 5401 backup
    server s3 127.0.0.1:5502 check port 5402 backup
```

### Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `bgw_replstatus.port` | 5400 | TCP port to listen on |
| `bgw_replstatus.bind` | (wildcard) | IP address to bind to |

**Security note**: There is no source verification. Protect the port with a host firewall.
