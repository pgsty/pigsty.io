---
title: "hdfs_fdw"
linkTitle: "hdfs_fdw"
description: "foreign-data wrapper for remote hdfs servers"
weight: 8740
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/hdfs_fdw">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">EnterpriseDB/hdfs_fdw</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/hdfs_fdw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/hdfs_fdw-2.4.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">hdfs_fdw-2.4.0.tar.gz</div>
    <div class="ext-card__desc">hdfs_fdw-2.4.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`hdfs_fdw`**](/ext/e/hdfs_fdw) | `2.0.5` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8740  | [**`hdfs_fdw`**](/ext/e/hdfs_fdw) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`aws_s3`](/ext/e/aws_s3) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`kafka_fdw`](/ext/e/kafka_fdw) [`pg_clickhouse`](/ext/e/pg_clickhouse) [`pg_parquet`](/ext/e/pg_parquet) [`file_fdw`](/ext/e/file_fdw) [`pg_lake`](/ext/e/pg_lake) [`pg_bulkload`](/ext/e/pg_bulkload) [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_ducklake`](/ext/e/pg_ducklake) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires a compatible JDBC driver and a reachable HiveServer2 or Spark SQL service.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `2.0.5` | {{< pgvers "19,18,17,16,15" >}} | `hdfs_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.0` | {{< pgvers "19,18,17,16,15" >}} | `hdfs_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.4.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-hdfs-fdw` | `default-jre-headless` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.4.0 3 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.4.0 3 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 6 |
| el9.x86_64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 12 |
| el9.aarch64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 12 |
| el10.x86_64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 |
| el10.aarch64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 |
| d12.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el9.x86_64.rpm pigsty 2.3.3 114.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/hdfs_fdw_19-2.3.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 117.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el9.aarch64.rpm pigsty 2.3.3 112.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/hdfs_fdw_19-2.3.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 118.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 120.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el10.x86_64.rpm pigsty 2.3.3 115.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/hdfs_fdw_19-2.3.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el10.aarch64.rpm pigsty 2.3.3 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/hdfs_fdw_19-2.3.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 100.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 111.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 110.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 116.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/hdfs_fdw_18-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 116.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 114.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 113.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/hdfs_fdw_18-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 117.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 115.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 113.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 114.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 118.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 120.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 116.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 116.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 100.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 111.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 110.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 116.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel8.x86_64.rpm pgdg 2.3.2 117.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.3.2-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 115.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 113.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 113.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel8.aarch64.rpm pgdg 2.3.2 115.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.3.2-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel9.x86_64.rpm pgdg 2.3.2 118.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.2-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 116.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 114.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 112.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 113.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel9.aarch64.rpm pgdg 2.3.2 116.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.2-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 118.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 119.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 116.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-5PGDG.rhel10.x86_64.rpm pgdg 2.3.2 116.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.2-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 115.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-5PGDG.rhel10.aarch64.rpm pgdg 2.3.2 114.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.2-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 99.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 125.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 123.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 116.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 129.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 115.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 113.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 113.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 126.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 130.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 116.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 116.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 115.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 113.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 114.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 128.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 119.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 119.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 119.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 116.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.2-5PGDG.rhel10.x86_64.rpm pgdg 2.3.2 115.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.2-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 115.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.2-5PGDG.rhel10.aarch64.rpm pgdg 2.3.2 114.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.2-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 103.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 99.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 124.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 122.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 115.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel8.x86_64.rpm pgdg 2.3.2 117.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 129.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel8.x86_64.rpm pgdg 2.3.0 127.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.2.0-1.rhel8.x86_64.rpm pgdg 2.2.0 117.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.2.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 115.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 113.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 112.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel8.aarch64.rpm pgdg 2.3.2 114.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 113.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel8.aarch64.rpm pgdg 2.3.0 124.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 119.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel9.x86_64.rpm pgdg 2.3.2 119.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 130.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel9.x86_64.rpm pgdg 2.3.0 130.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.2.0-1.rhel9.x86_64.rpm pgdg 2.2.0 119.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.2.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 116.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 115.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 113.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 114.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel9.aarch64.rpm pgdg 2.3.2 116.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 115.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel9.aarch64.rpm pgdg 2.3.0 127.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.2.0-1.rhel9.aarch64.rpm pgdg 2.2.0 117.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.2.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 119.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 119.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 117.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-5PGDG.rhel10.x86_64.rpm pgdg 2.3.2 115.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.2-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 117.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 115.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-5PGDG.rhel10.aarch64.rpm pgdg 2.3.2 114.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.2-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 99.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 124.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 122.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `hdfs_fdw` using `pig build`:

```bash
pig build pkg hdfs_fdw         # build RPM / DEB packages
```


## Install

You can install `hdfs_fdw` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install hdfs_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y hdfs_fdw -v 19  # PG 19
pig ext install -y hdfs_fdw -v 18  # PG 18
pig ext install -y hdfs_fdw -v 17  # PG 17
pig ext install -y hdfs_fdw -v 16  # PG 16
pig ext install -y hdfs_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y hdfs_fdw_19       # PG 19
dnf install -y hdfs_fdw_18       # PG 18
dnf install -y hdfs_fdw_17       # PG 17
dnf install -y hdfs_fdw_16       # PG 16
dnf install -y hdfs_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-hdfs-fdw   # PG 19
apt install -y postgresql-18-hdfs-fdw   # PG 18
apt install -y postgresql-17-hdfs-fdw   # PG 17
apt install -y postgresql-16-hdfs-fdw   # PG 16
apt install -y postgresql-15-hdfs-fdw   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "hdfs_fdw";
```

## Usage

Sources:

- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/blob/v2.4.0/README.md)
- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/blob/v2.4.0/hdfs_fdw.control)
- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/blob/v2.4.0/hdfs_fdw--2.0.5.sql)
- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/releases/tag/v2.4.0)

