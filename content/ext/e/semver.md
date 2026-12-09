---
title: "semver"
linkTitle: "semver"
description: "Semantic version data type"
weight: 3510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/theory/pg-semver">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">theory/pg-semver</div>
    <div class="ext-card__desc">https://github.com/theory/pg-semver</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg-semver-0.43.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg-semver-0.43.0.tar.gz</div>
    <div class="ext-card__desc">pg-semver-0.43.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_semver`**](/ext/e/semver) | `0.43.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3510  | [**`semver`**](/ext/e/semver) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_text_semver`](/ext/e/pg_text_semver) [`debversion`](/ext/e/debversion) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> 0.42.0 changes hashing; REINDEX all semver hash indexes.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.43.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_semver` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.43.0` | {{< pgvers "19,18,17,16,15" >}} | `semver_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.43.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-semver` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 8 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 7 |
| el9.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 14 |
| el9.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 13 |
| el10.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 |
| el10.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 11 | AVAIL PGDG 0.43.0 11 | AVAIL PGDG 0.43.0 11 | AVAIL PGDG 0.43.0 11 |
| d12.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| d12.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| d13.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| d13.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u22.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u22.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u24.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u24.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u26.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u26.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
@ el9.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/semver_19-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/semver_19-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/semver_19-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/semver_19-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/semver_19-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/semver_19-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/semver_19-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/semver_19-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/semver_19-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/semver_19-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/semver_19-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/semver_19-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 45.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/semver_18-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.40.0-1PGDG.rhel8.x86_64.rpm pgdg 0.40.0 27.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.40.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 44.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/semver_18-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.40.0-1PGDG.rhel8.aarch64.rpm pgdg 0.40.0 27.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.40.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/semver_18-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.40.0-1PGDG.rhel9.x86_64.rpm pgdg 0.40.0 26.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.40.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/semver_18-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 26.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 26.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 26.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.40.0-1PGDG.rhel9.aarch64.rpm pgdg 0.40.0 26.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.40.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 45.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/semver_18-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 27.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 45.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/semver_18-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 43.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 36.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 36.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 36.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 44.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/semver_17-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.32.1-1PGDG.rhel8.x86_64.rpm pgdg 0.32.1 27.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.32.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 43.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/semver_17-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.32.1-1PGDG.rhel8.aarch64.rpm pgdg 0.32.1 26.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.32.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/semver_17-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.32.1-1PGDG.rhel9.x86_64.rpm pgdg 0.32.1 26.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.32.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/semver_17-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 26.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 26.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 26.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.32.1-1PGDG.rhel9.aarch64.rpm pgdg 0.32.1 26.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.32.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 45.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/semver_17-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 27.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 44.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/semver_17-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 40.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 37.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 44.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/semver_16-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.32.1-1PGDG.rhel8.x86_64.rpm pgdg 0.32.1 27.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.32.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 43.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/semver_16-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.32.1-1PGDG.rhel8.aarch64.rpm pgdg 0.32.1 26.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.32.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/semver_16-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.32.1-1PGDG.rhel9.x86_64.rpm pgdg 0.32.1 26.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.32.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/semver_16-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 26.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 26.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 26.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.32.1-1PGDG.rhel9.aarch64.rpm pgdg 0.32.1 25.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.32.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 45.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/semver_16-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 27.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 44.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/semver_16-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 40.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 37.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 35.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 41.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 45.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/semver_15-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.32.1-1PGDG.rhel8.x86_64.rpm pgdg 0.32.1 27.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.32.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.32.0-1.rhel8.x86_64.rpm pgdg 0.32.0 41.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.32.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.31.2-1.rhel8.x86_64.rpm pgdg 0.31.2 40.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.31.2-1.rhel8.x86_64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 44.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/semver_15-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.32.1-1PGDG.rhel8.aarch64.rpm pgdg 0.32.1 26.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.32.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.32.0-1.rhel8.aarch64.rpm pgdg 0.32.0 41.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.32.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/semver_15-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.32.1-1PGDG.rhel9.x86_64.rpm pgdg 0.32.1 26.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.32.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.32.0-1.rhel9.x86_64.rpm pgdg 0.32.0 42.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.32.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.31.2-1.rhel9.x86_64.rpm pgdg 0.31.2 40.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.31.2-1.rhel9.x86_64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/semver_15-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 27.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 27.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 27.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.32.1-1PGDG.rhel9.aarch64.rpm pgdg 0.32.1 26.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.32.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.32.0-1.rhel9.aarch64.rpm pgdg 0.32.0 41.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.32.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 30.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 46.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/semver_15-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 28.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 30.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 30.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 45.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/semver_15-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 43.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 41.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 37.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 36.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 36.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_semver` using `pig build`:

