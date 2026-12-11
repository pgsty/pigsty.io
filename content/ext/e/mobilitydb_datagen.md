---
title: "mobilitydb_datagen"
linkTitle: "mobilitydb_datagen"
description: "MobilityDB random data generator functions"
weight: 1651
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
| [**`mobilitydb`**](/ext/e/mobilitydb) | `1.3.3` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1650  | [**`mobilitydb`**](/ext/e/mobilitydb) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 1651  | [**`mobilitydb_datagen`**](/ext/e/mobilitydb_datagen) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`mobilitydb`](/ext/e/mobilitydb) [`pgrouting`](/ext/e/pgrouting) [`faker`](/ext/e/faker) [`random`](/ext/e/random) [`h3`](/ext/e/h3) [`pg_polyline`](/ext/e/pg_polyline) [`dbt2`](/ext/e/dbt2) [`tsm_system_time`](/ext/e/tsm_system_time) [`tsm_system_rows`](/ext/e/tsm_system_rows) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> DataGen 1.3.3 ships fresh-install SQL only. MobilityDB 1.2 to 1.3 requires backup/restore.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.3` | {{< pgvers "19,18,17,16,15" >}} | `mobilitydb` | `mobilitydb` |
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


**Create Extension**:

```sql
CREATE EXTENSION "mobilitydb_datagen" CASCADE;  -- requires: mobilitydb
```

## Usage

Sources:

- [Version 1.3.3 data-generator manual](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/doc/data_generator.xml)
- [Extension control file](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/mobilitydb_datagen.in.control)
- [DataGen installation SQL generation](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/CMakeLists.txt)
- [Temporal generators](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/temporal/random_temporal.sql)
- [Temporal point generators](https://github.com/MobilityDB/MobilityDB/blob/8c8e047114e05baccdcfadf00e08d42b45347a7f/mobilitydb/datagen/geo/random_tpoint.sql)

`mobilitydb_datagen` 1.3.3 provides PL/pgSQL functions for generating synthetic PostgreSQL, PostGIS, and MobilityDB values. It is mainly useful for regression data, demos, and benchmark fixtures that need random temporal values or trajectories.

```sql
-- After the main MobilityDB extension is loaded:
CREATE EXTENSION mobilitydb_datagen;
```

### Generating Random Temporal Values

```sql
-- A random temporal float sequence.
SELECT random_tfloat_seq(
    -100.0, 100.0,                                  -- value bounds
    '2025-06-01 00:00+00', '2025-06-02 00:00+00',  -- time bounds
    10.0,                                           -- max value delta
    10,                                             -- max minutes between instants
    5, 10                                           -- min/max instants
);

-- Step interpolation instead of the default linear interpolation.
SELECT random_tfloat_seq(
    -100.0, 100.0,
    '2025-06-01 00:00+00', '2025-06-02 00:00+00',
    10.0, 10, 5, 10,
    false
);

-- A random temporal geometry point sequence.
SELECT asEWKT(
    random_tgeompoint_contseq(
        2.20, 2.50, 48.80, 48.95,                  -- x/y bounds
        '2025-06-01 08:00+00', '2025-06-01 18:00+00',
        0.02, 5, 20, 40,                           -- max delta, max minutes, min/max instants
        srid => 4326
    )
);
```

Other confirmed generator families include scalar helpers such as `random_bool`, `random_int`, `random_float`, `random_text`, and `random_timestamptz`; array, set, span, and range helpers; temporal helpers such as `random_tbool_inst`, `random_tint_discseq`, `random_tfloat_seq`, and `random_tfloat_seqset`; and spatial/temporal-point helpers such as `random_geom_point`, `random_geom_linestring`, `random_tgeompoint_contseq`, `random_tgeompoint_seqset`, `random_tgeogpoint_contseq`, and `random_tgeogpoint_seqset`.

### Generating Test Datasets

Create bulk test data for benchmarking trip queries:

```sql
CREATE TABLE trip_samples AS
SELECT
    vehicle_id,
    random_tgeompoint_contseq(
        2.20, 2.50, 48.80, 48.95,
        '2025-06-01 08:00+00', '2025-06-01 18:00+00',
        0.02, 5, 20, 40,
        srid => 4326
    ) AS trip
FROM generate_series(1, 1000) AS vehicle_id;
```

### Caveats

- The control file requires the main `mobilitydb` extension; `mobilitydb_datagen` is not standalone.
- MobilityDB ships `mobilitydb_datagen` `1.3.3` with a fresh-install SQL script. Upstream supplies no DataGen upgrade script from `1.3.2` to `1.3.3`. Build options determine which optional type families are available.
- Upstream docs intentionally omit detailed parameter lists for many generator functions and point users to the SQL source files for exact signatures.

The generator functions create synthetic values, not reproducible application datasets by default. Set a deliberate random seed when comparing runs, and review bounds, time zones, interpolation, and SRID for the workload.
