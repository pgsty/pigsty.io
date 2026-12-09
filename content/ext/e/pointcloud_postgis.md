---
title: "pointcloud_postgis"
linkTitle: "pointcloud_postgis"
description: "integration for pointcloud LIDAR data and PostGIS geometry data"
weight: 1521
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgpointcloud/pointcloud">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgpointcloud/pointcloud</div>
    <div class="ext-card__desc">https://github.com/pgpointcloud/pointcloud</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pointcloud-1.2.5.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pointcloud-1.2.5.tar.gz</div>
    <div class="ext-card__desc">pointcloud-1.2.5.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pointcloud`**](/ext/e/pointcloud) | `1.2.5` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1520  | [**`pointcloud`**](/ext/e/pointcloud) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 1521  | [**`pointcloud_postgis`**](/ext/e/pointcloud_postgis) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`postgis`](/ext/e/postgis) [`pointcloud`](/ext/e/pointcloud) [`postgis_raster`](/ext/e/postgis_raster) [`pgh_raster`](/ext/e/pgh_raster) [`ogr_fdw`](/ext/e/ogr_fdw) [`pgrouting`](/ext/e/pgrouting) [`q3c`](/ext/e/q3c) [`h3`](/ext/e/h3) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.5` | {{< pgvers "19,18,17,16,15" >}} | `pointcloud` | `postgis`, `pointcloud` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.5` | {{< pgvers "19,18,17,16,15" >}} | `pointcloud_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pointcloud` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| el9.x86_64 | AVAIL PGDG 1.2.5 4 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 |
| el9.aarch64 | AVAIL PGDG 1.2.5 4 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 |
| el10.x86_64 | AVAIL PGDG 1.2.5 4 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 |
| el10.aarch64 | AVAIL PGDG 1.2.5 4 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 | AVAIL PGDG 1.2.5 7 |
| d12.x86_64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| d12.aarch64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| d13.x86_64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| d13.aarch64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| u22.x86_64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| u22.aarch64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| u24.x86_64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| u24.aarch64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| u26.x86_64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
| u26.aarch64 | AVAIL PGDG 1.2.5 2 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 | AVAIL PGDG 1.2.5 3 |
@ el9.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel9.9.x86_64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pointcloud_19-1.2.5-11PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pointcloud_19-1.2.5-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pointcloud_19-1.2.5-11PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-1PGSTY.el9.x86_64.rpm pigsty 1.2.5 112.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pointcloud_19-1.2.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel9.9.aarch64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pointcloud_19-1.2.5-11PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pointcloud_19-1.2.5-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pointcloud_19-1.2.5-11PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-1PGSTY.el9.aarch64.rpm pigsty 1.2.5 111.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pointcloud_19-1.2.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel10.3.x86_64.rpm pgdg 1.2.5 71.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pointcloud_19-1.2.5-11PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 71.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pointcloud_19-1.2.5-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 71.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pointcloud_19-1.2.5-11PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pointcloud_19 pointcloud_19-1.2.5-1PGSTY.el10.x86_64.rpm pigsty 1.2.5 113.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pointcloud_19-1.2.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel10.3.aarch64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pointcloud_19-1.2.5-11PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pointcloud_19-1.2.5-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-11PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pointcloud_19-1.2.5-11PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pointcloud_19 pointcloud_19-1.2.5-1PGSTY.el10.aarch64.rpm pigsty 1.2.5 112.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pointcloud_19-1.2.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg12+1_amd64.deb pgdg 1.2.5 98.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~bookworm_amd64.deb pigsty 1.2.5 97.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg12+1_arm64.deb pgdg 1.2.5 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~bookworm_arm64.deb pigsty 1.2.5 95.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg13+1_amd64.deb pgdg 1.2.5 98.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~trixie_amd64.deb pigsty 1.2.5 98.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg13+1_arm64.deb pgdg 1.2.5 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~trixie_arm64.deb pigsty 1.2.5 95.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb pgdg 1.2.5 98.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~jammy_amd64.deb pigsty 1.2.5 105.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb pgdg 1.2.5 95.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~jammy_arm64.deb pigsty 1.2.5 104.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~noble_amd64.deb pigsty 1.2.5 102.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~noble_arm64.deb pigsty 1.2.5 102.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~resolute_amd64.deb pigsty 1.2.5 101.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb pgdg 1.2.5 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pointcloud postgresql-19-pointcloud_1.2.5-1PGSTY~resolute_arm64.deb pigsty 1.2.5 101.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpointcloud/postgresql-19-pointcloud_1.2.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 69.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pointcloud_18-1.2.5-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 68.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pointcloud_18-1.2.5-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-3PGDG.rhel8.x86_64.rpm pgdg 1.2.5 67.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pointcloud_18-1.2.5-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 67.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pointcloud_18-1.2.5-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 66.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pointcloud_18-1.2.5-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-3PGDG.rhel8.aarch64.rpm pgdg 1.2.5 65.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pointcloud_18-1.2.5-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pointcloud_18-1.2.5-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pointcloud_18-1.2.5-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pointcloud_18-1.2.5-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pointcloud_18-1.2.5-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pointcloud_18-1.2.5-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-5PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pointcloud_18-1.2.5-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-3PGDG.rhel9.x86_64.rpm pgdg 1.2.5 69.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pointcloud_18-1.2.5-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pointcloud_18-1.2.5-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pointcloud_18-1.2.5-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pointcloud_18-1.2.5-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pointcloud_18-1.2.5-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pointcloud_18-1.2.5-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-5PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 68.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pointcloud_18-1.2.5-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-3PGDG.rhel9.aarch64.rpm pgdg 1.2.5 68.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pointcloud_18-1.2.5-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2.5 70.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pointcloud_18-1.2.5-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 70.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pointcloud_18-1.2.5-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 70.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pointcloud_18-1.2.5-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pointcloud_18-1.2.5-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pointcloud_18-1.2.5-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-5PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 69.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pointcloud_18-1.2.5-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pointcloud_18 pointcloud_18-1.2.5-3PGDG.rhel10.x86_64.rpm pgdg 1.2.5 70.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pointcloud_18-1.2.5-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2.5 70.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pointcloud_18-1.2.5-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pointcloud_18-1.2.5-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pointcloud_18-1.2.5-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 69.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pointcloud_18-1.2.5-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-9PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 69.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pointcloud_18-1.2.5-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-5PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 69.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pointcloud_18-1.2.5-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pointcloud_18 pointcloud_18-1.2.5-3PGDG.rhel10.aarch64.rpm pgdg 1.2.5 69.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pointcloud_18-1.2.5-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg12+1_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg12+2_amd64.deb pgdg 1.2.5 97.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg12+1_amd64.deb pgdg 1.2.5 97.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg12+1_arm64.deb pgdg 1.2.5 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg12+2_arm64.deb pgdg 1.2.5 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg12+1_arm64.deb pgdg 1.2.5 94.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg13+1_amd64.deb pgdg 1.2.5 98.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg13+2_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg13+1_amd64.deb pgdg 1.2.5 98.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg13+1_arm64.deb pgdg 1.2.5 95.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg13+2_arm64.deb pgdg 1.2.5 95.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg13+1_arm64.deb pgdg 1.2.5 95.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb pgdg 1.2.5 98.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb pgdg 1.2.5 98.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb pgdg 1.2.5 98.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb pgdg 1.2.5 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb pgdg 1.2.5 94.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb pgdg 1.2.5 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb pgdg 1.2.5 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb pgdg 1.2.5 95.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb pgdg 1.2.5 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb pgdg 1.2.5 94.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb pgdg 1.2.5 93.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pointcloud postgresql-18-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb pgdg 1.2.5 93.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-18-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 69.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pointcloud_17-1.2.5-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 69.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pointcloud_17-1.2.5-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-2PGDG.rhel8.x86_64.rpm pgdg 1.2.5 67.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pointcloud_17-1.2.5-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 67.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pointcloud_17-1.2.5-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 66.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pointcloud_17-1.2.5-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-2PGDG.rhel8.aarch64.rpm pgdg 1.2.5 65.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pointcloud_17-1.2.5-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pointcloud_17-1.2.5-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pointcloud_17-1.2.5-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pointcloud_17-1.2.5-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pointcloud_17-1.2.5-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pointcloud_17-1.2.5-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-5PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 69.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pointcloud_17-1.2.5-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-2PGDG.rhel9.x86_64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pointcloud_17-1.2.5-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pointcloud_17-1.2.5-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pointcloud_17-1.2.5-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pointcloud_17-1.2.5-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pointcloud_17-1.2.5-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pointcloud_17-1.2.5-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-5PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 68.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pointcloud_17-1.2.5-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-2PGDG.rhel9.aarch64.rpm pgdg 1.2.5 68.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pointcloud_17-1.2.5-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2.5 71.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pointcloud_17-1.2.5-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 71.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pointcloud_17-1.2.5-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 71.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pointcloud_17-1.2.5-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 70.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pointcloud_17-1.2.5-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 70.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pointcloud_17-1.2.5-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-5PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 70.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pointcloud_17-1.2.5-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pointcloud_17 pointcloud_17-1.2.5-3PGDG.rhel10.x86_64.rpm pgdg 1.2.5 70.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pointcloud_17-1.2.5-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pointcloud_17-1.2.5-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pointcloud_17-1.2.5-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pointcloud_17-1.2.5-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pointcloud_17-1.2.5-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-9PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pointcloud_17-1.2.5-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-5PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 69.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pointcloud_17-1.2.5-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pointcloud_17 pointcloud_17-1.2.5-3PGDG.rhel10.aarch64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pointcloud_17-1.2.5-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg12+1_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg12+2_amd64.deb pgdg 1.2.5 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg12+1_amd64.deb pgdg 1.2.5 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg12+1_arm64.deb pgdg 1.2.5 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg12+2_arm64.deb pgdg 1.2.5 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg12+1_arm64.deb pgdg 1.2.5 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg13+1_amd64.deb pgdg 1.2.5 98.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg13+2_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg13+1_amd64.deb pgdg 1.2.5 98.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg13+1_arm64.deb pgdg 1.2.5 95.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg13+2_arm64.deb pgdg 1.2.5 95.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg13+1_arm64.deb pgdg 1.2.5 95.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb pgdg 1.2.5 108.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb pgdg 1.2.5 107.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb pgdg 1.2.5 107.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb pgdg 1.2.5 104.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb pgdg 1.2.5 104.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb pgdg 1.2.5 104.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb pgdg 1.2.5 96.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb pgdg 1.2.5 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb pgdg 1.2.5 95.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb pgdg 1.2.5 95.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb pgdg 1.2.5 94.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb pgdg 1.2.5 93.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pointcloud postgresql-17-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb pgdg 1.2.5 93.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-17-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 69.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pointcloud_16-1.2.5-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 69.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pointcloud_16-1.2.5-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-1PGDG.rhel8.x86_64.rpm pgdg 1.2.5 67.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pointcloud_16-1.2.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 67.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pointcloud_16-1.2.5-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 66.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pointcloud_16-1.2.5-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-1PGDG.rhel8.aarch64.rpm pgdg 1.2.5 65.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pointcloud_16-1.2.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2.5 70.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pointcloud_16-1.2.5-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pointcloud_16-1.2.5-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pointcloud_16-1.2.5-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pointcloud_16-1.2.5-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pointcloud_16-1.2.5-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-5PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pointcloud_16-1.2.5-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-1PGDG.rhel9.x86_64.rpm pgdg 1.2.5 69.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pointcloud_16-1.2.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pointcloud_16-1.2.5-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pointcloud_16-1.2.5-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pointcloud_16-1.2.5-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pointcloud_16-1.2.5-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pointcloud_16-1.2.5-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-5PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 68.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pointcloud_16-1.2.5-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-1PGDG.rhel9.aarch64.rpm pgdg 1.2.5 67.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pointcloud_16-1.2.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2.5 71.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pointcloud_16-1.2.5-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 71.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pointcloud_16-1.2.5-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 71.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pointcloud_16-1.2.5-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 70.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pointcloud_16-1.2.5-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 70.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pointcloud_16-1.2.5-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-5PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 70.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pointcloud_16-1.2.5-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pointcloud_16 pointcloud_16-1.2.5-3PGDG.rhel10.x86_64.rpm pgdg 1.2.5 70.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pointcloud_16-1.2.5-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pointcloud_16-1.2.5-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pointcloud_16-1.2.5-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pointcloud_16-1.2.5-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pointcloud_16-1.2.5-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-9PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pointcloud_16-1.2.5-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-5PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pointcloud_16-1.2.5-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pointcloud_16 pointcloud_16-1.2.5-3PGDG.rhel10.aarch64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pointcloud_16-1.2.5-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg12+1_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg12+2_amd64.deb pgdg 1.2.5 97.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg12+1_amd64.deb pgdg 1.2.5 97.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg12+1_arm64.deb pgdg 1.2.5 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg12+2_arm64.deb pgdg 1.2.5 94.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg12+1_arm64.deb pgdg 1.2.5 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg13+1_amd64.deb pgdg 1.2.5 98.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg13+2_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg13+1_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg13+1_arm64.deb pgdg 1.2.5 95.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg13+2_arm64.deb pgdg 1.2.5 95.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg13+1_arm64.deb pgdg 1.2.5 95.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb pgdg 1.2.5 108.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb pgdg 1.2.5 107.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb pgdg 1.2.5 107.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb pgdg 1.2.5 104.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb pgdg 1.2.5 104.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb pgdg 1.2.5 104.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb pgdg 1.2.5 94.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb pgdg 1.2.5 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb pgdg 1.2.5 95.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb pgdg 1.2.5 94.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb pgdg 1.2.5 93.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pointcloud postgresql-16-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb pgdg 1.2.5 93.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-16-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pointcloud_15-1.2.5-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel8.10.x86_64.rpm pgdg 1.2.5 69.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pointcloud_15-1.2.5-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-1PGDG.rhel8.x86_64.rpm pgdg 1.2.5 67.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pointcloud_15-1.2.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 67.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pointcloud_15-1.2.5-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel8.10.aarch64.rpm pgdg 1.2.5 66.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pointcloud_15-1.2.5-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-1PGDG.rhel8.aarch64.rpm pgdg 1.2.5 65.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pointcloud_15-1.2.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2.5 70.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pointcloud_15-1.2.5-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pointcloud_15-1.2.5-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pointcloud_15-1.2.5-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pointcloud_15-1.2.5-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel9.7.x86_64.rpm pgdg 1.2.5 70.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pointcloud_15-1.2.5-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-5PGDG.rhel9.8.x86_64.rpm pgdg 1.2.5 69.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pointcloud_15-1.2.5-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-1PGDG.rhel9.x86_64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pointcloud_15-1.2.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2.5 69.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pointcloud_15-1.2.5-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pointcloud_15-1.2.5-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pointcloud_15-1.2.5-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 69.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pointcloud_15-1.2.5-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel9.7.aarch64.rpm pgdg 1.2.5 69.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pointcloud_15-1.2.5-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-5PGDG.rhel9.8.aarch64.rpm pgdg 1.2.5 68.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pointcloud_15-1.2.5-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-1PGDG.rhel9.aarch64.rpm pgdg 1.2.5 68.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pointcloud_15-1.2.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2.5 71.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pointcloud_15-1.2.5-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 71.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pointcloud_15-1.2.5-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 71.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pointcloud_15-1.2.5-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 71.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pointcloud_15-1.2.5-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel10.1.x86_64.rpm pgdg 1.2.5 71.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pointcloud_15-1.2.5-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-5PGDG.rhel10.2.x86_64.rpm pgdg 1.2.5 70.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pointcloud_15-1.2.5-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pointcloud_15 pointcloud_15-1.2.5-3PGDG.rhel10.x86_64.rpm pgdg 1.2.5 70.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pointcloud_15-1.2.5-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2.5 70.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pointcloud_15-1.2.5-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pointcloud_15-1.2.5-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pointcloud_15-1.2.5-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pointcloud_15-1.2.5-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-9PGDG.rhel10.1.aarch64.rpm pgdg 1.2.5 70.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pointcloud_15-1.2.5-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-5PGDG.rhel10.2.aarch64.rpm pgdg 1.2.5 69.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pointcloud_15-1.2.5-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pointcloud_15 pointcloud_15-1.2.5-3PGDG.rhel10.aarch64.rpm pgdg 1.2.5 70.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pointcloud_15-1.2.5-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg12+1_amd64.deb pgdg 1.2.5 98.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg12+2_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg12+1_amd64.deb pgdg 1.2.5 98.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg12+1_arm64.deb pgdg 1.2.5 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg12+2_arm64.deb pgdg 1.2.5 94.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg12+1_arm64.deb pgdg 1.2.5 94.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg13+1_amd64.deb pgdg 1.2.5 99.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg13+2_amd64.deb pgdg 1.2.5 98.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg13+1_amd64.deb pgdg 1.2.5 98.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg13+1_arm64.deb pgdg 1.2.5 96.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg13+2_arm64.deb pgdg 1.2.5 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg13+1_arm64.deb pgdg 1.2.5 95.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb pgdg 1.2.5 108.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb pgdg 1.2.5 107.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb pgdg 1.2.5 107.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb pgdg 1.2.5 105.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb pgdg 1.2.5 104.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb pgdg 1.2.5 104.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb pgdg 1.2.5 97.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb pgdg 1.2.5 96.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb pgdg 1.2.5 96.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb pgdg 1.2.5 95.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb pgdg 1.2.5 94.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb pgdg 1.2.5 94.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb pgdg 1.2.5 96.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb pgdg 1.2.5 95.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb pgdg 1.2.5 95.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb pgdg 1.2.5 94.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb pgdg 1.2.5 93.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pointcloud postgresql-15-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb pgdg 1.2.5 93.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpointcloud/postgresql-15-pointcloud_1.2.5-4.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pointcloud` using `pig build`:

