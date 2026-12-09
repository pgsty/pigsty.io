---
title: "jdbc_fdw"
linkTitle: "jdbc_fdw"
description: "foreign-data wrapper for remote servers available over JDBC"
weight: 8530
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgspider/jdbc_fdw">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgspider/jdbc_fdw</div>
    <div class="ext-card__desc">https://github.com/pgspider/jdbc_fdw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/jdbc_fdw-0.5.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">jdbc_fdw-0.5.0.tar.gz</div>
    <div class="ext-card__desc">jdbc_fdw-0.5.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`jdbc_fdw`**](/ext/e/jdbc_fdw) | `1.2` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8530  | [**`jdbc_fdw`**](/ext/e/jdbc_fdw) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`odbc_fdw`](/ext/e/odbc_fdw) [`wrappers`](/ext/e/wrappers) [`multicorn`](/ext/e/multicorn) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 1.2; JDBC driver required.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `jdbc_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `jdbc_fdw_$v` | `java-11-openjdk-headless` |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-jdbc-fdw` | `default-jre-headless`, `libpq5` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.5.0 3 | AVAIL PGDG 0.5.0 3 | AVAIL PGDG 0.5.0 4 | AVAIL PGDG 0.5.0 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.5.0 3 | AVAIL PGDG 0.5.0 3 | AVAIL PGDG 0.5.0 3 | AVAIL PGDG 0.5.0 3 |
