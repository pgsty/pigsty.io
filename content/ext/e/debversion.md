---
title: "debversion"
linkTitle: "debversion"
description: "Debian version number data type"
weight: 3830
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://salsa.debian.org/postgresql/postgresql-debversion">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">https://salsa.debian.org/postgresql/postgresql-debversion</div>
    <div class="ext-card__desc">https://salsa.debian.org/postgresql/postgresql-debversion</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`debversion`**](/ext/e/debversion) | `1.2.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license gpl30orlater" href="/ext/license#gpl30orlater">GPL-3.0-or-later</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3830  | [**`debversion`**](/ext/e/debversion) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`semver`](/ext/e/semver) [`pg_text_semver`](/ext/e/pg_text_semver) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.0` | {{< pgvers "19,18,17,16,15" >}} | `debversion` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-debversion` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 |
| el8.aarch64 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.x86_64 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.aarch64 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.x86_64 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.aarch64 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 | N/A PGDG - 0 |
| d12.x86_64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| d12.aarch64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| d13.x86_64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| d13.aarch64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| u22.x86_64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| u22.aarch64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| u24.x86_64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| u24.aarch64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| u26.x86_64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
| u26.aarch64 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 | AVAIL PGDG 1.2.0 3 |
@ d12.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg12+1_amd64.deb pgdg 1.2.0 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg12+2_amd64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg12+1_amd64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg12+1_arm64.deb pgdg 1.2.0 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg12+2_arm64.deb pgdg 1.2.0 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg12+1_arm64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg13+1_amd64.deb pgdg 1.2.0 14.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg13+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg13+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg13+1_arm64.deb pgdg 1.2.0 14.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg13+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg13+1_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg22.04+2_amd64.deb pgdg 1.2.0 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg22.04+1_arm64.deb pgdg 1.2.0 15.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg22.04+2_arm64.deb pgdg 1.2.0 15.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg22.04+1_arm64.deb pgdg 1.2.0 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg24.04+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg24.04+1_arm64.deb pgdg 1.2.0 14.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg24.04+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg24.04+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg26.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg26.04+2_amd64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg26.04+1_amd64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-4.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg26.04+2_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-debversion postgresql-19-debversion_1.2.0-3.pgdg26.04+1_arm64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-19-debversion_1.2.0-3.pgdg26.04+1_arm64.deb
@ d12.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg12+1_amd64.deb pgdg 1.2.0 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg12+2_amd64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg12+1_amd64.deb pgdg 1.2.0 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg12+1_arm64.deb pgdg 1.2.0 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg12+2_arm64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg12+1_arm64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg13+1_amd64.deb pgdg 1.2.0 14.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg13+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg13+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg13+1_arm64.deb pgdg 1.2.0 14.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg13+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg13+1_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg22.04+2_amd64.deb pgdg 1.2.0 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg22.04+1_arm64.deb pgdg 1.2.0 15.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg22.04+2_arm64.deb pgdg 1.2.0 15.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg22.04+1_arm64.deb pgdg 1.2.0 15.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg24.04+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg24.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg24.04+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg24.04+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg26.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg26.04+2_amd64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg26.04+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-4.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg26.04+2_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-debversion postgresql-18-debversion_1.2.0-3.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-18-debversion_1.2.0-3.pgdg26.04+1_arm64.deb
@ d12.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg12+1_amd64.deb pgdg 1.2.0 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg12+2_amd64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg12+1_amd64.deb pgdg 1.2.0 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg12+1_arm64.deb pgdg 1.2.0 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg12+2_arm64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg12+1_arm64.deb pgdg 1.2.0 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg13+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg13+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg13+1_amd64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg13+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg13+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg13+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg22.04+2_amd64.deb pgdg 1.2.0 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg22.04+1_arm64.deb pgdg 1.2.0 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg22.04+2_arm64.deb pgdg 1.2.0 16.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg22.04+1_arm64.deb pgdg 1.2.0 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg24.04+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg24.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg24.04+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg24.04+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg26.04+1_amd64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg26.04+2_amd64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg26.04+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-4.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg26.04+2_arm64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-debversion postgresql-17-debversion_1.2.0-3.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-17-debversion_1.2.0-3.pgdg26.04+1_arm64.deb
@ d12.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg12+1_amd64.deb pgdg 1.2.0 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg12+2_amd64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg12+1_amd64.deb pgdg 1.2.0 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg12+1_arm64.deb pgdg 1.2.0 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg12+2_arm64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg12+1_arm64.deb pgdg 1.2.0 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg13+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg13+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg13+1_amd64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg13+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg13+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg13+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg22.04+2_amd64.deb pgdg 1.2.0 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg22.04+1_arm64.deb pgdg 1.2.0 16.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg22.04+2_arm64.deb pgdg 1.2.0 16.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg22.04+1_arm64.deb pgdg 1.2.0 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg24.04+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg24.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg24.04+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg24.04+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg26.04+1_amd64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg26.04+2_amd64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg26.04+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-4.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg26.04+2_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-debversion postgresql-16-debversion_1.2.0-3.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-16-debversion_1.2.0-3.pgdg26.04+1_arm64.deb
@ d12.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg12+1_amd64.deb pgdg 1.2.0 14.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg12+2_amd64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg12+1_amd64.deb pgdg 1.2.0 14.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg12+1_arm64.deb pgdg 1.2.0 14.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg12+2_arm64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg12+1_arm64.deb pgdg 1.2.0 14.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg13+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg13+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg13+1_amd64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg13+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg13+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg13+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg22.04+2_amd64.deb pgdg 1.2.0 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg22.04+1_amd64.deb pgdg 1.2.0 16.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg22.04+1_arm64.deb pgdg 1.2.0 16.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg22.04+2_arm64.deb pgdg 1.2.0 16.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg22.04+1_arm64.deb pgdg 1.2.0 16.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg24.04+2_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg24.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg24.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg24.04+2_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg24.04+1_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg26.04+1_amd64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg26.04+2_amd64.deb pgdg 1.2.0 13.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg26.04+1_amd64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-4.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg26.04+2_arm64.deb pgdg 1.2.0 13.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-debversion postgresql-15-debversion_1.2.0-3.pgdg26.04+1_arm64.deb pgdg 1.2.0 14.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-debversion/postgresql-15-debversion_1.2.0-3.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## Install

