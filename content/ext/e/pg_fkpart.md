---
title: "pg_fkpart"
linkTitle: "pg_fkpart"
description: "Table partitioning by foreign key utility"
weight: 2500
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/lemoineat/pg_fkpart">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">lemoineat/pg_fkpart</div>
    <div class="ext-card__desc">https://github.com/lemoineat/pg_fkpart</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_fkpart-1.7.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_fkpart-1.7.0.tar.gz</div>
    <div class="ext-card__desc">pg_fkpart-1.7.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_fkpart`**](/ext/e/pg_fkpart) | `1.7.0` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2500  | [**`pg_fkpart`**](/ext/e/pg_fkpart) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pgfkpart` |
{.ext-table .wide .expand}

| **Related** | [`timescaledb`](/ext/e/timescaledb) [`pg_partman`](/ext/e/pg_partman) [`pg_ttl_index`](/ext/e/pg_ttl_index) [`citus`](/ext/e/citus) [`timeseries`](/ext/e/timeseries) [`pg_cron`](/ext/e/pg_cron) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.7.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_fkpart` | - |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.7.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_fkpart_$v` | - |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.7.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-fkpart` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.7.0 2 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.7.0 2 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 3 |
| el9.x86_64 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 6 | AVAIL PGDG 1.7.0 6 | AVAIL PGDG 1.7.0 6 |
| el9.aarch64 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 6 | AVAIL PGDG 1.7.0 6 | AVAIL PGDG 1.7.0 6 |
| el10.x86_64 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 5 |
| el10.aarch64 | AVAIL PGDG 1.7.0 3 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 5 | AVAIL PGDG 1.7.0 5 |
| d12.x86_64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| d12.aarch64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| d13.x86_64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| d13.aarch64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| u22.x86_64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| u22.aarch64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| u24.x86_64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| u24.aarch64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| u26.x86_64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
| u26.aarch64 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 | AVAIL PIGSTY 1.7.0 1 |
@ el9.x86_64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_fkpart_19-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_fkpart_19-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_fkpart_19-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_fkpart_19-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_fkpart_19-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_fkpart_19-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_fkpart_19-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_fkpart_19-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_fkpart_19-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_fkpart_19-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_fkpart_19-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pg_fkpart_19 pg_fkpart_19-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_fkpart_19-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-fkpart postgresql-19-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-19-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_fkpart_18-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel8.noarch.rpm pgdg 1.7.0 24.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_fkpart_18-1.7.0-6PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_fkpart_18-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel8.noarch.rpm pgdg 1.7.0 24.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_fkpart_18-1.7.0-6PGDG.rhel8.noarch.rpm
@ el9.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_fkpart_18-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_fkpart_18-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_fkpart_18-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_fkpart_18-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel9.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_fkpart_18-1.7.0-6PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_fkpart_18-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_fkpart_18-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_fkpart_18-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_fkpart_18-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_fkpart_18-1.7.0-6PGDG.rhel9.noarch.rpm
@ el10.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_fkpart_18-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_fkpart_18-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_fkpart_18-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_fkpart_18-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_fkpart_18-1.7.0-6PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_fkpart_18-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_fkpart_18-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_fkpart_18-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_fkpart_18-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_fkpart_18 pg_fkpart_18-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_fkpart_18-1.7.0-6PGDG.rhel10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-fkpart postgresql-18-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-18-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_fkpart_17-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel8.noarch.rpm pgdg 1.7.0 24.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_fkpart_17-1.7.0-6PGDG.rhel8.noarch.rpm
@ el8.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-1PIGSTY.el8.x86_64.rpm pigsty 1.7.0 23.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_fkpart_17-1.7.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_fkpart_17-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel8.noarch.rpm pgdg 1.7.0 24.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_fkpart_17-1.7.0-6PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-1PIGSTY.el8.aarch64.rpm pigsty 1.7.0 23.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_fkpart_17-1.7.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_fkpart_17-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_fkpart_17-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_fkpart_17-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_fkpart_17-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel9.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_fkpart_17-1.7.0-6PGDG.rhel9.noarch.rpm
@ el9.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-1PIGSTY.el9.x86_64.rpm pigsty 1.7.0 22.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_fkpart_17-1.7.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_fkpart_17-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_fkpart_17-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_fkpart_17-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_fkpart_17-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_fkpart_17-1.7.0-6PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-1PIGSTY.el9.aarch64.rpm pigsty 1.7.0 22.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_fkpart_17-1.7.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_fkpart_17-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_fkpart_17-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_fkpart_17-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_fkpart_17-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_fkpart_17-1.7.0-6PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_fkpart_17-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_fkpart_17-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_fkpart_17-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_fkpart_17-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_fkpart_17 pg_fkpart_17-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_fkpart_17-1.7.0-6PGDG.rhel10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-fkpart postgresql-17-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-17-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_fkpart_16-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-4.rhel8.noarch.rpm pgdg 1.7.0 24.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_fkpart_16-1.7.0-4.rhel8.noarch.rpm
@ el8.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-1PIGSTY.el8.x86_64.rpm pigsty 1.7.0 23.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_fkpart_16-1.7.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_fkpart_16-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-4.rhel8.noarch.rpm pgdg 1.7.0 24.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_fkpart_16-1.7.0-4.rhel8.noarch.rpm
@ el8.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-1PIGSTY.el8.aarch64.rpm pigsty 1.7.0 23.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_fkpart_16-1.7.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_fkpart_16-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_fkpart_16-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_fkpart_16-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_fkpart_16-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-4.rhel9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_fkpart_16-1.7.0-4.rhel9.noarch.rpm
@ el9.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-1PIGSTY.el9.x86_64.rpm pigsty 1.7.0 22.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_fkpart_16-1.7.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_fkpart_16-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_fkpart_16-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_fkpart_16-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_fkpart_16-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-4.rhel9.noarch.rpm pgdg 1.7.0 22.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_fkpart_16-1.7.0-4.rhel9.noarch.rpm
@ el9.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-1PIGSTY.el9.aarch64.rpm pigsty 1.7.0 22.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_fkpart_16-1.7.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_fkpart_16-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_fkpart_16-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_fkpart_16-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_fkpart_16-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_fkpart_16-1.7.0-6PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_fkpart_16-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_fkpart_16-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_fkpart_16-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_fkpart_16-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_fkpart_16 pg_fkpart_16-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_fkpart_16-1.7.0-6PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-fkpart postgresql-16-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-16-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_fkpart_15-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-3.rhel8.noarch.rpm pgdg 1.7.0 24.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_fkpart_15-1.7.0-3.rhel8.noarch.rpm
@ el8.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-1PIGSTY.el8.x86_64.rpm pigsty 1.7.0 23.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_fkpart_15-1.7.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel8.10.noarch.rpm pgdg 1.7.0 24.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_fkpart_15-1.7.0-8PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-3.rhel8.noarch.rpm pgdg 1.7.0 24.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_fkpart_15-1.7.0-3.rhel8.noarch.rpm
@ el8.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-1PIGSTY.el8.aarch64.rpm pigsty 1.7.0 23.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_fkpart_15-1.7.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_fkpart_15-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_fkpart_15-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_fkpart_15-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_fkpart_15-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-3.rhel9.noarch.rpm pgdg 1.7.0 23.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_fkpart_15-1.7.0-3.rhel9.noarch.rpm
@ el9.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-1PIGSTY.el9.x86_64.rpm pigsty 1.7.0 22.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_fkpart_15-1.7.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel9.9.noarch.rpm pgdg 1.7.0 22.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_fkpart_15-1.7.0-8PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_fkpart_15-1.7.0-8PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel9.7.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_fkpart_15-1.7.0-8PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-6PGDG.rhel9.8.noarch.rpm pgdg 1.7.0 22.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_fkpart_15-1.7.0-6PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-3.rhel9.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_fkpart_15-1.7.0-3.rhel9.noarch.rpm
@ el9.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-1PIGSTY.el9.aarch64.rpm pigsty 1.7.0 22.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_fkpart_15-1.7.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_fkpart_15-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_fkpart_15-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_fkpart_15-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_fkpart_15-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_fkpart_15-1.7.0-6PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel10.3.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_fkpart_15-1.7.0-8PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_fkpart_15-1.7.0-8PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-8PGDG.rhel10.1.noarch.rpm pgdg 1.7.0 22.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_fkpart_15-1.7.0-8PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-6PGDG.rhel10.2.noarch.rpm pgdg 1.7.0 23.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_fkpart_15-1.7.0-6PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_fkpart_15 pg_fkpart_15-1.7.0-6PGDG.rhel10.noarch.rpm pgdg 1.7.0 23.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_fkpart_15-1.7.0-6PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb pigsty 1.7.0 15.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb pigsty 1.7.0 15.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~noble_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-fkpart postgresql-15-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb pigsty 1.7.0 15.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fkpart/postgresql-15-pg-fkpart_1.7.0-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_fkpart` using `pig build`:

