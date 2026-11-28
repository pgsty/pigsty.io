---
title: "pgpool_adm"
linkTitle: "pgpool_adm"
description: "Administrative functions for pgPool"
weight: 5900
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://pgpool.net/">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">https://pgpool.net/</div>
    <div class="ext-card__desc">https://pgpool.net/</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgpool`**](/ext/e/pgpool_adm) | `4.7.3` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5900  | [**`pgpool_adm`**](/ext/e/pgpool_adm) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 5910  | [**`pgpool_recovery`**](/ext/e/pgpool_recovery) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 5920  | [**`pgpool_regclass`**](/ext/e/pgpool_regclass) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pgautofailover`](/ext/e/pgautofailover) [`pgbouncer_fdw`](/ext/e/pgbouncer_fdw) [`repmgr`](/ext/e/repmgr) [`pg_failover_slots`](/ext/e/pg_failover_slots) [`bgw_replstatus`](/ext/e/bgw_replstatus) [`pgnodemx`](/ext/e/pgnodemx) [`pgmonitor`](/ext/e/pgmonitor) [`pglogical`](/ext/e/pglogical) [`pgactive`](/ext/e/pgactive) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Pgpool-II/PGDG package 4.7.3; pgpool_adm SQL/control version 1.6. Verified RPM/DEB payload includes pgpool_adm.so; standard native extension, no preload required.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.7.3` | {{< pgvers "18,17,16,15" >}} | `pgpool` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.7.3` | {{< pgvers "18,17,16,15" >}} | `pgpool-II-pg$v-extensions` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.7.3` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-pgpool2` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 9 | AVAIL PGDG 4.7.3 14 | AVAIL PGDG 4.7.3 17 | AVAIL PGDG 4.7.3 20 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 9 | AVAIL PGDG 4.7.3 14 | AVAIL PGDG 4.7.3 17 | AVAIL PGDG 4.7.3 19 |
