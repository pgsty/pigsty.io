---
title: "pgmeminfo"
linkTitle: "pgmeminfo"
description: "show memory usage"
weight: 6520
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/okbob/pgmeminfo">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">okbob/pgmeminfo</div>
    <div class="ext-card__desc">https://github.com/okbob/pgmeminfo</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgmeminfo-VERSION_1_0_1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgmeminfo-VERSION_1_0_1.tar.gz</div>
    <div class="ext-card__desc">pgmeminfo-VERSION_1_0_1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgmeminfo`**](/ext/e/pgmeminfo) | `1.0.1` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6520  | [**`pgmeminfo`**](/ext/e/pgmeminfo) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pgnodemx`](/ext/e/pgnodemx) [`system_stats`](/ext/e/system_stats) [`pg_stat_kcache`](/ext/e/pg_stat_kcache) [`pgmonitor`](/ext/e/pgmonitor) [`pg_stat_ch`](/ext/e/pg_stat_ch) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pgsentinel`](/ext/e/pgsentinel) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 1.0.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgmeminfo` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pgmeminfo_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgmeminfo` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 |
| el9.x86_64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| el9.aarch64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| el10.x86_64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| el10.aarch64 | AVAIL PGDG 1.0.1 4 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 | AVAIL PGDG 1.0.1 6 |
| d12.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| d12.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| d13.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| d13.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u22.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u22.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u24.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u24.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u26.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
| u26.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 |
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgmeminfo_19-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgmeminfo_19-1.0.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgmeminfo_19-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgmeminfo_19-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgmeminfo_19-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pgmeminfo_19 pgmeminfo_19-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgmeminfo_19-1.0.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 15.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 14.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgmeminfo postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-19-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgmeminfo_18-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgmeminfo_18-1.0.0-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgmeminfo_18-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel8.aarch64.rpm pgdg 1.0.0 15.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgmeminfo_18-1.0.0-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgmeminfo_18-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgmeminfo_18-1.0.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgmeminfo_18-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel9.aarch64.rpm pgdg 1.0.0 15.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgmeminfo_18-1.0.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgmeminfo_18-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgmeminfo_18-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgmeminfo_18-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgmeminfo_18 pgmeminfo_18-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgmeminfo_18-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 15.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 14.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgmeminfo postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-18-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgmeminfo_17-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgmeminfo_17-1.0.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgmeminfo_17-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel8.aarch64.rpm pgdg 1.0.0 15.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgmeminfo_17-1.0.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgmeminfo_17-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgmeminfo_17-1.0.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgmeminfo_17-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-2PGDG.rhel9.aarch64.rpm pgdg 1.0.0 15.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgmeminfo_17-1.0.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgmeminfo_17-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgmeminfo_17-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgmeminfo_17-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgmeminfo_17 pgmeminfo_17-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgmeminfo_17-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 17.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgmeminfo postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-17-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgmeminfo_16-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgmeminfo_16-1.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgmeminfo_16-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel8.aarch64.rpm pgdg 1.0.0 14.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgmeminfo_16-1.0.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgmeminfo_16-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgmeminfo_16-1.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgmeminfo_16-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-1PGDG.rhel9.aarch64.rpm pgdg 1.0.0 14.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgmeminfo_16-1.0.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgmeminfo_16-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgmeminfo_16-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgmeminfo_16-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgmeminfo_16 pgmeminfo_16-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgmeminfo_16-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 16.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgmeminfo postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-16-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el8.x86_64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgmeminfo_15-1.0.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel8.x86_64.rpm pgdg 1.0.0 15.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgmeminfo_15-1.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el8.aarch64.rpm pigsty 1.0.1 22.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgmeminfo_15-1.0.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel8.aarch64.rpm pgdg 1.0.0 14.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgmeminfo_15-1.0.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 16.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el9.x86_64.rpm pigsty 1.0.1 23.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgmeminfo_15-1.0.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 15.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel9.x86_64.rpm pgdg 1.0.0 15.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgmeminfo_15-1.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el9.aarch64.rpm pigsty 1.0.1 23.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgmeminfo_15-1.0.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 15.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-1PGDG.rhel9.aarch64.rpm pgdg 1.0.0 14.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgmeminfo_15-1.0.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 16.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.1-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el10.x86_64.rpm pigsty 1.0.1 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgmeminfo_15-1.0.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-3PGDG.rhel10.x86_64.rpm pgdg 1.0.0 15.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgmeminfo_15-1.0.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-4PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.1-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.1-1PGSTY.el10.aarch64.rpm pigsty 1.0.1 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgmeminfo_15-1.0.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 15.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgmeminfo_15 pgmeminfo_15-1.0.0-3PGDG.rhel10.aarch64.rpm pgdg 1.0.0 15.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgmeminfo_15-1.0.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 14.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 14.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 14.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 17.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 15.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 14.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 14.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgmeminfo postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 15.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgmeminfo/postgresql-15-pgmeminfo_1.0.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgmeminfo` using `pig build`:

```bash
pig build pkg pgmeminfo         # build RPM / DEB packages
```


## Install

You can install `pgmeminfo` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgmeminfo
```

```bash {tab="pig" value="pig"}
pig ext install -y pgmeminfo -v 19  # PG 19
pig ext install -y pgmeminfo -v 18  # PG 18
pig ext install -y pgmeminfo -v 17  # PG 17
pig ext install -y pgmeminfo -v 16  # PG 16
pig ext install -y pgmeminfo -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgmeminfo_19       # PG 19
dnf install -y pgmeminfo_18       # PG 18
dnf install -y pgmeminfo_17       # PG 17
dnf install -y pgmeminfo_16       # PG 16
dnf install -y pgmeminfo_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgmeminfo   # PG 19
apt install -y postgresql-18-pgmeminfo   # PG 18
apt install -y postgresql-17-pgmeminfo   # PG 17
apt install -y postgresql-16-pgmeminfo   # PG 16
apt install -y postgresql-15-pgmeminfo   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgmeminfo";
```

## Usage

Sources:

- [1.0.1 README](https://github.com/okbob/pgmeminfo/blob/VERSION_1_0_1/README.md)
- [Installation SQL](https://github.com/okbob/pgmeminfo/blob/VERSION_1_0_1/pgmeminfo--1.0.sql)
- [Control file](https://github.com/okbob/pgmeminfo/blob/VERSION_1_0_1/pgmeminfo.control)

`pgmeminfo` reports allocator statistics and the memory-context hierarchy of the current PostgreSQL backend. It does not aggregate memory across the cluster.

### Inspect Memory

Have a superuser install the extension, then inspect the current connection:

```sql
CREATE EXTENSION pgmeminfo;
SELECT * FROM pgmeminfo();
SELECT * FROM pgmeminfo_contexts();
SELECT * FROM pgmeminfo_contexts(deep => 1);
SELECT * FROM pgmeminfo_contexts(deep => -1, accum_mode => 'off');
```

`pgmeminfo()` returns allocator counters such as `arena`, `uordblks`, `fordblks`, and `keepcost`. They are allocator-specific measurements, not process RSS or an estimate of free cluster memory.

`pgmeminfo_contexts(deep, accum_mode)` returns context names, parents, levels and byte counts. The default accumulation mode is `all`; `off` reports contexts without descendant accumulation, while `deep => -1` removes the depth limit.

### Operation and Version

No preload or restart is required. Upstream release 1.0.1 keeps SQL extension version 1.0; do not use package release 1.0.1 as an SQL update target. Context names and output values can change as the backend executes queries. Review function access if internal context names should not be visible to ordinary users.
