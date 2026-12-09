---
title: "pg_uuidv7"
linkTitle: "pg_uuidv7"
description: "Create UUIDv7 values in postgres"
weight: 4520
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/fboulnois/pg_uuidv7">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">fboulnois/pg_uuidv7</div>
    <div class="ext-card__desc">https://github.com/fboulnois/pg_uuidv7</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_uuidv7-1.8.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_uuidv7-1.8.0.tar.gz</div>
    <div class="ext-card__desc">pg_uuidv7-1.8.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_uuidv7`**](/ext/e/pg_uuidv7) | `1.8.0` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mpl20" href="/ext/license#mpl20">MPL-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4520  | [**`pg_uuidv7`**](/ext/e/pg_uuidv7) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`sequential_uuids`](/ext/e/sequential_uuids) [`snowflake`](/ext/e/snowflake) [`pg_idkit`](/ext/e/pg_idkit) [`pgx_ulid`](/ext/e/pgx_ulid) [`pg_uuid_v8`](/ext/e/pg_uuid_v8) [`uuid-ossp`](/ext/e/uuid-ossp) [`typeid`](/ext/e/typeid) [`permuteseq`](/ext/e/permuteseq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.8.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_uuidv7` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.8.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_uuidv7_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.8.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-uuidv7` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.8.0 4 | AVAIL PGDG 1.8.0 5 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 12 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.8.0 4 | AVAIL PGDG 1.8.0 5 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 11 |
| el9.x86_64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 10 | AVAIL PGDG 1.8.0 14 | AVAIL PGDG 1.8.0 16 |
| el9.aarch64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 10 | AVAIL PGDG 1.8.0 14 | AVAIL PGDG 1.8.0 16 |
| el10.x86_64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 |
| el10.aarch64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 |
| d12.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| d12.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| d13.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| d13.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u22.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u22.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u24.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u24.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u26.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u26.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.6.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.6.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.6.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.6.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel8.x86_64.rpm pgdg 1.5.0 20.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.5.0-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel8.aarch64.rpm pgdg 1.5.0 20.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.5.0-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel9.x86_64.rpm pgdg 1.5.0 20.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.5.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel9.aarch64.rpm pgdg 1.5.0 20.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.5.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel8.x86_64.rpm pgdg 1.5.0 20.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 20.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel8.x86_64.rpm pgdg 1.4.0 20.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel8.x86_64.rpm pgdg 1.3.0 19.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 19.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel8.aarch64.rpm pgdg 1.5.0 20.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 20.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel8.aarch64.rpm pgdg 1.4.0 20.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel8.aarch64.rpm pgdg 1.3.0 19.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 19.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel9.x86_64.rpm pgdg 1.5.0 20.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 20.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel9.x86_64.rpm pgdg 1.4.0 19.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel9.x86_64.rpm pgdg 1.3.0 19.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 19.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel9.aarch64.rpm pgdg 1.5.0 20.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 19.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel9.aarch64.rpm pgdg 1.4.0 19.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel9.aarch64.rpm pgdg 1.3.0 19.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 19.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel8.x86_64.rpm pgdg 1.5.0 20.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 20.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel8.x86_64.rpm pgdg 1.4.0 20.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel8.x86_64.rpm pgdg 1.3.0 19.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 19.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel8.x86_64.rpm pgdg 1.1.1 19.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel8.x86_64.rpm pgdg 1.1.0 19.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.0.2-1PGDG.rhel8.x86_64.rpm pgdg 1.0.2 18.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.0.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel8.aarch64.rpm pgdg 1.5.0 20.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 20.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel8.aarch64.rpm pgdg 1.4.0 20.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel8.aarch64.rpm pgdg 1.3.0 19.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 19.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel8.aarch64.rpm pgdg 1.1.1 19.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.1.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel8.aarch64.rpm pgdg 1.1.0 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel9.x86_64.rpm pgdg 1.5.0 20.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 20.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel9.x86_64.rpm pgdg 1.4.0 20.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel9.x86_64.rpm pgdg 1.3.0 19.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 19.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel9.x86_64.rpm pgdg 1.1.1 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel9.x86_64.rpm pgdg 1.1.0 18.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel9.aarch64.rpm pgdg 1.5.0 20.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 19.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel9.aarch64.rpm pgdg 1.4.0 19.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel9.aarch64.rpm pgdg 1.3.0 19.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 19.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel9.aarch64.rpm pgdg 1.1.1 18.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.1.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel9.aarch64.rpm pgdg 1.1.0 18.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 13.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_uuidv7` using `pig build`:

```bash
pig build pkg pg_uuidv7         # build RPM / DEB packages
```


## Install

You can install `pg_uuidv7` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_uuidv7
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_uuidv7 -v 19  # PG 19
pig ext install -y pg_uuidv7 -v 18  # PG 18
pig ext install -y pg_uuidv7 -v 17  # PG 17
pig ext install -y pg_uuidv7 -v 16  # PG 16
pig ext install -y pg_uuidv7 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_uuidv7_19       # PG 19
dnf install -y pg_uuidv7_18       # PG 18
dnf install -y pg_uuidv7_17       # PG 17
dnf install -y pg_uuidv7_16       # PG 16
dnf install -y pg_uuidv7_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-uuidv7   # PG 19
apt install -y postgresql-18-pg-uuidv7   # PG 18
apt install -y postgresql-17-pg-uuidv7   # PG 17
apt install -y postgresql-16-pg-uuidv7   # PG 16
apt install -y postgresql-15-pg-uuidv7   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_uuidv7";
```

## Usage

Sources:

- [README](https://api.pgxn.org/src/pg_uuidv7/pg_uuidv7-1.8.0/README.md)
- [Control](https://api.pgxn.org/src/pg_uuidv7/pg_uuidv7-1.8.0/pg_uuidv7.control)
- [Changelog](https://api.pgxn.org/src/pg_uuidv7/pg_uuidv7-1.8.0/CHANGELOG.md)

`pg_uuidv7` generates time-ordered UUIDv7 values and converts between their timestamp component and `timestamptz`. Release 1.8.0 supports PostgreSQL 13–19 and uses SQL extension version 1.8. PostgreSQL 18 has a built-in `uuidv7()` function, but this extension also supplies the conversion helpers below.

### Core Workflow

```sql
CREATE EXTENSION pg_uuidv7;
SELECT uuid_generate_v7();
SELECT uuid_v7_to_timestamptz('018570bb-4a7d-7c7e-8df4-6d47afd8c8fc');
SELECT uuid_timestamptz_to_v7('2023-01-02 04:26:40.637+00', true);
CREATE TABLE events (
    id uuid PRIMARY KEY DEFAULT uuid_generate_v7(),
    data jsonb
);
```

`uuid_timestamptz_to_v7` accepts an optional boolean that zeros the random bits when true, useful for constructing time-range bounds. Ordinary generation retains random bits. Millisecond timestamp ordering does not guarantee strict ordering of every UUID generated within the same millisecond.

### Installation and Upgrades

Install the library matching the PostgreSQL server major. The control file is relocatable and has no declared extension dependency; installation requires the default superuser privilege. No preload or server restart is specified.

Release 1.8.0 adds PostgreSQL 19 support. After installing the matching files, follow the supplied update path with `ALTER EXTENSION pg_uuidv7 UPDATE`; the SQL extension receipt is 1.8.
