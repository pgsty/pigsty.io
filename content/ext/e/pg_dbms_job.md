---
title: "pg_dbms_job"
linkTitle: "pg_dbms_job"
description: "Extension to add Oracle DBMS_JOB full compatibility to PostgreSQL"
weight: 9260
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/HexaCluster/pg_dbms_job">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">HexaCluster/pg_dbms_job</div>
    <div class="ext-card__desc">https://github.com/HexaCluster/pg_dbms_job</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_dbms_job-2.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_dbms_job-2.1.tar.gz</div>
    <div class="ext-card__desc">pg_dbms_job-2.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_dbms_job`**](/ext/e/pg_dbms_job) | `2.1.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9260  | [**`pg_dbms_job`**](/ext/e/pg_dbms_job) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `dbms_job` |
{.ext-table .wide .expand}

| **Related** | [`pg_cron`](/ext/e/pg_cron) [`pg_task`](/ext/e/pg_task) [`pgagent`](/ext/e/pgagent) [`pg_dispatch`](/ext/e/pg_dispatch) [`pg_later`](/ext/e/pg_later) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`pg_dbms_lock`](/ext/e/pg_dbms_lock) [`pg_dbms_errlog`](/ext/e/pg_dbms_errlog) [`orafce`](/ext/e/orafce) [`pg_utl_smtp`](/ext/e/pg_utl_smtp) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Background worker; requires shared_preload_libraries=pg_dbms_job and restart. Worker connections also require valid database, user, and authentication settings.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `2.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_dbms_job` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_dbms_job_$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-dbms-job` | `libpq5` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 4 |
| el9.x86_64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| el9.aarch64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| el10.x86_64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| el10.aarch64 | AVAIL PGDG 2.1 4 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 | AVAIL PGDG 2.1 8 |
| d12.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| d12.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| d13.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| d13.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u22.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u22.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u24.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u24.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u26.x86_64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
| u26.aarch64 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 | AVAIL PIGSTY 2.1 1 |
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_dbms_job_19-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_dbms_job_19 pg_dbms_job_19-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_dbms_job_19-2.0-6PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 46.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 49.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 48.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-dbms-job postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-19-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel8.x86_64.rpm pgdg 1.5 26.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_dbms_job_18-1.5-5PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel8.aarch64.rpm pgdg 1.5 26.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_dbms_job_18-1.5-5PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 30.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel9.x86_64.rpm pgdg 1.5 26.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_dbms_job_18-1.5-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel9.aarch64.rpm pgdg 1.5 26.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_dbms_job_18-1.5-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_dbms_job_18-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pg_dbms_job_18 pg_dbms_job_18-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_dbms_job_18-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 46.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 49.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 48.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-dbms-job postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-18-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel8.x86_64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_dbms_job_17-1.5-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel8.aarch64.rpm pgdg 1.5 26.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_dbms_job_17-1.5-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 30.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel9.x86_64.rpm pgdg 1.5 26.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_dbms_job_17-1.5-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-3PGDG.rhel9.aarch64.rpm pgdg 1.5 26.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_dbms_job_17-1.5-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_dbms_job_17-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pg_dbms_job_17 pg_dbms_job_17-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_dbms_job_17-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 51.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 50.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-dbms-job postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-17-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel8.x86_64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_dbms_job_16-1.5-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel8.aarch64.rpm pgdg 1.5 26.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_dbms_job_16-1.5-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel9.x86_64.rpm pgdg 1.5 26.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_dbms_job_16-1.5-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-3PGDG.rhel9.aarch64.rpm pgdg 1.5 26.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_dbms_job_16-1.5-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_dbms_job_16-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pg_dbms_job_16 pg_dbms_job_16-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_dbms_job_16-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 51.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 50.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-dbms-job postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-16-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-2.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 31.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel8.x86_64.rpm pgdg 1.5 26.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_dbms_job_15-1.5-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-2.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel8.10.aarch64.rpm pgdg 2.0 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel8.aarch64.rpm pgdg 1.5 26.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_dbms_job_15-1.5-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel9.9.x86_64.rpm pgdg 2.1 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.9.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.7.x86_64.rpm pgdg 2.0 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel9.x86_64.rpm pgdg 1.5 25.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_dbms_job_15-1.5-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel9.9.aarch64.rpm pgdg 2.1 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.9.aarch64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel9.7.aarch64.rpm pgdg 2.0 31.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.0 30.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-1.rhel9.aarch64.rpm pgdg 1.5 25.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_dbms_job_15-1.5-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel10.3.x86_64.rpm pgdg 2.1 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.3.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.1.x86_64.rpm pgdg 2.0 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 31.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.0 31.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-2.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-5PGDG.rhel10.x86_64.rpm pgdg 1.5 26.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_dbms_job_15-1.5-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.1-1PGDG.rhel10.3.aarch64.rpm pgdg 2.1 31.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.3.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-6PGDG.rhel10.1.aarch64.rpm pgdg 2.0 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-2.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.0 30.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-2.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pg_dbms_job_15 pg_dbms_job_15-1.5-5PGDG.rhel10.aarch64.rpm pgdg 1.5 26.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_dbms_job_15-1.5-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb pigsty 2.1 45.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb pigsty 2.1 46.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb pigsty 2.1 45.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb pigsty 2.1 51.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb pigsty 2.1 50.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb pigsty 2.1 47.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb pigsty 2.1 48.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-dbms-job postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb pigsty 2.1 47.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-dbms-job/postgresql-15-pg-dbms-job_2.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the DEB packages for `pg_dbms_job` using `pig build`:

```bash
pig build pkg pg_dbms_job         # build DEB packages
```


## Install

You can install `pg_dbms_job` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_dbms_job
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_dbms_job -v 19  # PG 19
pig ext install -y pg_dbms_job -v 18  # PG 18
pig ext install -y pg_dbms_job -v 17  # PG 17
pig ext install -y pg_dbms_job -v 16  # PG 16
pig ext install -y pg_dbms_job -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_dbms_job_19       # PG 19
dnf install -y pg_dbms_job_18       # PG 18
dnf install -y pg_dbms_job_17       # PG 17
dnf install -y pg_dbms_job_16       # PG 16
dnf install -y pg_dbms_job_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-dbms-job   # PG 19
apt install -y postgresql-18-pg-dbms-job   # PG 18
apt install -y postgresql-17-pg-dbms-job   # PG 17
apt install -y postgresql-16-pg-dbms-job   # PG 16
apt install -y postgresql-15-pg-dbms-job   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_dbms_job'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_dbms_job";
```

