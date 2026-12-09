---
title: "pointcloud"
linkTitle: "pointcloud"
description: "data type for lidar point clouds"
weight: 1520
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

| **Related** | [`postgis_raster`](/ext/e/postgis_raster) [`pgh_raster`](/ext/e/pgh_raster) [`ogr_fdw`](/ext/e/ogr_fdw) [`pgrouting`](/ext/e/pgrouting) [`pg_sphere`](/ext/e/pg_sphere) [`q3c`](/ext/e/q3c) [`mobilitydb`](/ext/e/mobilitydb) [`h3`](/ext/e/h3) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`pointcloud_postgis`](/ext/e/pointcloud_postgis) |
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.5` | {{< pgvers "19,18,17,16,15" >}} | `pointcloud` | - |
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
CREATE EXTENSION "pointcloud";
```




## Usage

> [pgpointcloud/pointcloud: A PostgreSQL extension for storing point cloud (LIDAR) data](https://github.com/pgpointcloud/pointcloud)
>
> [Documentation](https://pgpointcloud.github.io/pointcloud/)

PostgreSQL Pointcloud stores point cloud (LIDAR) data in PostgreSQL. It introduces
two new data types: `PcPoint` for individual points and `PcPatch` for collections
of points. Data is organized by schema documents that describe the dimensions and
encoding of each point.

```sql
CREATE EXTENSION pointcloud;
-- For PostGIS integration:
CREATE EXTENSION pointcloud_postgis;
```


## Concepts

### Schemas

PostgreSQL Pointcloud uses a "schema document" to describe the contents of any
particular LIDAR point. Each point contains a number of dimensions, and each
dimension can be of any data type, with scaling and/or offsets applied to move
between the actual value and the value stored in the database. The schema
document format is the same one used by the [PDAL](https://pdal.io/) library.

Here is a simple 4-dimensional schema document:

```sql
INSERT INTO pointcloud_formats (pcid, srid, schema) VALUES (1, 4326,
'<?xml version="1.0" encoding="UTF-8"?>
<pc:PointCloudSchema xmlns:pc="http://pointcloud.org/schemas/PC/1.1"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <pc:dimension>
    <pc:position>1</pc:position>
    <pc:size>4</pc:size>
    <pc:description>X coordinate as a long integer. You must use the
                    scale and offset information of the header to
                    determine the double value.</pc:description>
    <pc:name>X</pc:name>
    <pc:interpretation>int32_t</pc:interpretation>
    <pc:scale>0.01</pc:scale>
  </pc:dimension>
  <pc:dimension>
    <pc:position>2</pc:position>
    <pc:size>4</pc:size>
    <pc:description>Y coordinate as a long integer. You must use the
                    scale and offset information of the header to
                    determine the double value.</pc:description>
    <pc:name>Y</pc:name>
    <pc:interpretation>int32_t</pc:interpretation>
    <pc:scale>0.01</pc:scale>
  </pc:dimension>
  <pc:dimension>
    <pc:position>3</pc:position>
    <pc:size>4</pc:size>
    <pc:description>Z coordinate as a long integer. You must use the
                    scale and offset information of the header to
                    determine the double value.</pc:description>
    <pc:name>Z</pc:name>
    <pc:interpretation>int32_t</pc:interpretation>
    <pc:scale>0.01</pc:scale>
  </pc:dimension>
  <pc:dimension>
    <pc:position>4</pc:position>
    <pc:size>2</pc:size>
    <pc:description>The intensity value is the integer representation
                    of the pulse return magnitude. This value is optional
                    and system specific. However, it should always be
                    included if available.</pc:description>
    <pc:name>Intensity</pc:name>
    <pc:interpretation>uint16_t</pc:interpretation>
    <pc:scale>1</pc:scale>
  </pc:dimension>
  <pc:metadata>
    <Metadata name="compression">dimensional</Metadata>
  </pc:metadata>
</pc:PointCloudSchema>');
```

Schema documents are stored in the `pointcloud_formats` table, along with a
`pcid` or "pointcloud identifier". Each object just has a `pcid`, which serves
as a key to find the schema in `pointcloud_formats`. This is similar to the way
the `srid` is resolved for spatial reference system support in PostGIS.

### Point Cloud Objects

**PcPoint**: The basic point cloud type. Every point has a (large) number of
dimensions, but at a minimum an X and Y coordinate. Points can be rendered in
JSON form using `PC_AsText(pcpoint)`:

```json
{
    "pcid" : 1,
      "pt" : [0.01, 0.02, 0.03, 4]
}
```

**PcPatch**: A collection of `PcPoint` grouped together. Instead of storing
billions of individual point records, LIDAR data is represented as a smaller
collection of `PcPatch` records. Patches are rendered with `PC_AsText(pcpatch)`:

```json
{
    "pcid" : 1,
     "pts" : [
              [0.02, 0.03, 0.05, 6],
              [0.02, 0.03, 0.05, 8]
             ]
}
```

### Tables

```sql
-- This requires the schema entry above so that pcid==1 exists.

-- A table of points
CREATE TABLE points (
    id SERIAL PRIMARY KEY,
    pt PCPOINT(1)
);

-- A table of patches
CREATE TABLE patches (
    id SERIAL PRIMARY KEY,
    pa PCPATCH(1)
);
```

Two system-provided tables are available:

- `pointcloud_formats`: holds all the pcid entries and schema documents
- `pointcloud_columns`: a view displaying all columns that contain point cloud objects

```sql
SELECT * FROM pointcloud_columns;

 schema |    table    | column | pcid | srid |  type
--------+-------------+--------+------+------+---------
 public | points      | pt     |    1 | 4326 | pcpoint
 public | patches     | pa     |    1 | 4326 | pcpatch
```

### Compressions

Compression is declared in the `<pc:metadata>` block of the schema document:

```xml
<pc:metadata>
  <Metadata name="compression">dimensional</Metadata>
</pc:metadata>
```

Three supported compression methods:

- **None**: stores points and patches as byte arrays using type and formats described in the schema document.
- **Dimensional**: stores patches as collections of dimensional data arrays with "appropriate" compression applied. Makes the most sense for smaller patch sizes.
- **LAZ** (LASZip): requires Pointcloud built with laz-perf support.

If no compression is declared, `none` is assumed.

Dimensional compression uses three schemes internally: run-length encoding (for low variability), common bits removal (for narrow bit range variability), and raw deflate compression via zlib.


## Functions: Schema

### PC_SchemaGetNDims

`PC_SchemaGetNDims(pcid integer) returns integer` -- Return the number of dimensions.

```sql
SELECT PC_SchemaGetNDims(1);
-- 18
```

### PC_SchemaIsValid

`PC_SchemaIsValid(xml text) returns boolean` -- Return true if the pointcloud schema is valid.

```sql
SELECT PC_SchemaIsValid(schema) FROM pointcloud_formats LIMIT 1;
-- t
```


## Functions: PcPoint

### PC_MakePoint

`PC_MakePoint(pcid integer, vals float8[]) returns pcpoint` -- Construct a new pcpoint from a pcid and array of doubles.

```sql
SELECT PC_MakePoint(1, ARRAY[-127, 45, 124.0, 4.0]);

-- 010100000064CEFFFF94110000703000000400
```

Insert test values:

```sql
INSERT INTO points (pt)
SELECT PC_MakePoint(1, ARRAY[x,y,z,intensity])
FROM (
  SELECT
  -127+a/100.0 AS x,
    45+a/100.0 AS y,
         1.0*a AS z,
          a/10 AS intensity
  FROM generate_series(1,100) AS a
) AS values;
```

### PC_AsText (point)

`PC_AsText(p pcpoint) returns text` -- Returns a JSON version of the point data.

```sql
SELECT PC_AsText('010100000064CEFFFF94110000703000000400'::pcpoint);
-- {"pcid":1,"pt":[-127,45,124,4]}
```

### PC_Get

`PC_Get(pt pcpoint) returns float8[]` -- Returns values of all dimensions in an array.

```sql
SELECT PC_Get('010100000064CEFFFF94110000703000000400'::pcpoint);
-- {-127,45,124,4}
```

`PC_Get(pt pcpoint, dimname text) returns numeric` -- Returns the value of a named dimension.

```sql
SELECT PC_Get('010100000064CEFFFF94110000703000000400'::pcpoint, 'Intensity');
-- 4
```

### PC_MemSize (point)

`PC_MemSize(pt pcpoint) returns int4` -- Returns the memory size of a pcpoint.

```sql
SELECT PC_MemSize(PC_MakePoint(1, ARRAY[-127, 45, 124.0, 4.0]));
-- 25
```

### PC_PCId (point)

`PC_PCId(p pcpoint) returns integer` -- Returns the pcid schema number of this point.

```sql
SELECT PC_PCId('010100000064CEFFFF94110000703000000400'::pcpoint);
-- 1
```


## Functions: PcPatch

### PC_Patch

`PC_Patch(pts pcpoint[]) returns pcpatch` -- Aggregate function that collects pcpoint values into a pcpatch.

```sql
INSERT INTO patches (pa)
SELECT PC_Patch(pt) FROM points GROUP BY id/10;
```

### PC_MakePatch

`PC_MakePatch(pcid integer, vals float8[]) returns pcpatch` -- Construct a new pcpatch from a pcid and array of doubles (array size must be a multiple of dimension count).

```sql
SELECT PC_AsText(PC_MakePatch(1, ARRAY[-126.99,45.01,1,0, -126.98,45.02,2,0, -126.97,45.03,3,0]));

-- {"pcid":1,"pts":[
--  [-126.99,45.01,1,0],[-126.98,45.02,2,0],[-126.97,45.03,3,0]
-- ]}
```

### PC_AsText (patch)

`PC_AsText(p pcpatch) returns text` -- Returns a JSON version of the patch data.

```sql
SELECT PC_AsText(pa) FROM patches LIMIT 1;

-- {"pcid":1,"pts":[
--  [-126.99,45.01,1,0],[-126.98,45.02,2,0],[-126.97,45.03,3,0],
--  [-126.96,45.04,4,0],[-126.95,45.05,5,0],[-126.94,45.06,6,0],
--  [-126.93,45.07,7,0],[-126.92,45.08,8,0],[-126.91,45.09,9,0]
-- ]}
```

### PC_Summary

`PC_Summary(p pcpatch) returns text` -- Returns a JSON formatted summary of the patch data.

```sql
SELECT PC_Summary(pa) FROM patches LIMIT 1;

-- {"pcid":1, "npts":9, "srid":4326, "compr":"dimensional",
--  "dims":[{"pos":0,"name":"X","size":4,"type":"int32_t","compr":"sigbits",
--           "stats":{"min":-126.99,"max":-126.91,"avg":-126.95}}, ...]}
```

### PC_NumPoints

`PC_NumPoints(p pcpatch) returns integer` -- Returns the number of points in a patch.

```sql
SELECT PC_NumPoints(pa) FROM patches LIMIT 1;
-- 9
```

### PC_PCId (patch)

`PC_PCId(p pcpatch) returns integer` -- Returns the pcid schema number of the patch.

### PC_MemSize (patch)

`PC_MemSize(p pcpatch) returns int4` -- Returns the memory size of a pcpatch.

### PC_Explode

`PC_Explode(p pcpatch) returns SetOf[pcpoint]` -- Set-returning function converting a patch to individual point records.

```sql
SELECT PC_AsText(PC_Explode(pa)), id
FROM patches WHERE id = 7;

              pc_astext               | id
--------------------------------------+----
 {"pcid":1,"pt":[-126.5,45.5,50,5]}   |  7
 {"pcid":1,"pt":[-126.49,45.51,51,5]} |  7
 {"pcid":1,"pt":[-126.48,45.52,52,5]} |  7
 ...
```

### PC_PointN

`PC_PointN(p pcpatch, n int4) returns pcpoint` -- Returns the n-th point (1-based). Negative n counts from the end.

### PC_Range

`PC_Range(p pcpatch, start int4, n int4) returns pcpatch` -- Returns a patch containing n points starting from the start-th point (1-based).

### PC_Union

`PC_Union(p pcpatch[]) returns pcpatch` -- Aggregate function that merges pcpatch entries into a single pcpatch.

```sql
SELECT PC_NumPoints(PC_Union(pa)) FROM patches;
-- 100
```

### PC_Intersects (patch-patch)

`PC_Intersects(p1 pcpatch, p2 pcpatch) returns boolean` -- Returns true if the bounds of p1 intersect the bounds of p2.

### PC_PatchAvg

`PC_PatchAvg(p pcpatch, dimname text) returns numeric` -- Returns the average value of a named dimension across all points.

```sql
SELECT PC_PatchAvg(pa, 'intensity') FROM patches WHERE id = 7;
-- 5.0000000000000000
```

`PC_PatchAvg(p pcpatch) returns pcpoint` -- Returns a PcPoint with average values of each dimension.

```sql
SELECT PC_AsText(PC_PatchAvg(pa)) FROM patches WHERE id = 7;
-- {"pcid":1,"pt":[-126.46,45.54,54.5,5]}
```

### PC_PatchMin

`PC_PatchMin(p pcpatch, dimname text) returns numeric` -- Returns the minimum value of a named dimension.

`PC_PatchMin(p pcpatch) returns pcpoint` -- Returns a PcPoint with the minimum values of each dimension.

### PC_PatchMax

`PC_PatchMax(p pcpatch, dimname text) returns numeric` -- Returns the maximum value of a named dimension.

`PC_PatchMax(p pcpatch) returns pcpoint` -- Returns a PcPoint with the maximum values of each dimension.

### PC_FilterGreaterThan

`PC_FilterGreaterThan(p pcpatch, dimname text, float8 value) returns pcpatch` -- Filter points with values greater than the given value.

```sql
SELECT PC_AsText(PC_FilterGreaterThan(pa, 'y', 45.57))
FROM patches WHERE id = 7;

-- {"pcid":1,"pts":[[-126.42,45.58,58,5],[-126.41,45.59,59,5]]}
```

### PC_FilterLessThan

`PC_FilterLessThan(p pcpatch, dimname text, float8 value) returns pcpatch` -- Filter points with values less than the given value.

### PC_FilterEquals

`PC_FilterEquals(p pcpatch, dimname text, float8 value) returns pcpatch` -- Filter points with values equal to the given value.

### PC_FilterBetween

`PC_FilterBetween(p pcpatch, dimname text, float8 value1, float8 value2) returns pcpatch` -- Filter points with values between (excluding) value1 and value2.

### PC_Sort

`PC_Sort(p pcpatch, dimnames text[]) returns pcpatch` -- Returns a copy of the patch lexicographically sorted along the given dimensions.

### PC_IsSorted

`PC_IsSorted(p pcpatch, dimnames text[], strict boolean default true) returns boolean` -- Checks whether a pcpatch is sorted lexicographically. The `strict` option checks for no duplicates.

### PC_SetPCId

`PC_SetPCId(p pcpatch, pcid int4, def float8 default 0.0) returns pcpatch` -- Sets the schema on a PcPatch. For dimensions in the new schema but not in the old, the value `def` is used (default `0.0`).

### PC_Transform

`PC_Transform(p pcpatch, pcid int4, def float8 default 0.0) returns pcpatch` -- Returns a new patch with data transformed based on the target schema. Unlike `PC_SetPCId`, this may change patch data if interpretations, scales or offsets differ.

### PC_Compress

`PC_Compress(p pcpatch, global_compression_scheme text, compression_config text) returns pcpatch` -- Compress a patch with a manually specified scheme.

Allowed global compression schemes: `auto`, `laz`, `dimensional`. For dimensional, the config is a comma-separated list of per-dimension compressions: `auto`, `zlib`, `sigbits`, `rle`.

### PC_Uncompress

`PC_Uncompress(p pcpatch) returns pcpatch` -- Returns an uncompressed version (compression type `none`). Must be the outer function in your query to return uncompressed data on the wire.


## Functions: WKB

### PC_AsBinary (point)

`PC_AsBinary(p pcpoint) returns bytea` -- Return the OGC "well-known binary" format for the point.

### PC_EnvelopeAsBinary

`PC_EnvelopeAsBinary(p pcpatch) returns bytea` -- Return the OGC WKB for the 2D bounds of the patch.

Note: `PC_Envelope` is a deprecated alias for `PC_EnvelopeAsBinary`.

### PC_BoundingDiagonalAsBinary

`PC_BoundingDiagonalAsBinary(p pcpatch) returns bytea` -- Return the OGC WKB for the bounding diagonal of the patch.


## Functions: PostGIS Integration

The `pointcloud_postgis` extension adds functions for using Pointcloud with PostGIS, converting `PcPoint` and `PcPatch` to Geometry and doing spatial filtering.

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION pointcloud;
CREATE EXTENSION pointcloud_postgis;
```

### Geometry Cast

`Geometry(pcpoint) returns geometry` / `pcpoint::geometry` -- Casts PcPoint to PostGIS geometry, mapping x/y/z/m.

```sql
SELECT ST_AsText(PC_MakePoint(1, ARRAY[-127, 45, 124.0, 4.0])::geometry);
-- POINT Z (-127 45 124)
```

### PC_EnvelopeGeometry

`PC_EnvelopeGeometry(pcpatch) returns geometry` -- Returns the 2D bounds as a PostGIS Polygon 2D.

```sql
SELECT ST_AsText(PC_EnvelopeGeometry(pa)) FROM patches LIMIT 1;
-- POLYGON((-126.99 45.01,-126.99 45.09,-126.91 45.09,-126.91 45.01,-126.99 45.01))
```

Useful for creating an index:

```sql
CREATE INDEX ON patches USING GIST(PC_EnvelopeGeometry(patch));
```

### PC_BoundingDiagonalGeometry

`PC_BoundingDiagonalGeometry(pcpatch) returns geometry` -- Returns the bounding diagonal as a LineString (2D/Z/M/ZM based on available dimensions).

```sql
SELECT ST_AsText(PC_BoundingDiagonalGeometry(pa)) FROM patches;
-- LINESTRING Z (-126.99 45.01 1,-126.91 45.09 9)
```

Useful for creating a ND index:

```sql
CREATE INDEX ON patches USING GIST(PC_BoundingDiagonalGeometry(patch) gist_geometry_ops_nd);
```

### PC_Intersection

`PC_Intersection(pcpatch, geometry) returns pcpatch` -- Returns a PcPatch containing only points that intersect the geometry.

```sql
SELECT PC_AsText(PC_Explode(PC_Intersection(
      pa,
      'SRID=4326;POLYGON((-126.451 45.552, -126.42 47.55, -126.40 45.552, -126.451 45.552))'::geometry
)))
FROM patches WHERE id = 7;

             pc_astext
--------------------------------------
 {"pcid":1,"pt":[-126.44,45.56,56,5]}
 {"pcid":1,"pt":[-126.43,45.57,57,5]}
 {"pcid":1,"pt":[-126.42,45.58,58,5]}
 {"pcid":1,"pt":[-126.41,45.59,59,5]}
```

### PC_Intersects (patch-geometry)

`PC_Intersects(p pcpatch, g geometry) returns boolean` / `PC_Intersects(g geometry, p pcpatch) returns boolean` -- Returns true if the bounds of the patch intersect the geometry.

```sql
SELECT PC_Intersects('SRID=4326;POINT(-126.451 45.552)'::geometry, pa)
FROM patches WHERE id = 7;
-- t
```


## Functions: Utils

### PC_Version / PC_Lib_Version / PC_Script_Version

```sql
SELECT PC_Version();           -- 1.2.5
SELECT PC_Lib_Version();       -- 1.2.5 2346cc2
SELECT PC_Script_Version();    -- 1.2.5
SELECT PC_Full_Version();
-- POINTCLOUD="1.2.5 2346cc2" PGSQL="170" LIBXML2="2.14.3 LAZPERF enabled=false
```

### PC_Lazperf_Enabled

`PC_Lazperf_Enabled() returns boolean` -- Returns true if LAZperf compression support is available.


## Loading Data with PDAL

[PDAL](https://pdal.io/) is used to load LIDAR files into PostgreSQL Pointcloud.
A PDAL pipeline is a JSON file declaring readers, filters, and writers.

Example pipeline to load a LAS file:

```json
{
  "pipeline":[
    {
      "type":"readers.las",
      "filename":"/home/lidar/st-helens-small.las",
      "spatialreference":"EPSG:26910"
    },
    {
      "type":"filters.chipper",
      "capacity":400
    },
    {
      "type":"writers.pgpointcloud",
      "connection":"host='localhost' dbname='pc' user='lidar' password='lidar' port='5432'",
      "table":"sthsm",
      "compression":"dimensional",
      "srid":"26910"
    }
  ]
}
```

Execute with:

```bash
pdal pipeline --input pipelinefile.json
```

The `filters.chipper` groups unordered points into compact patches for efficient storage.

### PDAL Writer Options

- **connection**: PostgreSQL connection string
- **table**: Table to write patches to
- **schema**: Schema to create the table in (optional)
- **column**: Column name for patches (default: `pa`)
- **compression**: Patch compression format (default: `dimensional`)
- **overwrite**: Replace any existing table (default: `true`)
- **srid**: Spatial reference id (default: `4326`)
- **pcid**: An existing PCID to use (optional)
- **pre_sql** / **post_sql**: SQL to execute before/after pipeline (optional)

### PDAL Reader Options

- **connection**: PostgreSQL connection string
- **table**: Table to read patches from
- **schema**: Schema to read from (optional)
- **column**: Column name to read (default: `pa`)
- **where**: SQL where clause to constrain the query (optional)
- **spatialreference**: Override the database SRID (optional)

Example pipeline to read and export:

```json
{
  "pipeline":[
    {
      "type":"readers.pgpointcloud",
      "connection":"host='localhost' dbname='pc' user='lidar' password='lidar' port='5432'",
      "table":"sthsm",
      "column":"pa",
      "spatialreference":"EPSG:26910",
      "where":"PC_Intersects(pa, ST_MakeEnvelope(560037.36, 5114846.45, 562667.31, 5118943.24, 26910))"
    },
    {
      "type":"writers.text",
      "filename":"/home/lidar/st-helens-small-out.txt"
    }
  ]
}
```
