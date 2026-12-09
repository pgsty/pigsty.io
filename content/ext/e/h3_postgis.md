---
title: "h3_postgis"
linkTitle: "h3_postgis"
description: "H3 PostGIS integration"
weight: 1531
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgis/h3-pg">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">postgis/h3-pg</div>
    <div class="ext-card__desc">https://github.com/postgis/h3-pg</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/h3-pg-4.5.0.tar.gz h3-4.5.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">h3-pg-4.5.0.tar.gz h3-4.5.0.tar.gz</div>
    <div class="ext-card__desc">h3-pg-4.5.0.tar.gz h3-4.5.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_h3`**](/ext/e/h3) | `4.5.0` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1530  | [**`h3`**](/ext/e/h3) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 1531  | [**`h3_postgis`**](/ext/e/h3_postgis) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`h3`](/ext/e/h3) [`postgis`](/ext/e/postgis) [`postgis_raster`](/ext/e/postgis_raster) [`postgis`](/ext/e/postgis) [`qdgc`](/ext/e/qdgc) [`pg_geohash`](/ext/e/pg_geohash) [`pgrouting`](/ext/e/pgrouting) [`q3c`](/ext/e/q3c) [`pg_polyline`](/ext/e/pg_polyline) [`pg_eviltransform`](/ext/e/pg_eviltransform) [`earthdistance`](/ext/e/earthdistance) [`mobilitydb`](/ext/e/mobilitydb) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Points use longitude,latitude.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_h3` | `h3`, `postgis`, `postgis_raster` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.5.0` | {{< pgvers "19,18,17,16,15" >}} | `h3-pg_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.5.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-h3` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 4.5.0 2 | AVAIL PGDG 4.5.0 2 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 4.5.0 4 | AVAIL PGDG 4.5.0 4 | AVAIL PGDG 4.5.0 4 | AVAIL PGDG 4.5.0 4 |
| el9.x86_64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 |
| el9.aarch64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 |
| el10.x86_64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 | AVAIL PGDG 4.5.0 8 |
| el10.aarch64 | AVAIL PGDG 4.5.0 3 | AVAIL PGDG 4.5.0 9 | AVAIL PGDG 4.5.0 9 | AVAIL PGDG 4.5.0 9 | AVAIL PGDG 4.5.0 9 |
| d12.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| d12.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| d13.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| d13.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u22.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u22.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u24.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u24.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u26.x86_64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
| u26.aarch64 | AVAIL PIGSTY 4.5.0 3 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 | AVAIL PIGSTY 4.5.0 4 |
@ el9.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/h3-pg_19-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/h3-pg_19-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/h3-pg_19-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/h3-pg_19-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/h3-pg_19-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/h3-pg_19-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/h3-pg_19-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/h3-pg_19-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/h3-pg_19-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/h3-pg_19-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/h3-pg_19-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 h3-pg_19 h3-pg_19-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/h3-pg_19-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d13.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg13+3_arm64.deb
@ u22.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 243.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 239.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u24.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u26.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-19-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-h3 postgresql-19-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-19-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ el8.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/h3-pg_18-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 252.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/h3-pg_18-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 94.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/h3-pg_18-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/h3-pg_18-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/h3-pg_18-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 70.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/h3-pg_18-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/h3-pg_18-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 72.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/h3-pg_18-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/h3-pg_18-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 70.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/h3-pg_18-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 260.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/h3-pg_18-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 73.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 73.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/h3-pg_18-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/h3-pg_18-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 h3-pg_18 h3-pg_18-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 72.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/h3-pg_18-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 53.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 243.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 239.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-18-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-h3 postgresql-18-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 47.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-18-h3_4.2.3-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/h3-pg_17-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 252.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/h3-pg_17-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 94.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/h3-pg_17-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/h3-pg_17-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/h3-pg_17-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 h3-pg_17 h3-pg_17-4.1.3-3PGDG.rhel8.aarch64.rpm pgdg 4.1.3 63.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/h3-pg_17-4.1.3-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/h3-pg_17-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 h3-pg_17 h3-pg_17-4.1.3-3PGDG.rhel9.x86_64.rpm pgdg 4.1.3 65.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/h3-pg_17-4.1.3-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/h3-pg_17-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 h3-pg_17 h3-pg_17-4.1.3-3PGDG.rhel9.aarch64.rpm pgdg 4.1.3 64.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/h3-pg_17-4.1.3-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 260.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/h3-pg_17-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 72.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 h3-pg_17 h3-pg_17-4.2.2-1PGDG.rhel10.x86_64.rpm pgdg 4.2.2 71.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/h3-pg_17-4.2.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/h3-pg_17-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 h3-pg_17 h3-pg_17-4.2.2-1PGDG.rhel10.aarch64.rpm pgdg 4.2.2 71.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/h3-pg_17-4.2.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 257.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 254.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-17-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-h3 postgresql-17-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-17-h3_4.2.3-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/h3-pg_16-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 252.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/h3-pg_16-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel8.x86_64.rpm pgdg 4.1.3 65.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/h3-pg_16-4.1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 94.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/h3-pg_16-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/h3-pg_16-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/h3-pg_16-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel8.aarch64.rpm pgdg 4.1.3 63.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/h3-pg_16-4.1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/h3-pg_16-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel9.x86_64.rpm pgdg 4.1.3 65.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/h3-pg_16-4.1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 95.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/h3-pg_16-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 h3-pg_16 h3-pg_16-4.1.3-1PGDG.rhel9.aarch64.rpm pgdg 4.1.3 63.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/h3-pg_16-4.1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 260.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/h3-pg_16-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 72.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 h3-pg_16 h3-pg_16-4.2.2-1PGDG.rhel10.x86_64.rpm pgdg 4.2.2 71.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/h3-pg_16-4.2.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/h3-pg_16-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 h3-pg_16 h3-pg_16-4.2.2-1PGDG.rhel10.aarch64.rpm pgdg 4.2.2 71.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/h3-pg_16-4.2.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 226.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 52.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 257.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 254.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 242.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-16-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-h3 postgresql-16-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-16-h3_4.2.3-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel8.10.x86_64.rpm pgdg 4.5.0 97.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/h3-pg_15-4.5.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el8.x86_64.rpm pigsty 4.5.0 251.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/h3-pg_15-4.5.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel8.x86_64.rpm pgdg 4.1.3 65.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/h3-pg_15-4.1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/h3-pg_15-4.5.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel8.10.aarch64.rpm pgdg 4.5.0 93.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/h3-pg_15-4.5.0-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el8.aarch64.rpm pigsty 4.5.0 244.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/h3-pg_15-4.5.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel8.aarch64.rpm pgdg 4.1.3 63.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/h3-pg_15-4.1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.9.x86_64.rpm pgdg 4.5.0 96.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.8.x86_64.rpm pgdg 4.5.0 96.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.7.x86_64.rpm pgdg 4.5.0 96.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.5.0-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el9.x86_64.rpm pigsty 4.5.0 253.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/h3-pg_15-4.5.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 72.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.2.3-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel9.x86_64.rpm pgdg 4.1.3 65.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/h3-pg_15-4.1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.9.aarch64.rpm pgdg 4.5.0 94.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 95.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 95.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.8.aarch64.rpm pgdg 4.5.0 94.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel9.7.aarch64.rpm pgdg 4.5.0 94.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.5.0-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el9.aarch64.rpm pigsty 4.5.0 250.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/h3-pg_15-4.5.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 71.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.2.3-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 h3-pg_15 h3-pg_15-4.1.3-1PGDG.rhel9.aarch64.rpm pgdg 4.1.3 63.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/h3-pg_15-4.1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.3.x86_64.rpm pgdg 4.5.0 100.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 100.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.2.x86_64.rpm pgdg 4.5.0 99.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.1.x86_64.rpm pgdg 4.5.0 100.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.5.0-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el10.x86_64.rpm pigsty 4.5.0 259.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/h3-pg_15-4.5.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 73.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.2.3-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 h3-pg_15 h3-pg_15-4.2.2-1PGDG.rhel10.x86_64.rpm pgdg 4.2.2 71.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/h3-pg_15-4.2.2-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.3.aarch64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-5PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.2.aarch64.rpm pgdg 4.5.0 97.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-4PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 98.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-3PGDG.rhel10.1.aarch64.rpm pgdg 4.5.0 97.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.5.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.5.0-1PGSTY.el10.aarch64.rpm pigsty 4.5.0 256.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/h3-pg_15-4.5.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.2.3-4PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 72.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.2.3-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 h3-pg_15 h3-pg_15-4.2.2-1PGDG.rhel10.aarch64.rpm pgdg 4.2.2 71.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/h3-pg_15-4.2.2-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~bookworm_amd64.deb pigsty 4.5.0 234.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 52.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg12+3_amd64.deb pgdg 4.2.3 52.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg12+1_amd64.deb pgdg 4.2.3 52.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~bookworm_arm64.deb pigsty 4.5.0 225.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 51.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg12+3_arm64.deb pgdg 4.2.3 50.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg12+1_arm64.deb pgdg 4.2.3 50.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~trixie_amd64.deb pigsty 4.5.0 236.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 53.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg13+3_amd64.deb pgdg 4.2.3 53.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg13+1_amd64.deb pgdg 4.2.3 52.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~trixie_arm64.deb pigsty 4.5.0 229.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 51.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg13+3_arm64.deb pgdg 4.2.3 51.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg13+1_arm64.deb pgdg 4.2.3 51.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~jammy_amd64.deb pigsty 4.5.0 257.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 49.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg22.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg22.04+1_amd64.deb pgdg 4.2.3 48.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~jammy_arm64.deb pigsty 4.5.0 254.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg22.04+3_arm64.deb pgdg 4.2.3 46.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg22.04+1_arm64.deb pgdg 4.2.3 46.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~noble_amd64.deb pigsty 4.5.0 241.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg24.04+3_amd64.deb pgdg 4.2.3 48.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg24.04+1_amd64.deb pgdg 4.2.3 48.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~noble_arm64.deb pigsty 4.5.0 238.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg24.04+3_arm64.deb pgdg 4.2.3 47.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg24.04+1_arm64.deb pgdg 4.2.3 47.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~resolute_amd64.deb pigsty 4.5.0 242.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg26.04+3_amd64.deb pgdg 4.2.3 49.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg26.04+1_amd64.deb pgdg 4.2.3 49.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.5.0-1PGSTY~resolute_arm64.deb pigsty 4.5.0 238.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/h/h3-pg/postgresql-15-h3_4.5.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-5.pgdg26.04+3_arm64.deb pgdg 4.2.3 48.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-5.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-h3 postgresql-15-h3_4.2.3-4.pgdg26.04+1_arm64.deb pgdg 4.2.3 47.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/h/h3-pg/postgresql-15-h3_4.2.3-4.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_h3` using `pig build`:

