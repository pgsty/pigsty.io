---
title: "postgis_topology"
linkTitle: "postgis_topology"
description: "PostGIS topology spatial types and functions"
weight: 1501
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://git.osgeo.org/gitea/postgis/postgis">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">https://git.osgeo.org/gitea/postgis/postgis</div>
    <div class="ext-card__desc">https://git.osgeo.org/gitea/postgis/postgis</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/postgis-3.7.0.tar.gz postgis-3.7.0-en.pdf postgis37-filter-requires-perl-Pg.sh">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">postgis-3.7.0.tar.gz postgis-3.7.0-en.pdf postgis37-filter-requires-perl-Pg.sh</div>
    <div class="ext-card__desc">postgis-3.7.0.tar.gz postgis-3.7.0-en.pdf postgis37-filter-requires-perl-Pg.sh</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`postgis`**](/ext/e/postgis) | `3.7.0` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1500  | [**`postgis`**](/ext/e/postgis) | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 1501  | [**`postgis_topology`**](/ext/e/postgis_topology) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `topology` |
| 1502  | [**`postgis_raster`**](/ext/e/postgis_raster) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 1503  | [**`postgis_sfcgal`**](/ext/e/postgis_sfcgal) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`postgis`](/ext/e/postgis) [`pgrouting`](/ext/e/pgrouting) [`h3`](/ext/e/h3) [`qdgc`](/ext/e/qdgc) [`q3c`](/ext/e/q3c) [`mobilitydb`](/ext/e/mobilitydb) [`pg_polyline`](/ext/e/pg_polyline) [`pg_geohash`](/ext/e/pg_geohash) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Pigsty fills EL8 gaps.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.7.0` | {{< pgvers "19,18,17,16,15" >}} | `postgis` | `postgis` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.7.0` | {{< pgvers "19,18,17,16,15" >}} | `postgis37_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.7.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-postgis-3` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 | AVAIL PIGSTY 3.7.0 1 |
| el9.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| el9.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| el10.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| el10.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 | AVAIL PGDG 3.7.0 11 |
| d12.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| d12.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| d13.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| d13.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u22.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u22.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u24.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u24.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u26.x86_64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
| u26.aarch64 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 | AVAIL PGDG 3.7.0 3 |
@ el9.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/postgis37_19-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/postgis37_19-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/postgis37_19-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/postgis37_19-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/postgis37_19-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/postgis37_19-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/postgis37_19-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/postgis37_19-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/postgis37_19-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/postgis37_19-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/postgis37_19-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 postgis37_19 postgis37_19-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/postgis37_19-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgis37_18-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgis37_18-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgis37_18 postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgis37_18-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgis37_17-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgis37_17-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgis37_17 postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgis37_17-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgis37_16-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgis37_16-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgis37_16 postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgis37_16-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGSTY.el8.x86_64.rpm pigsty 3.7.0 5.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgis37_15-3.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGSTY.el8.aarch64.rpm pigsty 3.7.0 5.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgis37_15-3.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.7.0 3.3MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.3MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.3MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.3MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.3MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.3MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.3MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc3_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-rc1_5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgis37_15 postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm pgdg 3.7.0 3.2MiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgis37_15-3.7.0-beta2_2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `postgis` using `pig build`:

```bash
pig build pkg postgis         # build RPM / DEB packages
```


## Install

