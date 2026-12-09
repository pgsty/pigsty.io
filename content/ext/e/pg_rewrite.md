---
title: "pg_rewrite"
linkTitle: "pg_rewrite"
description: "Tool allows read write to the table during the rewriting"
weight: 5020
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/cybertec-postgresql/pg_rewrite">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">cybertec-postgresql/pg_rewrite</div>
    <div class="ext-card__desc">https://github.com/cybertec-postgresql/pg_rewrite</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_rewrite-REL2_2.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_rewrite-REL2_2.tar.gz</div>
    <div class="ext-card__desc">pg_rewrite-REL2_2.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_rewrite`**](/ext/e/pg_rewrite) | `2.2` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5020  | [**`pg_rewrite`**](/ext/e/pg_rewrite) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_repack`](/ext/e/pg_repack) [`pgstattuple`](/ext/e/pgstattuple) [`pg_squeeze`](/ext/e/pg_squeeze) [`pg_dirtyread`](/ext/e/pg_dirtyread) [`pg_column_tetris`](/ext/e/pg_column_tetris) [`pg_visibility`](/ext/e/pg_visibility) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG 2.2 covers EL8-10; all supported coordinates are now PGDG. Build capability retained; preload and wal_level=logical required.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_rewrite` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_rewrite_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-rewrite` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.2 5 | AVAIL PGDG 2.2 5 | AVAIL PGDG 2.2 6 | AVAIL PGDG 2.2 6 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.2 5 | AVAIL PGDG 2.2 5 | AVAIL PGDG 2.2 6 | AVAIL PGDG 2.2 6 |