| el9.x86_64 | AVAIL PGDG 4.7.3 1 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 |
| el9.aarch64 | AVAIL PGDG 4.7.3 1 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 |
| el10.x86_64 | AVAIL PGDG 4.7.3 1 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 | AVAIL PGDG 4.7.3 2 |
| el10.aarch64 | AVAIL PGDG 4.7.3 1 | AVAIL PGDG 4.7.3 18 | AVAIL PGDG 4.7.3 21 | AVAIL PGDG 4.7.3 21 | AVAIL PGDG 4.7.3 21 |
| d12.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| d12.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| d13.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| d13.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| u22.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| u22.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| u24.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| u24.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| u26.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
| u26.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 | AVAIL PGDG 4.7.3 3 |
@ el9.x86_64 19 pgpool-II-pg19-extensions pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 19 pgpool-II-pg19-extensions pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 19 pgpool-II-pg19-extensions pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 19 pgpool-II-pg19-extensions pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgpool-II-pg19-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 35.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.2 33.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.1 33.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.0 33.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.5 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.4 31.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.3-2PGDG.rhel8.x86_64.rpm pgdg 4.6.3 31.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpool-II-pg18-extensions-4.6.3-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 33.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.2 33.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.1 32.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.0 32.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.5 31.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.4 31.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.3-2PGDG.rhel8.aarch64.rpm pgdg 4.6.3 30.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpool-II-pg18-extensions-4.6.3-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 33.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 33.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.0 32.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.0 32.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6.5 31.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm pgdg 4.6.5 31.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm pgdg 4.6.4 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm pgdg 4.6.4 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 18 pgpool-II-pg18-extensions pgpool-II-pg18-extensions-4.6.3-2PGDG.rhel10.aarch64.rpm pgdg 4.6.3 30.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpool-II-pg18-extensions-4.6.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg12+2_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg12+1_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg12+2_amd64.deb pgdg 4.7.2 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg12+2_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg12+1_arm64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg12+2_arm64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg13+2_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg13+1_amd64.deb pgdg 4.7.3 156.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg13+2_amd64.deb pgdg 4.7.2 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg13+2_arm64.deb pgdg 4.7.3 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg13+1_arm64.deb pgdg 4.7.3 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg13+2_arm64.deb pgdg 4.7.2 155.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb pgdg 4.7.3 161.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb pgdg 4.7.3 161.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb pgdg 4.7.2 161.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb pgdg 4.7.3 160.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb pgdg 4.7.3 160.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb pgdg 4.7.2 160.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb pgdg 4.7.3 156.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb pgdg 4.7.2 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb pgdg 4.7.2 155.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb pgdg 4.7.3 155.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb pgdg 4.7.3 154.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgpool2 postgresql-18-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb pgdg 4.7.2 154.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-18-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 35.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.2 33.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.1 33.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.0 33.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.5 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.4 31.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.3-1PGDG.rhel8.x86_64.rpm pgdg 4.6.3 31.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.6.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.2-1PGDG.rhel8.x86_64.rpm pgdg 4.6.2 31.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.6.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.1-1PGDG.rhel8.x86_64.rpm pgdg 4.6.1 30.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.6.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.0-1PGDG.rhel8.x86_64.rpm pgdg 4.6.0 30.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.5.5-1PGDG.rhel8.x86_64.rpm pgdg 4.5.5 30.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.5.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.5.4-1PGDG.rhel8.x86_64.rpm pgdg 4.5.4 30.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpool-II-pg17-extensions-4.5.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 33.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.2 33.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.1 32.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.0 32.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.5 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.4 31.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.3-1PGDG.rhel8.aarch64.rpm pgdg 4.6.3 30.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.6.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.2-1PGDG.rhel8.aarch64.rpm pgdg 4.6.2 30.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.6.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.1-1PGDG.rhel8.aarch64.rpm pgdg 4.6.1 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.6.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.0-1PGDG.rhel8.aarch64.rpm pgdg 4.6.0 30.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.5.5-1PGDG.rhel8.aarch64.rpm pgdg 4.5.5 29.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.5.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.5.4-1PGDG.rhel8.aarch64.rpm pgdg 4.5.4 29.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpool-II-pg17-extensions-4.5.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 33.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 33.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.0 32.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.0 32.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6.5 31.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm pgdg 4.6.5 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm pgdg 4.6.4 31.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm pgdg 4.6.4 31.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.3-1PGDG.rhel10.aarch64.rpm pgdg 4.6.3 30.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.2-1PGDG.rhel10.aarch64.rpm pgdg 4.6.2 30.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.1-1PGDG.rhel10.aarch64.rpm pgdg 4.6.1 30.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgpool-II-pg17-extensions pgpool-II-pg17-extensions-4.6.0-1PGDG.rhel10.aarch64.rpm pgdg 4.6.0 30.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpool-II-pg17-extensions-4.6.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg12+2_amd64.deb pgdg 4.7.3 156.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg12+1_amd64.deb pgdg 4.7.3 156.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg12+2_amd64.deb pgdg 4.7.2 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg12+2_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg12+1_arm64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg12+2_arm64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg13+2_amd64.deb pgdg 4.7.3 156.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg13+1_amd64.deb pgdg 4.7.3 156.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg13+2_amd64.deb pgdg 4.7.2 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg13+2_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg13+1_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg13+2_arm64.deb pgdg 4.7.2 155.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb pgdg 4.7.3 165.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb pgdg 4.7.3 165.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb pgdg 4.7.2 165.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb pgdg 4.7.3 164.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb pgdg 4.7.3 164.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb pgdg 4.7.2 164.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb pgdg 4.7.3 156.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb pgdg 4.7.3 156.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb pgdg 4.7.2 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb pgdg 4.7.3 155.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb pgdg 4.7.3 155.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb pgdg 4.7.3 155.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb pgdg 4.7.3 154.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgpool2 postgresql-17-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb pgdg 4.7.2 154.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-17-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 35.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.2 33.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.1 33.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.0 33.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.5 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.4 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.3-1PGDG.rhel8.x86_64.rpm pgdg 4.6.3 31.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.6.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.2-1PGDG.rhel8.x86_64.rpm pgdg 4.6.2 31.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.6.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.1-1PGDG.rhel8.x86_64.rpm pgdg 4.6.1 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.6.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.0-1PGDG.rhel8.x86_64.rpm pgdg 4.6.0 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.5-1PGDG.rhel8.x86_64.rpm pgdg 4.5.5 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.5.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.4-1PGDG.rhel8.x86_64.rpm pgdg 4.5.4 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.5.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.3-1PGDG.rhel8.x86_64.rpm pgdg 4.5.3 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.5.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.2-1PGDG.rhel8.x86_64.rpm pgdg 4.5.2 30.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.5.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.1-1PGDG.rhel8.x86_64.rpm pgdg 4.5.1 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg16-extensions-4.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 33.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.2 33.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.1 32.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.0 32.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.5 31.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.4 31.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.3-1PGDG.rhel8.aarch64.rpm pgdg 4.6.3 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.6.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.2-1PGDG.rhel8.aarch64.rpm pgdg 4.6.2 30.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.6.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.1-1PGDG.rhel8.aarch64.rpm pgdg 4.6.1 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.6.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.0-1PGDG.rhel8.aarch64.rpm pgdg 4.6.0 30.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.5-1PGDG.rhel8.aarch64.rpm pgdg 4.5.5 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.5.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.4-1PGDG.rhel8.aarch64.rpm pgdg 4.5.4 29.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.5.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.3-1PGDG.rhel8.aarch64.rpm pgdg 4.5.3 29.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.5.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.2-1PGDG.rhel8.aarch64.rpm pgdg 4.5.2 29.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.5.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.5.1-1PGDG.rhel8.aarch64.rpm pgdg 4.5.1 29.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpool-II-pg16-extensions-4.5.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 33.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 33.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.0 32.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.0 32.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6.5 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm pgdg 4.6.5 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm pgdg 4.6.4 31.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm pgdg 4.6.4 31.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.3-1PGDG.rhel10.aarch64.rpm pgdg 4.6.3 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.2-1PGDG.rhel10.aarch64.rpm pgdg 4.6.2 30.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.1-1PGDG.rhel10.aarch64.rpm pgdg 4.6.1 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgpool-II-pg16-extensions pgpool-II-pg16-extensions-4.6.0-1PGDG.rhel10.aarch64.rpm pgdg 4.6.0 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpool-II-pg16-extensions-4.6.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg12+2_amd64.deb pgdg 4.7.3 156.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg12+1_amd64.deb pgdg 4.7.3 156.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg12+2_amd64.deb pgdg 4.7.2 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg12+2_arm64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg12+1_arm64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg12+2_arm64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg13+2_amd64.deb pgdg 4.7.3 156.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg13+1_amd64.deb pgdg 4.7.3 156.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg13+2_amd64.deb pgdg 4.7.2 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg13+2_arm64.deb pgdg 4.7.3 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg13+1_arm64.deb pgdg 4.7.3 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg13+2_arm64.deb pgdg 4.7.2 155.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb pgdg 4.7.3 165.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb pgdg 4.7.3 165.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb pgdg 4.7.2 165.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb pgdg 4.7.3 164.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb pgdg 4.7.3 164.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb pgdg 4.7.2 164.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb pgdg 4.7.3 156.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb pgdg 4.7.3 156.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb pgdg 4.7.2 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb pgdg 4.7.3 154.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb pgdg 4.7.3 154.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgpool2 postgresql-16-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb pgdg 4.7.2 154.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-16-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 35.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.3 34.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.7.3-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.2 33.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.1 33.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm pgdg 4.7.0 33.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.5 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm pgdg 4.6.4 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.6.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.3-1PGDG.rhel8.x86_64.rpm pgdg 4.6.3 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.6.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.2-1PGDG.rhel8.x86_64.rpm pgdg 4.6.2 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.6.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.1-1PGDG.rhel8.x86_64.rpm pgdg 4.6.1 31.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.6.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.0-1PGDG.rhel8.x86_64.rpm pgdg 4.6.0 30.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.5-1PGDG.rhel8.x86_64.rpm pgdg 4.5.5 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.5.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.4-1PGDG.rhel8.x86_64.rpm pgdg 4.5.4 30.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.5.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.3-1PGDG.rhel8.x86_64.rpm pgdg 4.5.3 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.5.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.1-1PGDG.rhel8.x86_64.rpm pgdg 4.5.1 29.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.0-1PGDG.rhel8.x86_64.rpm pgdg 4.5.0 29.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.4.2-1.rhel8.x86_64.rpm pgdg 4.4.2 29.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.4.2-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.4.1-1.rhel8.x86_64.rpm pgdg 4.4.1 28.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.4.1-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.3.3-1.rhel8.x86_64.rpm pgdg 4.3.3 28.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.3.3-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 34.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.3 33.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.7.3-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.2 33.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm pgdg 4.7.0 32.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.5 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm pgdg 4.6.4 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.6.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.3-1PGDG.rhel8.aarch64.rpm pgdg 4.6.3 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.6.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.2-1PGDG.rhel8.aarch64.rpm pgdg 4.6.2 30.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.6.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.1-1PGDG.rhel8.aarch64.rpm pgdg 4.6.1 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.6.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.0-1PGDG.rhel8.aarch64.rpm pgdg 4.6.0 30.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.5-1PGDG.rhel8.aarch64.rpm pgdg 4.5.5 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.5.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.4-1PGDG.rhel8.aarch64.rpm pgdg 4.5.4 29.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.5.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.3-1PGDG.rhel8.aarch64.rpm pgdg 4.5.3 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.5.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.1-1PGDG.rhel8.aarch64.rpm pgdg 4.5.1 29.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.5.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.5.0-1PGDG.rhel8.aarch64.rpm pgdg 4.5.0 29.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.4.2-1.rhel8.aarch64.rpm pgdg 4.4.2 28.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.4.2-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.4.1-1.rhel8.aarch64.rpm pgdg 4.4.1 28.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpool-II-pg15-extensions-4.4.1-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm pgdg 4.7.3 33.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm pgdg 4.7.3 33.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 34.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm pgdg 4.7.3 33.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.3-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm pgdg 4.7.3 33.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.3-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.3 33.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.3-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.2 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.2-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.1-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 4.7.0 32.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm pgdg 4.7.0 32.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.7.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm pgdg 4.6.5 31.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm pgdg 4.6.5 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.5-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm pgdg 4.6.4 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.4-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm pgdg 4.6.4 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.4-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.3-1PGDG.rhel10.aarch64.rpm pgdg 4.6.3 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.2-1PGDG.rhel10.aarch64.rpm pgdg 4.6.2 30.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.1-1PGDG.rhel10.aarch64.rpm pgdg 4.6.1 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgpool-II-pg15-extensions pgpool-II-pg15-extensions-4.6.0-1PGDG.rhel10.aarch64.rpm pgdg 4.6.0 30.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpool-II-pg15-extensions-4.6.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg12+2_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg12+1_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg12+2_amd64.deb pgdg 4.7.2 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg12+2_arm64.deb pgdg 4.7.3 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg12+1_arm64.deb pgdg 4.7.3 155.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg12+2_arm64.deb pgdg 4.7.2 155.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg13+2_amd64.deb pgdg 4.7.3 156.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg13+1_amd64.deb pgdg 4.7.3 156.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg13+2_amd64.deb pgdg 4.7.2 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg13+2_arm64.deb pgdg 4.7.3 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg13+1_arm64.deb pgdg 4.7.3 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg13+2_arm64.deb pgdg 4.7.2 155.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb pgdg 4.7.3 165.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb pgdg 4.7.3 165.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb pgdg 4.7.2 165.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb pgdg 4.7.3 164.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb pgdg 4.7.3 164.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb pgdg 4.7.2 164.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb pgdg 4.7.3 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb pgdg 4.7.2 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb pgdg 4.7.3 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb pgdg 4.7.3 155.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb pgdg 4.7.2 155.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb pgdg 4.7.3 155.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb pgdg 4.7.2 155.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb pgdg 4.7.3 154.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb pgdg 4.7.3 154.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgpool2 postgresql-15-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb pgdg 4.7.2 154.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpool2/postgresql-15-pgpool2_4.7.2-2.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## Install

