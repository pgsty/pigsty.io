---
title: "pg_eviltransform"
linkTitle: "pg_eviltransform"
description: "Coordinate transforms for BD09/GCJ02 via PostGIS ST_Transform"
weight: 1580
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/aiyou178/pg_eviltransform">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">aiyou178/pg_eviltransform</div>
    <div class="ext-card__desc">https://github.com/aiyou178/pg_eviltransform</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_eviltransform-0.0.9.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_eviltransform-0.0.9.tar.gz</div>
    <div class="ext-card__desc">pg_eviltransform-0.0.9.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_eviltransform`**](/ext/e/pg_eviltransform) | `0.0.9` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1580  | [**`pg_eviltransform`**](/ext/e/pg_eviltransform) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | `eviltransform_internal` |
{.ext-table .wide .expand}

| **Related** | [`postgis`](/ext/e/postgis) [`postgis`](/ext/e/postgis) [`h3`](/ext/e/h3) [`pg_geohash`](/ext/e/pg_geohash) [`pg_polyline`](/ext/e/pg_polyline) [`earthdistance`](/ext/e/earthdistance) [`qdgc`](/ext/e/qdgc) [`convert`](/ext/e/convert) [`pgrouting`](/ext/e/pgrouting) [`nominatim_fdw`](/ext/e/nominatim_fdw) [`q3c`](/ext/e/q3c) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> 0.0.9 requires PG 15.20+, 16.16+, 17.12+, 18.7+ or 19.0+.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.9` | {{< pgvers "19,18,17,16,15" >}} | `pg_eviltransform` | `postgis` |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.9` | {{< pgvers "19,18,17,16,15" >}} | `pg_eviltransform_$v` | `postgis37_$v` |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.9` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-eviltransform` | `postgresql-$v-postgis-3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.7 1 | AVAIL PIGSTY 0.0.7 1 | AVAIL PIGSTY 0.0.7 1 | AVAIL PIGSTY 0.0.7 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.7 1 | AVAIL PIGSTY 0.0.7 1 | AVAIL PIGSTY 0.0.7 1 | AVAIL PIGSTY 0.0.7 1 |
| el9.x86_64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| el9.aarch64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| el10.x86_64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| el10.aarch64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| d12.x86_64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| d12.aarch64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| d13.x86_64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| d13.aarch64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| u22.x86_64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| u22.aarch64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| u24.x86_64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| u24.aarch64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| u26.x86_64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
| u26.aarch64 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 | AVAIL PIGSTY 0.0.9 1 |
@ el9.x86_64 19 pg_eviltransform_19 pg_eviltransform_19-0.0.9-1PGSTY.el9.x86_64.rpm pigsty 0.0.9 814.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_eviltransform_19-0.0.9-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_eviltransform_19 pg_eviltransform_19-0.0.9-1PGSTY.el9.aarch64.rpm pigsty 0.0.9 768.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_eviltransform_19-0.0.9-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_eviltransform_19 pg_eviltransform_19-0.0.9-1PGSTY.el10.x86_64.rpm pigsty 0.0.9 813.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_eviltransform_19-0.0.9-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_eviltransform_19 pg_eviltransform_19-0.0.9-1PGSTY.el10.aarch64.rpm pigsty 0.0.9 768.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_eviltransform_19-0.0.9-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb pigsty 0.0.9 643.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb pigsty 0.0.9 558.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb pigsty 0.0.9 643.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb pigsty 0.0.9 559.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb pigsty 0.0.9 713.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb pigsty 0.0.9 660.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~noble_amd64.deb pigsty 0.0.9 711.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~noble_arm64.deb pigsty 0.0.9 654.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb pigsty 0.0.9 702.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-eviltransform postgresql-19-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb pigsty 0.0.9 653.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-19-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_eviltransform_18 pg_eviltransform_18-0.0.7-1PGSTY.el8.x86_64.rpm pigsty 0.0.7 895.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_eviltransform_18-0.0.7-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_eviltransform_18 pg_eviltransform_18-0.0.7-1PGSTY.el8.aarch64.rpm pigsty 0.0.7 767.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_eviltransform_18-0.0.7-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_eviltransform_18 pg_eviltransform_18-0.0.9-1PGSTY.el9.x86_64.rpm pigsty 0.0.9 807.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_eviltransform_18-0.0.9-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_eviltransform_18 pg_eviltransform_18-0.0.9-1PGSTY.el9.aarch64.rpm pigsty 0.0.9 764.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_eviltransform_18-0.0.9-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_eviltransform_18 pg_eviltransform_18-0.0.9-1PGSTY.el10.x86_64.rpm pigsty 0.0.9 808.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_eviltransform_18-0.0.9-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_eviltransform_18 pg_eviltransform_18-0.0.9-1PGSTY.el10.aarch64.rpm pigsty 0.0.9 764.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_eviltransform_18-0.0.9-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb pigsty 0.0.9 640.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb pigsty 0.0.9 557.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb pigsty 0.0.9 640.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb pigsty 0.0.9 557.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb pigsty 0.0.9 711.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb pigsty 0.0.9 658.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~noble_amd64.deb pigsty 0.0.9 709.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~noble_arm64.deb pigsty 0.0.9 652.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb pigsty 0.0.9 700.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-eviltransform postgresql-18-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb pigsty 0.0.9 650.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-18-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_eviltransform_17 pg_eviltransform_17-0.0.7-1PGSTY.el8.x86_64.rpm pigsty 0.0.7 891.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_eviltransform_17-0.0.7-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_eviltransform_17 pg_eviltransform_17-0.0.7-1PGSTY.el8.aarch64.rpm pigsty 0.0.7 763.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_eviltransform_17-0.0.7-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_eviltransform_17 pg_eviltransform_17-0.0.9-1PGSTY.el9.x86_64.rpm pigsty 0.0.9 805.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_eviltransform_17-0.0.9-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_eviltransform_17 pg_eviltransform_17-0.0.9-1PGSTY.el9.aarch64.rpm pigsty 0.0.9 760.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_eviltransform_17-0.0.9-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_eviltransform_17 pg_eviltransform_17-0.0.9-1PGSTY.el10.x86_64.rpm pigsty 0.0.9 805.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_eviltransform_17-0.0.9-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_eviltransform_17 pg_eviltransform_17-0.0.9-1PGSTY.el10.aarch64.rpm pigsty 0.0.9 760.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_eviltransform_17-0.0.9-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb pigsty 0.0.9 638.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb pigsty 0.0.9 554.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb pigsty 0.0.9 638.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb pigsty 0.0.9 555.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb pigsty 0.0.9 709.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb pigsty 0.0.9 656.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~noble_amd64.deb pigsty 0.0.9 707.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~noble_arm64.deb pigsty 0.0.9 649.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb pigsty 0.0.9 697.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-eviltransform postgresql-17-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb pigsty 0.0.9 647.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-17-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_eviltransform_16 pg_eviltransform_16-0.0.7-1PGSTY.el8.x86_64.rpm pigsty 0.0.7 890.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_eviltransform_16-0.0.7-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_eviltransform_16 pg_eviltransform_16-0.0.7-1PGSTY.el8.aarch64.rpm pigsty 0.0.7 762.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_eviltransform_16-0.0.7-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_eviltransform_16 pg_eviltransform_16-0.0.9-1PGSTY.el9.x86_64.rpm pigsty 0.0.9 803.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_eviltransform_16-0.0.9-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_eviltransform_16 pg_eviltransform_16-0.0.9-1PGSTY.el9.aarch64.rpm pigsty 0.0.9 758.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_eviltransform_16-0.0.9-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_eviltransform_16 pg_eviltransform_16-0.0.9-1PGSTY.el10.x86_64.rpm pigsty 0.0.9 803.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_eviltransform_16-0.0.9-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_eviltransform_16 pg_eviltransform_16-0.0.9-1PGSTY.el10.aarch64.rpm pigsty 0.0.9 759.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_eviltransform_16-0.0.9-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb pigsty 0.0.9 637.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb pigsty 0.0.9 554.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb pigsty 0.0.9 637.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb pigsty 0.0.9 554.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb pigsty 0.0.9 706.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb pigsty 0.0.9 654.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~noble_amd64.deb pigsty 0.0.9 704.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~noble_arm64.deb pigsty 0.0.9 648.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb pigsty 0.0.9 696.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-eviltransform postgresql-16-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb pigsty 0.0.9 646.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-16-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_eviltransform_15 pg_eviltransform_15-0.0.7-1PGSTY.el8.x86_64.rpm pigsty 0.0.7 881.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_eviltransform_15-0.0.7-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_eviltransform_15 pg_eviltransform_15-0.0.7-1PGSTY.el8.aarch64.rpm pigsty 0.0.7 753.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_eviltransform_15-0.0.7-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_eviltransform_15 pg_eviltransform_15-0.0.9-1PGSTY.el9.x86_64.rpm pigsty 0.0.9 795.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_eviltransform_15-0.0.9-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_eviltransform_15 pg_eviltransform_15-0.0.9-1PGSTY.el9.aarch64.rpm pigsty 0.0.9 753.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_eviltransform_15-0.0.9-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_eviltransform_15 pg_eviltransform_15-0.0.9-1PGSTY.el10.x86_64.rpm pigsty 0.0.9 798.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_eviltransform_15-0.0.9-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_eviltransform_15 pg_eviltransform_15-0.0.9-1PGSTY.el10.aarch64.rpm pigsty 0.0.9 752.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_eviltransform_15-0.0.9-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb pigsty 0.0.9 634.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb pigsty 0.0.9 551.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb pigsty 0.0.9 634.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb pigsty 0.0.9 552.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb pigsty 0.0.9 703.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb pigsty 0.0.9 650.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~noble_amd64.deb pigsty 0.0.9 701.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~noble_arm64.deb pigsty 0.0.9 644.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb pigsty 0.0.9 693.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-eviltransform postgresql-15-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb pigsty 0.0.9 642.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-eviltransform/postgresql-15-eviltransform_0.0.9-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_eviltransform` using `pig build`:

```bash
pig build pkg pg_eviltransform         # build RPM / DEB packages
```


## Install

You can install `pg_eviltransform` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_eviltransform
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_eviltransform -v 19  # PG 19
pig ext install -y pg_eviltransform -v 18  # PG 18
pig ext install -y pg_eviltransform -v 17  # PG 17
pig ext install -y pg_eviltransform -v 16  # PG 16
pig ext install -y pg_eviltransform -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_eviltransform_19       # PG 19
dnf install -y pg_eviltransform_18       # PG 18
dnf install -y pg_eviltransform_17       # PG 17
dnf install -y pg_eviltransform_16       # PG 16
dnf install -y pg_eviltransform_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-eviltransform   # PG 19
apt install -y postgresql-18-eviltransform   # PG 18
apt install -y postgresql-17-eviltransform   # PG 17
apt install -y postgresql-16-eviltransform   # PG 16
apt install -y postgresql-15-eviltransform   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_eviltransform" CASCADE;  -- requires: postgis
```