| el9.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 7 | AVAIL PGDG 0.5.0 7 |
| el9.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 |
| el10.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 |
| el10.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 | AVAIL PGDG 0.5.0 6 |
| d12.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
@ el9.x86_64 19 jdbc_fdw_19 jdbc_fdw_19-0.5.0-1PGSTY.el9.x86_64.rpm pigsty 0.5.0 142.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/jdbc_fdw_19-0.5.0-1PGSTY.el9.x86_64.rpm
@ d12.x86_64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 129.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 126.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 129.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 126.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 140.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 138.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 135.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 133.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 133.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-jdbc-fdw postgresql-19-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 132.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-19-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 62.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/jdbc_fdw_18-0.5.0-11PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/jdbc_fdw_18-0.5.0-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-1PIGSTY.el8.x86_64.rpm pigsty 0.5.0 62.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/jdbc_fdw_18-0.5.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 60.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/jdbc_fdw_18-0.5.0-11PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 60.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/jdbc_fdw_18-0.5.0-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-1PIGSTY.el8.aarch64.rpm pigsty 0.5.0 60.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/jdbc_fdw_18-0.5.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel9.9.x86_64.rpm pgdg 0.5.0 62.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jdbc_fdw_18-0.5.0-11PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 62.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jdbc_fdw_18-0.5.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 62.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jdbc_fdw_18-0.5.0-11PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 62.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jdbc_fdw_18-0.5.0-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 62.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jdbc_fdw_18-0.5.0-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-1PIGSTY.el9.x86_64.rpm pigsty 0.5.0 61.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/jdbc_fdw_18-0.5.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel9.9.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jdbc_fdw_18-0.5.0-11PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jdbc_fdw_18-0.5.0-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jdbc_fdw_18-0.5.0-11PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 61.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jdbc_fdw_18-0.5.0-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 61.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jdbc_fdw_18-0.5.0-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-1PIGSTY.el9.aarch64.rpm pigsty 0.5.0 59.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/jdbc_fdw_18-0.5.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel10.3.x86_64.rpm pgdg 0.5.0 63.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jdbc_fdw_18-0.5.0-11PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 63.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jdbc_fdw_18-0.5.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 63.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jdbc_fdw_18-0.5.0-11PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 63.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jdbc_fdw_18-0.5.0-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 63.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jdbc_fdw_18-0.5.0-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-1PIGSTY.el10.x86_64.rpm pigsty 0.5.0 62.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/jdbc_fdw_18-0.5.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel10.3.aarch64.rpm pgdg 0.5.0 62.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jdbc_fdw_18-0.5.0-11PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 62.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jdbc_fdw_18-0.5.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-11PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 62.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jdbc_fdw_18-0.5.0-11PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 62.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jdbc_fdw_18-0.5.0-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-10PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 62.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jdbc_fdw_18-0.5.0-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 jdbc_fdw_18 jdbc_fdw_18-0.5.0-1PIGSTY.el10.aarch64.rpm pigsty 0.5.0 60.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/jdbc_fdw_18-0.5.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 129.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 126.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 129.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 127.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 140.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 138.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 135.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 134.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 133.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-jdbc-fdw postgresql-18-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 132.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-18-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 62.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/jdbc_fdw_17-0.5.0-11PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 62.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/jdbc_fdw_17-0.5.0-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-1PIGSTY.el8.x86_64.rpm pigsty 0.5.0 62.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/jdbc_fdw_17-0.5.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 60.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/jdbc_fdw_17-0.5.0-11PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 60.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/jdbc_fdw_17-0.5.0-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-1PIGSTY.el8.aarch64.rpm pigsty 0.5.0 60.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/jdbc_fdw_17-0.5.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel9.9.x86_64.rpm pgdg 0.5.0 62.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jdbc_fdw_17-0.5.0-11PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 62.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jdbc_fdw_17-0.5.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 62.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jdbc_fdw_17-0.5.0-11PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jdbc_fdw_17-0.5.0-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jdbc_fdw_17-0.5.0-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-1PIGSTY.el9.x86_64.rpm pigsty 0.5.0 61.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/jdbc_fdw_17-0.5.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel9.9.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jdbc_fdw_17-0.5.0-11PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jdbc_fdw_17-0.5.0-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jdbc_fdw_17-0.5.0-11PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 60.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jdbc_fdw_17-0.5.0-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 60.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jdbc_fdw_17-0.5.0-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-1PIGSTY.el9.aarch64.rpm pigsty 0.5.0 59.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/jdbc_fdw_17-0.5.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel10.3.x86_64.rpm pgdg 0.5.0 63.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jdbc_fdw_17-0.5.0-11PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 63.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jdbc_fdw_17-0.5.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 63.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jdbc_fdw_17-0.5.0-11PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 63.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jdbc_fdw_17-0.5.0-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 63.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jdbc_fdw_17-0.5.0-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-1PIGSTY.el10.x86_64.rpm pigsty 0.5.0 61.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/jdbc_fdw_17-0.5.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel10.3.aarch64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jdbc_fdw_17-0.5.0-11PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jdbc_fdw_17-0.5.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-11PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jdbc_fdw_17-0.5.0-11PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 62.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jdbc_fdw_17-0.5.0-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-10PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 62.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jdbc_fdw_17-0.5.0-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 jdbc_fdw_17 jdbc_fdw_17-0.5.0-1PIGSTY.el10.aarch64.rpm pigsty 0.5.0 60.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/jdbc_fdw_17-0.5.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 129.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 126.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 129.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 126.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 161.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 159.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 134.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 133.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 133.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-jdbc-fdw postgresql-17-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 131.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-17-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 62.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/jdbc_fdw_16-0.5.0-11PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 62.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/jdbc_fdw_16-0.5.0-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-1PIGSTY.el8.x86_64.rpm pigsty 0.5.0 62.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/jdbc_fdw_16-0.5.0-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.4.0-1PGDG.rhel8.x86_64.rpm pgdg 0.4.0 49.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/jdbc_fdw_16-0.4.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 60.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/jdbc_fdw_16-0.5.0-11PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 60.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/jdbc_fdw_16-0.5.0-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-1PIGSTY.el8.aarch64.rpm pigsty 0.5.0 60.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/jdbc_fdw_16-0.5.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel9.9.x86_64.rpm pgdg 0.5.0 62.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jdbc_fdw_16-0.5.0-11PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 62.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jdbc_fdw_16-0.5.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 62.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jdbc_fdw_16-0.5.0-11PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jdbc_fdw_16-0.5.0-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 62.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jdbc_fdw_16-0.5.0-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-1PIGSTY.el9.x86_64.rpm pigsty 0.5.0 61.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/jdbc_fdw_16-0.5.0-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.4.0-1PGDG.rhel9.x86_64.rpm pgdg 0.4.0 49.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jdbc_fdw_16-0.4.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel9.9.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jdbc_fdw_16-0.5.0-11PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jdbc_fdw_16-0.5.0-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 61.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jdbc_fdw_16-0.5.0-11PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 60.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jdbc_fdw_16-0.5.0-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 61.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jdbc_fdw_16-0.5.0-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-1PIGSTY.el9.aarch64.rpm pigsty 0.5.0 59.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/jdbc_fdw_16-0.5.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel10.3.x86_64.rpm pgdg 0.5.0 63.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jdbc_fdw_16-0.5.0-11PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 63.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jdbc_fdw_16-0.5.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 63.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jdbc_fdw_16-0.5.0-11PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 63.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jdbc_fdw_16-0.5.0-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 63.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jdbc_fdw_16-0.5.0-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-1PIGSTY.el10.x86_64.rpm pigsty 0.5.0 61.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/jdbc_fdw_16-0.5.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel10.3.aarch64.rpm pgdg 0.5.0 62.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jdbc_fdw_16-0.5.0-11PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 62.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jdbc_fdw_16-0.5.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-11PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 62.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jdbc_fdw_16-0.5.0-11PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 61.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jdbc_fdw_16-0.5.0-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-10PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 62.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jdbc_fdw_16-0.5.0-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 jdbc_fdw_16 jdbc_fdw_16-0.5.0-1PIGSTY.el10.aarch64.rpm pigsty 0.5.0 60.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/jdbc_fdw_16-0.5.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 129.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 126.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 129.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 126.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 159.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 158.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 134.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 133.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 133.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-jdbc-fdw postgresql-16-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 131.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-16-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 63.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/jdbc_fdw_15-0.5.0-11PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel8.10.x86_64.rpm pgdg 0.5.0 62.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/jdbc_fdw_15-0.5.0-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-1PIGSTY.el8.x86_64.rpm pigsty 0.5.0 63.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/jdbc_fdw_15-0.5.0-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.4.0-1PGDG.rhel8.x86_64.rpm pgdg 0.4.0 50.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/jdbc_fdw_15-0.4.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 61.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/jdbc_fdw_15-0.5.0-11PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel8.10.aarch64.rpm pgdg 0.5.0 60.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/jdbc_fdw_15-0.5.0-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-1PIGSTY.el8.aarch64.rpm pigsty 0.5.0 61.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/jdbc_fdw_15-0.5.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel9.9.x86_64.rpm pgdg 0.5.0 65.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jdbc_fdw_15-0.5.0-11PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 65.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jdbc_fdw_15-0.5.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 65.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jdbc_fdw_15-0.5.0-11PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel9.8.x86_64.rpm pgdg 0.5.0 64.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jdbc_fdw_15-0.5.0-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel9.7.x86_64.rpm pgdg 0.5.0 64.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jdbc_fdw_15-0.5.0-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-1PIGSTY.el9.x86_64.rpm pigsty 0.5.0 63.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/jdbc_fdw_15-0.5.0-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.4.0-1PGDG.rhel9.x86_64.rpm pgdg 0.4.0 52.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jdbc_fdw_15-0.4.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel9.9.aarch64.rpm pgdg 0.5.0 63.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jdbc_fdw_15-0.5.0-11PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 63.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jdbc_fdw_15-0.5.0-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 63.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jdbc_fdw_15-0.5.0-11PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel9.8.aarch64.rpm pgdg 0.5.0 63.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jdbc_fdw_15-0.5.0-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel9.7.aarch64.rpm pgdg 0.5.0 63.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jdbc_fdw_15-0.5.0-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-1PIGSTY.el9.aarch64.rpm pigsty 0.5.0 62.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/jdbc_fdw_15-0.5.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel10.3.x86_64.rpm pgdg 0.5.0 65.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jdbc_fdw_15-0.5.0-11PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 65.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jdbc_fdw_15-0.5.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 65.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jdbc_fdw_15-0.5.0-11PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel10.2.x86_64.rpm pgdg 0.5.0 65.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jdbc_fdw_15-0.5.0-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel10.1.x86_64.rpm pgdg 0.5.0 65.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jdbc_fdw_15-0.5.0-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-1PIGSTY.el10.x86_64.rpm pigsty 0.5.0 64.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/jdbc_fdw_15-0.5.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel10.3.aarch64.rpm pgdg 0.5.0 64.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jdbc_fdw_15-0.5.0-11PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 64.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jdbc_fdw_15-0.5.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-11PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 64.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jdbc_fdw_15-0.5.0-11PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel10.2.aarch64.rpm pgdg 0.5.0 64.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jdbc_fdw_15-0.5.0-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-10PGDG.rhel10.1.aarch64.rpm pgdg 0.5.0 64.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jdbc_fdw_15-0.5.0-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 jdbc_fdw_15 jdbc_fdw_15-0.5.0-1PIGSTY.el10.aarch64.rpm pigsty 0.5.0 63.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/jdbc_fdw_15-0.5.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 130.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 127.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 130.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 127.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 161.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 159.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 136.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 136.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 135.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-jdbc-fdw postgresql-15-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 133.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/j/jdbc-fdw/postgresql-15-jdbc-fdw_0.5.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `jdbc_fdw` using `pig build`:

