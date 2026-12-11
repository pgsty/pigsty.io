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
| [**`postgis`**](/ext/e/postgis) | `3.7.0` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license gpl20orlater" href="/ext/license#gpl20orlater">GPL-2.0-or-later</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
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
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-postgis-3 postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-19-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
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
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-postgis-3 postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-18-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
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
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-postgis-3 postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-17-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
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
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-postgis-3 postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-16-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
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
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb pgdg 3.7.0 1.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb pgdg 3.7.0 1.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-postgis-3 postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb pgdg 3.7.0 1.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgis/postgresql-15-postgis-3_3.7.0+dfsg-1.pgdg26.04+2_arm64.deb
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

Sources:

- [PostGIS 3.7 raster functions](https://postgis.net/docs/manual-3.7/RT_reference.html)
- [PostGIS 3.7.0 extension control](https://github.com/postgis/postgis/blob/3.7.0/extensions/postgis_raster/postgis_raster.control.in)
- [Raster loading and storage](https://postgis.net/docs/manual-3.7/using_raster_dataman.html)
- [Upstream raster reclassification fix](https://github.com/postgis/postgis/commit/ab5b0255a487b5859db3ce94636f46446158b379)
- [Upstream raster string handling fix](https://github.com/postgis/postgis/commit/54ee375b4d06d713d9524e9493a30f36eeac091d)

`postgis_raster` adds the `raster` type and SQL operations on gridded data. It depends on `postgis` and uses GDAL for raster input and output.

### Load a GeoTIFF

Connect to the destination database as an administrator to enable both extensions. This example uses a file already in EPSG:4326.

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_raster;
SELECT PostGIS_GDAL_Version();
```

```bash
raster2pgsql -s 4326 -t 100x100 -I -C -M elevation.tif public.dem | psql -X -v ON_ERROR_STOP=1 -d mydb
```

`raster2pgsql` writes SQL to standard output. The command creates a table of 100-by-100-pixel tiles, adds a spatial index and raster constraints, and analyzes the table. The SRID flag labels the input coordinates. Reproject the source first if its coordinates use a different system.

### Inspect pixels and statistics

```sql
SELECT rid, ST_Width(rast), ST_Height(rast), ST_NumBands(rast), ST_SRID(rast)
FROM public.dem ORDER BY rid LIMIT 5;

WITH sample AS (SELECT ST_SetSRID(ST_MakePoint(-73.985, 40.748), 4326) AS geom)
SELECT d.rid, ST_Value(d.rast, 1, s.geom) AS elevation
FROM public.dem AS d CROSS JOIN sample AS s
WHERE ST_Intersects(d.rast, s.geom);

SELECT rid, (ST_SummaryStats(rast, 1, true)).* FROM public.dem ORDER BY rid LIMIT 1;
```

The point and raster must have the same SRID. The statistics query skips NoData values and summarizes one tile. Use `ST_SummaryStatsAgg` for statistics over multiple tiles. `ST_Clip` crops a raster to a geometry, `ST_MapAlgebra` computes new pixel values, and `ST_AsGDALRaster` exports through an enabled GDAL driver.

### Maintenance

For deployments on the 3.7.0 line, verify that the installed raster library includes the upstream fixes for CVE-2026-144604 and CVE-2026-144605. Distributions can backport both fixes while retaining SQL version 3.7.0. Check the supplier's package revision or security notice when planning an update.
