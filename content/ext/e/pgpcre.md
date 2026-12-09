---
title: "pgpcre"
linkTitle: "pgpcre"
description: "Perl Compatible Regular Expression functions"
weight: 4240
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/petere/pgpcre">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">petere/pgpcre</div>
    <div class="ext-card__desc">https://github.com/petere/pgpcre</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgpcre-0.20190509.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgpcre-0.20190509.tar.gz</div>
    <div class="ext-card__desc">pgpcre-0.20190509.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgpcre`**](/ext/e/pgpcre) | `0.20190509` | <a class="ext-badge ext-badge--cate util" href="/ext/cate/util">UTIL</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4240  | [**`pgpcre`**](/ext/e/pgpcre) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_trgm`](/ext/e/pg_trgm) [`re2`](/ext/e/re2) [`omni_regex`](/ext/e/omni_regex) [`pg_similarity`](/ext/e/pg_similarity) [`fuzzystrmatch`](/ext/e/fuzzystrmatch) [`smlar`](/ext/e/smlar) [`biscuit`](/ext/e/biscuit) [`pg_bigm`](/ext/e/pg_bigm) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG supplies RPM and DEB packages for PostgreSQL 14-18, including EL10. The Pigsty RPM recipe remains limited to EL8/EL9 because it uses legacy PCRE 1.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#util) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.20190509` | {{< pgvers "19,18,17,16,15" >}} | `pgpcre` | - |