```bash
pig build pkg pg_semver         # build RPM / DEB packages
```


## Install

You can install `pg_semver` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_semver
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_semver -v 19  # PG 19
pig ext install -y pg_semver -v 18  # PG 18
pig ext install -y pg_semver -v 17  # PG 17
pig ext install -y pg_semver -v 16  # PG 16
pig ext install -y pg_semver -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y semver_19       # PG 19
dnf install -y semver_18       # PG 18
dnf install -y semver_17       # PG 17
dnf install -y semver_16       # PG 16
dnf install -y semver_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-semver   # PG 19
apt install -y postgresql-18-semver   # PG 18
apt install -y postgresql-17-semver   # PG 17
apt install -y postgresql-16-semver   # PG 16
apt install -y postgresql-15-semver   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "semver";
```

## Usage

Sources:

- [doc/semver.md](https://api.pgxn.org/src/semver/semver-0.43.0/doc/semver.md)
- [Changes](https://api.pgxn.org/src/semver/semver-0.43.0/Changes)
- [semver.control](https://api.pgxn.org/src/semver/semver-0.43.0/semver.control)
- [sql/semver.sql](https://api.pgxn.org/src/semver/semver-0.43.0/sql/semver.sql)

`semver` provides a Semantic Versioning 2.0.0 data type, comparison operators and the `semverrange` range type. Version 0.43.0 keeps the hash behavior introduced in 0.42.0; indexes created under older hash semantics still need the historical REINDEX.

### Core Workflow

```sql
CREATE EXTENSION semver;
SELECT '1.2.0'::semver > '1.2.0-b1'::semver;
SELECT '1.2.0'::semver = '1.2.0+build1'::semver;
SELECT to_semver('1.0'), is_semver('1.2.0');
SELECT get_semver_major('4.2.0'::semver);
SELECT '1.0.5'::semver <@ '[1.0.0,2.0.0)'::semverrange;
```

### Operational Boundaries

`semver(text)` and casts from `text` require valid semantic versions; `to_semver(text)` performs more permissive conversion, and `is_semver(text)` checks validity. `get_semver_major`, `get_semver_minor` and `get_semver_patch` return integer components; `get_semver_prerelease` returns the prerelease text. Casts also accept `numeric`, `real`, `double precision`, `integer`, `bigint` and `smallint`. Version 0.43.0 retains the 0.42.0 rejection of Infinity and NaN instead of producing malformed versions.

The comparison operators `=`, `<>`, `<`, `<=`, `>` and `>=`, plus `MIN(semver)` and `MAX(semver)`, use semantic ordering. A prerelease sorts before its final release; build metadata does not affect precedence. Btree and hash indexes are available. `semverrange` supports standard range operations.

Install this native, untrusted extension with administrator privileges. After installing 0.43.0, run `ALTER EXTENSION semver UPDATE` and use REINDEX on every existing hash index containing semver keys. The hash change is not repaired by updating the extension’s SQL definitions alone. The release also fixes ordering of alphanumeric prerelease identifiers beginning with a digit and validation of strings with multiple plus signs. When upgrading from old releases, inspect the upstream compatibility notes for previously accepted invalid values.