```bash
pig build pkg pg_fkpart         # build RPM / DEB packages
```


## Install

You can install `pg_fkpart` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_fkpart
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_fkpart -v 19  # PG 19
pig ext install -y pg_fkpart -v 18  # PG 18
pig ext install -y pg_fkpart -v 17  # PG 17
pig ext install -y pg_fkpart -v 16  # PG 16
pig ext install -y pg_fkpart -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_fkpart_19       # PG 19
dnf install -y pg_fkpart_18       # PG 18
dnf install -y pg_fkpart_17       # PG 17
dnf install -y pg_fkpart_16       # PG 16
dnf install -y pg_fkpart_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-fkpart   # PG 19
apt install -y postgresql-18-pg-fkpart   # PG 18
apt install -y postgresql-17-pg-fkpart   # PG 17
apt install -y postgresql-16-pg-fkpart   # PG 16
apt install -y postgresql-15-pg-fkpart   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_fkpart";
```




## Usage

> [pg_fkpart: Table partitioning by foreign key utility](https://github.com/lemoineat/pg_fkpart)

`pg_fkpart` enables partitioning PostgreSQL tables based on a foreign key relationship.
All functions reside in the `pgfkpart` schema.

### Create the Extension

```sql
CREATE EXTENSION pg_fkpart;
```

### Partition a Table by Foreign Key

```sql
SELECT pgfkpart.partition_with_fk(
    'public',           -- schema of the table to partition
    'my_table',         -- table to partition
    'public',           -- schema of the foreign key table
    'fk_table',         -- foreign key table
    true                -- support SQL RETURNING
);
```

### Unpartition a Table

```sql
SELECT pgfkpart.unpartition_with_fk('public', 'my_table');
```

### Index Management

Propagate indexes and constraints from parent to all child tables:

```sql
SELECT pgfkpart.dispatch_index('public', 'my_table');
```

Drop an index across all child tables:

```sql
SELECT pgfkpart.drop_index('public', 'my_table', 'my_index_name');
```

Drop a unique constraint across all child tables:

```sql
SELECT pgfkpart.drop_unique_constraint('public', 'my_table', 'my_constraint_name');
```

### Partition Tracking

The extension maintains a `pgfkpart.partition` table that records all partitioned tables,
including schema, table name, foreign key column, and foreign table information.