You can install `pgpool` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgpool
```

```bash {tab="pig" value="pig"}
pig ext install -y pgpool -v 18  # PG 18
pig ext install -y pgpool -v 17  # PG 17
pig ext install -y pgpool -v 16  # PG 16
pig ext install -y pgpool -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgpool-II-pg18-extensions       # PG 18
dnf install -y pgpool-II-pg17-extensions       # PG 17
dnf install -y pgpool-II-pg16-extensions       # PG 16
dnf install -y pgpool-II-pg15-extensions       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-pgpool2   # PG 18
apt install -y postgresql-17-pgpool2   # PG 17
apt install -y postgresql-16-pgpool2   # PG 16
apt install -y postgresql-15-pgpool2   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION pgpool_adm;
```

## Usage

Sources:

- [Pgpool-II 4.7.3 control](https://github.com/pgpool/pgpool2/blob/V4_7_3/src/sql/pgpool_adm/pgpool_adm.control)
- [SQL API 1.6](https://github.com/pgpool/pgpool2/blob/V4_7_3/src/sql/pgpool_adm/pgpool_adm--1.6.sql)
- [PCP node reference](https://github.com/pgpool/pgpool2/blob/V4_7_3/doc/src/sgml/ref/pgpool_adm_pcp_node_info.sgml)
- [Foreign-server setup](https://github.com/pgpool/pgpool2/blob/V4_7_3/src/sql/pgpool_adm/pgpool_adm.c)

`pgpool_adm` exposes SQL wrappers for Pgpool-II PCP administration. A reachable Pgpool-II PCP service and appropriate PCP credentials are required; installing the extension does not deploy Pgpool-II.

### Install and Inspect a Node

```sql
CREATE EXTENSION pgpool_adm;