| [**RPM**](/ext/rpm#util) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.20190509` | {{< pgvers "19,18,17,16,15" >}} | `pgpcre_$v` | - |
| [**DEB**](/ext/deb#util) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.20190509` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgpcre` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.20190509 2 | AVAIL PGDG 0.20190509 2 | AVAIL PGDG 0.20190509 2 | AVAIL PGDG 0.20190509 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.20190509 2 | AVAIL PGDG 0.20190509 2 | AVAIL PGDG 0.20190509 2 | AVAIL PGDG 0.20190509 2 |
| el9.x86_64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 5 | AVAIL PGDG 0.20190509 5 | AVAIL PGDG 0.20190509 5 | AVAIL PGDG 0.20190509 5 |
| el9.aarch64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 5 | AVAIL PGDG 0.20190509 5 | AVAIL PGDG 0.20190509 5 | AVAIL PGDG 0.20190509 5 |
| el10.x86_64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 6 | AVAIL PGDG 0.20190509 7 | AVAIL PGDG 0.20190509 7 | AVAIL PGDG 0.20190509 7 |
| el10.aarch64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 6 | AVAIL PGDG 0.20190509 7 | AVAIL PGDG 0.20190509 7 | AVAIL PGDG 0.20190509 7 |
| d12.x86_64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| d12.aarch64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| d13.x86_64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| d13.aarch64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| u22.x86_64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| u22.aarch64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| u24.x86_64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| u24.aarch64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| u26.x86_64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
| u26.aarch64 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 | AVAIL PGDG 0.20190509 3 |
@ el9.x86_64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel9.9.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgpcre_19-0.20190509-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgpcre_19-0.20190509-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel9.7.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgpcre_19-0.20190509-10PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel9.9.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgpcre_19-0.20190509-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgpcre_19-0.20190509-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel9.7.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgpcre_19-0.20190509-10PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel10.3.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgpcre_19-0.20190509-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 19.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgpcre_19-0.20190509-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel10.1.x86_64.rpm pgdg 0.20190509 19.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgpcre_19-0.20190509-10PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel10.3.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgpcre_19-0.20190509-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgpcre_19-0.20190509-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgpcre_19 pgpcre_19-0.20190509-10PGDG.rhel10.1.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgpcre_19-0.20190509-10PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg12+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg12+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg12+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg12+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg12+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg12+1_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg13+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg13+2_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg13+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg13+1_arm64.deb pgdg 0.20190509 18.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg13+2_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg13+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb pgdg 0.20190509 18.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pgpcre postgresql-19-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-19-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel8.10.x86_64.rpm pgdg 0.20190509 18.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpcre_18-0.20190509-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-3PGDG.rhel8.x86_64.rpm pgdg 0.20190509 17.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpcre_18-0.20190509-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel8.10.aarch64.rpm pgdg 0.20190509 18.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpcre_18-0.20190509-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-3PGDG.rhel8.aarch64.rpm pgdg 0.20190509 17.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpcre_18-0.20190509-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel9.9.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpcre_18-0.20190509-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpcre_18-0.20190509-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel9.7.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpcre_18-0.20190509-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-6PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpcre_18-0.20190509-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-3PGDG.rhel9.x86_64.rpm pgdg 0.20190509 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpcre_18-0.20190509-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel9.9.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpcre_18-0.20190509-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpcre_18-0.20190509-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel9.7.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpcre_18-0.20190509-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-6PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpcre_18-0.20190509-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-3PGDG.rhel9.aarch64.rpm pgdg 0.20190509 17.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpcre_18-0.20190509-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel10.3.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpcre_18-0.20190509-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpcre_18-0.20190509-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel10.1.x86_64.rpm pgdg 0.20190509 19.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpcre_18-0.20190509-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-6PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 18.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpcre_18-0.20190509-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-4PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpcre_18-0.20190509-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 18 pgpcre_18 pgpcre_18-0.20190509-3PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpcre_18-0.20190509-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel10.3.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpcre_18-0.20190509-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpcre_18-0.20190509-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-10PGDG.rhel10.1.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpcre_18-0.20190509-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-6PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpcre_18-0.20190509-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-4PGDG.rhel10.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpcre_18-0.20190509-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 18 pgpcre_18 pgpcre_18-0.20190509-3PGDG.rhel10.aarch64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpcre_18-0.20190509-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg12+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg12+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg12+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg12+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg12+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg12+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg13+1_amd64.deb pgdg 0.20190509 18.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg13+2_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg13+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg13+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg13+2_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg13+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgpcre postgresql-18-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-18-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel8.10.x86_64.rpm pgdg 0.20190509 18.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpcre_17-0.20190509-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-1PGDG.rhel8.x86_64.rpm pgdg 0.20190509 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpcre_17-0.20190509-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel8.10.aarch64.rpm pgdg 0.20190509 18.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpcre_17-0.20190509-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-1PGDG.rhel8.aarch64.rpm pgdg 0.20190509 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpcre_17-0.20190509-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel9.9.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpcre_17-0.20190509-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpcre_17-0.20190509-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel9.7.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpcre_17-0.20190509-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-6PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpcre_17-0.20190509-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-1PGDG.rhel9.x86_64.rpm pgdg 0.20190509 17.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpcre_17-0.20190509-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel9.9.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpcre_17-0.20190509-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpcre_17-0.20190509-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel9.7.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpcre_17-0.20190509-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-6PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 17.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpcre_17-0.20190509-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-1PGDG.rhel9.aarch64.rpm pgdg 0.20190509 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpcre_17-0.20190509-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel10.3.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpcre_17-0.20190509-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpcre_17-0.20190509-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel10.1.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpcre_17-0.20190509-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-6PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 18.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpcre_17-0.20190509-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-4PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpcre_17-0.20190509-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-3PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpcre_17-0.20190509-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgpcre_17 pgpcre_17-0.20190509-2PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpcre_17-0.20190509-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel10.3.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpcre_17-0.20190509-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpcre_17-0.20190509-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-10PGDG.rhel10.1.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpcre_17-0.20190509-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-6PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpcre_17-0.20190509-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-4PGDG.rhel10.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpcre_17-0.20190509-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-3PGDG.rhel10.aarch64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpcre_17-0.20190509-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgpcre_17 pgpcre_17-0.20190509-2PGDG.rhel10.aarch64.rpm pgdg 0.20190509 17.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpcre_17-0.20190509-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg12+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg12+2_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg12+1_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg12+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg12+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg12+1_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg13+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg13+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg13+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg13+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg13+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg13+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb pgdg 0.20190509 18.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb pgdg 0.20190509 18.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgpcre postgresql-17-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-17-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel8.10.x86_64.rpm pgdg 0.20190509 18.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpcre_16-0.20190509-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-1PGDG.rhel8.x86_64.rpm pgdg 0.20190509 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpcre_16-0.20190509-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel8.10.aarch64.rpm pgdg 0.20190509 18.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpcre_16-0.20190509-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-1PGDG.rhel8.aarch64.rpm pgdg 0.20190509 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpcre_16-0.20190509-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel9.9.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpcre_16-0.20190509-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpcre_16-0.20190509-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel9.7.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpcre_16-0.20190509-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-6PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpcre_16-0.20190509-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-1PGDG.rhel9.x86_64.rpm pgdg 0.20190509 17.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpcre_16-0.20190509-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel9.9.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpcre_16-0.20190509-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpcre_16-0.20190509-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel9.7.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpcre_16-0.20190509-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-6PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 17.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpcre_16-0.20190509-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-1PGDG.rhel9.aarch64.rpm pgdg 0.20190509 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpcre_16-0.20190509-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel10.3.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpcre_16-0.20190509-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpcre_16-0.20190509-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel10.1.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpcre_16-0.20190509-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-6PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 18.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpcre_16-0.20190509-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-4PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpcre_16-0.20190509-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-3PGDG.rhel10.x86_64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpcre_16-0.20190509-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgpcre_16 pgpcre_16-0.20190509-2PGDG.rhel10.x86_64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpcre_16-0.20190509-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel10.3.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpcre_16-0.20190509-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpcre_16-0.20190509-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-10PGDG.rhel10.1.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpcre_16-0.20190509-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-6PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpcre_16-0.20190509-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-4PGDG.rhel10.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpcre_16-0.20190509-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-3PGDG.rhel10.aarch64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpcre_16-0.20190509-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgpcre_16 pgpcre_16-0.20190509-2PGDG.rhel10.aarch64.rpm pgdg 0.20190509 17.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpcre_16-0.20190509-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg12+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg12+2_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg12+1_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg12+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg12+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg12+1_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg13+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg13+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg13+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg13+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg13+2_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg13+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb pgdg 0.20190509 19.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb pgdg 0.20190509 18.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb pgdg 0.20190509 18.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgpcre postgresql-16-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-16-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel8.10.x86_64.rpm pgdg 0.20190509 18.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpcre_15-0.20190509-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-1PGDG.rhel8.x86_64.rpm pgdg 0.20190509 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpcre_15-0.20190509-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel8.10.aarch64.rpm pgdg 0.20190509 18.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpcre_15-0.20190509-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-1PGDG.rhel8.aarch64.rpm pgdg 0.20190509 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpcre_15-0.20190509-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel9.9.x86_64.rpm pgdg 0.20190509 19.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpcre_15-0.20190509-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpcre_15-0.20190509-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel9.7.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpcre_15-0.20190509-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-6PGDG.rhel9.8.x86_64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpcre_15-0.20190509-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-1PGDG.rhel9.x86_64.rpm pgdg 0.20190509 17.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpcre_15-0.20190509-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel9.9.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpcre_15-0.20190509-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpcre_15-0.20190509-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel9.7.aarch64.rpm pgdg 0.20190509 18.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpcre_15-0.20190509-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-6PGDG.rhel9.8.aarch64.rpm pgdg 0.20190509 17.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpcre_15-0.20190509-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-1PGDG.rhel9.aarch64.rpm pgdg 0.20190509 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpcre_15-0.20190509-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel10.3.x86_64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpcre_15-0.20190509-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 19.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpcre_15-0.20190509-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel10.1.x86_64.rpm pgdg 0.20190509 19.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpcre_15-0.20190509-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-6PGDG.rhel10.2.x86_64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpcre_15-0.20190509-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-4PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpcre_15-0.20190509-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-3PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpcre_15-0.20190509-3PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgpcre_15 pgpcre_15-0.20190509-2PGDG.rhel10.x86_64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpcre_15-0.20190509-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel10.3.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpcre_15-0.20190509-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpcre_15-0.20190509-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-10PGDG.rhel10.1.aarch64.rpm pgdg 0.20190509 19.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpcre_15-0.20190509-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-6PGDG.rhel10.2.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpcre_15-0.20190509-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-4PGDG.rhel10.aarch64.rpm pgdg 0.20190509 18.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpcre_15-0.20190509-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-3PGDG.rhel10.aarch64.rpm pgdg 0.20190509 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpcre_15-0.20190509-3PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgpcre_15 pgpcre_15-0.20190509-2PGDG.rhel10.aarch64.rpm pgdg 0.20190509 17.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpcre_15-0.20190509-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg12+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg12+2_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg12+1_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg12+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg12+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg12+1_arm64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg13+1_amd64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg13+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg13+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg13+1_arm64.deb pgdg 0.20190509 18.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg13+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg13+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb pgdg 0.20190509 19.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb pgdg 0.20190509 18.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb pgdg 0.20190509 18.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb pgdg 0.20190509 18.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb pgdg 0.20190509 18.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb pgdg 0.20190509 18.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb pgdg 0.20190509 18.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgpcre postgresql-15-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb pgdg 0.20190509 18.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgpcre/postgresql-15-pgpcre_0.20190509-9.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM packages for `pgpcre` using `pig build`:

```bash
pig build pkg pgpcre         # build RPM packages
```


## Install

You can install `pgpcre` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgpcre
```

```bash {tab="pig" value="pig"}
pig ext install -y pgpcre -v 19  # PG 19
pig ext install -y pgpcre -v 18  # PG 18
pig ext install -y pgpcre -v 17  # PG 17
pig ext install -y pgpcre -v 16  # PG 16
pig ext install -y pgpcre -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgpcre_19       # PG 19
dnf install -y pgpcre_18       # PG 18
dnf install -y pgpcre_17       # PG 17
dnf install -y pgpcre_16       # PG 16
dnf install -y pgpcre_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgpcre   # PG 19
apt install -y postgresql-18-pgpcre   # PG 18
apt install -y postgresql-17-pgpcre   # PG 17
apt install -y postgresql-16-pgpcre   # PG 16
apt install -y postgresql-15-pgpcre   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgpcre";
```




## Usage

> [pgpcre: Perl-compatible regular expressions (PCRE) for PostgreSQL](https://github.com/petere/pgpcre)

Provides a `pcre` data type and operators/functions for PCRE pattern matching.

### Basic Matching

```sql
SELECT 'foo' ~ pcre 'fo+';        -- true
SELECT 'bar' !~ pcre 'fo+';       -- true
SELECT 'foo' =~ pcre 'fo+';       -- true (Perl-style operator)
```

Reverse operand order:

```sql
SELECT pcre 'fo+' ~ 'foo';        -- true
SELECT pcre 'fo+' ~ ANY(ARRAY['foo', 'bar']);
```

### Case-Insensitive Matching

```sql
SELECT 'FOO' ~ pcre '(?i)fo+';    -- true
```

### Extract Matched String

```sql
SELECT pcre_match('fo+', 'foobar');    -- 'foo'
SELECT pcre_match('fo+', 'barbar');    -- NULL
```

### Extract Captured Substrings

```sql
SELECT pcre_captured_substrings('(fo+)(b..)', 'foobar');
-- ARRAY['foo','bar']

SELECT pcre_captured_substrings('(a|(z))(bc)', 'abc');
-- ARRAY['a',NULL,'bc']
```

### Storing Regular Expressions

The `pcre` type can be stored in table columns. The binary form contains the compiled regex, tied to the PCRE library version. After a PCRE library upgrade, recompile stored values:

```sql
UPDATE my_table SET pcre_col = pcre_col::text::pcre;
```
