---
title: "pg_sphere"
linkTitle: "pg_sphere"
description: "spherical objects with useful functions, operators and index support"
weight: 3650
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgrespro/pgsphere">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">postgrespro/pgsphere</div>
    <div class="ext-card__desc">https://github.com/postgrespro/pgsphere</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgsphere-1.5.2.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgsphere-1.5.2.tar.gz</div>
    <div class="ext-card__desc">pgsphere-1.5.2.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgsphere`**](/ext/e/pg_sphere) | `1.5.2` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3650  | [**`pg_sphere`**](/ext/e/pg_sphere) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`q3c`](/ext/e/q3c) [`postgis`](/ext/e/postgis) [`earthdistance`](/ext/e/earthdistance) [`pointcloud`](/ext/e/pointcloud) [`h3`](/ext/e/h3) [`pgrouting`](/ext/e/pgrouting) [`mobilitydb`](/ext/e/mobilitydb) [`ogr_fdw`](/ext/e/ogr_fdw) [`pg_geohash`](/ext/e/pg_geohash) [`qdgc`](/ext/e/qdgc) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pgsphere` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pgsphere_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgsphere` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el9.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el9.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el10.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el10.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d12.x86_64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d12.aarch64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d13.x86_64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| d13.aarch64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u22.x86_64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u22.aarch64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u24.x86_64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u24.aarch64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u26.x86_64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
| u26.aarch64 | AVAIL PGDG 1.5.2 2 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 | AVAIL PGDG 1.5.2 3 |
@ el9.x86_64 19 pgsphere_19 pgsphere_19-1.5.2-1PGSTY.el9.x86_64.rpm pigsty 1.5.2 299.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsphere_19-1.5.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgsphere_19 pgsphere_19-1.5.2-1PGSTY.el9.aarch64.rpm pigsty 1.5.2 299.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsphere_19-1.5.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgsphere_19 pgsphere_19-1.5.2-1PGSTY.el10.x86_64.rpm pigsty 1.5.2 302.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsphere_19-1.5.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgsphere_19 pgsphere_19-1.5.2-1PGSTY.el10.aarch64.rpm pigsty 1.5.2 304.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsphere_19-1.5.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 405.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~bookworm_amd64.deb pigsty 1.5.2 405.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 400.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~bookworm_arm64.deb pigsty 1.5.2 400.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 405.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~trixie_amd64.deb pigsty 1.5.2 405.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 403.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~trixie_arm64.deb pigsty 1.5.2 402.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 414.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~jammy_amd64.deb pigsty 1.5.2 439.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 407.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~jammy_arm64.deb pigsty 1.5.2 436.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 406.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~noble_amd64.deb pigsty 1.5.2 428.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 401.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~noble_arm64.deb pigsty 1.5.2 426.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 403.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~resolute_amd64.deb pigsty 1.5.2 423.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 400.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgsphere postgresql-19-pgsphere_1.5.2-1PGSTY~resolute_arm64.deb pigsty 1.5.2 424.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsphere/postgresql-19-pgsphere_1.5.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgsphere_18 pgsphere_18-1.5.2-1PGSTY.el8.x86_64.rpm pigsty 1.5.2 293.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsphere_18-1.5.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgsphere_18 pgsphere_18-1.5.2-1PGSTY.el8.aarch64.rpm pigsty 1.5.2 290.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsphere_18-1.5.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgsphere_18 pgsphere_18-1.5.2-1PGSTY.el9.x86_64.rpm pigsty 1.5.2 299.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsphere_18-1.5.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgsphere_18 pgsphere_18-1.5.2-1PGSTY.el9.aarch64.rpm pigsty 1.5.2 299.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsphere_18-1.5.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgsphere_18 pgsphere_18-1.5.2-1PGSTY.el10.x86_64.rpm pigsty 1.5.2 302.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsphere_18-1.5.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgsphere_18 pgsphere_18-1.5.2-1PGSTY.el10.aarch64.rpm pigsty 1.5.2 304.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsphere_18-1.5.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 405.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 405.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 405.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 400.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 400.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 400.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 405.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 405.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 405.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 402.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 402.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 402.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 414.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 413.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 413.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 407.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 407.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 407.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 406.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 406.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 406.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 401.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 401.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 401.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 403.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 403.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 404.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 400.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 400.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgsphere postgresql-18-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 400.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-18-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgsphere_17 pgsphere_17-1.5.2-1PGSTY.el8.x86_64.rpm pigsty 1.5.2 293.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsphere_17-1.5.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgsphere_17 pgsphere_17-1.5.2-1PGSTY.el8.aarch64.rpm pigsty 1.5.2 290.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsphere_17-1.5.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgsphere_17 pgsphere_17-1.5.2-1PGSTY.el9.x86_64.rpm pigsty 1.5.2 299.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsphere_17-1.5.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgsphere_17 pgsphere_17-1.5.2-1PGSTY.el9.aarch64.rpm pigsty 1.5.2 299.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsphere_17-1.5.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgsphere_17 pgsphere_17-1.5.2-1PGSTY.el10.x86_64.rpm pigsty 1.5.2 302.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsphere_17-1.5.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgsphere_17 pgsphere_17-1.5.2-1PGSTY.el10.aarch64.rpm pigsty 1.5.2 304.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsphere_17-1.5.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 405.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 404.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 404.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 400.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 400.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 400.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 405.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 405.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 405.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 402.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 402.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 402.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 434.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 434.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 434.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 427.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 427.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 427.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 406.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 406.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 406.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 401.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 401.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 401.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 403.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 403.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 404.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 400.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 399.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgsphere postgresql-17-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 400.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-17-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgsphere_16 pgsphere_16-1.5.2-1PGSTY.el8.x86_64.rpm pigsty 1.5.2 293.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsphere_16-1.5.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgsphere_16 pgsphere_16-1.5.2-1PGSTY.el8.aarch64.rpm pigsty 1.5.2 290.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsphere_16-1.5.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgsphere_16 pgsphere_16-1.5.2-1PGSTY.el9.x86_64.rpm pigsty 1.5.2 299.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsphere_16-1.5.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgsphere_16 pgsphere_16-1.5.2-1PGSTY.el9.aarch64.rpm pigsty 1.5.2 299.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsphere_16-1.5.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgsphere_16 pgsphere_16-1.5.2-1PGSTY.el10.x86_64.rpm pigsty 1.5.2 302.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsphere_16-1.5.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgsphere_16 pgsphere_16-1.5.2-1PGSTY.el10.aarch64.rpm pigsty 1.5.2 304.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsphere_16-1.5.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 405.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 404.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 404.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 400.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 400.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 400.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 405.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 405.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 405.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 402.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 402.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 402.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 434.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 433.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 433.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 427.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 427.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 427.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 406.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 406.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 406.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 401.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 401.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 401.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 403.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 403.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 405.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 400.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 399.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgsphere postgresql-16-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 400.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-16-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgsphere_15 pgsphere_15-1.5.2-1PGSTY.el8.x86_64.rpm pigsty 1.5.2 294.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsphere_15-1.5.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgsphere_15 pgsphere_15-1.5.2-1PGSTY.el8.aarch64.rpm pigsty 1.5.2 291.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsphere_15-1.5.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgsphere_15 pgsphere_15-1.5.2-1PGSTY.el9.x86_64.rpm pigsty 1.5.2 296.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsphere_15-1.5.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgsphere_15 pgsphere_15-1.5.2-1PGSTY.el9.aarch64.rpm pigsty 1.5.2 297.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsphere_15-1.5.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgsphere_15 pgsphere_15-1.5.2-1PGSTY.el10.x86_64.rpm pigsty 1.5.2 297.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsphere_15-1.5.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgsphere_15 pgsphere_15-1.5.2-1PGSTY.el10.aarch64.rpm pigsty 1.5.2 301.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsphere_15-1.5.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg12+1_amd64.deb pgdg 1.5.2 406.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg12+2_amd64.deb pgdg 1.5.2 406.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg12+1_amd64.deb pgdg 1.5.2 405.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg12+1_arm64.deb pgdg 1.5.2 401.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg12+2_arm64.deb pgdg 1.5.2 401.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg12+1_arm64.deb pgdg 1.5.2 401.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg13+1_amd64.deb pgdg 1.5.2 406.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg13+2_amd64.deb pgdg 1.5.2 406.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg13+1_amd64.deb pgdg 1.5.2 406.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg13+1_arm64.deb pgdg 1.5.2 403.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg13+2_arm64.deb pgdg 1.5.2 403.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg13+1_arm64.deb pgdg 1.5.2 403.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb pgdg 1.5.2 434.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb pgdg 1.5.2 434.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb pgdg 1.5.2 434.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb pgdg 1.5.2 428.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb pgdg 1.5.2 428.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb pgdg 1.5.2 428.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb pgdg 1.5.2 405.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb pgdg 1.5.2 405.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb pgdg 1.5.2 404.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb pgdg 1.5.2 402.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb pgdg 1.5.2 402.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb pgdg 1.5.2 402.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb pgdg 1.5.2 401.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb pgdg 1.5.2 401.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb pgdg 1.5.2 402.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb pgdg 1.5.2 398.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb pgdg 1.5.2 398.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgsphere postgresql-15-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb pgdg 1.5.2 399.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgsphere/postgresql-15-pgsphere_1.5.2-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgsphere` using `pig build`:

```bash
pig build pkg pgsphere         # build RPM / DEB packages
```


## Install

You can install `pgsphere` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgsphere
```

```bash {tab="pig" value="pig"}
pig ext install -y pgsphere -v 19  # PG 19
pig ext install -y pgsphere -v 18  # PG 18
pig ext install -y pgsphere -v 17  # PG 17
pig ext install -y pgsphere -v 16  # PG 16
pig ext install -y pgsphere -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgsphere_19       # PG 19
dnf install -y pgsphere_18       # PG 18
dnf install -y pgsphere_17       # PG 17
dnf install -y pgsphere_16       # PG 16
dnf install -y pgsphere_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgsphere   # PG 19
apt install -y postgresql-18-pgsphere   # PG 18
apt install -y postgresql-17-pgsphere   # PG 17
apt install -y postgresql-16-pgsphere   # PG 16
apt install -y postgresql-15-pgsphere   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_sphere";
```




## Usage

> [pg_sphere: spherical geometry data types and operations for PostgreSQL](https://github.com/postgrespro/pgsphere)

The `pg_sphere` extension provides spherical geometry types and operations, useful for astronomy, geospatial, and other applications involving spherical coordinates.

```sql
CREATE EXTENSION pg_sphere;
```

### Data Types

- **Spherical point (`spoint`)**: A location on a sphere (longitude, latitude in radians)
- **Spherical circle (`scircle`)**: A circular region defined by center and radius
- **Spherical line (`sline`)**: A great circle segment
- **Spherical ellipse (`sellipse`)**: An elliptical region on a sphere
- **Spherical polygon (`spoly`)**: A multi-vertex shape on a sphere
- **Spherical path (`spath`)**: A connected sequence of points
- **Spherical box (`sbox`)**: A bounding box on a sphere

### Core Operations

- Membership testing (point in polygon, point in circle, etc.)
- Overlap detection between spherical objects
- Circumference and area calculations
- Object rotation using Euler angles for coordinate transformations
- Distance calculations between spherical objects

### Index Support

- **GiST index**: R-tree implementation for efficient spatial queries
- **BRIN index**: Block range indexing for large datasets

### Input/Output

The extension handles input and output in various coordinate formats commonly used in astronomy and geospatial applications, including degrees, radians, and HMS/DMS notation.

```sql
-- Create a spherical point (RA, Dec)
SELECT spoint '(10.25d, 45.5d)';

-- Create a spherical circle (center, radius)
SELECT scircle '<(10.25d, 45.5d), 1d>';

-- Check containment
SELECT spoint '(10.25d, 45.5d)' @ scircle '<(10d, 45d), 2d>';
```
