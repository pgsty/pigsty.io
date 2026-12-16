---
title: "mobilitydb"
linkTitle: "mobilitydb"
description: "MobilityDB geospatial trajectory data management & analysis platform"
weight: 1650
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/MobilityDB/MobilityDB">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">MobilityDB/MobilityDB</div>
    <div class="ext-card__desc">https://github.com/MobilityDB/MobilityDB</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/mobilitydb-1.3.3.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">mobilitydb-1.3.3.tar.gz</div>
    <div class="ext-card__desc">mobilitydb-1.3.3.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`mobilitydb`**](/ext/e/mobilitydb) | `1.3.3` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1650  | [**`mobilitydb`**](/ext/e/mobilitydb) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 1651  | [**`mobilitydb_datagen`**](/ext/e/mobilitydb_datagen) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`postgis`](/ext/e/postgis) [`h3`](/ext/e/h3) [`pgrouting`](/ext/e/pgrouting) [`postgis`](/ext/e/postgis) [`pg_polyline`](/ext/e/pg_polyline) [`q3c`](/ext/e/q3c) [`pg_sphere`](/ext/e/pg_sphere) [`pointcloud`](/ext/e/pointcloud) [`pg_geohash`](/ext/e/pg_geohash) [`qdgc`](/ext/e/qdgc) [`pg_eviltransform`](/ext/e/pg_eviltransform) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`mobilitydb_datagen`](/ext/e/mobilitydb_datagen) |
{.ext-table .ext-table--rel}


> RPM fixes input mutation; 1.2 to 1.3 needs backup/restore.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.3` | {{< pgvers "19,18,17,16,15" >}} | `mobilitydb` | `postgis` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.3` | {{< pgvers "19,18,17,16,15" >}} | `mobilitydb_$v` | `postgis37_$v` |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-mobilitydb` | `postgresql-$v-postgis-3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el9.x86_64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el9.aarch64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el10.x86_64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| el10.aarch64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 |
| d12.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| d12.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| d13.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| d13.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u22.x86_64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 |
| u22.aarch64 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 1 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 | AVAIL PIGSTY 1.3.3 2 |
| u24.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u24.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u26.x86_64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
| u26.aarch64 | AVAIL PGDG 1.3.3 2 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 | AVAIL PGDG 1.3.3 4 |
@ el9.x86_64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 693.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/mobilitydb_19-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/mobilitydb_19-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 710.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/mobilitydb_19-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 mobilitydb_19 mobilitydb_19-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/mobilitydb_19-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 718.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 717.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 650.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 717.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 660.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 660.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 658.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 583.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 662.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-mobilitydb postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-19-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/mobilitydb_18-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 739.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/mobilitydb_18-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/mobilitydb_18-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/mobilitydb_18-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 709.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/mobilitydb_18-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 mobilitydb_18 mobilitydb_18-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/mobilitydb_18-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 717.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 716.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 717.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 650.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 650.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 717.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 718.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 660.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 660.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 660.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 657.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 619.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 663.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 582.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 624.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 624.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 582.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mobilitydb postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-18-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/mobilitydb_17-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 739.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/mobilitydb_17-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/mobilitydb_17-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/mobilitydb_17-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 709.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/mobilitydb_17-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 mobilitydb_17 mobilitydb_17-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/mobilitydb_17-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 717.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 716.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 716.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 650.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 649.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 717.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 716.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 660.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 660.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 659.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb pgdg 1.2.0 574.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 656.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u22.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb pgdg 1.2.0 535.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 619.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 662.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 581.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 623.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 624.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 581.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mobilitydb postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-17-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/mobilitydb_16-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 739.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/mobilitydb_16-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/mobilitydb_16-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/mobilitydb_16-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 709.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/mobilitydb_16-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 mobilitydb_16 mobilitydb_16-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/mobilitydb_16-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 716.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 717.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 716.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 649.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 649.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 717.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 718.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 716.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 659.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 660.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 660.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb pgdg 1.2.0 574.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 663.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u22.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb pgdg 1.2.0 535.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 665.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 619.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 663.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 581.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 624.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 662.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 623.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 622.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 581.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mobilitydb postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-16-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el8.x86_64.rpm pigsty 1.3.3 791.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/mobilitydb_15-1.3.3-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el8.aarch64.rpm pigsty 1.3.3 738.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/mobilitydb_15-1.3.3-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el9.x86_64.rpm pigsty 1.3.3 692.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/mobilitydb_15-1.3.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el9.aarch64.rpm pigsty 1.3.3 678.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/mobilitydb_15-1.3.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el10.x86_64.rpm pigsty 1.3.3 708.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/mobilitydb_15-1.3.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 mobilitydb_15 mobilitydb_15-1.3.3-2PGSTY.el10.aarch64.rpm pigsty 1.3.3 684.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/mobilitydb_15-1.3.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb pgdg 1.3.3 717.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb pigsty 1.3.3 716.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_amd64.deb
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb pgdg 1.3.2 716.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb pgdg 1.3.1 716.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb pgdg 1.3.3 649.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb pigsty 1.3.3 649.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~bookworm_arm64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb pgdg 1.3.2 649.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb pgdg 1.3.1 649.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb pgdg 1.3.3 718.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb pigsty 1.3.3 718.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_amd64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb pgdg 1.3.2 717.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb pgdg 1.3.1 717.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb pgdg 1.3.3 661.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb pigsty 1.3.3 659.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~trixie_arm64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb pgdg 1.3.2 659.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb pgdg 1.3.1 659.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb pigsty 1.3.3 667.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_amd64.deb
@ u22.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb pgdg 1.2.0 573.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb pigsty 1.3.3 657.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~jammy_arm64.deb
@ u22.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb pgdg 1.2.0 536.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.2.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb pgdg 1.3.3 620.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb pigsty 1.3.3 663.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_amd64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb pgdg 1.3.2 619.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb pgdg 1.3.1 618.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb pgdg 1.3.3 582.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb pigsty 1.3.3 661.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~noble_arm64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb pgdg 1.3.2 582.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb pgdg 1.3.1 581.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb pgdg 1.3.3 623.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb pigsty 1.3.3 661.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_amd64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb pgdg 1.3.2 623.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb pgdg 1.3.1 622.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb pgdg 1.3.3 582.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb pigsty 1.3.3 650.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.3-2PGSTY~resolute_arm64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb pgdg 1.3.2 584.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.2-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mobilitydb postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb pgdg 1.3.1 581.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mobilitydb/postgresql-15-mobilitydb_1.3.1-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `mobilitydb` using `pig build`:

```bash
pig build pkg mobilitydb         # build RPM / DEB packages
```


## Install

You can install `mobilitydb` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install mobilitydb
```

```bash {tab="pig" value="pig"}
pig ext install -y mobilitydb -v 19  # PG 19
pig ext install -y mobilitydb -v 18  # PG 18
pig ext install -y mobilitydb -v 17  # PG 17
pig ext install -y mobilitydb -v 16  # PG 16
pig ext install -y mobilitydb -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y mobilitydb_19       # PG 19
dnf install -y mobilitydb_18       # PG 18
dnf install -y mobilitydb_17       # PG 17
dnf install -y mobilitydb_16       # PG 16
dnf install -y mobilitydb_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-mobilitydb   # PG 19
apt install -y postgresql-18-mobilitydb   # PG 18
apt install -y postgresql-17-mobilitydb   # PG 17
apt install -y postgresql-16-mobilitydb   # PG 16
apt install -y postgresql-15-mobilitydb   # PG 15
```


Follow the usage guide to load or enable this extension and check whether a restart is required.


**Create Extension**:

```sql
CREATE EXTENSION "mobilitydb" CASCADE;  -- requires: postgis
```

## Usage

Sources:

- [1.3.3 release](https://github.com/MobilityDB/MobilityDB/releases/tag/v1.3.3)
- [mobilitydb--1.3.2--1.3.3.sql](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/sql/mobilitydb--1.3.2--1.3.3.sql)

- [1.3.2 release](https://github.com/MobilityDB/MobilityDB/releases/tag/v1.3.2)
- [1.3.1 to 1.3.2 SQL migration](https://github.com/MobilityDB/MobilityDB/blob/v1.3.2/mobilitydb/sql/mobilitydb--1.3.1--1.3.2.sql)
- [MobilityDB v1.3.1 README](https://github.com/MobilityDB/MobilityDB/blob/v1.3.1/README.md)
- [Extension control file](https://github.com/MobilityDB/MobilityDB/blob/v1.3.1/mobilitydb/sql/mobilitydb.in.control)
- [Version 1.3 migration manual](https://github.com/MobilityDB/MobilityDB/blob/v1.3.1/doc/introduction.xml)
- [Temporal spatial API](https://github.com/MobilityDB/MobilityDB/blob/v1.3.1/doc/temporal_spatial_p1.xml)
- [Version 1.3.1 release and upgrade](https://github.com/MobilityDB/MobilityDB/releases/tag/v1.3.1)
- [1.3.0 to 1.3.1 SQL migration](https://github.com/MobilityDB/MobilityDB/blob/v1.3.1/mobilitydb/sql/mobilitydb--1.3.0--1.3.1.sql)

`mobilitydb` 1.3.3 extends PostgreSQL and PostGIS with temporal values and moving-object trajectories. It supports storing changing attributes, reconstructing positions at a timestamp, and indexing space-time bounds. The 1.3.2 patch corrects date-span-set intersection results and extension installation on PostgreSQL 18.7 and the corresponding minor releases.

### Enable the Extension

The release requires PostgreSQL 14 or later and PostGIS 3 or later; it also adds PostgreSQL 19 build support. Package availability is tracked separately. Upstream requires loading the matching PostGIS library and recommends this lock allocation:

```conf
shared_preload_libraries = 'postgis-3'
max_locks_per_transaction = 128
```

Append the PostGIS library to the existing preload list, restart PostgreSQL, and enable both extensions in the target database with an authorized administrative role:

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION mobilitydb;
```

