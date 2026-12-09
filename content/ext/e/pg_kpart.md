---
title: "pg_kpart"
linkTitle: "pg_kpart"
description: "Guard full partition scans and restrict partition creation windows"
weight: 7460
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/hexacluster/pg_kpart">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">hexacluster/pg_kpart</div>
    <div class="ext-card__desc">https://github.com/hexacluster/pg_kpart</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_kpart-2.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_kpart-2.0.tar.gz</div>
    <div class="ext-card__desc">pg_kpart-2.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_kpart`**](/ext/e/pg_kpart) | `2.0` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7460  | [**`pg_kpart`**](/ext/e/pg_kpart) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`plan_filter`](/ext/e/plan_filter) [`pg_partman`](/ext/e/pg_partman) [`safeupdate`](/ext/e/safeupdate) [`block_copy_command`](/ext/e/block_copy_command) [`pg_strict`](/ext/e/pg_strict) [`prioritize`](/ext/e/prioritize) [`qos`](/ext/e/qos) [`pg_readonly`](/ext/e/pg_readonly) [`pgextwlist`](/ext/e/pgextwlist) [`timescaledb`](/ext/e/timescaledb) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload; CREATE EXTENSION optional.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_kpart` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_kpart_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-kpart` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 4 |
| el9.x86_64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| el9.aarch64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| el10.x86_64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| el10.aarch64 | AVAIL PGDG 2.0 4 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 | AVAIL PGDG 2.0 9 |
| d12.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 | AVAIL PIGSTY 2.0 1 |
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_kpart_19-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_kpart_19-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_kpart_19-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el9.x86_64.rpm pigsty 1.0 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_kpart_19-1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_kpart_19-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_kpart_19-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_kpart_19-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el9.aarch64.rpm pigsty 1.0 27.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_kpart_19-1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_kpart_19-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_kpart_19-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_kpart_19-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el10.x86_64.rpm pigsty 1.0 27.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_kpart_19-1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_kpart_19-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_kpart_19-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_kpart_19-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pg_kpart_19 pg_kpart_19-1.0-1PGSTY.el10.aarch64.rpm pigsty 1.0 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_kpart_19-1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 29.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 29.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-kpart postgresql-19-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-19-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_kpart_18-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_kpart_18-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_kpart_18-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_kpart_18-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_kpart_18-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_kpart_18-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_kpart_18-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_kpart_18-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_kpart_18-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_kpart_18-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_kpart_18-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_kpart_18-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_kpart_18-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_kpart_18-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_kpart_18-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_kpart_18 pg_kpart_18-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_kpart_18-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 29.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 29.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-kpart postgresql-18-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-18-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_kpart_17-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_kpart_17-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_kpart_17-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_kpart_17-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_kpart_17-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_kpart_17-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_kpart_17-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_kpart_17-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_kpart_17-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_kpart_17-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_kpart_17-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_kpart_17-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_kpart_17-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_kpart_17-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_kpart_17-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_kpart_17 pg_kpart_17-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_kpart_17-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 33.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 33.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-kpart postgresql-17-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-17-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_kpart_16-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_kpart_16-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_kpart_16-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_kpart_16-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_kpart_16-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_kpart_16-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_kpart_16-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_kpart_16-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_kpart_16-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_kpart_16-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_kpart_16-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_kpart_16-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_kpart_16-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_kpart_16-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_kpart_16-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_kpart_16 pg_kpart_16-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_kpart_16-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 28.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 32.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 32.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 28.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 28.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-kpart postgresql-16-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 28.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-16-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 21.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_kpart_15-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_kpart_15-1.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_kpart_15-1.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el8.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_kpart_15-1.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 21.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_kpart_15-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_kpart_15-1.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_kpart_15-1.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el8.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_kpart_15-1.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-2.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 22.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.9.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.8.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.7.x86_64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0 17.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0 17.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_kpart_15-1.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el9.x86_64.rpm pigsty 1.0 16.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_kpart_15-1.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-2.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 21.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.9.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0 17.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_kpart_15-1.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el9.aarch64.rpm pigsty 1.0 17.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_kpart_15-1.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-2.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 22.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.3.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.2.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.1.x86_64.rpm pgdg 1.0 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0 17.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_kpart_15-1.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el10.x86_64.rpm pigsty 1.0 17.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_kpart_15-1.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.0 22.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-2.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 22.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 22.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.3.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.2.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-6PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_kpart_15-1.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_kpart_15 pg_kpart_15-1.0-1PIGSTY.el10.aarch64.rpm pigsty 1.0 17.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_kpart_15-1.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb pigsty 2.0 28.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~trixie_amd64.deb pigsty 2.0 29.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~trixie_arm64.deb pigsty 2.0 28.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~jammy_amd64.deb pigsty 2.0 33.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~jammy_arm64.deb pigsty 2.0 32.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~noble_amd64.deb pigsty 2.0 29.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~noble_arm64.deb pigsty 2.0 29.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~resolute_amd64.deb pigsty 2.0 29.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-kpart postgresql-15-pg-kpart_2.0-1PGSTY~resolute_arm64.deb pigsty 2.0 29.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-kpart/postgresql-15-pg-kpart_2.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_kpart` using `pig build`:

```bash
pig build pkg pg_kpart         # build RPM / DEB packages
```


## Install

You can install `pg_kpart` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_kpart
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_kpart -v 19  # PG 19
pig ext install -y pg_kpart -v 18  # PG 18
pig ext install -y pg_kpart -v 17  # PG 17
pig ext install -y pg_kpart -v 16  # PG 16
pig ext install -y pg_kpart -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_kpart_19       # PG 19
dnf install -y pg_kpart_18       # PG 18
dnf install -y pg_kpart_17       # PG 17
dnf install -y pg_kpart_16       # PG 16
dnf install -y pg_kpart_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-kpart   # PG 19
apt install -y postgresql-18-pg-kpart   # PG 18
apt install -y postgresql-17-pg-kpart   # PG 17
apt install -y postgresql-16-pg-kpart   # PG 16
apt install -y postgresql-15-pg-kpart   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_kpart'
```


## Usage

Sources:

- [Official v2.0 README](https://github.com/HexaCluster/pg_kpart/blob/v2.0/README.md)
- [v2.0 control file](https://github.com/HexaCluster/pg_kpart/blob/v2.0/pg_kpart.control)

`pg_kpart` prevents accidental queries that would scan every leaf partition of a partitioned table without effective partition pruning. Its planner hook can raise, warn, or log before execution. The functional unit is the preloaded library; there are no SQL objects to create, and upstream describes `CREATE EXTENSION` only as optional catalog registration.

### Enable and Roll Out

For cluster-wide enforcement, preload the library and restart PostgreSQL:

```ini
shared_preload_libraries = 'pg_kpart'
```

It can also be loaded for selected sessions or databases without a server restart:

```ini
session_preload_libraries = 'pg_kpart'
```

Start in audit mode before enforcing errors:

```sql
ALTER SYSTEM SET pg_kpart.message_level = 'warning';
SELECT pg_reload_conf();
```

Once the observed queries are understood, set `pg_kpart.message_level = 'error'`.

### Scope and Behavior

```sql
-- Check only these tables and their sub-partitions.
ALTER SYSTEM SET pg_kpart.blacklisted =
    'public.measurement, public.orders';

-- Or check all partitioned tables except selected hierarchies.
ALTER SYSTEM SET pg_kpart.whitelisted = 'public.audit_log';
SELECT pg_reload_conf();
```

```sql
-- Partition key is logdate.
SELECT * FROM measurement WHERE city_id = 5;              -- violation
SELECT * FROM measurement WHERE logdate = DATE '2026-07-01'; -- pruned, allowed
SELECT * FROM measurement WHERE logdate = $1;             -- runtime pruning, allowed
```

Violations use SQLSTATE `FS001`, which applications can trap when `message_level` is `error`.

### Configuration Index and Caveats

- `pg_kpart.enabled`: master switch; default `on`.
- `pg_kpart.message_level`: `error`, `warning`, `notice`, `log`, and other PostgreSQL message levels.
- `pg_kpart.min_partitions`: minimum leaf-partition count to check; default `2`.
- `pg_kpart.check_superuser`: superusers bypass checks by default.
- `pg_kpart.blacklisted`: when nonempty, only named hierarchies are checked and `whitelisted` is ignored.
- `pg_kpart.whitelisted`: hierarchies exempt from checking when no blacklist is set.
- A predicate whose range still includes every partition is treated as a full scan and rejected, even if it mentions the partition key.
- The hook also applies to `UPDATE`, `DELETE`, and `EXPLAIN` without `ANALYZE`. It relies on PostgreSQL's planned pruning result, not textual inspection of `WHERE` clauses.
- Upstream v2.0 is tested on PostgreSQL 14 and newer.

### Version 2.0 Controls

```sql
ALTER SYSTEM SET pg_kpart.nouser_change = on;
ALTER SYSTEM SET pg_kpart.deny_partition_creation = '08:00-12:00,14:00-18:30';
SELECT pg_reload_conf();
```

`pg_kpart.nouser_change` prevents non-superusers from changing the extension's settings. Without it, USERSET switches allow a session to bypass checks. Existing cached plans are checked only when replanned; this remains an accidental-scan guard rather than a complete authorization policy.

`pg_kpart.deny_partition_creation` uses server time in log_timezone. Windows include the start and exclude the end, and can cross midnight. During a window it rejects partition creation or ATTACH PARTITION with SQLSTATE FS002, including superusers and operations issued by pg_partman or pg_restore. DETACH PARTITION and creating a partitioned parent are unaffected; binary-upgrade mode is exempt.