`hdfs_fdw` connects PostgreSQL to HiveServer2 or a Spark SQL service. Distribution 2.4.0 supports PostgreSQL 14–19 and retains SQL/control version 2.0.5. It needs the compatible JVM/JDBC client and a reachable remote service; installing the extension alone does not provide HDFS or Hive.

### Connect and Query

Install as a superuser. Shared preload is not required. With a remote table already present, replace the example endpoint and mapping credentials:

```sql
CREATE EXTENSION hdfs_fdw;
CREATE SERVER hive_server FOREIGN DATA WRAPPER hdfs_fdw
  OPTIONS (host '127.0.0.1', port '10000', client_type 'hiveserver2');
CREATE USER MAPPING FOR CURRENT_USER SERVER hive_server
  OPTIONS (username 'hive_user', password 'replace_with_remote_password');
CREATE FOREIGN TABLE hive_events (event_id bigint, event_type text)
  SERVER hive_server OPTIONS (dbname 'default', table_name 'events');
SELECT event_type, count(*) FROM hive_events GROUP BY event_type;
```

The mapping must provide the username required by the JDBC authentication path. Select `auth_type` deliberately for the remote service; do not depend on dummy credentials. Grant server usage and foreign-table access only to intended roles. Remote credentials remain in user mappings and need restricted access.

### Options and Plans

`client_type` selects `hiveserver2` or `spark`. Server settings include `connect_timeout`, `fetch_size`, `use_remote_estimate` and `log_remote_sql`. Table options `dbname` and `table_name` select the remote object. Version 2.4.0 accepts only alphanumeric characters and underscores in those two names; rename incompatible objects before upgrading.

Join, aggregate, ordering and limit pushdown reduce remote work. Use `EXPLAIN` and the `hdfs_fdw.enable_join_pushdown`, `hdfs_fdw.enable_aggregate_pushdown`, `hdfs_fdw.enable_order_by_pushdown` and `hdfs_fdw.enable_limit_pushdown` settings to examine plans. Remote SQL semantics, network latency and authentication still apply.

### Upgrade Boundaries

This release fixes HiveQL string-literal injection and JVM-load error handling. Install the updated library/JDBC components and reconnect processes using the old library. An existing SQL version 2.0.5 remains unchanged. `log_remote_sql` includes literal values in server logs; restrict log access. Credential masking improves this release, but it does not make SQL logging suitable for secrets.