### Store and Query a Trajectory

The example uses projected coordinates and complete UTC timestamps. Choose the coordinate reference system appropriate for the application; geographic coordinates require different distance semantics.

```sql
CREATE TABLE trips (
    trip_id bigint PRIMARY KEY,
    trip tgeompoint NOT NULL
);

INSERT INTO trips VALUES (
    1,
    tgeompoint 'SRID=3857;[Point(0 0)@2026-01-01 08:00:00+00,
                         Point(1000 0)@2026-01-01 09:00:00+00]'
);

SELECT valueAtTimestamp(trip, '2026-01-01 08:30:00+00'),
       ST_AsText(trajectory(trip)),
       length(trip),
       speed(trip)
FROM trips;

CREATE INDEX trips_space_time_idx ON trips USING gist (trip);

SELECT trip_id
FROM trips
WHERE trip && stbox(
    ST_MakeEnvelope(-100, -100, 1100, 100, 3857),
    tstzspan '[2026-01-01 08:00:00+00, 2026-01-01 09:00:00+00]'
);
```

The bounding-box operator supplies an indexable filter. Apply the appropriate exact temporal or spatial predicate afterward when bounding overlap is insufficient.

### Type and Function Index

- `tbool`, `tint`, `tfloat`, and `ttext`: time-varying scalar values.
- `tgeompoint` and `tgeogpoint`: moving geometry or geography points; `tnpoint` represents a network point when that optional family is built.
- `tgeometry` and `tgeography`: arbitrary changing spatial values with discrete or step interpolation.
- `tcbuffer`, `tpose`, and `trgeometry`: optional experimental spatial families in the 1.3 line; do not assume every build contains them.
- Instant, sequence, and sequence-set representations describe one timestamp, one sequence, or multiple non-overlapping sequences. Linear interpolation is type-dependent.
- `valueAtTimestamp`, `startTimestamp`, `endTimestamp`, and `duration`: inspect temporal extent and values.
- `atTime` and `atGeometry`: restrict values to a time domain or geometry.
- `trajectory`, `length`, and `speed`: inspect the spatial path and motion.
- `twAvg` and `tUnion`: time-weighted summaries and temporal aggregation.
- GiST and SP-GiST operator classes accelerate supported temporal and space-time bounding queries.

### Upgrade and Safety Boundaries

Version 1.3.3 fixes PostgreSQL 19 compilation, memory retained during temporal aggregate merging, GiST exclusion-constraint checking and the maximum x coordinate of poses. Its SQL surface is unchanged from 1.3.2; the supplied upgrade only advances the extension version.

Install the new library and SQL files, then update each database:

```sql
ALTER EXTENSION mobilitydb UPDATE TO '1.3.3';
SELECT extversion FROM pg_extension WHERE extname = 'mobilitydb';
```

- Version 1.3.2 replaces `* (datespanset, date)` and `span_intersection(datespanset, date)` with definitions returning `datespanset`, matching the actual computed value and the commutator. Review dependencies on these objects before updating. Update before making a dump for restoration on PostgreSQL 18.7: older definitions fail during extension creation there.
- Version 1.3.1 fixes CVE-2026-102639: malformed WKB temporal, set, or span input could read beyond the input buffer and crash a backend. The SQL migration alone does not replace the vulnerable library; reconnect or restart processes that loaded the older binary.
- The earlier 1.3.0-to-1.3.1 migration removes five same-base-type `<->` operators and their `set_distance` functions because they conflict with operators supplied by `btree_gist`. Review dependent objects before updating and use the appropriate `btree_gist` operators where needed.
- Upgrading from the 1.2 line to 1.3 changes the temporal binary format and requires the upstream backup-and-restore procedure. An in-place 1.3.0-to-1.3.1 SQL update does not replace that major-line migration.
- Coordinate systems, interpolation, gaps, inclusive bounds, and units affect results. Validate them against the data model rather than treating every trajectory as a continuous geographical line.