You can install `postgis` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install postgis
```

```bash {tab="pig" value="pig"}
pig ext install -y postgis -v 19  # PG 19
pig ext install -y postgis -v 18  # PG 18
pig ext install -y postgis -v 17  # PG 17
pig ext install -y postgis -v 16  # PG 16
pig ext install -y postgis -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postgis37_19       # PG 19
dnf install -y postgis37_18       # PG 18
dnf install -y postgis37_17       # PG 17
dnf install -y postgis37_16       # PG 16
dnf install -y postgis37_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-postgis-3   # PG 19
apt install -y postgresql-18-postgis-3   # PG 18
apt install -y postgresql-17-postgis-3   # PG 17
apt install -y postgresql-16-postgis-3   # PG 16
apt install -y postgresql-15-postgis-3   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "postgis_topology" CASCADE;  -- requires: postgis
```




## Usage

> [PostGIS Topology: Topological data model support for PostGIS](https://github.com/postgis/postgis)

PostGIS Topology implements the SQL/MM topology model for PostgreSQL. It represents spatial data as a graph of nodes, edges, and faces, ensuring that shared boundaries are stored only once and geometric consistency is enforced.

- [Topology Reference](https://postgis.net/docs/Topology.html)

### Setup

```sql
CREATE EXTENSION postgis_topology;
```

This creates the `topology` schema with management tables and functions.

--------

## Creating a Topology

A topology is a named schema with a defined SRID and tolerance for snapping:

```sql
-- Create a topology named 'city_topo' with SRID 4326 and 0.00001 degree tolerance
SELECT topology.CreateTopology('city_topo', 4326, 0.00001);
```

List all topologies:

```sql
SELECT * FROM topology.topology;
```

--------

## Building Topology Primitives

### Adding Edges

Edges are the fundamental building blocks. Nodes are created automatically at edge endpoints.

```sql
-- Add isolated nodes
SELECT topology.ST_AddIsoNode('city_topo', NULL, ST_Point(-73.98, 40.75));

-- Add an edge between two points (creates nodes if needed)
SELECT topology.ST_AddEdgeModFace('city_topo',
    ST_MakeLine(ST_Point(-73.99, 40.74), ST_Point(-73.98, 40.74)));

SELECT topology.ST_AddEdgeModFace('city_topo',
    ST_MakeLine(ST_Point(-73.98, 40.74), ST_Point(-73.98, 40.75)));

SELECT topology.ST_AddEdgeModFace('city_topo',
    ST_MakeLine(ST_Point(-73.98, 40.75), ST_Point(-73.99, 40.75)));

SELECT topology.ST_AddEdgeModFace('city_topo',
    ST_MakeLine(ST_Point(-73.99, 40.75), ST_Point(-73.99, 40.74)));
```

### Inspecting Primitives

```sql
-- List nodes
SELECT node_id, ST_AsText(geom) FROM city_topo.node;

-- List edges
SELECT edge_id, ST_AsText(geom) FROM city_topo.edge_data;

-- List faces (face_id 0 is the universal face)
SELECT face_id, ST_AsText(mbr) FROM city_topo.face;

-- Get the geometry of a face
SELECT topology.ST_GetFaceGeometry('city_topo', 1);
```

--------

## TopoGeometry

A TopoGeometry is a spatial object defined by references to topology primitives rather than coordinates. This ensures shared boundaries stay consistent.

### Creating a TopoGeometry Layer

```sql
-- Create a table with a topogeometry column
CREATE TABLE city_topo.blocks (
    id serial PRIMARY KEY,
    name text
);

-- Register a topogeometry column (returns a layer_id)
SELECT topology.AddTopoGeometryColumn('city_topo', 'city_topo', 'blocks', 'topo', 'POLYGON');
```

### Assigning TopoGeometry Values

```sql
-- Create a TopoGeometry from a regular geometry (snaps to existing topology)
INSERT INTO city_topo.blocks (name, topo) VALUES
    ('Block A', topology.toTopoGeom(
        ST_GeomFromText('POLYGON((-73.99 40.74,-73.98 40.74,-73.98 40.75,-73.99 40.75,-73.99 40.74))', 4326),
        'city_topo', 1));

-- Convert a TopoGeometry back to a regular geometry
SELECT name, topo::geometry FROM city_topo.blocks;
```

### Validating Topology

```sql
-- Validate the entire topology
SELECT * FROM topology.ValidateTopology('city_topo');

-- Check for topology errors
SELECT error FROM topology.ValidateTopology('city_topo')
WHERE error IS NOT NULL;
```

--------

## Cleanup

```sql
-- Drop a topology and all its objects
SELECT topology.DropTopology('city_topo');
```
