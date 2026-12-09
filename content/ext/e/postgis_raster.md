---
title: "postgis_raster"
linkTitle: "postgis_raster"
description: "PostGIS raster types and functions"
weight: 1502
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

| **Related** | [`postgis`](/ext/e/postgis) [`pgh_raster`](/ext/e/pgh_raster) [`pointcloud`](/ext/e/pointcloud) [`ogr_fdw`](/ext/e/ogr_fdw) [`pgrouting`](/ext/e/pgrouting) [`q3c`](/ext/e/q3c) [`h3`](/ext/e/h3) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`h3_postgis`](/ext/e/h3_postgis) [`pgh_hgm`](/ext/e/pgh_hgm) [`pgh_raster`](/ext/e/pgh_raster) |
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
CREATE EXTENSION "postgis_raster" CASCADE;  -- requires: postgis
```




## Usage

> [PostGIS Raster: Raster data support for PostGIS](https://github.com/postgis/postgis)

PostGIS Raster extends PostGIS with support for raster (gridded) data stored directly in PostgreSQL. It enables raster analysis, raster/vector interaction, and map algebra operations within SQL.

- [Raster Reference](https://postgis.net/docs/RT_reference.html)

### Setup

```sql
CREATE EXTENSION postgis_raster;
```

--------

## Loading Raster Data

The `raster2pgsql` command-line tool imports raster files (GeoTIFF, etc.) into PostgreSQL:

```bash
# Load a GeoTIFF as tiled 100x100 rasters, create spatial index, use COPY
raster2pgsql -s 4326 -t 100x100 -I -C -M elevation.tif public.dem | psql mydb

# Append to existing table
raster2pgsql -s 4326 -t 100x100 -a more_data.tif public.dem | psql mydb
```

Key flags:
- `-s <srid>` -- Set the SRID
- `-t <width>x<height>` -- Tile the raster into chunks
- `-I` -- Create a spatial GiST index
- `-C` -- Apply raster constraints
- `-M` -- Vacuum analyze after loading

--------

## Querying Raster Data

### Raster Metadata

```sql
-- Get raster dimensions and pixel size
SELECT rid,
    ST_Width(rast) AS width,
    ST_Height(rast) AS height,
    ST_ScaleX(rast) AS pixel_size_x,
    ST_ScaleY(rast) AS pixel_size_y,
    ST_NumBands(rast) AS bands,
    ST_SRID(rast) AS srid
FROM dem LIMIT 5;
```

### Pixel Values

```sql
-- Get the value at a specific point
SELECT ST_Value(rast, ST_SetSRID(ST_MakePoint(-73.985, 40.748), 4326)) AS elevation
FROM dem
WHERE ST_Intersects(rast, ST_SetSRID(ST_MakePoint(-73.985, 40.748), 4326));

-- Get value at column/row position (band 1)
SELECT ST_Value(rast, 1, 10, 20) FROM dem WHERE rid = 1;
```

### Band Statistics

```sql
SELECT (ST_SummaryStats(rast)).*
FROM dem WHERE rid = 1;
-- Returns: count, sum, mean, stddev, min, max
```

--------

## Raster Processing

### Clipping Rasters by Vector Geometry

```sql
-- Clip raster to a polygon boundary
SELECT ST_Clip(rast, geom) AS clipped_rast
FROM dem, boundaries
WHERE ST_Intersects(rast, geom);
```

### Map Algebra

Apply pixel-by-pixel operations:

```sql
-- Single-raster map algebra: classify elevation
SELECT ST_MapAlgebra(rast, 1, NULL,
    'CASE WHEN [rast] > 100 THEN 1 WHEN [rast] > 50 THEN 2 ELSE 3 END') AS classified
FROM dem;

-- Two-raster map algebra: difference between two DEMs
SELECT ST_MapAlgebra(a.rast, 1, b.rast, 1, '[rast1] - [rast2]') AS diff
FROM dem_old a, dem_new b
WHERE ST_Intersects(a.rast, b.rast);
```

### Raster/Vector Interaction

```sql
-- Convert raster pixels to vector points
SELECT (ST_PixelAsPoints(rast)).*
FROM dem WHERE rid = 1;

-- Convert raster to polygons (one per unique value)
SELECT (ST_DumpAsPolygons(rast)).*
FROM dem WHERE rid = 1;

-- Intersect raster with vector and get values
SELECT p.name, ST_Value(d.rast, p.geom) AS elevation
FROM dem d, points p
WHERE ST_Intersects(d.rast, p.geom);
```

### Resampling and Reprojection

```sql
-- Resample to a different pixel size
SELECT ST_Rescale(rast, 0.001, -0.001) FROM dem;

-- Reproject to a different SRID
SELECT ST_Transform(rast, 3857) FROM dem;
```

--------

## Exporting Rasters

```sql
-- Export as GeoTIFF (binary)
SELECT ST_AsTIFF(rast) FROM dem WHERE rid = 1;

-- Export as PNG
SELECT ST_AsPNG(rast) FROM dem WHERE rid = 1;

-- Export as JPEG
SELECT ST_AsJPEG(rast) FROM dem WHERE rid = 1;
```