## Usage

Sources:

- [README.md](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/README.md)
- [pg_dbms_job.control](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/pg_dbms_job.control)
- [sql/pg_dbms_job--2.1.0.sql](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/sql/pg_dbms_job--2.1.0.sql)
- [updates/pg_dbms_job--2.0.0--2.1.0.sql](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/updates/pg_dbms_job--2.0.0--2.1.0.sql)
- [ChangeLog](https://github.com/HexaCluster/pg_dbms_job/blob/v2.1/ChangeLog)

`pg_dbms_job` 2.1.0 schedules SQL and PL/pgSQL jobs through an Oracle-style DBMS_JOB interface. It requires PostgreSQL 10 or later according to upstream documentation. Since 2.0, scheduling uses a PostgreSQL background worker; the old external scheduler command no longer describes this version.

### Enable the Scheduler

Install matching files, preserve other required preload entries, and configure the jobs database and scheduler role:

```ini
shared_preload_libraries = 'pg_dbms_job'
pg_dbms_job.database = 'jobs'
pg_dbms_job.username = 'jobs_owner'
pg_dbms_job.job_queue_interval = 5
pg_dbms_job.job_queue_processes = 10
pg_dbms_job.naptime = 100
```

Restart PostgreSQL after changing preload settings. In the configured database, a superuser installs the fixed, nonrelocatable schema:

```sql
CREATE EXTENSION pg_dbms_job;
```

The scheduler role must own the extension tables or be a superuser to bypass their row-level security, and must be able to assume job owners with SET ROLE. Configure authentication for its libpq LISTEN/NOTIFY connection; use protected password credentials rather than broadly enabling trust. Grant application roles only the necessary schema, table and routine privileges; the SQL script revokes PUBLIC access to the job interfaces.

### Submit and Inspect Jobs

The submit entry point is a function returning a bigint job ID. Its job text is wrapped in a PL/pgSQL block and must include a terminating semicolon. This example assumes an existing public.accounts table:

```sql
BEGIN;
SELECT dbms_job.submit(
  'ANALYZE public.accounts;',
  current_timestamp + interval '1 minute',
  'current_timestamp + ''1 day''::interval'
) AS job_id;
COMMIT;
SELECT * FROM dbms_job.all_jobs;
SELECT * FROM dbms_job.all_scheduler_job_run_details;
```

Omitting the date and interval requests immediate asynchronous execution after commit. A future date with a null interval schedules a one-shot job. A repeating interval is SQL text that must evaluate to a future timestamp. Jobs run with the submitting role and saved search path; job visibility is limited by row-level security. Submission is not proof of successful execution: inspect history and failures.

### Manage a Job

Use a real returned job ID for the following calls:

```sql
CALL dbms_job.broken(12345, true);
CALL dbms_job.next_date(12345, current_timestamp + interval '1 hour');
CALL dbms_job.what(12345, 'ANALYZE public.accounts;');
CALL dbms_job.broken(12345, false);
CALL dbms_job.run(12345);
CALL dbms_job.remove(12345);
```

The interval and change procedures adjust recurrence or multiple job attributes. Notification polling uses naptime in milliseconds; fallback queue polling uses job_queue_interval in seconds. Size job_queue_processes together with PostgreSQL background-worker capacity and the workload.

### Upgrade to 2.1.0

Version 2.1.0 fixes scheduler recovery after termination while the server remains running. The postmaster can restart the scheduler after its worker restart interval; server shutdown still stops it normally. Install matching library and SQL files, reload the preloaded library through a planned server restart, and use the supplied upgrade chain:

```sql
ALTER EXTENSION pg_dbms_job UPDATE TO '2.1.0';
```

Check scheduler activity and representative jobs after the upgrade, especially if the jobs database was dropped or the scheduler was terminated.
