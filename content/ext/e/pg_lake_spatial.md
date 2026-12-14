---
title: "pg_lake_spatial"
linkTitle: "pg_lake_spatial"
description: "Adds geospatial file-format and spatial-function support to pg_lake through PostGIS and GDAL-backed workflows."
weight: 2569
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_spatial">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">main/pg_lake_spatial</div>
    <div class="ext-card__desc">https://github.com/Snowflake-Labs/pg_lake/tree/main/pg_lake_spatial</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_lake-3.7.4.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_lake-3.7.4.tar.gz</div>
    <div class="ext-card__desc">pg_lake-3.7.4.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_lake`**](/ext/e/pg_lake) | `3.7` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2560  | [**`pg_lake`**](/ext/e/pg_lake) | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `lake` |
| 2561  | [**`pg_extension_base`**](/ext/e/pg_extension_base) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `extension_base` |
| 2562  | [**`pg_extension_updater`**](/ext/e/pg_extension_updater) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `extension_updater` |
| 2563  | [**`pg_map`**](/ext/e/pg_map) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `map_type` |
| 2564  | [**`pg_lake_engine`**](/ext/e/pg_lake_engine) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `__lake__internal__nsp__` |
| 2565  | [**`pg_lake_iceberg`**](/ext/e/pg_lake_iceberg) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `lake_iceberg` |
| 2566  | [**`pg_lake_table`**](/ext/e/pg_lake_table) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `__pg_lake_table_writes` |
| 2567  | [**`pg_lake_copy`**](/ext/e/pg_lake_copy) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
| 2569  | [**`pg_lake_spatial`**](/ext/e/pg_lake_spatial) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **Related** | [`pg_lake`](/ext/e/pg_lake) [`postgis`](/ext/e/postgis) [`postgis`](/ext/e/postgis) [`qdgc`](/ext/e/qdgc) [`pg_geohash`](/ext/e/pg_geohash) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires DuckDB spatial plugin.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7` | {{< pgvers "19,18,17,16" >}} | `pg_lake` | `pg_lake`, `postgis` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.4` | {{< pgvers "19,18,17,16" >}} | `pg_lake_spatial_$v` | `pg_lake_$v`, `postgis3_$v` |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.7.4` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-lake-spatial` | `postgresql-$v-pg-lake`, `postgresql-$v-postgis-3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | AVAIL PIGSTY 3.7.4 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lake_spatial_19-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lake_spatial_19-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lake_spatial_19-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_lake_spatial_19 pg_lake_spatial_19-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lake_spatial_19-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-lake-spatial postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-19-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
@ el9.x86_64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lake_spatial_18-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lake_spatial_18-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lake_spatial_18-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_lake_spatial_18 pg_lake_spatial_18-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lake_spatial_18-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-lake-spatial postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-18-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
@ el9.x86_64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lake_spatial_17-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lake_spatial_17-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lake_spatial_17-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_lake_spatial_17 pg_lake_spatial_17-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lake_spatial_17-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-lake-spatial postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-17-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
@ el9.x86_64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el9.x86_64.rpm pigsty 3.7.4 23.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lake_spatial_16-3.7.4-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el9.aarch64.rpm pigsty 3.7.4 23.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lake_spatial_16-3.7.4-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el10.x86_64.rpm pigsty 3.7.4 23.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lake_spatial_16-3.7.4-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_lake_spatial_16 pg_lake_spatial_16-3.7.4-2PGSTY.el10.aarch64.rpm pigsty 3.7.4 23.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lake_spatial_16-3.7.4-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb pigsty 3.7.4 16.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb pigsty 3.7.4 16.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb pigsty 3.7.4 17.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb pigsty 3.7.4 17.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb pigsty 3.7.4 17.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb pigsty 3.7.4 17.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb pigsty 3.7.4 17.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-lake-spatial postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb pigsty 3.7.4 17.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lake/postgresql-16-pg-lake-spatial_3.7.4-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_lake` using `pig build`:

```bash
pig build pkg pg_lake         # build RPM / DEB packages
```


## Install

You can install `pg_lake` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_lake
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_lake -v 19  # PG 19
pig ext install -y pg_lake -v 18  # PG 18
pig ext install -y pg_lake -v 17  # PG 17
pig ext install -y pg_lake -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_lake_spatial_19       # PG 19
dnf install -y pg_lake_spatial_18       # PG 18
dnf install -y pg_lake_spatial_17       # PG 17
dnf install -y pg_lake_spatial_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-lake-spatial   # PG 19
apt install -y postgresql-18-pg-lake-spatial   # PG 18
apt install -y postgresql-17-pg-lake-spatial   # PG 17
apt install -y postgresql-16-pg-lake-spatial   # PG 16
```


**Preload**:

```ini
shared_preload_libraries = 'pg_extension_base'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_lake_spatial" CASCADE;  -- requires: pg_lake, postgis
```

## Usage

Sources:

- [pg_lake_spatial.control](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pg_lake_spatial/pg_lake_spatial.control)
- [docs/spatial.md](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/docs/spatial.md)
- [pgduck_server](https://github.com/Snowflake-Labs/pg_lake/blob/v3.7.4/pgduck_server/README.md)

`pg_lake_spatial` connects `pg_lake` analytics tables to PostGIS geometry and DuckDB spatial/GDAL readers. It can infer schemas from spatial files, query remote GeoParquet or GeoJSON directly, and load supported files into regular analytics tables. It requires both `pg_lake` and `postgis`.

For PostgreSQL 16–19, release 3.7.4 packages the spatial module separately as `pg_lake_spatial_N` (RPM) or `postgresql-N-pg-lake-spatial` (DEB). Replace N with the PostgreSQL major. It depends on the same upstream version of the main package and on PostGIS. The SQL version is 3.7.

Add `pg_extension_base` to `shared_preload_libraries` and restart PostgreSQL. Start the matching `pgduck_server`. For offline operation, populate the server’s extension cache with `spatial.duckdb_extension` for its DuckDB version and platform. The spatial subpackage does not bundle this plugin.

### Core Workflow

Create the dependency chain, then define a foreign table whose columns are inferred from a remote file:

```sql
CREATE EXTENSION IF NOT EXISTS pg_extension_updater CASCADE;
CREATE EXTENSION IF NOT EXISTS pg_lake CASCADE;
CREATE EXTENSION pg_lake_spatial CASCADE;

CREATE FOREIGN TABLE world ()
SERVER pg_lake
OPTIONS (path 's3://my-bucket/world.parquet');

SELECT ST_GeometryType(geom), count(*)
FROM world
GROUP BY 1;
```

For a persisted copy, create a regular analytics table with `load_from = '...'` or use `COPY` as described by `pg_lake`. For GDAL-supported archives, set the documented `format 'gdal'` and, where needed, `zip_path` options.

### Formats and Execution

The extension covers GeoParquet, GeoJSON/GeoJSONSeq, WKB/WKT, and formats readable through GDAL. Spatial expressions that DuckDB can execute are pushed into the analytics engine; unsupported or semantically incompatible operations fall back to PostGIS in PostgreSQL.

### Caveats

GeoParquet support currently expects WKB geometry. GDAL assets may be downloaded and cached, so remote access needs working network/object-store credentials and predictable cache storage. Writing through GDAL is not supported. Analytics tables can report SRID `0`; clients such as QGIS may need an explicit SRID assignment.

Spatial pushdown is incomplete. A fallback to PostGIS is correct but can add transfer and execution overhead, and joins between unlike table types can be less efficient. Verify plans and results for every important function, keep both dependencies at compatible versions, and benchmark with representative file sizes and coordinate systems.