```bash
pig build pkg pg_h3         # build RPM / DEB packages
```


## Install

You can install `pg_h3` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_h3
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_h3 -v 19  # PG 19
pig ext install -y pg_h3 -v 18  # PG 18
pig ext install -y pg_h3 -v 17  # PG 17
pig ext install -y pg_h3 -v 16  # PG 16
pig ext install -y pg_h3 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y h3-pg_19       # PG 19
dnf install -y h3-pg_18       # PG 18
dnf install -y h3-pg_17       # PG 17
dnf install -y h3-pg_16       # PG 16
dnf install -y h3-pg_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-h3   # PG 19
apt install -y postgresql-18-h3   # PG 18
apt install -y postgresql-17-h3   # PG 17
apt install -y postgresql-16-h3   # PG 16
apt install -y postgresql-15-h3   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "h3_postgis" CASCADE;  -- requires: h3, postgis, postgis_raster
```

## Usage

Sources:

- [4.5.0 PostGIS API](https://github.com/postgis/h3-pg/blob/v4.5.0/docs/api.md)
- [Dependencies and extension definition](https://github.com/postgis/h3-pg/blob/v4.5.0/h3_postgis/CMakeLists.txt)
- [4.5.0 migration SQL](https://github.com/postgis/h3-pg/blob/v4.5.0/h3_postgis/sql/updates/h3_postgis--4.2.3--4.5.0.sql)
- [4.5.0 release](https://github.com/postgis/h3-pg/releases/tag/v4.5.0)

`h3_postgis` bridges H3 cells with PostGIS geometry, geography, and raster. It requires `h3`, `postgis`, and `postgis_raster`, including for geometry-only use. Input geometries must use SRID 4326 with longitude, latitude coordinates; the functions do not reproject inputs.

### Convert Points and Cells

```sql
CREATE EXTENSION h3_postgis CASCADE;
SET h3.strict = true;

