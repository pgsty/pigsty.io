---
title: "pg_polyline"
linkTitle: "pg_polyline"
description: "Fast Google Encoded Polyline encoding & decoding for postgres"
weight: 1570
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/yihong0618/pg_polyline">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">yihong0618/pg_polyline</div>
    <div class="ext-card__desc">https://github.com/yihong0618/pg_polyline</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_polyline-0.0.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_polyline-0.0.1.tar.gz</div>
    <div class="ext-card__desc">pg_polyline-0.0.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_polyline`**](/ext/e/pg_polyline) | `0.0.1` | <a class="ext-badge ext-badge--cate gis" href="/ext/cate/gis">GIS</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1570  | [**`pg_polyline`**](/ext/e/pg_polyline) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`h3`](/ext/e/h3) [`pgrouting`](/ext/e/pgrouting) [`mobilitydb`](/ext/e/mobilitydb) [`postgis`](/ext/e/postgis) [`pg_geohash`](/ext/e/pg_geohash) [`qdgc`](/ext/e/qdgc) [`q3c`](/ext/e/q3c) [`pointcloud`](/ext/e/pointcloud) [`pg_eviltransform`](/ext/e/pg_eviltransform) [`earthdistance`](/ext/e/earthdistance) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_polyline` | - |
| [**RPM**](/ext/rpm#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_polyline_$v` | - |
| [**DEB**](/ext/deb#gis) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-polyline` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el9.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el10.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el10.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d12.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
@ el9.x86_64 19 pg_polyline_19 pg_polyline_19-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 888.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_polyline_19-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_polyline_19 pg_polyline_19-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 849.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_polyline_19-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_polyline_19 pg_polyline_19-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 889.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_polyline_19-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_polyline_19 pg_polyline_19-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 849.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_polyline_19-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb pigsty 0.0.1 603.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb pigsty 0.0.1 524.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb pigsty 0.0.1 603.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb pigsty 0.0.1 526.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb pigsty 0.0.1 671.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb pigsty 0.0.1 619.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb pigsty 0.0.1 663.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb pigsty 0.0.1 612.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb pigsty 0.0.1 659.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-polyline postgresql-19-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb pigsty 0.0.1 611.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-19-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_polyline_18 pg_polyline_18-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 855.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_polyline_18-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_polyline_18 pg_polyline_18-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 768.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_polyline_18-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_polyline_18 pg_polyline_18-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 882.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_polyline_18-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_polyline_18 pg_polyline_18-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 845.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_polyline_18-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_polyline_18 pg_polyline_18-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 882.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_polyline_18-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_polyline_18 pg_polyline_18-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 846.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_polyline_18-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb pigsty 0.0.1 600.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb pigsty 0.0.1 524.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb pigsty 0.0.1 601.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb pigsty 0.0.1 525.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb pigsty 0.0.1 668.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb pigsty 0.0.1 617.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb pigsty 0.0.1 660.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb pigsty 0.0.1 611.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb pigsty 0.0.1 656.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-polyline postgresql-18-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb pigsty 0.0.1 609.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-18-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_polyline_17 pg_polyline_17-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 853.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_polyline_17-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_polyline_17 pg_polyline_17-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 765.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_polyline_17-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_polyline_17 pg_polyline_17-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 877.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_polyline_17-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_polyline_17 pg_polyline_17-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 838.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_polyline_17-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_polyline_17 pg_polyline_17-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 877.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_polyline_17-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_polyline_17 pg_polyline_17-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 839.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_polyline_17-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb pigsty 0.0.1 598.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb pigsty 0.0.1 521.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb pigsty 0.0.1 598.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb pigsty 0.0.1 521.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb pigsty 0.0.1 664.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb pigsty 0.0.1 614.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb pigsty 0.0.1 658.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb pigsty 0.0.1 608.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb pigsty 0.0.1 653.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-polyline postgresql-17-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb pigsty 0.0.1 606.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-17-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_polyline_16 pg_polyline_16-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 851.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_polyline_16-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_polyline_16 pg_polyline_16-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 763.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_polyline_16-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_polyline_16 pg_polyline_16-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 877.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_polyline_16-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_polyline_16 pg_polyline_16-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 836.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_polyline_16-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_polyline_16 pg_polyline_16-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 877.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_polyline_16-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_polyline_16 pg_polyline_16-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 837.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_polyline_16-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb pigsty 0.0.1 597.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb pigsty 0.0.1 520.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb pigsty 0.0.1 597.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb pigsty 0.0.1 522.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb pigsty 0.0.1 665.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb pigsty 0.0.1 613.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb pigsty 0.0.1 655.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb pigsty 0.0.1 606.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb pigsty 0.0.1 652.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-polyline postgresql-16-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb pigsty 0.0.1 604.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-16-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_polyline_15 pg_polyline_15-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 841.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_polyline_15-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_polyline_15 pg_polyline_15-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 755.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_polyline_15-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_polyline_15 pg_polyline_15-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 869.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_polyline_15-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_polyline_15 pg_polyline_15-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 828.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_polyline_15-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_polyline_15 pg_polyline_15-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 869.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_polyline_15-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_polyline_15 pg_polyline_15-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 830.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_polyline_15-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb pigsty 0.0.1 594.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb pigsty 0.0.1 519.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb pigsty 0.0.1 595.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb pigsty 0.0.1 518.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb pigsty 0.0.1 662.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb pigsty 0.0.1 610.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb pigsty 0.0.1 652.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb pigsty 0.0.1 602.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb pigsty 0.0.1 649.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-polyline postgresql-15-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb pigsty 0.0.1 601.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-polyline/postgresql-15-pg-polyline_0.0.1-4PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_polyline` using `pig build`:

```bash
pig build pkg pg_polyline         # build RPM / DEB packages
```


## Install

You can install `pg_polyline` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_polyline
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_polyline -v 19  # PG 19
pig ext install -y pg_polyline -v 18  # PG 18
pig ext install -y pg_polyline -v 17  # PG 17
pig ext install -y pg_polyline -v 16  # PG 16
pig ext install -y pg_polyline -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_polyline_19       # PG 19
dnf install -y pg_polyline_18       # PG 18
dnf install -y pg_polyline_17       # PG 17
dnf install -y pg_polyline_16       # PG 16
dnf install -y pg_polyline_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-polyline   # PG 19
apt install -y postgresql-18-pg-polyline   # PG 18
apt install -y postgresql-17-pg-polyline   # PG 17
apt install -y postgresql-16-pg-polyline   # PG 16
apt install -y postgresql-15-pg-polyline   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_polyline";
```




## Usage

> [pg_polyline: Google Encoded Polyline encoding & decoding for PostgreSQL](https://github.com/yihong0618/pg_polyline)

Fast Google Encoded Polyline encoding & decoding as a PostgreSQL extension. Built with `pgrx`.

```sql
CREATE EXTENSION pg_polyline;

-- Encode an array of points to a polyline string
SELECT polyline_encode(
  ARRAY[point(-120.2, 38.5), point(-120.95, 40.7), point(-126.453, 43.252)], 6
);
--          polyline_encode
-- ----------------------------------
--  _izlhA~rlgdF_{geC~ywl@_kwzCn`{nI

-- Decode a polyline string back to points
SELECT polyline_decode('_ibE_seK_seK_seK', 6);
--       polyline_decode
-- ---------------------------
--  {"(0.2,0.1)","(0.4,0.3)"}
```

The second parameter is the precision (number of decimal places).