You can install `debversion` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install debversion
```

```bash {tab="pig" value="pig"}
pig ext install -y debversion -v 19  # PG 19
pig ext install -y debversion -v 18  # PG 18
pig ext install -y debversion -v 17  # PG 17
pig ext install -y debversion -v 16  # PG 16
pig ext install -y debversion -v 15  # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-debversion   # PG 19
apt install -y postgresql-18-debversion   # PG 18
apt install -y postgresql-17-debversion   # PG 17
apt install -y postgresql-16-debversion   # PG 16
apt install -y postgresql-15-debversion   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "debversion";
```




## Usage

> [debversion: Debian version number type for PostgreSQL](https://github.com/ATIX-AG/postgresql-debversion-evr)

The `debversion` extension provides Debian package version comparison functionality, implementing the same sorting logic used by `dpkg`.

```sql
CREATE EXTENSION debversion;
```

### Data Type

The `debversion` type stores Debian package version strings and compares them according to the Debian versioning specification (epoch:upstream-revision format).

```sql
CREATE TABLE packages (
    name    text,
    version debversion
);

INSERT INTO packages VALUES ('foo', '1.0-1'), ('foo', '2.0-1'), ('foo', '1.0-2');

SELECT * FROM packages ORDER BY version;
```

### Version Comparison

```sql
SELECT '1.60-26+b1'::debversion < '1.60+git20161116.90da8a0-1'::debversion;
```

### Operators

Standard comparison operators are supported: `=`, `<>`, `<`, `>`, `<=`, `>=`.

The comparison algorithm mirrors `dpkg --compare-versions`, ensuring results identical to standard Debian package management utilities.