| el9.x86_64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 11 | AVAIL PGDG 2.2 11 |
| el9.aarch64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 11 | AVAIL PGDG 2.2 11 |
| el10.x86_64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 11 | AVAIL PGDG 2.2 11 |
| el10.aarch64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 10 | AVAIL PGDG 2.2 11 | AVAIL PGDG 2.2 11 |
| d12.x86_64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| d12.aarch64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| d13.x86_64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| d13.aarch64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| u22.x86_64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| u22.aarch64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| u24.x86_64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| u24.aarch64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| u26.x86_64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
| u26.aarch64 | AVAIL PGDG 2.2 3 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 | AVAIL PGDG 2.2 4 |
@ el9.x86_64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel9.9.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_rewrite_19-2.2-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_rewrite_19-2.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel9.7.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_rewrite_19-2.2-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel9.9.aarch64.rpm pgdg 2.2 38.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_rewrite_19-2.2-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2 38.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_rewrite_19-2.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel9.7.aarch64.rpm pgdg 2.2 38.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_rewrite_19-2.2-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel10.3.x86_64.rpm pgdg 2.2 40.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_rewrite_19-2.2-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_rewrite_19-2.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_rewrite_19-2.2-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel10.3.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_rewrite_19-2.2-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_rewrite_19-2.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_rewrite_19 pg_rewrite_19-2.2-5PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_rewrite_19-2.2-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg12+1_amd64.deb pgdg 2.2 76.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg12+2_amd64.deb pgdg 2.2 76.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg12+1_amd64.deb pgdg 2.2 76.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg12+1_arm64.deb pgdg 2.2 72.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg12+2_arm64.deb pgdg 2.2 72.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg12+1_arm64.deb pgdg 2.2 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg13+1_amd64.deb pgdg 2.2 76.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg13+2_amd64.deb pgdg 2.2 76.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg13+1_amd64.deb pgdg 2.2 75.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg13+1_arm64.deb pgdg 2.2 72.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg13+2_arm64.deb pgdg 2.2 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg13+1_arm64.deb pgdg 2.2 71.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb pgdg 2.2 79.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb pgdg 2.2 79.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb pgdg 2.2 78.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb pgdg 2.2 74.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb pgdg 2.2 74.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb pgdg 2.2 74.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb pgdg 2.2 76.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb pgdg 2.2 76.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb pgdg 2.2 75.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb pgdg 2.2 71.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb pgdg 2.2 71.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb pgdg 2.2 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb pgdg 2.2 75.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb pgdg 2.2 75.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb pgdg 2.2 75.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb pgdg 2.2 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb pgdg 2.2 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-rewrite postgresql-19-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb pgdg 2.2 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-19-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel8.10.x86_64.rpm pgdg 2.2 39.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_rewrite_18-2.2-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel8.10.x86_64.rpm pgdg 2.2 39.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_rewrite_18-2.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-1PIGSTY.el8.x86_64.rpm pigsty 2.2 39.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_rewrite_18-2.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.0 38.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_rewrite_18-2.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.0.0-1PGDG.rhel8.x86_64.rpm pgdg 2.0.0 37.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_rewrite_18-2.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel8.10.aarch64.rpm pgdg 2.2 37.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_rewrite_18-2.2-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel8.10.aarch64.rpm pgdg 2.2 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_rewrite_18-2.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-1PIGSTY.el8.aarch64.rpm pigsty 2.2 37.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_rewrite_18-2.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.0 36.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_rewrite_18-2.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.0.0-1PGDG.rhel8.aarch64.rpm pgdg 2.0.0 35.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_rewrite_18-2.0.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel9.9.x86_64.rpm pgdg 2.2 40.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.2-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2 40.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel9.7.x86_64.rpm pgdg 2.2 40.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.2-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel9.8.x86_64.rpm pgdg 2.2 39.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel9.7.x86_64.rpm pgdg 2.2 39.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-1PIGSTY.el9.x86_64.rpm pigsty 2.2 39.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_rewrite_18-2.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.0 38.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.0 38.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.0 38.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.0.0-1PGDG.rhel9.x86_64.rpm pgdg 2.0.0 38.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_rewrite_18-2.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel9.9.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.2-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel9.7.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.2-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel9.8.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel9.7.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-1PIGSTY.el9.aarch64.rpm pigsty 2.2 38.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_rewrite_18-2.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.0 37.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.0 37.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.0 37.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.0.0-1PGDG.rhel9.aarch64.rpm pgdg 2.0.0 36.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_rewrite_18-2.0.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel10.3.x86_64.rpm pgdg 2.2 40.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.2-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.2-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.2-1PIGSTY.el10.x86_64.rpm pigsty 2.2 40.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_rewrite_18-2.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.0 39.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.0 39.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.0 39.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pg_rewrite_18 pg_rewrite_18-2.0.0-1PGDG.rhel10.x86_64.rpm pgdg 2.0.0 39.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_rewrite_18-2.0.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel10.3.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.2-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-5PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.2-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-4PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.2-1PIGSTY.el10.aarch64.rpm pigsty 2.2 38.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_rewrite_18-2.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.1.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pg_rewrite_18 pg_rewrite_18-2.0.0-1PGDG.rhel10.aarch64.rpm pgdg 2.0.0 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_rewrite_18-2.0.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg12+1_amd64.deb pgdg 2.2 76.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg12+2_amd64.deb pgdg 2.2 76.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg12+1_amd64.deb pgdg 2.2 76.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb pigsty 2.2 76.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg12+1_arm64.deb pgdg 2.2 72.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg12+2_arm64.deb pgdg 2.2 72.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg12+1_arm64.deb pgdg 2.2 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb pigsty 2.2 71.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg13+1_amd64.deb pgdg 2.2 76.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg13+2_amd64.deb pgdg 2.2 76.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg13+1_amd64.deb pgdg 2.2 76.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb pigsty 2.2 75.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg13+1_arm64.deb pgdg 2.2 72.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg13+2_arm64.deb pgdg 2.2 71.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg13+1_arm64.deb pgdg 2.2 71.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb pigsty 2.2 71.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb pgdg 2.2 79.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb pgdg 2.2 79.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb pgdg 2.2 79.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb pigsty 2.2 84.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb pgdg 2.2 74.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb pgdg 2.2 74.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb pgdg 2.2 74.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb pigsty 2.2 79.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb pgdg 2.2 76.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb pgdg 2.2 77.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb pgdg 2.2 76.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb pigsty 2.2 79.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb pgdg 2.2 71.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb pgdg 2.2 71.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb pgdg 2.2 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb pigsty 2.2 75.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb pgdg 2.2 75.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb pgdg 2.2 75.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb pgdg 2.2 75.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb pigsty 2.2 77.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb pgdg 2.2 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb pgdg 2.2 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb pgdg 2.2 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-rewrite postgresql-18-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb pigsty 2.2 74.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-18-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel8.10.x86_64.rpm pgdg 2.2 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_rewrite_17-2.2-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel8.10.x86_64.rpm pgdg 2.2 38.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_rewrite_17-2.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-1PIGSTY.el8.x86_64.rpm pigsty 2.2 39.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_rewrite_17-2.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.0 37.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_rewrite_17-2.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.0.0-1PGDG.rhel8.x86_64.rpm pgdg 2.0.0 37.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_rewrite_17-2.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel8.10.aarch64.rpm pgdg 2.2 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_rewrite_17-2.2-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel8.10.aarch64.rpm pgdg 2.2 36.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_rewrite_17-2.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-1PIGSTY.el8.aarch64.rpm pigsty 2.2 37.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_rewrite_17-2.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.0 35.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_rewrite_17-2.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.0.0-1PGDG.rhel8.aarch64.rpm pgdg 2.0.0 35.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_rewrite_17-2.0.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel9.9.x86_64.rpm pgdg 2.2 39.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.2-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2 39.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel9.7.x86_64.rpm pgdg 2.2 39.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.2-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel9.8.x86_64.rpm pgdg 2.2 39.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel9.7.x86_64.rpm pgdg 2.2 39.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-1PIGSTY.el9.x86_64.rpm pigsty 2.2 39.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_rewrite_17-2.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.0 38.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.0 38.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.0 38.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.0.0-1PGDG.rhel9.x86_64.rpm pgdg 2.0.0 37.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_rewrite_17-2.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel9.9.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.2-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel9.7.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.2-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel9.8.aarch64.rpm pgdg 2.2 37.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel9.7.aarch64.rpm pgdg 2.2 37.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-1PIGSTY.el9.aarch64.rpm pigsty 2.2 37.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_rewrite_17-2.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.0 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.0 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.0 37.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.0.0-1PGDG.rhel9.aarch64.rpm pgdg 2.0.0 36.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_rewrite_17-2.0.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel10.3.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.2-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.2-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel10.1.x86_64.rpm pgdg 2.2 39.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.2-1PIGSTY.el10.x86_64.rpm pigsty 2.2 40.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_rewrite_17-2.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.0 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.0 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.0 39.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pg_rewrite_17 pg_rewrite_17-2.0.0-1PGDG.rhel10.x86_64.rpm pgdg 2.0.0 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_rewrite_17-2.0.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel10.3.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.2-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-5PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.2-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-4PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.2-1PIGSTY.el10.aarch64.rpm pigsty 2.2 38.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_rewrite_17-2.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.1.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pg_rewrite_17 pg_rewrite_17-2.0.0-1PGDG.rhel10.aarch64.rpm pgdg 2.0.0 37.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_rewrite_17-2.0.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg12+1_amd64.deb pgdg 2.2 76.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg12+2_amd64.deb pgdg 2.2 75.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg12+1_amd64.deb pgdg 2.2 75.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb pigsty 2.2 75.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg12+1_arm64.deb pgdg 2.2 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg12+2_arm64.deb pgdg 2.2 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg12+1_arm64.deb pgdg 2.2 71.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb pigsty 2.2 70.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg13+1_amd64.deb pgdg 2.2 75.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg13+2_amd64.deb pgdg 2.2 75.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg13+1_amd64.deb pgdg 2.2 75.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb pigsty 2.2 75.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg13+1_arm64.deb pgdg 2.2 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg13+2_arm64.deb pgdg 2.2 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg13+1_arm64.deb pgdg 2.2 71.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb pigsty 2.2 70.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb pgdg 2.2 90.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb pgdg 2.2 90.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb pgdg 2.2 90.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb pigsty 2.2 95.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb pgdg 2.2 86.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb pgdg 2.2 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb pgdg 2.2 85.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb pigsty 2.2 91.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb pgdg 2.2 76.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb pgdg 2.2 76.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb pgdg 2.2 75.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb pigsty 2.2 78.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb pgdg 2.2 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb pgdg 2.2 71.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb pgdg 2.2 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb pigsty 2.2 74.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb pgdg 2.2 74.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb pgdg 2.2 74.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb pgdg 2.2 74.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb pigsty 2.2 77.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb pgdg 2.2 70.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb pgdg 2.2 70.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb pgdg 2.2 70.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-rewrite postgresql-17-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb pigsty 2.2 74.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-17-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel8.10.x86_64.rpm pgdg 2.2 39.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_rewrite_16-2.2-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel8.10.x86_64.rpm pgdg 2.2 38.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_rewrite_16-2.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-1PIGSTY.el8.x86_64.rpm pigsty 2.2 39.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_rewrite_16-2.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.0 37.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_rewrite_16-2.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.0.0-1PGDG.rhel8.x86_64.rpm pgdg 2.0.0 37.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_rewrite_16-2.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_rewrite_16 pg_rewrite_16-1.1.0-1PGDG.rhel8.x86_64.rpm pgdg 1.1.0 36.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_rewrite_16-1.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel8.10.aarch64.rpm pgdg 2.2 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_rewrite_16-2.2-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel8.10.aarch64.rpm pgdg 2.2 36.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_rewrite_16-2.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-1PIGSTY.el8.aarch64.rpm pigsty 2.2 37.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_rewrite_16-2.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.0 35.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_rewrite_16-2.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.0.0-1PGDG.rhel8.aarch64.rpm pgdg 2.0.0 35.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_rewrite_16-2.0.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_rewrite_16 pg_rewrite_16-1.1.0-1PGDG.rhel8.aarch64.rpm pgdg 1.1.0 34.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_rewrite_16-1.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel9.9.x86_64.rpm pgdg 2.2 39.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.2-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2 39.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel9.7.x86_64.rpm pgdg 2.2 39.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.2-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel9.8.x86_64.rpm pgdg 2.2 39.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel9.7.x86_64.rpm pgdg 2.2 39.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-1PIGSTY.el9.x86_64.rpm pigsty 2.2 39.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_rewrite_16-2.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.0 38.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.0 38.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.0 38.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.0.0-1PGDG.rhel9.x86_64.rpm pgdg 2.0.0 37.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-2.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_rewrite_16 pg_rewrite_16-1.1.0-1PGDG.rhel9.x86_64.rpm pgdg 1.1.0 36.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_rewrite_16-1.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel9.9.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.2-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel9.7.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.2-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel9.8.aarch64.rpm pgdg 2.2 37.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel9.7.aarch64.rpm pgdg 2.2 37.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-1PIGSTY.el9.aarch64.rpm pigsty 2.2 37.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_rewrite_16-2.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.0 37.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.0 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.0 37.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.0.0-1PGDG.rhel9.aarch64.rpm pgdg 2.0.0 36.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-2.0.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_rewrite_16 pg_rewrite_16-1.1.0-1PGDG.rhel9.aarch64.rpm pgdg 1.1.0 34.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_rewrite_16-1.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel10.3.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.2-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.2-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel10.1.x86_64.rpm pgdg 2.2 39.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.2-1PIGSTY.el10.x86_64.rpm pigsty 2.2 40.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_rewrite_16-2.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.0 39.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.0 39.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.0 39.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-2.0.0-1PGDG.rhel10.x86_64.rpm pgdg 2.0.0 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-2.0.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_rewrite_16 pg_rewrite_16-1.1.0-1PGDG.rhel10.x86_64.rpm pgdg 1.1.0 37.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_rewrite_16-1.1.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel10.3.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.2-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-5PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.2-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-4PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.2-1PIGSTY.el10.aarch64.rpm pigsty 2.2 38.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_rewrite_16-2.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.0 37.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.1.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-2.0.0-1PGDG.rhel10.aarch64.rpm pgdg 2.0.0 37.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-2.0.0-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_rewrite_16 pg_rewrite_16-1.1.0-1PGDG.rhel10.aarch64.rpm pgdg 1.1.0 35.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_rewrite_16-1.1.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg12+1_amd64.deb pgdg 2.2 75.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg12+2_amd64.deb pgdg 2.2 76.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg12+1_amd64.deb pgdg 2.2 75.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb pigsty 2.2 75.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg12+1_arm64.deb pgdg 2.2 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg12+2_arm64.deb pgdg 2.2 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg12+1_arm64.deb pgdg 2.2 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb pigsty 2.2 70.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg13+1_amd64.deb pgdg 2.2 75.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg13+2_amd64.deb pgdg 2.2 75.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg13+1_amd64.deb pgdg 2.2 75.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb pigsty 2.2 74.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg13+1_arm64.deb pgdg 2.2 71.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg13+2_arm64.deb pgdg 2.2 71.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg13+1_arm64.deb pgdg 2.2 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb pigsty 2.2 70.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb pgdg 2.2 89.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb pgdg 2.2 90.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb pgdg 2.2 89.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb pigsty 2.2 94.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb pgdg 2.2 85.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb pgdg 2.2 85.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb pgdg 2.2 84.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb pigsty 2.2 90.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb pgdg 2.2 75.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb pgdg 2.2 76.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb pgdg 2.2 75.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb pigsty 2.2 78.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb pgdg 2.2 71.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb pgdg 2.2 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb pgdg 2.2 70.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb pigsty 2.2 74.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb pgdg 2.2 74.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb pgdg 2.2 74.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb pgdg 2.2 74.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb pigsty 2.2 77.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb pgdg 2.2 70.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb pgdg 2.2 70.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb pgdg 2.2 70.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-rewrite postgresql-16-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb pigsty 2.2 74.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-16-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel8.10.x86_64.rpm pgdg 2.2 39.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_rewrite_15-2.2-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel8.10.x86_64.rpm pgdg 2.2 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_rewrite_15-2.2-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-1PIGSTY.el8.x86_64.rpm pigsty 2.2 39.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_rewrite_15-2.2-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.1.0 38.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_rewrite_15-2.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.0.0-1PGDG.rhel8.x86_64.rpm pgdg 2.0.0 37.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_rewrite_15-2.0.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_rewrite_15 pg_rewrite_15-1.1.0-1PGDG.rhel8.x86_64.rpm pgdg 1.1.0 36.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_rewrite_15-1.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel8.10.aarch64.rpm pgdg 2.2 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_rewrite_15-2.2-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel8.10.aarch64.rpm pgdg 2.2 36.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_rewrite_15-2.2-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-1PIGSTY.el8.aarch64.rpm pigsty 2.2 37.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_rewrite_15-2.2-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.1.0 35.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_rewrite_15-2.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.0.0-1PGDG.rhel8.aarch64.rpm pgdg 2.0.0 35.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_rewrite_15-2.0.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_rewrite_15 pg_rewrite_15-1.1.0-1PGDG.rhel8.aarch64.rpm pgdg 1.1.0 34.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_rewrite_15-1.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel9.9.x86_64.rpm pgdg 2.2 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.2-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.2-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel9.7.x86_64.rpm pgdg 2.2 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.2-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel9.8.x86_64.rpm pgdg 2.2 39.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.2-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel9.7.x86_64.rpm pgdg 2.2 39.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.2-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-1PIGSTY.el9.x86_64.rpm pigsty 2.2 39.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_rewrite_15-2.2-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.1.0 38.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.1.0 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 2.1.0 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.0.0-1PGDG.rhel9.x86_64.rpm pgdg 2.0.0 38.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-2.0.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_rewrite_15 pg_rewrite_15-1.1.0-1PGDG.rhel9.x86_64.rpm pgdg 1.1.0 36.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_rewrite_15-1.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel9.9.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.2-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.2-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel9.7.aarch64.rpm pgdg 2.2 38.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.2-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel9.8.aarch64.rpm pgdg 2.2 37.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.2-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel9.7.aarch64.rpm pgdg 2.2 37.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.2-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-1PIGSTY.el9.aarch64.rpm pigsty 2.2 37.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_rewrite_15-2.2-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.1.0 36.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.1.0 36.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 2.1.0 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.0.0-1PGDG.rhel9.aarch64.rpm pgdg 2.0.0 36.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-2.0.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_rewrite_15 pg_rewrite_15-1.1.0-1PGDG.rhel9.aarch64.rpm pgdg 1.1.0 34.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_rewrite_15-1.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel10.3.x86_64.rpm pgdg 2.2 40.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.2-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2 40.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.2-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel10.1.x86_64.rpm pgdg 2.2 40.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.2-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel10.2.x86_64.rpm pgdg 2.2 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.2-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel10.1.x86_64.rpm pgdg 2.2 39.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.2-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.2-1PIGSTY.el10.x86_64.rpm pigsty 2.2 39.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_rewrite_15-2.2-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.1.0 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.1.0 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 2.1.0 39.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-2.0.0-1PGDG.rhel10.x86_64.rpm pgdg 2.0.0 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-2.0.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_rewrite_15 pg_rewrite_15-1.1.0-1PGDG.rhel10.x86_64.rpm pgdg 1.1.0 37.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_rewrite_15-1.1.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel10.3.aarch64.rpm pgdg 2.2 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.2-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.2-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-5PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.2-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel10.2.aarch64.rpm pgdg 2.2 38.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.2-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-4PGDG.rhel10.1.aarch64.rpm pgdg 2.2 38.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.2-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.2-1PIGSTY.el10.aarch64.rpm pigsty 2.2 38.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_rewrite_15-2.2-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.1.0 37.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.1.0 37.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 2.1.0 37.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.1.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-2.0.0-1PGDG.rhel10.aarch64.rpm pgdg 2.0.0 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-2.0.0-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_rewrite_15 pg_rewrite_15-1.1.0-1PGDG.rhel10.aarch64.rpm pgdg 1.1.0 36.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_rewrite_15-1.1.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg12+1_amd64.deb pgdg 2.2 75.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg12+2_amd64.deb pgdg 2.2 75.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg12+1_amd64.deb pgdg 2.2 75.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb pigsty 2.2 75.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg12+1_arm64.deb pgdg 2.2 71.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg12+2_arm64.deb pgdg 2.2 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg12+1_arm64.deb pgdg 2.2 71.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb pigsty 2.2 70.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg13+1_amd64.deb pgdg 2.2 75.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg13+2_amd64.deb pgdg 2.2 75.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg13+1_amd64.deb pgdg 2.2 75.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb pigsty 2.2 74.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg13+1_arm64.deb pgdg 2.2 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg13+2_arm64.deb pgdg 2.2 71.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg13+1_arm64.deb pgdg 2.2 70.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb pigsty 2.2 70.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb pgdg 2.2 89.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb pgdg 2.2 89.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb pgdg 2.2 90.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb pigsty 2.2 94.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb pgdg 2.2 85.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb pgdg 2.2 85.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb pgdg 2.2 84.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb pigsty 2.2 90.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb pgdg 2.2 75.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb pgdg 2.2 75.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb pgdg 2.2 75.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb pigsty 2.2 77.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb pgdg 2.2 71.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb pgdg 2.2 71.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb pgdg 2.2 70.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb pigsty 2.2 74.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb pgdg 2.2 74.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb pgdg 2.2 74.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb pgdg 2.2 74.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb pigsty 2.2 77.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb pgdg 2.2 70.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb pgdg 2.2 70.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb pgdg 2.2 70.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-rewrite postgresql-15-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb pigsty 2.2 73.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-rewrite/postgresql-15-pg-rewrite_2.2-2PIGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_rewrite` using `pig build`:

```bash
pig build pkg pg_rewrite         # build RPM / DEB packages
```


## Install

You can install `pg_rewrite` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_rewrite
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_rewrite -v 19  # PG 19
pig ext install -y pg_rewrite -v 18  # PG 18
pig ext install -y pg_rewrite -v 17  # PG 17
pig ext install -y pg_rewrite -v 16  # PG 16
pig ext install -y pg_rewrite -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_rewrite_19       # PG 19
dnf install -y pg_rewrite_18       # PG 18
dnf install -y pg_rewrite_17       # PG 17
dnf install -y pg_rewrite_16       # PG 16
dnf install -y pg_rewrite_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-rewrite   # PG 19
apt install -y postgresql-18-pg-rewrite   # PG 18
apt install -y postgresql-17-pg-rewrite   # PG 17
apt install -y postgresql-16-pg-rewrite   # PG 16
apt install -y postgresql-15-pg-rewrite   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_rewrite'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_rewrite";
```