```bash
pig build pkg jdbc_fdw         # build RPM / DEB packages
```


## Install

You can install `jdbc_fdw` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install jdbc_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y jdbc_fdw -v 19  # PG 19
pig ext install -y jdbc_fdw -v 18  # PG 18
pig ext install -y jdbc_fdw -v 17  # PG 17
pig ext install -y jdbc_fdw -v 16  # PG 16
pig ext install -y jdbc_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y jdbc_fdw_19       # PG 19
dnf install -y jdbc_fdw_18       # PG 18
dnf install -y jdbc_fdw_17       # PG 17
dnf install -y jdbc_fdw_16       # PG 16
dnf install -y jdbc_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-jdbc-fdw   # PG 19
apt install -y postgresql-18-jdbc-fdw   # PG 18
apt install -y postgresql-17-jdbc-fdw   # PG 17
apt install -y postgresql-16-jdbc-fdw   # PG 16
apt install -y postgresql-15-jdbc-fdw   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "jdbc_fdw";
```

## Usage

Sources:

- [jdbc_fdw v0.5.0 README](https://github.com/pgspider/jdbc_fdw/blob/v0.5.0/README.md)
- [Extension control file](https://github.com/pgspider/jdbc_fdw/blob/v0.5.0/jdbc_fdw.control)
- [jdbc_fdw v0.5.0 release](https://github.com/pgspider/jdbc_fdw/releases/tag/v0.5.0)

`jdbc_fdw` exposes a JDBC data source as PostgreSQL foreign tables and can execute remote SQL through a helper function. Use it when a suitable JDBC driver exists but no more specialized FDW is available; the JVM, driver JAR, credentials, and remote query behavior all run inside a PostgreSQL backend process.

### Core Workflow

```sql
CREATE EXTENSION jdbc_fdw;

