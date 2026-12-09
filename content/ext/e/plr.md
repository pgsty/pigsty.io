---
title: "plr"
linkTitle: "plr"
description: "load R interpreter and execute R script from within a database"
weight: 3100
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgres-plr/plr">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">postgres-plr/plr</div>
    <div class="ext-card__desc">https://github.com/postgres-plr/plr</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/plr-8.4.8.12.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">plr-8.4.8.12.tar.gz</div>
    <div class="ext-card__desc">plr-8.4.8.12.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`plr`**](/ext/e/plr) | `8.4.8.12` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3100  | [**`plr`**](/ext/e/plr) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`plxslt`](/ext/e/plxslt) [`pltcl`](/ext/e/pltcl) [`plperl`](/ext/e/plperl) [`pljava`](/ext/e/pljava) [`plsh`](/ext/e/plsh) [`plpython3u`](/ext/e/plpython3u) [`plpgsql`](/ext/e/plpgsql) [`plperlu`](/ext/e/plperlu) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`fbsql`](/ext/e/fbsql) |
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `8.4.8.12` | {{< pgvers "19,18,17,16,15" >}} | `plr` | - |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `8.4.8.12` | {{< pgvers "19,18,17,16,15" >}} | `plr_$v` | `R-core` |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `8.4.8.12` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-plr` | `r-base-core` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 8.4.8.12 7 | AVAIL PGDG 8.4.8.12 8 | AVAIL PGDG 8.4.8.12 9 | AVAIL PGDG 8.4.8.12 10 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 8.4.8.12 7 | AVAIL PGDG 8.4.8.12 8 | AVAIL PGDG 8.4.8.12 9 | AVAIL PGDG 8.4.8.12 9 |
| el9.x86_64 | AVAIL PGDG 8.4.8.12 6 | AVAIL PGDG 8.4.8.12 16 | AVAIL PGDG 8.4.8.12 17 | AVAIL PGDG 8.4.8.12 19 | AVAIL PGDG 8.4.8.12 19 |
| el9.aarch64 | AVAIL PGDG 8.4.8.12 6 | AVAIL PGDG 8.4.8.12 16 | AVAIL PGDG 8.4.8.12 17 | AVAIL PGDG 8.4.8.12 18 | AVAIL PGDG 8.4.8.12 18 |
| el10.x86_64 | AVAIL PGDG 8.4.8.12 6 | AVAIL PGDG 8.4.8.12 15 | AVAIL PGDG 8.4.8.12 15 | AVAIL PGDG 8.4.8.12 15 | AVAIL PGDG 8.4.8.12 15 |
| el10.aarch64 | AVAIL PGDG 8.4.8.12 6 | AVAIL PGDG 8.4.8.12 14 | AVAIL PGDG 8.4.8.12 14 | AVAIL PGDG 8.4.8.12 14 | AVAIL PGDG 8.4.8.12 14 |
| d12.x86_64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| d12.aarch64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| d13.x86_64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| d13.aarch64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| u22.x86_64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| u22.aarch64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| u24.x86_64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| u24.aarch64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| u26.x86_64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
| u26.aarch64 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 | AVAIL PGDG 8.4.8.12 3 |
@ el9.x86_64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.12 78.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/plr_19-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.12 78.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/plr_19-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.12 78.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/plr_19-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/plr_19-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/plr_19-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/plr_19-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/plr_19-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/plr_19-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/plr_19-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.10 76.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/plr_19-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 76.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/plr_19-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 76.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/plr_19-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/plr_19-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/plr_19-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.12 80.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/plr_19-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/plr_19-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/plr_19-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/plr_19-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/plr_19-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/plr_19-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 plr_19 plr_19-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.12 77.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/plr_19-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/plr_19-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/plr_19-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 plr_19 plr_19-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 77.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/plr_19-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg12+1_amd64.deb pgdg 8.4.8.12 136.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg12+2_amd64.deb pgdg 8.4.8.10 136.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg12+1_amd64.deb pgdg 8.4.8.10 136.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg12+1_arm64.deb pgdg 8.4.8.12 133.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg12+2_arm64.deb pgdg 8.4.8.10 133.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg12+1_arm64.deb pgdg 8.4.8.10 133.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg13+1_amd64.deb pgdg 8.4.8.12 136.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg13+2_amd64.deb pgdg 8.4.8.10 136.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg13+1_amd64.deb pgdg 8.4.8.10 136.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg13+1_arm64.deb pgdg 8.4.8.12 133.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg13+2_arm64.deb pgdg 8.4.8.10 133.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg13+1_arm64.deb pgdg 8.4.8.10 133.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.12 132.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb pgdg 8.4.8.10 132.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.10 132.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.12 129.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb pgdg 8.4.8.10 129.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.10 129.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.12 128.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb pgdg 8.4.8.10 127.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.10 127.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.12 124.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb pgdg 8.4.8.10 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.10 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.12 126.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb pgdg 8.4.8.10 126.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.10 125.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.12 122.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb pgdg 8.4.8.10 122.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-plr postgresql-19-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.10 122.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-19-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.12 80.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/plr_18-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 80.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/plr_18-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 80.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/plr_18-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.9 79.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/plr_18-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.6 77.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/plr_18-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.4 77.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/plr_18-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plr_18 plr_18-8.4.8-1PGDG.rhel8.x86_64.rpm pgdg 8.4.8 76.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/plr_18-8.4.8-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.12 78.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/plr_18-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 78.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/plr_18-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 77.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/plr_18-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.9 77.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/plr_18-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.6 75.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/plr_18-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.4 75.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/plr_18-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plr_18 plr_18-8.4.8-1PGDG.rhel8.aarch64.rpm pgdg 8.4.8 73.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/plr_18-8.4.8-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.12 78.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.12 78.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.12 78.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 77.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 77.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.9 77.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.9 77.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.6 75.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.6 75.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.6 75.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.4 75.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.4 75.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 plr_18 plr_18-8.4.8-1PGDG.rhel9.x86_64.rpm pgdg 8.4.8 73.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/plr_18-8.4.8-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.10 76.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 76.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 76.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 75.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 75.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.9 75.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.9 75.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.6 73.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.6 73.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.6 73.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.4 73.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.4 73.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 plr_18 plr_18-8.4.8-1PGDG.rhel9.aarch64.rpm pgdg 8.4.8 72.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/plr_18-8.4.8-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.12 80.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 79.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.9 78.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.9 78.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.6 76.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.6 76.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.6 77.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.4 76.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.4 76.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/plr_18-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.12 77.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.12 77.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.10 77.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.10 77.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 77.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.9 76.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.6 74.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.6 74.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.6 74.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.4 74.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.4 74.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 plr_18 plr_18-8.4.8-1PGDG.rhel10.aarch64.rpm pgdg 8.4.8 73.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/plr_18-8.4.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg12+1_amd64.deb pgdg 8.4.8.12 136.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg12+2_amd64.deb pgdg 8.4.8.10 136.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg12+1_amd64.deb pgdg 8.4.8.10 136.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg12+1_arm64.deb pgdg 8.4.8.12 133.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg12+2_arm64.deb pgdg 8.4.8.10 133.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg12+1_arm64.deb pgdg 8.4.8.10 132.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg13+1_amd64.deb pgdg 8.4.8.12 136.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg13+2_amd64.deb pgdg 8.4.8.10 136.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg13+1_amd64.deb pgdg 8.4.8.10 136.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg13+1_arm64.deb pgdg 8.4.8.12 133.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg13+2_arm64.deb pgdg 8.4.8.10 133.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg13+1_arm64.deb pgdg 8.4.8.10 133.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.12 132.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb pgdg 8.4.8.10 132.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.10 132.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.12 129.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb pgdg 8.4.8.10 129.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.10 129.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.12 127.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb pgdg 8.4.8.10 127.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.10 127.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.12 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb pgdg 8.4.8.10 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.10 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.12 126.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb pgdg 8.4.8.10 126.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.10 125.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.12 123.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb pgdg 8.4.8.10 122.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-plr postgresql-18-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.10 122.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-18-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.12 80.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 80.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 80.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.9 79.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.6 77.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.4 77.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plr_17 plr_17-8.4.8-1PGDG.rhel8.x86_64.rpm pgdg 8.4.8 76.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 plr_17 plr_17-8.4.7-1PGDG.rhel8.x86_64.rpm pgdg 8.4.7 75.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/plr_17-8.4.7-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.12 78.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 77.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.9 77.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.6 75.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.4 75.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.8-1PGDG.rhel8.aarch64.rpm pgdg 8.4.8 73.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 plr_17 plr_17-8.4.7-1PGDG.rhel8.aarch64.rpm pgdg 8.4.7 73.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/plr_17-8.4.7-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.12 78.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.12 78.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.12 78.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.10 77.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 77.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 77.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 77.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 77.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.9 77.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.9 77.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.6 75.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.6 75.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.6 75.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.4 74.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.4 75.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.8-1PGDG.rhel9.x86_64.rpm pgdg 8.4.8 73.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 plr_17 plr_17-8.4.7-1PGDG.rhel9.x86_64.rpm pgdg 8.4.7 73.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/plr_17-8.4.7-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.10 76.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 76.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 76.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 75.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 75.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.9 75.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.9 75.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.6 73.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.6 73.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.6 73.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.4 73.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.4 73.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.8-1PGDG.rhel9.aarch64.rpm pgdg 8.4.8 72.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 plr_17 plr_17-8.4.7-1PGDG.rhel9.aarch64.rpm pgdg 8.4.7 72.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/plr_17-8.4.7-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.10 79.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 78.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 78.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.9 78.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.9 78.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.6 76.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.6 76.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.6 77.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.4 76.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.4 76.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/plr_17-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.10 77.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 76.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.9 76.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.6 74.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.6 74.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.6 74.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.4 74.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.4 74.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 plr_17 plr_17-8.4.8-1PGDG.rhel10.aarch64.rpm pgdg 8.4.8 73.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/plr_17-8.4.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg12+1_amd64.deb pgdg 8.4.8.12 136.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg12+2_amd64.deb pgdg 8.4.8.10 136.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg12+1_amd64.deb pgdg 8.4.8.10 136.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg12+1_arm64.deb pgdg 8.4.8.12 132.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg12+2_arm64.deb pgdg 8.4.8.10 132.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg12+1_arm64.deb pgdg 8.4.8.10 132.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg13+1_amd64.deb pgdg 8.4.8.12 136.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg13+2_amd64.deb pgdg 8.4.8.10 136.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg13+1_amd64.deb pgdg 8.4.8.10 136.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg13+1_arm64.deb pgdg 8.4.8.12 133.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg13+2_arm64.deb pgdg 8.4.8.10 133.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg13+1_arm64.deb pgdg 8.4.8.10 133.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.12 156.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb pgdg 8.4.8.10 156.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.10 155.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.12 153.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb pgdg 8.4.8.10 153.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.10 152.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.12 127.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb pgdg 8.4.8.10 127.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.10 127.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.12 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb pgdg 8.4.8.10 124.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.10 124.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.12 126.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb pgdg 8.4.8.10 126.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.10 125.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.12 122.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb pgdg 8.4.8.10 122.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-plr postgresql-17-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.10 122.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-17-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.12 80.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 80.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 80.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.9 79.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.6 77.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.4 77.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.8-1PGDG.rhel8.x86_64.rpm pgdg 8.4.8 76.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.7-1PGDG.rhel8.x86_64.rpm pgdg 8.4.7 75.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 plr_16 plr_16-8.4.6-1PGDG.rhel8.x86_64.rpm pgdg 8.4.6 74.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/plr_16-8.4.6-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.12 78.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 77.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 77.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.9 77.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.6 75.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.4 75.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.8-1PGDG.rhel8.aarch64.rpm pgdg 8.4.8 73.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.7-1PGDG.rhel8.aarch64.rpm pgdg 8.4.7 73.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 plr_16 plr_16-8.4.6-1PGDG.rhel8.aarch64.rpm pgdg 8.4.6 72.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/plr_16-8.4.6-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.12 78.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.12 78.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.12 78.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.10 77.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 77.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 77.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 77.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 77.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.9 77.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.9 77.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.6 75.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.6 75.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.6 75.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.4 74.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.4 75.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.8-1PGDG.rhel9.x86_64.rpm pgdg 8.4.8 73.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.7-1PGDG.rhel9.x86_64.rpm pgdg 8.4.7 73.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.6-1PGDG.rhel9.x86_64.rpm pgdg 8.4.6 72.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/plr_16-8.4.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 plr_16 plr_16-8.4.6-1PGDG.rhel9.x86_64.rpm pgdg 8.4.6 73.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_16-8.4.6-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.12 76.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.10 76.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 76.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 76.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 75.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 75.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.9 75.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.9 75.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.6 73.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.6 73.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.6 73.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.4 73.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.4 73.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.8-1PGDG.rhel9.aarch64.rpm pgdg 8.4.8 72.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.7-1PGDG.rhel9.aarch64.rpm pgdg 8.4.7 72.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 plr_16 plr_16-8.4.6-1PGDG.rhel9.aarch64.rpm pgdg 8.4.6 71.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/plr_16-8.4.6-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.12 79.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 78.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.9 78.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.9 78.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.6 76.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.6 76.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.6 77.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.4 76.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.4 76.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/plr_16-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.12 77.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 77.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 76.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.9 76.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.6 74.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.6 74.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.6 74.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.4 74.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.4 74.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 plr_16 plr_16-8.4.8-1PGDG.rhel10.aarch64.rpm pgdg 8.4.8 73.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/plr_16-8.4.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg12+1_amd64.deb pgdg 8.4.8.12 136.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg12+2_amd64.deb pgdg 8.4.8.10 136.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg12+1_amd64.deb pgdg 8.4.8.10 136.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg12+1_arm64.deb pgdg 8.4.8.12 133.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg12+2_arm64.deb pgdg 8.4.8.10 132.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg12+1_arm64.deb pgdg 8.4.8.10 132.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg13+1_amd64.deb pgdg 8.4.8.12 136.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg13+2_amd64.deb pgdg 8.4.8.10 136.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg13+1_amd64.deb pgdg 8.4.8.10 136.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg13+1_arm64.deb pgdg 8.4.8.12 133.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg13+2_arm64.deb pgdg 8.4.8.10 133.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg13+1_arm64.deb pgdg 8.4.8.10 133.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.12 152.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb pgdg 8.4.8.10 152.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.10 151.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.12 149.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb pgdg 8.4.8.10 149.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.10 149.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.12 127.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb pgdg 8.4.8.10 127.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.10 127.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.12 124.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb pgdg 8.4.8.10 124.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.10 124.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.12 126.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb pgdg 8.4.8.10 125.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.10 125.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.12 122.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb pgdg 8.4.8.10 122.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-plr postgresql-16-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.10 122.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-16-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.12 81.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.8.12-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 81.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.8.10-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.10 80.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.8.10-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.9 80.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.8.9-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.6 78.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.8.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm pgdg 8.4.8.4 77.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.8.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.8-1PGDG.rhel8.x86_64.rpm pgdg 8.4.8 76.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.7-1PGDG.rhel8.x86_64.rpm pgdg 8.4.7 76.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.6-1PGDG.rhel8.x86_64.rpm pgdg 8.4.6 75.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 plr_15 plr_15-8.4.5-1.rhel8.x86_64.rpm pgdg 8.4.5 167.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/plr_15-8.4.5-1.rhel8.x86_64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.12 78.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.8.12-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 78.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.8.10-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.10 78.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.8.10-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.9 77.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.8.9-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.6 75.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.8.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm pgdg 8.4.8.4 75.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.8.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.8-1PGDG.rhel8.aarch64.rpm pgdg 8.4.8 74.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.7-1PGDG.rhel8.aarch64.rpm pgdg 8.4.7 73.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 plr_15 plr_15-8.4.6-1PGDG.rhel8.aarch64.rpm pgdg 8.4.6 73.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/plr_15-8.4.6-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.12 79.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.12-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.12 79.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.12-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.12 79.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.12-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm pgdg 8.4.8.10 78.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.10-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 78.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.10-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 78.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.10-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.10 78.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.10-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.10 78.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.10-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.9 77.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.9-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.9 77.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.9-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm pgdg 8.4.8.6 76.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.6 76.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.6 76.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.6-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm pgdg 8.4.8.4 75.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm pgdg 8.4.8.4 75.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.8-1PGDG.rhel9.x86_64.rpm pgdg 8.4.8 74.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.7-1PGDG.rhel9.x86_64.rpm pgdg 8.4.7 74.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.6-1PGDG.rhel9.x86_64.rpm pgdg 8.4.6 73.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 plr_15 plr_15-8.4.5-1.rhel9.x86_64.rpm pgdg 8.4.5 167.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/plr_15-8.4.5-1.rhel9.x86_64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.12 77.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.12-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.12 77.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.12-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.12 77.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.12-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm pgdg 8.4.8.10 76.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.10-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 76.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.10-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 76.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.10-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.10 76.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.10-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.10 76.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.10-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.9 76.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.9-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.9 76.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.9-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm pgdg 8.4.8.6 74.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.6 74.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.6 74.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.6-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm pgdg 8.4.8.4 73.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm pgdg 8.4.8.4 73.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.8-1PGDG.rhel9.aarch64.rpm pgdg 8.4.8 72.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.7-1PGDG.rhel9.aarch64.rpm pgdg 8.4.7 72.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 plr_15 plr_15-8.4.6-1PGDG.rhel9.aarch64.rpm pgdg 8.4.6 71.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/plr_15-8.4.6-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.12 80.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.12-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.12 80.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.12-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.12 80.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.12-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm pgdg 8.4.8.10 79.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.10-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 79.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.10-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.10-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.10 79.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.10-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.10 79.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.10-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.9 79.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.9-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.9 79.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.9-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm pgdg 8.4.8.6 77.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.6 77.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.6 77.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.6-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm pgdg 8.4.8.4 76.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm pgdg 8.4.8.4 77.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/plr_15-8.4.8.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.12 78.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.12-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.12 78.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.12-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.12 78.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.12-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm pgdg 8.4.8.10 77.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.10-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.10 77.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.10-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 77.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.10-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.10 77.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.10-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.9 77.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.9-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm pgdg 8.4.8.6 75.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.6 75.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.6 75.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.6-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm pgdg 8.4.8.4 74.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm pgdg 8.4.8.4 74.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 plr_15 plr_15-8.4.8-1PGDG.rhel10.aarch64.rpm pgdg 8.4.8 74.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/plr_15-8.4.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg12+1_amd64.deb pgdg 8.4.8.12 136.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg12+2_amd64.deb pgdg 8.4.8.10 136.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg12+1_amd64.deb pgdg 8.4.8.10 136.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg12+1_arm64.deb pgdg 8.4.8.12 133.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg12+2_arm64.deb pgdg 8.4.8.10 133.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg12+1_arm64.deb pgdg 8.4.8.10 133.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg13+1_amd64.deb pgdg 8.4.8.12 136.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg13+2_amd64.deb pgdg 8.4.8.10 136.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg13+1_amd64.deb pgdg 8.4.8.10 136.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg13+1_arm64.deb pgdg 8.4.8.12 133.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg13+2_arm64.deb pgdg 8.4.8.10 133.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg13+1_arm64.deb pgdg 8.4.8.10 133.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.12 152.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb pgdg 8.4.8.10 152.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb pgdg 8.4.8.10 152.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.12 149.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb pgdg 8.4.8.10 149.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb pgdg 8.4.8.10 148.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.12 128.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb pgdg 8.4.8.10 127.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb pgdg 8.4.8.10 127.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.12 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb pgdg 8.4.8.10 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb pgdg 8.4.8.10 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.12 126.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb pgdg 8.4.8.10 126.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb pgdg 8.4.8.10 126.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.12 122.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.12-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb pgdg 8.4.8.10 122.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-plr postgresql-15-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb pgdg 8.4.8.10 122.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/plr/postgresql-15-plr_8.4.8.10-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `plr` using `pig build`:

```bash
pig build pkg plr         # build RPM / DEB packages
```


## Install

You can install `plr` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install plr
```