## Usage

Sources:

- [Official source](https://github.com/aiyou178/pg_eviltransform/releases/tag/v0.0.9)
- [Official source](https://github.com/aiyou178/pg_eviltransform/blob/v0.0.9/pg_eviltransform.control)

- [Upstream source](https://github.com/aiyou178/pg_eviltransform/releases/tag/v0.0.8)
- [Upstream source](https://github.com/aiyou178/pg_eviltransform/blob/v0.0.8/README.md)
- [Upstream source](https://github.com/aiyou178/pg_eviltransform/blob/v0.0.8/pg_eviltransform--0.0.7--0.0.8.sql)

- [Official v0.0.7 README](https://github.com/aiyou178/pg_eviltransform/blob/v0.0.7/README.md)
- [v0.0.7 release notes](https://github.com/aiyou178/pg_eviltransform/releases/tag/v0.0.7)
- [v0.0.7 control file](https://github.com/aiyou178/pg_eviltransform/blob/v0.0.7/pg_eviltransform.control)
- [v0.0.7 upgrade SQL](https://github.com/aiyou178/pg_eviltransform/blob/v0.0.7/pg_eviltransform--0.0.6--0.0.7.sql)

`pg_eviltransform` extends PostGIS with coordinate transformations involving China's GCJ-02 and BD-09 systems. Version `0.0.4` also adds exact Jenks natural-break classification through `ST_JenksBins` array and aggregate overloads.

### Coordinate Transformation

```sql
CREATE EXTENSION postgis;
CREATE EXTENSION pg_eviltransform;

-- WGS84 to GCJ-02 using a readable coordinate-system name.
SELECT ST_EvilTransform(
    ST_SetSRID('POINT(120 30)'::geometry, 4326),
    'GCJ02'
);

-- BD-09 to Web Mercator.
SELECT ST_EvilTransform(
    ST_SetSRID('POINT(120.011070620552 30.0038830555128)'::geometry, 990002),
    3857
);
```

Custom SRIDs are `990001` for GCJ-02 and `990002` for BD-09. When neither endpoint uses a custom system, `ST_EvilTransform` delegates to PostGIS `ST_Transform`; otherwise it converts through WGS84 (`4326`) when necessary.

Version 0.0.7 adds the geographic CGCS2000 aliases `CGCS2000`, `CGCS-2000`, `4490`, and `EPSG:4490` to text overloads. PostGIS/PROJ chooses the datum transformation. For a projected CGCS2000 Gauss-Kruger zone, use its explicit integer EPSG SRID.

```sql
SELECT ST_EvilTransform(
    ST_SetSRID('POINT(120 30)'::geometry, 4326), 'CGCS2000'
);
```

### Jenks Natural Breaks

```sql
-- Array form; NULL elements are ignored.
SELECT ST_JenksBins(ARRAY[1, 2, NULL, 10, 11]::numeric[], 2);

-- Streaming aggregate form for a large table.
SELECT ST_JenksBins(value, 7)
FROM measurements;

-- Return lower rather than upper bin edges.
SELECT ST_JenksBins(value, 7, true)
FROM measurements;
```

Array inputs support `numeric`, `double precision`, `real`, `bigint`, `integer`, and `smallint`. Aggregate inputs are `numeric` or `double precision`; cast other numeric columns when needed.

### API Index and Caveats

- `ST_EvilTransform(geometry, integer|text)` and `ST_EvilTransform(geometry, text, integer|text)`: four overloads corresponding to the PostGIS `ST_Transform` interface.
- `ST_JenksBins(values[], breaks [, invert])`: classifies an array and returns `double precision[]` edges.
- `ST_JenksBins(value, breaks [, invert])`: streaming aggregate that avoids materializing `array_agg`.
- PostGIS is a runtime prerequisite and must be installed before `pg_eviltransform`.
- Jenks inputs must be finite and `breaks` must be at least one. `numeric` values are converted to finite `f64`, so returned edges are floating-point values.
- When the distinct value count does not exceed `breaks`, the result is the sorted set of unique values; no valid input rows return `NULL`.

### 0.0.7 Compatibility

The 0.0.6-to-0.0.7 upgrade SQL updates the coordinate-name resolution functions. Upstream supports PostgreSQL 14-18 and PostgreSQL 19 beta4 with pgrx 0.19.3. The `ST_JenksBins` interface remains unchanged; package/build metadata is maintained separately from the upstream release.

### 0.0.8 compatibility and safety

Current pgrx 0.20.0 binaries and build headers require at least PostgreSQL 15.20, 16.16, 17.12 or 18.7. PostgreSQL 14 is no longer supported; 19 RC2 support is experimental. This supersedes the older compatibility paragraph above.

Invalid non-geometry transformation input now raises an SQL error instead of crashing. PostGIS functions/types resolve independently of the caller's search_path. Install matching files, reconnect, and migrate each existing database:

```sql
ALTER EXTENSION pg_eviltransform UPDATE TO '0.0.8';
```

### Version 0.0.9

This release requires PostgreSQL 15.20, 16.16, 17.12, 18.7 or 19.0 or later within the corresponding major, for both the server and build headers. Install matching files, reconnect, and run `ALTER EXTENSION pg_eviltransform UPDATE TO '0.0.9';`.

The release fixes cached geometry bounding boxes, parallel-query catalog access and Jenks numerical edge cases. Recompute stored custom-transform results from original geometries, refresh affected materialized views, and rebuild expression indexes using `ST_EvilTransform`; a library upgrade alone does not repair previously stored results. Function OIDs and dependent views are preserved by the upgrade script.
