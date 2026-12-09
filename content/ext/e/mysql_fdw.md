---
title: "mysql_fdw"
linkTitle: "mysql_fdw"
description: "Foreign data wrapper for querying a MySQL server"
weight: 8600
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/mysql_fdw">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">EnterpriseDB/mysql_fdw</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/mysql_fdw</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`mysql_fdw`**](/ext/e/mysql_fdw) | `2.10.0` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8600  | [**`mysql_fdw`**](/ext/e/mysql_fdw) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`postgres_fdw`](/ext/e/postgres_fdw) [`oracle_fdw`](/ext/e/oracle_fdw) [`tds_fdw`](/ext/e/tds_fdw) [`db2_fdw`](/ext/e/db2_fdw) [`sqlite_fdw`](/ext/e/sqlite_fdw) [`informix_fdw`](/ext/e/informix_fdw) [`firebird_fdw`](/ext/e/firebird_fdw) [`odbc_fdw`](/ext/e/odbc_fdw) [`jdbc_fdw`](/ext/e/jdbc_fdw) [`db_migrator`](/ext/e/db_migrator) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.10.0` | {{< pgvers "19,18,17,16,15" >}} | `mysql_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.10.0` | {{< pgvers "19,18,17,16,15" >}} | `mysql_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.10.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-mysql-fdw` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 4 | AVAIL PGDG 2.10.0 5 | AVAIL PGDG 2.10.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 4 | AVAIL PGDG 2.10.0 5 | AVAIL PGDG 2.10.0 6 |
| el9.x86_64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 10 | AVAIL PGDG 2.10.0 12 |
| el9.aarch64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 10 | AVAIL PGDG 2.10.0 11 |
| el10.x86_64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 |
| el10.aarch64 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 8 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 | AVAIL PGDG 2.10.0 9 |
| d12.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| d12.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| d13.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| d13.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u22.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u22.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u24.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u24.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u26.x86_64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
| u26.aarch64 | AVAIL PGDG 2.10.0 2 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 | AVAIL PGDG 2.10.0 3 |
@ el9.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 138.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 138.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 140.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 140.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 140.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/mysql_fdw_19-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 138.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 138.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 mysql_fdw_19 mysql_fdw_19-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/mysql_fdw_19-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 125.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 129.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 134.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 133.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 130.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 130.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 128.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 128.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-mysql-fdw postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-19-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 134.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/mysql_fdw_18-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 137.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/mysql_fdw_18-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 139.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 139.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 140.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 134.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 135.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mysql_fdw_18-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 133.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 133.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 134.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mysql_fdw_18-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 140.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 140.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 135.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 136.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 137.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 136.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mysql_fdw_18-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 139.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 139.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 134.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 134.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mysql_fdw_18 mysql_fdw_18-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 135.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mysql_fdw_18-2.9.3-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 125.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 120.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 128.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 134.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 133.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 129.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 130.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 130.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 126.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 128.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 128.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 124.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 122.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mysql-fdw postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 118.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-18-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 134.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel8.x86_64.rpm pgdg 2.9.2 139.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mysql_fdw_17-2.9.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 136.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel8.aarch64.rpm pgdg 2.9.2 137.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mysql_fdw_17-2.9.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 138.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 138.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 140.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 134.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 135.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel9.x86_64.rpm pgdg 2.9.2 139.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mysql_fdw_17-2.9.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 132.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 133.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-2PGDG.rhel9.aarch64.rpm pgdg 2.9.2 138.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mysql_fdw_17-2.9.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 139.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 140.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 135.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 136.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 136.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-3PGDG.rhel10.x86_64.rpm pgdg 2.9.2 136.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mysql_fdw_17-2.9.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 138.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 138.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 133.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 134.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.3-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 mysql_fdw_17 mysql_fdw_17-2.9.2-3PGDG.rhel10.aarch64.rpm pgdg 2.9.2 134.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mysql_fdw_17-2.9.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 124.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 124.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 120.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 128.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 152.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 150.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 146.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 149.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 147.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 143.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 128.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 127.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 123.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 121.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mysql-fdw postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 118.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-17-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 134.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel8.x86_64.rpm pgdg 2.9.2 139.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel8.x86_64.rpm pgdg 2.9.1 155.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mysql_fdw_16-2.9.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 136.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel8.aarch64.rpm pgdg 2.9.2 137.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel8.aarch64.rpm pgdg 2.9.1 152.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mysql_fdw_16-2.9.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 138.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 138.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 139.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 134.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 135.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel9.x86_64.rpm pgdg 2.9.2 139.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel9.x86_64.rpm pgdg 2.9.1 155.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mysql_fdw_16-2.9.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 132.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 133.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-1PGDG.rhel9.aarch64.rpm pgdg 2.9.2 138.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.1-1PGDG.rhel9.aarch64.rpm pgdg 2.9.1 154.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mysql_fdw_16-2.9.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 139.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 139.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 141.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 135.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 136.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 135.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 136.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-3PGDG.rhel10.x86_64.rpm pgdg 2.9.2 136.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mysql_fdw_16-2.9.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 138.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 138.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 139.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 133.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 133.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 134.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.3-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 mysql_fdw_16 mysql_fdw_16-2.9.2-3PGDG.rhel10.aarch64.rpm pgdg 2.9.2 134.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mysql_fdw_16-2.9.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 128.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 123.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 124.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 120.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 128.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 151.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 149.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 145.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 148.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 147.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 142.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 127.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 127.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 123.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 121.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 122.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 122.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mysql-fdw postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 118.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-16-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.10.0 139.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel8.10.x86_64.rpm pgdg 2.9.3 135.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel8.x86_64.rpm pgdg 2.9.3 135.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.3-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel8.x86_64.rpm pgdg 2.9.2 139.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel8.x86_64.rpm pgdg 2.9.1 155.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel8.x86_64.rpm pgdg 2.9.0 155.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.9.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.8.0-2.rhel8.x86_64.rpm pgdg 2.8.0 138.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mysql_fdw_15-2.8.0-2.rhel8.x86_64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.10.0 136.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel8.10.aarch64.rpm pgdg 2.9.3 132.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel8.aarch64.rpm pgdg 2.9.3 133.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.3-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel8.aarch64.rpm pgdg 2.9.2 137.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel8.aarch64.rpm pgdg 2.9.1 134.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel8.aarch64.rpm pgdg 2.9.0 152.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mysql_fdw_15-2.9.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.10.0 139.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.10.0 139.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.10.0 141.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.9.x86_64.rpm pgdg 2.9.3 135.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 135.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.7.x86_64.rpm pgdg 2.9.3 136.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel9.8.x86_64.rpm pgdg 2.9.3 134.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel9.x86_64.rpm pgdg 2.9.3 135.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.3-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel9.x86_64.rpm pgdg 2.9.2 140.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel9.x86_64.rpm pgdg 2.9.1 156.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel9.x86_64.rpm pgdg 2.9.0 156.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.9.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.8.0-2.rhel9.x86_64.rpm pgdg 2.8.0 140.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mysql_fdw_15-2.8.0-2.rhel9.x86_64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.10.0 137.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.10.0 137.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.10.0 138.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.9.aarch64.rpm pgdg 2.9.3 133.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 133.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel9.7.aarch64.rpm pgdg 2.9.3 134.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel9.8.aarch64.rpm pgdg 2.9.3 132.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel9.aarch64.rpm pgdg 2.9.3 133.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.3-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-1PGDG.rhel9.aarch64.rpm pgdg 2.9.2 138.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.1-1PGDG.rhel9.aarch64.rpm pgdg 2.9.1 136.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.0-1.rhel9.aarch64.rpm pgdg 2.9.0 154.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mysql_fdw_15-2.9.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.10.0 140.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.10.0 141.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.10.0 142.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.10.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.3.x86_64.rpm pgdg 2.9.3 136.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 136.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.1.x86_64.rpm pgdg 2.9.3 137.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel10.2.x86_64.rpm pgdg 2.9.3 136.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel10.x86_64.rpm pgdg 2.9.3 137.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.3-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-3PGDG.rhel10.x86_64.rpm pgdg 2.9.2 137.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mysql_fdw_15-2.9.2-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.10.0 139.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.10.0 139.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.10.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.10.0 140.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.10.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.3.aarch64.rpm pgdg 2.9.3 134.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 134.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-9PGDG.rhel10.1.aarch64.rpm pgdg 2.9.3 135.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-5PGDG.rhel10.2.aarch64.rpm pgdg 2.9.3 134.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.3-3PGDG.rhel10.aarch64.rpm pgdg 2.9.3 135.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.3-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 mysql_fdw_15 mysql_fdw_15-2.9.2-3PGDG.rhel10.aarch64.rpm pgdg 2.9.2 135.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mysql_fdw_15-2.9.2-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb pgdg 2.10.0 128.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg12+1_amd64.deb pgdg 2.10 129.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb pgdg 2.9.3 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb pgdg 2.10.0 125.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg12+1_arm64.deb pgdg 2.10 125.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb pgdg 2.9.3 121.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb pgdg 2.10.0 129.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg13+1_amd64.deb pgdg 2.10 128.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb pgdg 2.9.3 125.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb pgdg 2.10.0 125.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg13+1_arm64.deb pgdg 2.10 125.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb pgdg 2.9.3 121.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb pgdg 2.10.0 152.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb pgdg 2.10 150.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb pgdg 2.9.3 146.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb pgdg 2.10.0 148.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb pgdg 2.10 147.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb pgdg 2.9.3 142.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb pgdg 2.10.0 129.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb pgdg 2.10 128.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb pgdg 2.9.3 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb pgdg 2.10.0 124.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb pgdg 2.10 124.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb pgdg 2.9.3 120.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb pgdg 2.10.0 126.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb pgdg 2.10 126.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb pgdg 2.9.3 122.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb pgdg 2.10.0 123.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb pgdg 2.10 123.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.10-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mysql-fdw postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb pgdg 2.9.3 119.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-mysql-fdw/postgresql-15-mysql-fdw_2.9.3-2.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## Install

You can install `mysql_fdw` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install mysql_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y mysql_fdw -v 19  # PG 19
pig ext install -y mysql_fdw -v 18  # PG 18
pig ext install -y mysql_fdw -v 17  # PG 17
pig ext install -y mysql_fdw -v 16  # PG 16
pig ext install -y mysql_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y mysql_fdw_19       # PG 19
dnf install -y mysql_fdw_18       # PG 18
dnf install -y mysql_fdw_17       # PG 17
dnf install -y mysql_fdw_16       # PG 16
dnf install -y mysql_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-mysql-fdw   # PG 19
apt install -y postgresql-18-mysql-fdw   # PG 18
apt install -y postgresql-17-mysql-fdw   # PG 17
apt install -y postgresql-16-mysql-fdw   # PG 16
apt install -y postgresql-15-mysql-fdw   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "mysql_fdw";
```