SELECT h3_latlng_to_cell(
    ST_SetSRID(ST_MakePoint(-122.0553238, 37.3615593), 4326), 9
);
SELECT h3_cell_to_geometry('85283473fffffff'::h3index);
SELECT h3_cell_to_boundary_geometry('85283473fffffff'::h3index);
```

Transform other coordinate systems to SRID 4326 with PostGIS before calling the H3 functions. Setting an SRID label alone does not transform coordinates.

### Core API

| Task | Functions |
| --- | --- |
| Point to cell | `h3_latlng_to_cell(geometry, integer)`, `h3_latlng_to_cell(geography, integer)` |
| Cell center | `h3_cell_to_geometry`, `h3_cell_to_geography` |
| Cell boundary | `h3_cell_to_boundary_geometry`, `h3_cell_to_boundary_geography` |
| Polygon coverage | `h3_polygon_to_cells`, `h3_cells_to_multi_polygon_geometry`, `h3_cells_to_multi_polygon_geography` |
| Continuous raster summaries | `h3_raster_summary`, `h3_raster_summary_stats_agg` |
| Categorical raster summaries | `h3_raster_class_summary`, `h3_raster_class_summary_item_agg` |

The geometry-to-resolution `@` operator also maps a location to an H3 cell. Validate polygon inputs with `ST_IsValid()`; repairs through `ST_MakeValid()` can change topology and produce geometry collections, so retain and review polygonal components before coverage calculations. Invalid polygons have undefined behavior.

### Summarize Raster Data

```sql
SELECT (summary).h3,
       (h3_raster_summary_stats_agg((summary).stats)).*
FROM (
    SELECT h3_raster_summary(rast, 8) AS summary
    FROM rasters
) AS r
GROUP BY (summary).h3;
```

The default summary chooses a method; explicit clip, centroid, and subpixel variants let you control how raster pixels are assigned to cells. Review the choice against raster resolution and the requested H3 resolution.

### Upgrade and Boundaries

```sql
ALTER EXTENSION h3 UPDATE TO '4.5.0';
ALTER EXTENSION h3_postgis UPDATE TO '4.5.0';
```

The base extension update performs affected btree rebuilds and distance-dependent refreshes, so plan its maintenance window before updating the companion. Version 4.5.0 fixes restricted-search-path maintenance on PostgreSQL 17+, expression-index dump/restore, and several geometry and polygonization errors. Both extension versions should match. Install the matching 4.5.0 package files before updating either extension.

`h3.extend_antimeridian` should normally remain false for planar overlays. Both extensions are relocatable; ensure the schemas containing H3 and PostGIS objects are visible when issuing unqualified SQL. Neither extension requires shared preloading.