SELECT * FROM pcp_node_info(
  node_id => 0, host => 'localhost', port => 9898,
  username => 'pcp_admin', password => 'example-password');
SELECT pcp_node_count(
  host => 'localhost', port => 9898,
  username => 'pcp_admin', password => 'example-password');
```

The actual SQL names are `pcp_node_info`, `pcp_health_check_stats`, `pcp_pool_status`, `pcp_node_count`, `pcp_attach_node`, `pcp_detach_node`, and `pcp_proc_info`. The documentation page names may carry a package prefix; that prefix is not part of these SQL functions.

### Credential and Server References

The direct overload accepts host, port, username and password, with node ID first where required. Other overloads accept a foreign-server reference through the `pcp_server` argument. Configure that server and user mapping according to the source implementation; do not assume a client-side `.pcppass` file supplies credentials to the database backend.

```sql
SELECT * FROM pcp_node_info(node_id => 0, pcp_server => 'pgpool_server');
SELECT pcp_node_count(pcp_server => 'pgpool_server');
```

The usual PCP port is 9898. Credential handling and network access occur on the PostgreSQL server. Literal passwords can enter SQL logs and activity views; prefer the configured server-reference path where suitable.

### Manage Nodes

```sql
SELECT pcp_detach_node(
  node_id => 1, gracefully => true,
  host => 'localhost', port => 9898,
  username => 'pcp_admin', password => 'example-password');
SELECT pcp_attach_node(
  node_id => 1, host => 'localhost', port => 9898,
  username => 'pcp_admin', password => 'example-password');
```

Detaching or attaching nodes changes Pgpool-II routing and can affect application traffic. Restrict function access and PCP credentials to administrators. A database transaction rollback does not undo an external PCP operation.

### Version and Loading

Have a superuser install the extension. It needs no preload or PostgreSQL restart. Pgpool-II package release 4.7.3 ships SQL extension version 1.6; update existing databases using `ALTER EXTENSION pgpool_adm UPDATE` after installing matching files, rather than specifying 4.7.3 as an SQL version.