## Usage

Sources:

- [Official source](https://github.com/EnterpriseDB/mysql_fdw/blob/REL-2_10_0/README.md)
- [Official source](https://github.com/EnterpriseDB/mysql_fdw/blob/REL-2_10_0/mysql_fdw.control)
- [Official source](https://github.com/EnterpriseDB/mysql_fdw/blob/REL-2_10_0/mysql_fdw--1.2.sql)
- [Official source](https://github.com/EnterpriseDB/mysql_fdw/releases/tag/REL-2_10_0)

`mysql_fdw` 2.10.0 exposes MySQL tables through PostgreSQL 14–19. Its SQL/control version is 1.2. The server needs the compatible MySQL client library. Installation requires a superuser, without shared preload.

### Connect and Map Tables

Create a server and a restricted remote account mapping for an existing table:

```sql
CREATE EXTENSION mysql_fdw;
CREATE SERVER mysql_server FOREIGN DATA WRAPPER mysql_fdw
  OPTIONS (host '127.0.0.1', port '3306');
CREATE USER MAPPING FOR CURRENT_USER SERVER mysql_server
  OPTIONS (username 'mysql_user', password 'replace_with_remote_password');
CREATE FOREIGN TABLE warehouse (warehouse_id integer, warehouse_name text)
  SERVER mysql_server OPTIONS (dbname 'mydb', table_name 'warehouse');
SELECT * FROM warehouse;
```

`dbname` is required; `table_name` defaults to the foreign-table name. The FDW also supports `IMPORT FOREIGN SCHEMA`. Grant server and table access only to intended roles. Protect mapping credentials and use certificate-verified TLS for untrusted networks.

### Writes and Pushdown

The first foreign-table column is used as the row identifier for `UPDATE` and `DELETE`; it must identify one remote row. Version 2.10.0 rejects those operations when that column belongs to a composite key, because older versions could affect multiple rows sharing its value. Match local constraints to remote data. Remote writes have their own transaction/failure boundaries.

The FDW can push filters, joins, aggregates, ordering and limits. Check `EXPLAIN` before relying on an index or pushdown. `fetch_size`, `use_remote_estimate` and `reconnect` affect remote access. Ordering optimization trusts local NOT NULL declarations; a nullable remote column can therefore sort differently if the declarations disagree.

### Upgrade and Security Changes

2.10.0 fixes remote/local SQL injection, generated-column INSERT handling, repeated-parameter queries and binary/text buffer reads. `init_command`, `mysql_default_file` and SSL path/options are restricted to superusers. Existing foreign servers created by other users with restricted options need a superuser to alter or recreate them.

`NO_BACKSLASH_ESCAPES` is always added to the remote `sql_mode`. Imported defaults are now string literals; restore expression defaults such as `CURRENT_TIMESTAMP` on the foreign table after import. Install the new library and reconnect existing sessions; SQL version 1.2 does not change. Recheck writable-table keys, defaults, escaping and affected-row counts before returning the connection to applications.