```bash {tab="pig" value="pig"}
pig ext install -y plr -v 19  # PG 19
pig ext install -y plr -v 18  # PG 18
pig ext install -y plr -v 17  # PG 17
pig ext install -y plr -v 16  # PG 16
pig ext install -y plr -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y plr_19       # PG 19
dnf install -y plr_18       # PG 18
dnf install -y plr_17       # PG 17
dnf install -y plr_16       # PG 16
dnf install -y plr_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-plr   # PG 19
apt install -y postgresql-18-plr   # PG 18
apt install -y postgresql-17-plr   # PG 17
apt install -y postgresql-16-plr   # PG 16
apt install -y postgresql-15-plr   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "plr";
```

## Usage

Sources:

- [8.4.8.7 README](https://github.com/postgres-plr/plr/blob/REL8_4_8_7/README.md)
- [Versioned user guide](https://github.com/postgres-plr/plr/blob/REL8_4_8_7/userguide.md)
- [Control file](https://github.com/postgres-plr/plr/blob/REL8_4_8_7/plr.control)
- [Version 8.4.8.7 SQL](https://github.com/postgres-plr/plr/blob/REL8_4_8_7/plr--8.4.8.7.sql)

`plr` enables writing PostgreSQL functions in the R programming language, providing full access to R's statistical and data analysis capabilities.

```sql
CREATE EXTENSION plr;
```

### Create Functions

```sql
CREATE OR REPLACE FUNCTION r_max(integer, integer) RETURNS integer AS '
if (arg1 > arg2)
  return(arg1)
else
  return(arg2)
' LANGUAGE plr STRICT;

SELECT r_max(10, 20);  -- 20
```

With named arguments:

```sql
CREATE OR REPLACE FUNCTION sd(vals float8[]) RETURNS float AS '
sd(vals)
' LANGUAGE plr STRICT;

SELECT sd(ARRAY[1.0, 2.0, 3.0, 4.0, 5.0]);
```

### Argument Handling

- Unnamed arguments are available as `arg1`, `arg2`, ...; an explicitly named parameter replaces its corresponding `argN` variable.
- Scalar SQL NULL becomes R NULL; null array elements become R `NA`. A `STRICT` function skips calls with a whole NULL argument, not arrays containing null elements.
- Composite types (rows) are passed as R data.frames
- One-dimensional arrays become R vectors; two-dimensional arrays become matrices and three-dimensional arrays become R arrays. Higher dimensions are unsupported.

```sql
CREATE OR REPLACE FUNCTION r_max(integer, integer) RETURNS integer AS '
if (is.null(arg1) && is.null(arg2))
  return(NULL)
if (is.null(arg1))
  return(arg2)
if (is.null(arg2))
  return(arg1)
if (arg1 > arg2)
  return(arg1)
return(arg2)
' LANGUAGE plr;
```

### Database Access via SPI

```sql
CREATE OR REPLACE FUNCTION test_spi(text) RETURNS SETOF record AS '
pg.spi.exec(arg1)
' LANGUAGE plr;

SELECT * FROM test_spi('SELECT oid, typname FROM pg_type LIMIT 5')
  AS t(oid oid, typname name);
```

Initialize the type OID variables in the same connection before calling a function that prepares a parameterized query:

```sql
SELECT load_r_typenames();

CREATE OR REPLACE FUNCTION lookup_type(type_name text)
RETURNS SETOF record AS $$
sp <- pg.spi.prepare(
  'SELECT oid, typname FROM pg_type WHERE typname = $1',
  c(NAMEOID)
)
pg.spi.execp(sp, list(type_name))
$$ LANGUAGE plr;

SELECT * FROM lookup_type('text') AS t(oid oid, typname name);
```

### Set-Returning Functions

Return an R vector for a set of scalar values:

```sql
CREATE OR REPLACE FUNCTION get_numbers(n int) RETURNS SETOF integer AS '
1:n
' LANGUAGE plr;

SELECT * FROM get_numbers(5);
```

### Window Functions

```sql
CREATE OR REPLACE FUNCTION r_regr_slope(float8, float8, int)
RETURNS float8 AS '
slope <- NA
y <- farg1
x <- farg2
if (fnumrows == arg3 + 1L)
  try(slope <- lm(y ~ x)$coefficients[2])
return(slope)
' LANGUAGE plr WINDOW;
```

Window functions receive `farg1..fargN` (vectors of values in the window frame), `fnumrows` (frame size), and `prownum` (current row position in partition).

### Global Variables

Persist data across function calls using R's global environment:

```sql
CREATE OR REPLACE FUNCTION set_state(key text, val text) RETURNS void AS '
assign(key, val, env=.GlobalEnv)
' LANGUAGE plr;
```

### Useful Support Functions

```sql
SELECT load_r_typenames();  -- Load type OID variables
SELECT * FROM r_typenames(); -- List available type OIDs
SELECT plr_version();        -- PL/R version
```

### Trigger Functions

PL/R supports trigger functions with access to `pg.tg.name`, `pg.tg.relname`, `pg.tg.when`, `pg.tg.level`, `pg.tg.op`, `pg.tg.new`, and `pg.tg.old`.

### Runtime and Privileges

This page follows PL/R 8.4.8.7. PL/R is an untrusted language: creating its functions requires a superuser, and R code runs with the PostgreSQL operating-system user's access to files and processes. Review function bodies and EXECUTE grants accordingly. The R shared library must be available, and upstream requires `R_HOME` in the PostgreSQL server process environment before startup on Unix systems. Adding it only to an interactive client shell does not configure the server.

SQL scalar NULL converts to R NULL, while null elements within an array convert to R NA; declaring a function STRICT prevents calls with null arguments. R global state belongs to a backend process, not to all sessions or to a durable database table. Upstream revokes PUBLIC execution of environment-changing helpers including `plr_set_rhome(text)`; use an administrator-managed runtime rather than exposing these helpers to application roles. Normal usage does not require shared preload.
