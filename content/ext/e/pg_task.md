---
title: "pg_task"
linkTitle: "pg_task"
description: "execute any sql command at any specific time at background"
weight: 1080
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/RekGRpth/pg_task">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">RekGRpth/pg_task</div>
    <div class="ext-card__desc">https://github.com/RekGRpth/pg_task</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_task-3.0.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_task-3.0.0.tar.gz</div>
    <div class="ext-card__desc">pg_task-3.0.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_task`**](/ext/e/pg_task) | `3.0.0` | <a class="ext-badge ext-badge--cate time" href="/ext/cate/time">TIME</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1080  | [**`pg_task`**](/ext/e/pg_task) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_cron`](/ext/e/pg_cron) [`pg_durable`](/ext/e/pg_durable) [`pg_background`](/ext/e/pg_background) [`pgagent`](/ext/e/pgagent) [`pg_dispatch`](/ext/e/pg_dispatch) [`pg_dbms_job`](/ext/e/pg_dbms_job) [`pg_later`](/ext/e/pg_later) [`pgmq`](/ext/e/pgmq) [`ulak`](/ext/e/ulak) [`pg_retry`](/ext/e/pg_retry) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload worker without a control file.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.0.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_task` | - |
| [**RPM**](/ext/rpm#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.0.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_task_$v` | - |
| [**DEB**](/ext/deb#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.0.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-task` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.0.0 2 | AVAIL PIGSTY 3.0.0 2 | AVAIL PIGSTY 3.0.0 3 | AVAIL PIGSTY 3.0.0 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.0.0 2 | AVAIL PIGSTY 3.0.0 2 | AVAIL PIGSTY 3.0.0 3 | AVAIL PIGSTY 3.0.0 3 |
| el9.x86_64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 8 | AVAIL PGDG 3.0.0 8 |
| el9.aarch64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 8 | AVAIL PGDG 3.0.0 8 |
| el10.x86_64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 |
| el10.aarch64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 | AVAIL PGDG 3.0.0 7 |
| d12.x86_64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| d12.aarch64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| d13.x86_64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| d13.aarch64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| u22.x86_64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| u22.aarch64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| u24.x86_64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| u24.aarch64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| u26.x86_64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
| u26.aarch64 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 | AVAIL PIGSTY 3.0.0 1 |
@ el9.x86_64 19 pg_task_19 pg_task_19-3.0.0-1PGSTY.el9.x86_64.rpm pigsty 3.0.0 192.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_task_19-3.0.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_task_19 pg_task_19-3.0.0-1PGSTY.el9.aarch64.rpm pigsty 3.0.0 189.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_task_19-3.0.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_task_19 pg_task_19-3.0.0-1PGSTY.el10.x86_64.rpm pigsty 3.0.0 193.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_task_19-3.0.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_task_19 pg_task_19-3.0.0-1PGSTY.el10.aarch64.rpm pigsty 3.0.0 190.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_task_19-3.0.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb pigsty 3.0.0 158.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb pigsty 3.0.0 153.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~trixie_amd64.deb pigsty 3.0.0 159.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~trixie_arm64.deb pigsty 3.0.0 153.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~jammy_amd64.deb pigsty 3.0.0 172.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~jammy_arm64.deb pigsty 3.0.0 169.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~noble_amd64.deb pigsty 3.0.0 167.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~noble_arm64.deb pigsty 3.0.0 164.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~resolute_amd64.deb pigsty 3.0.0 166.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-task postgresql-19-pg-task_3.0.0-1PGSTY~resolute_arm64.deb pigsty 3.0.0 163.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-19-pg-task_3.0.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_task_18 pg_task_18-3.0.0-1PGSTY.el8.x86_64.rpm pigsty 3.0.0 189.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_task_18-3.0.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pg_task_18 pg_task_18-2.1.7-3PGDG.rhel8.x86_64.rpm pgdg 2.1.7 72.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_task_18-2.1.7-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_task_18 pg_task_18-3.0.0-1PGSTY.el8.aarch64.rpm pigsty 3.0.0 184.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_task_18-3.0.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pg_task_18 pg_task_18-2.1.7-3PGDG.rhel8.aarch64.rpm pgdg 2.1.7 63.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_task_18-2.1.7-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 73.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_task_18-3.0.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 74.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_task_18-3.0.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 73.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_task_18-3.0.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_task_18 pg_task_18-3.0.0-1PGSTY.el9.x86_64.rpm pigsty 3.0.0 192.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_task_18-3.0.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 73.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_task_18-3.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 73.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_task_18-3.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_task_18 pg_task_18-2.1.7-3PGDG.rhel9.x86_64.rpm pgdg 2.1.7 63.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_task_18-2.1.7-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_task_18-3.0.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_task_18-3.0.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_task_18-3.0.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_task_18 pg_task_18-3.0.0-1PGSTY.el9.aarch64.rpm pigsty 3.0.0 189.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_task_18-3.0.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 71.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_task_18-3.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 71.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_task_18-3.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_task_18 pg_task_18-2.1.7-3PGDG.rhel9.aarch64.rpm pgdg 2.1.7 54.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_task_18-2.1.7-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 74.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_task_18-3.0.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 74.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_task_18-3.0.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 74.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_task_18-3.0.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_task_18 pg_task_18-3.0.0-1PGSTY.el10.x86_64.rpm pigsty 3.0.0 192.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_task_18-3.0.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 73.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_task_18-3.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 73.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_task_18-3.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_task_18 pg_task_18-2.1.7-3PGDG.rhel10.x86_64.rpm pgdg 2.1.7 59.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_task_18-2.1.7-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_task_18-3.0.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_task_18-3.0.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_task_18 pg_task_18-3.0.0-3PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 72.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_task_18-3.0.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_task_18 pg_task_18-3.0.0-1PGSTY.el10.aarch64.rpm pigsty 3.0.0 190.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_task_18-3.0.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 71.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_task_18-3.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_task_18 pg_task_18-3.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 71.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_task_18-3.0.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_task_18 pg_task_18-2.1.7-3PGDG.rhel10.aarch64.rpm pgdg 2.1.7 56.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_task_18-2.1.7-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb pigsty 3.0.0 158.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb pigsty 3.0.0 153.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~trixie_amd64.deb pigsty 3.0.0 158.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~trixie_arm64.deb pigsty 3.0.0 153.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~jammy_amd64.deb pigsty 3.0.0 172.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~jammy_arm64.deb pigsty 3.0.0 169.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~noble_amd64.deb pigsty 3.0.0 166.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~noble_arm64.deb pigsty 3.0.0 164.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~resolute_amd64.deb pigsty 3.0.0 166.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-task postgresql-18-pg-task_3.0.0-1PGSTY~resolute_arm64.deb pigsty 3.0.0 163.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-18-pg-task_3.0.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_task_17 pg_task_17-3.0.0-1PGSTY.el8.x86_64.rpm pigsty 3.0.0 189.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_task_17-3.0.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pg_task_17 pg_task_17-2.1.7-1PGDG.rhel8.x86_64.rpm pgdg 2.1.7 72.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_task_17-2.1.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_task_17 pg_task_17-3.0.0-1PGSTY.el8.aarch64.rpm pigsty 3.0.0 184.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_task_17-3.0.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pg_task_17 pg_task_17-2.1.7-1PGDG.rhel8.aarch64.rpm pgdg 2.1.7 63.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_task_17-2.1.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 73.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_task_17-3.0.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 73.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_task_17-3.0.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_task_17-3.0.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_task_17 pg_task_17-3.0.0-1PGSTY.el9.x86_64.rpm pigsty 3.0.0 191.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_task_17-3.0.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 73.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_task_17-3.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 73.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_task_17-3.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_task_17 pg_task_17-2.1.7-1PGDG.rhel9.x86_64.rpm pgdg 2.1.7 63.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_task_17-2.1.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_task_17-3.0.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_task_17-3.0.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_task_17-3.0.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_task_17 pg_task_17-3.0.0-1PGSTY.el9.aarch64.rpm pigsty 3.0.0 189.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_task_17-3.0.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 71.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_task_17-3.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 71.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_task_17-3.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_task_17 pg_task_17-2.1.7-1PGDG.rhel9.aarch64.rpm pgdg 2.1.7 54.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_task_17-2.1.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 74.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_task_17-3.0.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 74.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_task_17-3.0.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 74.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_task_17-3.0.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_task_17 pg_task_17-3.0.0-1PGSTY.el10.x86_64.rpm pigsty 3.0.0 192.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_task_17-3.0.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_task_17-3.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_task_17-3.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_task_17 pg_task_17-2.1.7-3PGDG.rhel10.x86_64.rpm pgdg 2.1.7 59.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_task_17-2.1.7-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 72.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_task_17-3.0.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_task_17-3.0.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_task_17 pg_task_17-3.0.0-3PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 72.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_task_17-3.0.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_task_17 pg_task_17-3.0.0-1PGSTY.el10.aarch64.rpm pigsty 3.0.0 189.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_task_17-3.0.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 71.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_task_17-3.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_task_17 pg_task_17-3.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 71.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_task_17-3.0.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_task_17 pg_task_17-2.1.7-3PGDG.rhel10.aarch64.rpm pgdg 2.1.7 56.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_task_17-2.1.7-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb pigsty 3.0.0 157.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb pigsty 3.0.0 153.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~trixie_amd64.deb pigsty 3.0.0 158.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~trixie_arm64.deb pigsty 3.0.0 153.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~jammy_amd64.deb pigsty 3.0.0 201.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~jammy_arm64.deb pigsty 3.0.0 198.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~noble_amd64.deb pigsty 3.0.0 166.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~noble_arm64.deb pigsty 3.0.0 163.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~resolute_amd64.deb pigsty 3.0.0 166.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-task postgresql-17-pg-task_3.0.0-1PGSTY~resolute_arm64.deb pigsty 3.0.0 162.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-17-pg-task_3.0.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_task_16 pg_task_16-3.0.0-1PGSTY.el8.x86_64.rpm pigsty 3.0.0 189.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_task_16-3.0.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pg_task_16 pg_task_16-2.1.7-1PGDG.rhel8.x86_64.rpm pgdg 2.1.7 72.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_task_16-2.1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_task_16 pg_task_16-2.1.5-1PGDG.rhel8.x86_64.rpm pgdg 2.1.5 72.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_task_16-2.1.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_task_16 pg_task_16-3.0.0-1PGSTY.el8.aarch64.rpm pigsty 3.0.0 184.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_task_16-3.0.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pg_task_16 pg_task_16-2.1.7-1PGDG.rhel8.aarch64.rpm pgdg 2.1.7 63.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_task_16-2.1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_task_16 pg_task_16-2.1.5-1PGDG.rhel8.aarch64.rpm pgdg 2.1.5 63.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_task_16-2.1.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 73.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_task_16-3.0.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_task_16-3.0.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 73.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_task_16-3.0.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-3.0.0-1PGSTY.el9.x86_64.rpm pigsty 3.0.0 191.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_task_16-3.0.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 73.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_task_16-3.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 73.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_task_16-3.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-2.1.7-1PGDG.rhel9.x86_64.rpm pgdg 2.1.7 62.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_task_16-2.1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_task_16 pg_task_16-2.1.5-1PGDG.rhel9.x86_64.rpm pgdg 2.1.5 62.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_task_16-2.1.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 72.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_task_16-3.0.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 72.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_task_16-3.0.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 72.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_task_16-3.0.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-3.0.0-1PGSTY.el9.aarch64.rpm pigsty 3.0.0 189.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_task_16-3.0.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 71.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_task_16-3.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 71.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_task_16-3.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-2.1.7-1PGDG.rhel9.aarch64.rpm pgdg 2.1.7 53.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_task_16-2.1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_task_16 pg_task_16-2.1.5-1PGDG.rhel9.aarch64.rpm pgdg 2.1.5 53.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_task_16-2.1.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 74.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_task_16-3.0.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 74.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_task_16-3.0.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 74.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_task_16-3.0.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_task_16 pg_task_16-3.0.0-1PGSTY.el10.x86_64.rpm pigsty 3.0.0 192.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_task_16-3.0.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_task_16-3.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_task_16-3.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_task_16 pg_task_16-2.1.7-3PGDG.rhel10.x86_64.rpm pgdg 2.1.7 58.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_task_16-2.1.7-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 72.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_task_16-3.0.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 72.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_task_16-3.0.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_task_16 pg_task_16-3.0.0-3PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 72.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_task_16-3.0.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_task_16 pg_task_16-3.0.0-1PGSTY.el10.aarch64.rpm pigsty 3.0.0 189.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_task_16-3.0.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 71.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_task_16-3.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_task_16 pg_task_16-3.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 71.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_task_16-3.0.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_task_16 pg_task_16-2.1.7-3PGDG.rhel10.aarch64.rpm pgdg 2.1.7 55.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_task_16-2.1.7-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb pigsty 3.0.0 157.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb pigsty 3.0.0 153.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~trixie_amd64.deb pigsty 3.0.0 158.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~trixie_arm64.deb pigsty 3.0.0 153.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~jammy_amd64.deb pigsty 3.0.0 199.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~jammy_arm64.deb pigsty 3.0.0 196.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~noble_amd64.deb pigsty 3.0.0 166.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~noble_arm64.deb pigsty 3.0.0 163.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~resolute_amd64.deb pigsty 3.0.0 165.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-task postgresql-16-pg-task_3.0.0-1PGSTY~resolute_arm64.deb pigsty 3.0.0 162.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-16-pg-task_3.0.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_task_15 pg_task_15-3.0.0-1PGSTY.el8.x86_64.rpm pigsty 3.0.0 190.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_task_15-3.0.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pg_task_15 pg_task_15-2.1.7-1PGDG.rhel8.x86_64.rpm pgdg 2.1.7 73.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_task_15-2.1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_task_15 pg_task_15-2.1.5-1PGDG.rhel8.x86_64.rpm pgdg 2.1.5 73.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_task_15-2.1.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_task_15 pg_task_15-3.0.0-1PGSTY.el8.aarch64.rpm pigsty 3.0.0 185.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_task_15-3.0.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pg_task_15 pg_task_15-2.1.7-1PGDG.rhel8.aarch64.rpm pgdg 2.1.7 64.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_task_15-2.1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_task_15 pg_task_15-2.1.5-1PGDG.rhel8.aarch64.rpm pgdg 2.1.5 63.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_task_15-2.1.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 75.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_task_15-3.0.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 75.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_task_15-3.0.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 75.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_task_15-3.0.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-3.0.0-1PGSTY.el9.x86_64.rpm pigsty 3.0.0 193.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_task_15-3.0.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 74.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_task_15-3.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 74.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_task_15-3.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-2.1.7-1PGDG.rhel9.x86_64.rpm pgdg 2.1.7 75.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_task_15-2.1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_task_15 pg_task_15-2.1.5-1PGDG.rhel9.x86_64.rpm pgdg 2.1.5 75.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_task_15-2.1.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 73.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_task_15-3.0.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_task_15-3.0.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 73.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_task_15-3.0.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-3.0.0-1PGSTY.el9.aarch64.rpm pigsty 3.0.0 190.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_task_15-3.0.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 73.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_task_15-3.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 72.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_task_15-3.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-2.1.7-1PGDG.rhel9.aarch64.rpm pgdg 2.1.7 68.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_task_15-2.1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_task_15 pg_task_15-2.1.5-1PGDG.rhel9.aarch64.rpm pgdg 2.1.5 68.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_task_15-2.1.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 75.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_task_15-3.0.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 75.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_task_15-3.0.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 75.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_task_15-3.0.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_task_15 pg_task_15-3.0.0-1PGSTY.el10.x86_64.rpm pigsty 3.0.0 194.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_task_15-3.0.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 75.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_task_15-3.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 75.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_task_15-3.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_task_15 pg_task_15-2.1.7-3PGDG.rhel10.x86_64.rpm pgdg 2.1.7 72.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_task_15-2.1.7-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 73.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_task_15-3.0.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 73.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_task_15-3.0.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_task_15 pg_task_15-3.0.0-3PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 73.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_task_15-3.0.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_task_15 pg_task_15-3.0.0-1PGSTY.el10.aarch64.rpm pigsty 3.0.0 191.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_task_15-3.0.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 73.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_task_15-3.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_task_15 pg_task_15-3.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 73.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_task_15-3.0.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_task_15 pg_task_15-2.1.7-3PGDG.rhel10.aarch64.rpm pgdg 2.1.7 69.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_task_15-2.1.7-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb pigsty 3.0.0 159.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb pigsty 3.0.0 153.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~trixie_amd64.deb pigsty 3.0.0 160.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~trixie_arm64.deb pigsty 3.0.0 154.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~jammy_amd64.deb pigsty 3.0.0 199.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~jammy_arm64.deb pigsty 3.0.0 196.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~noble_amd64.deb pigsty 3.0.0 167.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~noble_arm64.deb pigsty 3.0.0 164.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~resolute_amd64.deb pigsty 3.0.0 166.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-task postgresql-15-pg-task_3.0.0-1PGSTY~resolute_arm64.deb pigsty 3.0.0 163.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-task/postgresql-15-pg-task_3.0.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_task` using `pig build`:

```bash
pig build pkg pg_task         # build RPM / DEB packages
```


## Install

You can install `pg_task` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_task
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_task -v 19  # PG 19
pig ext install -y pg_task -v 18  # PG 18
pig ext install -y pg_task -v 17  # PG 17
pig ext install -y pg_task -v 16  # PG 16
pig ext install -y pg_task -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_task_19       # PG 19
dnf install -y pg_task_18       # PG 18
dnf install -y pg_task_17       # PG 17
dnf install -y pg_task_16       # PG 16
dnf install -y pg_task_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-task   # PG 19
apt install -y postgresql-18-pg-task   # PG 18
apt install -y postgresql-17-pg-task   # PG 17
apt install -y postgresql-16-pg-task   # PG 16
apt install -y postgresql-15-pg-task   # PG 15
```


Follow the usage guide to load or enable this extension and check whether a restart is required.


## Usage

Sources:

- [3.0.0 usage guide](https://api.pgxn.org/src/pg_task/pg_task-3.0.0/README.md)
- [3.0.0 release metadata](https://api.pgxn.org/dist/pg_task/3.0.0/META.json)

`pg_task` is a background-worker scheduler for running SQL asynchronously at a planned time. Upstream documents PostgreSQL, Greenplum, and Greengage support.

Add `pg_task` to the existing `shared_preload_libraries` setting and restart PostgreSQL. On its first connection the worker creates the schema and task table it needs.

```conf
shared_preload_libraries = 'pg_task'
```

### Schedule Tasks

Schedule work by inserting rows into the configured task table, which defaults to `public.task` in database `postgres` unless changed with GUCs.

```sql
-- Run SQL immediately
INSERT INTO task (input) VALUES ('SELECT now()');

-- Run SQL after 5 minutes
INSERT INTO task (plan, input) VALUES (now() + '5 min'::interval, 'SELECT now()');

-- Run SQL at a specific time
INSERT INTO task (plan, input) VALUES ('2029-07-01 12:51:00', 'SELECT now()');

-- Repeat SQL every 5 minutes
INSERT INTO task (repeat, input) VALUES ('5 min', 'SELECT now()');

-- Exceptions are caught and written to the error column
INSERT INTO task (input) VALUES ('SELECT 1/0');

-- Limit concurrent tasks in a group.
-- max = 0 runs one task at a time in this group.
INSERT INTO task ("group", max, input) VALUES ('billing', 0, 'SELECT refresh_billing_cache()');

-- Run SQL on a remote database
INSERT INTO task (input, remote) VALUES ('SELECT now()', 'user=user host=host');
```

### Task Table

The task table is meant to be user-visible. Upstream notes that users may add columns or partition it.

Key columns:

| Name | Type | Default | Description |
|------|------|---------|-------------|
| id | bigserial | autoincrement | Primary key |
| parent | bigint | pg_task.id | Parent task id |
| plan | timestamptz | statement_timestamp() | Planned start time |
| start | timestamptz | | Actual start time |
| stop | timestamptz | | Actual stop time |
| active | interval | 1 hour | Period after plan time when task is active |
| live | interval | 0 sec | Max lifetime of background worker |
| repeat | interval | 0 sec | Auto repeat interval |
| timeout | interval | 0 sec | Allowed time for task run |
| count | int | 0 | Max task count before worker exit |
| max | int | 0 | Additional concurrent tasks in the group. Zero runs tasks serially. A negative value sets a delay in milliseconds |
| pid | int | | Process id executing task |
| state | enum | PLAN | PLAN, GONE, TAKE, WORK, DONE, FAIL, STOP |
| delete | bool | true | Auto delete when output and error are null |
| drift | bool | false | Compute next repeat by stop time |
| header | bool | true | Show column headers in output |
| group | text | 'group' | Task grouping name |
| input | text | | SQL command(s) to execute |
| output | text | | Received result(s) |
| error | text | | Caught error |
| remote | text | | Remote database connection string |
{.wide .expand}

### Configuration

Key settings:

| Name | Type | Default | Description |
|------|------|---------|-------------|
| pg_task.delete | bool | true | Auto delete completed tasks |
| pg_task.drift | bool | false | Compute repeat by stop time |
| pg_task.header | bool | true | Show column headers in task output |
| pg_task.string | bool | true | Quote only strings in output |
| pg_task.count | int | 0 | Default maximum number of tasks per worker before exit |
| pg_task.fetch | int | 100 | Number of task rows fetched at once |
| pg_task.limit | int | 1000 | Limit task rows at once |
| pg_task.max | int | 0 | Default number of additional concurrent tasks in a group |
| pg_task.run | int | 2147483647 | Maximum concurrently executing tasks in work |
| pg_task.sleep | int | 1000 | Check tasks every N milliseconds |
| pg_task.active | interval | 1 hour | Period after plan time when a task remains active for execution |
| pg_task.live | interval | 0 sec | Maximum lifetime of a worker process |
| pg_task.repeat | interval | 0 sec | Default repeat interval |
| pg_task.timeout | interval | 0 sec | Default task timeout |
| pg_task.data | text | postgres | Database name for tasks table |
| pg_task.user | text | postgres | User name for tasks table |
| pg_task.schema | text | public | Schema name for tasks table |
| pg_task.table | text | task | Table name for tasks table |
| pg_task.json | json | `[{"data":"postgres"}]` | Multi-database configuration |
| pg_task.id | bigint | 0 | Current task id, read-only session setting |
{.wide .expand}

### Multi-Database Configuration

To run tasks on multiple databases, configure via JSON:

```conf
pg_task.json = '[{"data":"database1"},{"data":"database2","user":"username2"},{"data":"database3","schema":"schema3"}]'
```

If the specified database, user, schema or table does not exist, `pg_task` will create them.

Local tasks run with the privileges of the role that inserted the row. Grant write access to the task table accordingly and restrict access to stored remote connection parameters.