## Usage

Sources:

- [Official README](https://github.com/cybertec-postgresql/pg_rewrite)
- [Release history](https://github.com/cybertec-postgresql/pg_rewrite/releases)
- [Extension control file](https://github.com/cybertec-postgresql/pg_rewrite/blob/master/pg_rewrite.control)

`pg_rewrite` 2.2 requires `wal_level = logical` and must be added to `shared_preload_libraries`. It rewrites a table while allowing concurrent reads and writes, which is useful for changing column data types, partitioning tables, reordering columns, and moving tables to different tablespaces.

### Rewrite a Table

Create the target table with the desired schema, then call `rewrite_table()`:

```sql
-- Source table
CREATE TABLE measurement (id int, city_id int NOT NULL, logdate date NOT NULL, peaktemp int, PRIMARY KEY(id, logdate));

-- Target table with new schema (e.g., bigint id + partitioning)
CREATE TABLE measurement_aux (id bigint, city_id int NOT NULL, logdate date NOT NULL, peaktemp int, PRIMARY KEY(id, logdate))
  PARTITION BY RANGE (logdate);

CREATE TABLE measurement_y2006m02 PARTITION OF measurement_aux FOR VALUES FROM ('2006-02-01') TO ('2006-03-01');

-- Perform the rewrite (copies data, applies concurrent changes, then renames)
SELECT rewrite_table('measurement', 'measurement_aux', 'measurement_old');
```

Both source and target tables must have an identity index (typically a primary key). The function copies all rows, replays concurrent changes via logical decoding, then atomically renames the tables.

### Progress Monitoring

```sql
SELECT * FROM pg_rewrite_progress;
```

Shows `ins_initial` (initial rows copied), `ins`, `upd`, `del` (concurrent changes applied).

### Configuration

- **`rewrite.max_xlock_time`** -- Maximum time (ms) the exclusive lock is held during the final rename stage. Default `0` (unlimited). Set to e.g. `100` to limit lock duration to 0.1s; the function will retry if exceeded.

```sql
SET rewrite.max_xlock_time TO 100;
```

### Constraints Handling

- PRIMARY KEY, UNIQUE, EXCLUDE: add to target table before calling `rewrite_table()`
- CHECK, NOT NULL (PG18+), FOREIGN KEY: created automatically as NOT VALID; validate with `ALTER TABLE ... VALIDATE CONSTRAINT ...`