```bash
pig build pkg pointcloud         # build RPM / DEB packages
```


## Install

You can install `pointcloud` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pointcloud
```

```bash {tab="pig" value="pig"}
pig ext install -y pointcloud -v 19  # PG 19
pig ext install -y pointcloud -v 18  # PG 18
pig ext install -y pointcloud -v 17  # PG 17
pig ext install -y pointcloud -v 16  # PG 16
pig ext install -y pointcloud -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pointcloud_19       # PG 19
dnf install -y pointcloud_18       # PG 18
dnf install -y pointcloud_17       # PG 17
dnf install -y pointcloud_16       # PG 16
dnf install -y pointcloud_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pointcloud   # PG 19
apt install -y postgresql-18-pointcloud   # PG 18
apt install -y postgresql-17-pointcloud   # PG 17
apt install -y postgresql-16-pointcloud   # PG 16
apt install -y postgresql-15-pointcloud   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pointcloud_postgis" CASCADE;  -- requires: postgis, pointcloud
```




## Usage

> [pointcloud_postgis: PostGIS integration for pgPointcloud](https://github.com/pgpointcloud/pointcloud)

`pointcloud_postgis` is a bridge extension that integrates the pgPointcloud extension with PostGIS. It enables conversion between pointcloud geometry types and PostGIS geometry types.

```sql
CREATE EXTENSION pointcloud_postgis;
```

This extension requires both `pointcloud` and `postgis` to be installed. It adds functions to convert between `pcpoint`/`pcpatch` types and PostGIS `geometry` types, enabling spatial queries on point cloud data using PostGIS operators and functions.