CREATE SERVER reporting_jdbc
  FOREIGN DATA WRAPPER jdbc_fdw
  OPTIONS (
    drivername 'org.postgresql.Driver',
    url 'jdbc:postgresql://db.example/reporting',
    jarfile '/opt/jdbc/postgresql.jar',
    querytimeout '10',
    maxheapsize '256'
  );

CREATE USER MAPPING FOR app_user
  SERVER reporting_jdbc
  OPTIONS (username 'reader', password 'secret');

CREATE FOREIGN TABLE remote_orders (
  id bigint OPTIONS (key 'true'),
  created_at timestamptz,
  total numeric
) SERVER reporting_jdbc;

SELECT * FROM remote_orders WHERE id = 42;
```

There are no table-level options in v0.5.0. Foreign columns map by name. Mark the remote primary-key column with `OPTIONS (key 'true')` when `UPDATE` or `DELETE` needs row identity.

### Import and Direct SQL

```sql
IMPORT FOREIGN SCHEMA public
  FROM SERVER reporting_jdbc
  INTO jdbc_import
  OPTIONS (recreate 'true');

SELECT *
FROM jdbc_exec('reporting_jdbc', 'SELECT id, name FROM customer')
  AS t(id bigint, name text);
```

The upstream README says `IMPORT FOREIGN SCHEMA` currently works only with GridDB. `jdbc_exec` returns `record`, so queries returning columns require a column definition list.

### Important Options and Limits

- Server options: required `drivername` and `url`, absolute `jarfile`, plus `querytimeout` and JVM `maxheapsize`.
- User-mapping options: `username` and `password`.
- Column option: `key = true` identifies primary-key columns for writable operations.
- `jdbc_exec(connname, sql)` executes driver-specific SQL and can return a defined record set.

Version 0.5.0 supports predicate, column, and aggregate pushdown according to the upstream project, but not remote `RETURNING`, `GROUP BY`, `ORDER BY`, casts, or transaction-control statements. Arrays and foreign-table `TRUNCATE` are not implemented. Test type conversion and write semantics with the selected driver.

Protect JAR paths and server definitions from untrusted users, keep passwords in user mappings, and bound the JVM heap and remote query time. The source/package release is 0.5.0 while `jdbc_fdw.control` continues to declare SQL extension version 1.2; use `pg_extension.extversion` rather than assuming those version spaces are identical.
