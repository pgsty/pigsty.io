---
title: "multicorn"
linkTitle: "multicorn"
description: "Fetch foreign data in Python in your PostgreSQL server."
weight: 8510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/ShaheedHaque/multicorn2/tree/91d26f01a3ab6da47770fe1a530d184e7ebe11ee">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">tree/91d26f01a3ab6da47770fe1a530d184e7ebe11ee</div>
    <div class="ext-card__desc">https://github.com/ShaheedHaque/multicorn2/tree/91d26f01a3ab6da47770fe1a530d184e7ebe11ee</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/multicorn2-3.2.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">multicorn2-3.2.tar.gz</div>
    <div class="ext-card__desc">multicorn2-3.2.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`multicorn`**](/ext/e/multicorn) | `3.2` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8510  | [**`multicorn`**](/ext/e/multicorn) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`odbc_fdw`](/ext/e/odbc_fdw) [`wrappers`](/ext/e/wrappers) [`jdbc_fdw`](/ext/e/jdbc_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Use separate PL/Python sessions on PG15–18.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.2` | {{< pgvers "19,18,17,16,15" >}} | `multicorn` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.2` | {{< pgvers "19,18,17,16,15" >}} | `multicorn2_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-multicorn` | `python3-multicorn` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 3.2 3 | AVAIL PGDG 3.2 4 | AVAIL PGDG 3.2 4 | AVAIL PGDG 3.2 6 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 3.2 3 | AVAIL PGDG 3.2 4 | AVAIL PGDG 3.2 4 | AVAIL PGDG 3.2 6 |
| el9.x86_64 | AVAIL PIGSTY 3.2 1 | AVAIL PGDG 3.2 6 | AVAIL PGDG 3.2 7 | AVAIL PGDG 3.2 7 | AVAIL PGDG 3.2 9 |
| el9.aarch64 | AVAIL PIGSTY 3.2 1 | AVAIL PGDG 3.2 6 | AVAIL PGDG 3.2 7 | AVAIL PGDG 3.2 7 | AVAIL PGDG 3.2 9 |
| el10.x86_64 | AVAIL PIGSTY 3.2 1 | AVAIL PGDG 3.2 6 | AVAIL PGDG 3.2 7 | AVAIL PGDG 3.2 7 | AVAIL PGDG 3.2 7 |
| el10.aarch64 | AVAIL PIGSTY 3.2 1 | AVAIL PGDG 3.2 5 | AVAIL PGDG 3.2 6 | AVAIL PGDG 3.2 6 | AVAIL PGDG 3.2 6 |
| d12.x86_64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| d12.aarch64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| d13.x86_64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| d13.aarch64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| u22.x86_64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| u22.aarch64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| u24.x86_64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| u24.aarch64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| u26.x86_64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
| u26.aarch64 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 | AVAIL PIGSTY 3.2 1 |
@ el9.x86_64 19 multicorn2_19 multicorn2_19-3.2-1PGSTY.el9.x86_64.rpm pigsty 3.2 194.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/multicorn2_19-3.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 multicorn2_19 multicorn2_19-3.2-1PGSTY.el9.aarch64.rpm pigsty 3.2 193.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/multicorn2_19-3.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 multicorn2_19 multicorn2_19-3.2-1PGSTY.el10.x86_64.rpm pigsty 3.2 194.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/multicorn2_19-3.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 multicorn2_19 multicorn2_19-3.2-1PGSTY.el10.aarch64.rpm pigsty 3.2 193.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/multicorn2_19-3.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~bookworm_amd64.deb pigsty 3.2 82.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~bookworm_arm64.deb pigsty 3.2 80.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~trixie_amd64.deb pigsty 3.2 83.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~trixie_arm64.deb pigsty 3.2 81.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~jammy_amd64.deb pigsty 3.2 88.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~jammy_arm64.deb pigsty 3.2 88.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~noble_amd64.deb pigsty 3.2 86.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~noble_arm64.deb pigsty 3.2 85.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~resolute_amd64.deb pigsty 3.2 85.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-multicorn postgresql-19-multicorn_3.2-2PGSTY~resolute_arm64.deb pigsty 3.2 84.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-19-multicorn_3.2-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel8.10.x86_64.rpm pgdg 3.2 144.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/multicorn2_18-3.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 multicorn2_18 multicorn2_18-3.2-1PGDG.rhel8.x86_64.rpm pgdg 3.2 138.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/multicorn2_18-3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 18 multicorn2_18 multicorn2_18-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 135.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/multicorn2_18-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel8.10.aarch64.rpm pgdg 3.2 142.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/multicorn2_18-3.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 multicorn2_18 multicorn2_18-3.2-1PGDG.rhel8.aarch64.rpm pgdg 3.2 136.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/multicorn2_18-3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 18 multicorn2_18 multicorn2_18-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 133.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/multicorn2_18-3.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel9.8.x86_64.rpm pgdg 3.2 141.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/multicorn2_18-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel9.8.x86_64.rpm pigsty 3.2 141.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/multicorn2_18-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel9.7.x86_64.rpm pgdg 3.2 141.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/multicorn2_18-3.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 multicorn2_18 multicorn2_18-3.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.2 134.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/multicorn2_18-3.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 multicorn2_18 multicorn2_18-3.2-1PGDG.rhel9.x86_64.rpm pgdg 3.2 134.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/multicorn2_18-3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 18 multicorn2_18 multicorn2_18-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 111.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/multicorn2_18-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel9.8.aarch64.rpm pgdg 3.2 140.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/multicorn2_18-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel9.8.aarch64.rpm pigsty 3.2 140.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/multicorn2_18-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel9.7.aarch64.rpm pgdg 3.2 140.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/multicorn2_18-3.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 multicorn2_18 multicorn2_18-3.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.2 133.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/multicorn2_18-3.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 multicorn2_18 multicorn2_18-3.2-1PGDG.rhel9.aarch64.rpm pgdg 3.2 133.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/multicorn2_18-3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 18 multicorn2_18 multicorn2_18-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 110.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/multicorn2_18-3.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel10.2.x86_64.rpm pgdg 3.2 142.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/multicorn2_18-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel10.2.x86_64.rpm pigsty 3.2 142.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/multicorn2_18-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel10.1.x86_64.rpm pgdg 3.2 142.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/multicorn2_18-3.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 multicorn2_18 multicorn2_18-3.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.2 135.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/multicorn2_18-3.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 multicorn2_18 multicorn2_18-3.2-1PGDG.rhel10.x86_64.rpm pgdg 3.2 135.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/multicorn2_18-3.2-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 18 multicorn2_18 multicorn2_18-3.1-1PGDG.rhel10.x86_64.rpm pgdg 3.1 133.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/multicorn2_18-3.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel10.2.aarch64.rpm pgdg 3.2 141.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/multicorn2_18-3.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 multicorn2_18 multicorn2_18-3.2-10PGDG.rhel10.1.aarch64.rpm pgdg 3.2 141.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/multicorn2_18-3.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 multicorn2_18 multicorn2_18-3.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.2 134.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/multicorn2_18-3.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 multicorn2_18 multicorn2_18-3.2-1PGDG.rhel10.aarch64.rpm pgdg 3.2 134.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/multicorn2_18-3.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 18 multicorn2_18 multicorn2_18-3.1-1PGDG.rhel10.aarch64.rpm pgdg 3.1 131.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/multicorn2_18-3.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~bookworm_amd64.deb pigsty 3.2 82.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~bookworm_arm64.deb pigsty 3.2 80.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~trixie_amd64.deb pigsty 3.2 83.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~trixie_arm64.deb pigsty 3.2 82.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~jammy_amd64.deb pigsty 3.2 88.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~jammy_arm64.deb pigsty 3.2 88.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~noble_amd64.deb pigsty 3.2 86.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~noble_arm64.deb pigsty 3.2 85.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~resolute_amd64.deb pigsty 3.2 86.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-multicorn postgresql-18-multicorn_3.2-2PGSTY~resolute_arm64.deb pigsty 3.2 84.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-18-multicorn_3.2-2PGSTY~resolute_arm64.deb
@ el8.x86_64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel8.10.x86_64.rpm pgdg 3.2 144.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/multicorn2_17-3.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 multicorn2_17 multicorn2_17-3.2-1PGDG.rhel8.x86_64.rpm pgdg 3.2 138.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/multicorn2_17-3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 multicorn2_17 multicorn2_17-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 135.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/multicorn2_17-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 multicorn2_17 multicorn2_17-3.0-1PGDG.rhel8.x86_64.rpm pgdg 3.0 114.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/multicorn2_17-3.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel8.10.aarch64.rpm pgdg 3.2 142.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/multicorn2_17-3.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 multicorn2_17 multicorn2_17-3.2-1PGDG.rhel8.aarch64.rpm pgdg 3.2 136.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/multicorn2_17-3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 multicorn2_17 multicorn2_17-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 133.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/multicorn2_17-3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 multicorn2_17 multicorn2_17-3.0-1PGDG.rhel8.aarch64.rpm pgdg 3.0 113.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/multicorn2_17-3.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel9.8.x86_64.rpm pgdg 3.2 141.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/multicorn2_17-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel9.8.x86_64.rpm pigsty 3.2 141.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/multicorn2_17-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel9.7.x86_64.rpm pgdg 3.2 141.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/multicorn2_17-3.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 multicorn2_17 multicorn2_17-3.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.2 134.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/multicorn2_17-3.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 multicorn2_17 multicorn2_17-3.2-1PGDG.rhel9.x86_64.rpm pgdg 3.2 134.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/multicorn2_17-3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 multicorn2_17 multicorn2_17-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 111.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/multicorn2_17-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 multicorn2_17 multicorn2_17-3.0-1PGDG.rhel9.x86_64.rpm pgdg 3.0 110.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/multicorn2_17-3.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel9.8.aarch64.rpm pgdg 3.2 140.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/multicorn2_17-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel9.8.aarch64.rpm pigsty 3.2 140.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/multicorn2_17-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel9.7.aarch64.rpm pgdg 3.2 140.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/multicorn2_17-3.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 multicorn2_17 multicorn2_17-3.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.2 133.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/multicorn2_17-3.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 multicorn2_17 multicorn2_17-3.2-1PGDG.rhel9.aarch64.rpm pgdg 3.2 133.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/multicorn2_17-3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 multicorn2_17 multicorn2_17-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 109.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/multicorn2_17-3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 multicorn2_17 multicorn2_17-3.0-1PGDG.rhel9.aarch64.rpm pgdg 3.0 109.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/multicorn2_17-3.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel10.2.x86_64.rpm pgdg 3.2 142.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/multicorn2_17-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel10.2.x86_64.rpm pigsty 3.2 142.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/multicorn2_17-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel10.1.x86_64.rpm pgdg 3.2 142.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/multicorn2_17-3.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 multicorn2_17 multicorn2_17-3.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.2 135.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/multicorn2_17-3.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 multicorn2_17 multicorn2_17-3.2-1PGDG.rhel10.x86_64.rpm pgdg 3.2 135.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/multicorn2_17-3.2-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 multicorn2_17 multicorn2_17-3.1-1PGDG.rhel10.x86_64.rpm pgdg 3.1 132.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/multicorn2_17-3.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 multicorn2_17 multicorn2_17-3.0-2PGDG.rhel10.x86_64.rpm pgdg 3.0 132.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/multicorn2_17-3.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel10.2.aarch64.rpm pgdg 3.2 141.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/multicorn2_17-3.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 multicorn2_17 multicorn2_17-3.2-10PGDG.rhel10.1.aarch64.rpm pgdg 3.2 141.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/multicorn2_17-3.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 multicorn2_17 multicorn2_17-3.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.2 134.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/multicorn2_17-3.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 multicorn2_17 multicorn2_17-3.2-1PGDG.rhel10.aarch64.rpm pgdg 3.2 134.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/multicorn2_17-3.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 multicorn2_17 multicorn2_17-3.1-1PGDG.rhel10.aarch64.rpm pgdg 3.1 132.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/multicorn2_17-3.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 multicorn2_17 multicorn2_17-3.0-2PGDG.rhel10.aarch64.rpm pgdg 3.0 131.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/multicorn2_17-3.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~bookworm_amd64.deb pigsty 3.2 82.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~bookworm_arm64.deb pigsty 3.2 80.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~trixie_amd64.deb pigsty 3.2 83.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~trixie_arm64.deb pigsty 3.2 81.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~jammy_amd64.deb pigsty 3.2 107.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~jammy_arm64.deb pigsty 3.2 106.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~noble_amd64.deb pigsty 3.2 86.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~noble_arm64.deb pigsty 3.2 85.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~resolute_amd64.deb pigsty 3.2 85.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-multicorn postgresql-17-multicorn_3.2-2PGSTY~resolute_arm64.deb pigsty 3.2 84.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-17-multicorn_3.2-2PGSTY~resolute_arm64.deb
@ el8.x86_64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel8.10.x86_64.rpm pgdg 3.2 144.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/multicorn2_16-3.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 multicorn2_16 multicorn2_16-3.2-1PGDG.rhel8.x86_64.rpm pgdg 3.2 138.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/multicorn2_16-3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 multicorn2_16 multicorn2_16-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 135.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/multicorn2_16-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 multicorn2_16 multicorn2_16-3.0-1PGDG.rhel8.x86_64.rpm pgdg 3.0 114.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/multicorn2_16-3.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel8.10.aarch64.rpm pgdg 3.2 142.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/multicorn2_16-3.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 multicorn2_16 multicorn2_16-3.2-1PGDG.rhel8.aarch64.rpm pgdg 3.2 136.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/multicorn2_16-3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 multicorn2_16 multicorn2_16-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 134.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/multicorn2_16-3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 multicorn2_16 multicorn2_16-3.0-1PGDG.rhel8.aarch64.rpm pgdg 3.0 113.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/multicorn2_16-3.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel9.8.x86_64.rpm pgdg 3.2 141.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/multicorn2_16-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel9.8.x86_64.rpm pigsty 3.2 141.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/multicorn2_16-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel9.7.x86_64.rpm pgdg 3.2 141.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/multicorn2_16-3.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 multicorn2_16 multicorn2_16-3.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.2 134.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/multicorn2_16-3.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 multicorn2_16 multicorn2_16-3.2-1PGDG.rhel9.x86_64.rpm pgdg 3.2 134.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/multicorn2_16-3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 multicorn2_16 multicorn2_16-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 111.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/multicorn2_16-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 multicorn2_16 multicorn2_16-3.0-1PGDG.rhel9.x86_64.rpm pgdg 3.0 110.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/multicorn2_16-3.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel9.8.aarch64.rpm pgdg 3.2 140.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/multicorn2_16-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel9.8.aarch64.rpm pigsty 3.2 140.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/multicorn2_16-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel9.7.aarch64.rpm pgdg 3.2 140.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/multicorn2_16-3.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 multicorn2_16 multicorn2_16-3.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.2 133.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/multicorn2_16-3.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 multicorn2_16 multicorn2_16-3.2-1PGDG.rhel9.aarch64.rpm pgdg 3.2 133.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/multicorn2_16-3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 multicorn2_16 multicorn2_16-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 110.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/multicorn2_16-3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 multicorn2_16 multicorn2_16-3.0-1PGDG.rhel9.aarch64.rpm pgdg 3.0 109.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/multicorn2_16-3.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel10.2.x86_64.rpm pgdg 3.2 142.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/multicorn2_16-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel10.2.x86_64.rpm pigsty 3.2 142.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/multicorn2_16-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel10.1.x86_64.rpm pgdg 3.2 142.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/multicorn2_16-3.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 multicorn2_16 multicorn2_16-3.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.2 135.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/multicorn2_16-3.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 multicorn2_16 multicorn2_16-3.2-1PGDG.rhel10.x86_64.rpm pgdg 3.2 135.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/multicorn2_16-3.2-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 multicorn2_16 multicorn2_16-3.1-1PGDG.rhel10.x86_64.rpm pgdg 3.1 133.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/multicorn2_16-3.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 multicorn2_16 multicorn2_16-3.0-2PGDG.rhel10.x86_64.rpm pgdg 3.0 132.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/multicorn2_16-3.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel10.2.aarch64.rpm pgdg 3.2 141.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/multicorn2_16-3.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 multicorn2_16 multicorn2_16-3.2-10PGDG.rhel10.1.aarch64.rpm pgdg 3.2 141.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/multicorn2_16-3.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 multicorn2_16 multicorn2_16-3.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.2 134.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/multicorn2_16-3.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 multicorn2_16 multicorn2_16-3.2-1PGDG.rhel10.aarch64.rpm pgdg 3.2 134.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/multicorn2_16-3.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 multicorn2_16 multicorn2_16-3.1-1PGDG.rhel10.aarch64.rpm pgdg 3.1 132.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/multicorn2_16-3.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 multicorn2_16 multicorn2_16-3.0-2PGDG.rhel10.aarch64.rpm pgdg 3.0 131.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/multicorn2_16-3.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~bookworm_amd64.deb pigsty 3.2 82.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~bookworm_arm64.deb pigsty 3.2 80.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~trixie_amd64.deb pigsty 3.2 83.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~trixie_arm64.deb pigsty 3.2 81.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~jammy_amd64.deb pigsty 3.2 107.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~jammy_arm64.deb pigsty 3.2 106.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~noble_amd64.deb pigsty 3.2 86.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~noble_arm64.deb pigsty 3.2 85.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~resolute_amd64.deb pigsty 3.2 86.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-multicorn postgresql-16-multicorn_3.2-2PGSTY~resolute_arm64.deb pigsty 3.2 84.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-16-multicorn_3.2-2PGSTY~resolute_arm64.deb
@ el8.x86_64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel8.10.x86_64.rpm pgdg 3.2 146.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/multicorn2_15-3.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 multicorn2_15 multicorn2_15-3.2-1PGDG.rhel8.x86_64.rpm pgdg 3.2 139.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/multicorn2_15-3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 multicorn2_15 multicorn2_15-3.1-1PGDG.rhel8.x86_64.rpm pgdg 3.1 136.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/multicorn2_15-3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 multicorn2_15 multicorn2_15-3.0-1PGDG.rhel8.x86_64.rpm pgdg 3.0 115.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/multicorn2_15-3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 multicorn2_15 multicorn2_15-2.4-2.rhel8.x86_64.rpm pgdg 2.4 111.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/multicorn2_15-2.4-2.rhel8.x86_64.rpm
@ el8.x86_64 15 multicorn2_15 multicorn2_15-2.4-1.rhel8.x86_64.rpm pgdg 2.4 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/multicorn2_15-2.4-1.rhel8.x86_64.rpm
@ el8.aarch64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel8.10.aarch64.rpm pgdg 3.2 143.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/multicorn2_15-3.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 multicorn2_15 multicorn2_15-3.2-1PGDG.rhel8.aarch64.rpm pgdg 3.2 137.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/multicorn2_15-3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 multicorn2_15 multicorn2_15-3.1-1PGDG.rhel8.aarch64.rpm pgdg 3.1 135.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/multicorn2_15-3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 multicorn2_15 multicorn2_15-3.0-1PGDG.rhel8.aarch64.rpm pgdg 3.0 114.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/multicorn2_15-3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 multicorn2_15 multicorn2_15-2.4-2.rhel8.aarch64.rpm pgdg 2.4 110.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/multicorn2_15-2.4-2.rhel8.aarch64.rpm
@ el8.aarch64 15 multicorn2_15 multicorn2_15-2.4-1.rhel8.aarch64.rpm pgdg 2.4 35.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/multicorn2_15-2.4-1.rhel8.aarch64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel9.8.x86_64.rpm pgdg 3.2 145.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel9.8.x86_64.rpm pigsty 3.2 145.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/multicorn2_15-3.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel9.7.x86_64.rpm pgdg 3.2 145.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-3.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-3.2-3PGDG.rhel9.8.x86_64.rpm pgdg 3.2 138.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-3.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-3.2-1PGDG.rhel9.x86_64.rpm pgdg 3.2 138.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-3.1-1PGDG.rhel9.x86_64.rpm pgdg 3.1 114.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-3.0-1PGDG.rhel9.x86_64.rpm pgdg 3.0 114.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-2.4-2.rhel9.x86_64.rpm pgdg 2.4 109.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-2.4-2.rhel9.x86_64.rpm
@ el9.x86_64 15 multicorn2_15 multicorn2_15-2.4-1.rhel9.x86_64.rpm pgdg 2.4 37.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/multicorn2_15-2.4-1.rhel9.x86_64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel9.8.aarch64.rpm pgdg 3.2 143.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel9.8.aarch64.rpm pigsty 3.2 143.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/multicorn2_15-3.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel9.7.aarch64.rpm pgdg 3.2 143.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-3.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-3.2-3PGDG.rhel9.8.aarch64.rpm pgdg 3.2 136.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-3.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-3.2-1PGDG.rhel9.aarch64.rpm pgdg 3.2 136.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-3.1-1PGDG.rhel9.aarch64.rpm pgdg 3.1 113.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-3.0-1PGDG.rhel9.aarch64.rpm pgdg 3.0 112.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-2.4-2.rhel9.aarch64.rpm pgdg 2.4 108.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-2.4-2.rhel9.aarch64.rpm
@ el9.aarch64 15 multicorn2_15 multicorn2_15-2.4-1.rhel9.aarch64.rpm pgdg 2.4 35.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/multicorn2_15-2.4-1.rhel9.aarch64.rpm
@ el10.x86_64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel10.2.x86_64.rpm pgdg 3.2 146.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/multicorn2_15-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel10.2.x86_64.rpm pigsty 3.2 146.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/multicorn2_15-3.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel10.1.x86_64.rpm pgdg 3.2 146.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/multicorn2_15-3.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 multicorn2_15 multicorn2_15-3.2-3PGDG.rhel10.2.x86_64.rpm pgdg 3.2 139.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/multicorn2_15-3.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 multicorn2_15 multicorn2_15-3.2-1PGDG.rhel10.x86_64.rpm pgdg 3.2 139.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/multicorn2_15-3.2-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 multicorn2_15 multicorn2_15-3.1-1PGDG.rhel10.x86_64.rpm pgdg 3.1 136.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/multicorn2_15-3.1-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 multicorn2_15 multicorn2_15-3.0-2PGDG.rhel10.x86_64.rpm pgdg 3.0 135.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/multicorn2_15-3.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel10.2.aarch64.rpm pgdg 3.2 144.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/multicorn2_15-3.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 multicorn2_15 multicorn2_15-3.2-10PGDG.rhel10.1.aarch64.rpm pgdg 3.2 144.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/multicorn2_15-3.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 multicorn2_15 multicorn2_15-3.2-3PGDG.rhel10.2.aarch64.rpm pgdg 3.2 137.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/multicorn2_15-3.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 multicorn2_15 multicorn2_15-3.2-1PGDG.rhel10.aarch64.rpm pgdg 3.2 137.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/multicorn2_15-3.2-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 multicorn2_15 multicorn2_15-3.1-1PGDG.rhel10.aarch64.rpm pgdg 3.1 135.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/multicorn2_15-3.1-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 multicorn2_15 multicorn2_15-3.0-2PGDG.rhel10.aarch64.rpm pgdg 3.0 134.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/multicorn2_15-3.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~bookworm_amd64.deb pigsty 3.2 83.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~bookworm_arm64.deb pigsty 3.2 81.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~trixie_amd64.deb pigsty 3.2 84.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~trixie_arm64.deb pigsty 3.2 82.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~jammy_amd64.deb pigsty 3.2 109.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~jammy_arm64.deb pigsty 3.2 108.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~noble_amd64.deb pigsty 3.2 88.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~noble_arm64.deb pigsty 3.2 87.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~resolute_amd64.deb pigsty 3.2 87.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-multicorn postgresql-15-multicorn_3.2-2PGSTY~resolute_arm64.deb pigsty 3.2 86.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/multicorn/postgresql-15-multicorn_3.2-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `multicorn` using `pig build`:

```bash
pig build pkg multicorn         # build RPM / DEB packages
```


## Install

You can install `multicorn` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install multicorn
```

```bash {tab="pig" value="pig"}
pig ext install -y multicorn -v 19  # PG 19
pig ext install -y multicorn -v 18  # PG 18
pig ext install -y multicorn -v 17  # PG 17
pig ext install -y multicorn -v 16  # PG 16
pig ext install -y multicorn -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y multicorn2_19       # PG 19
dnf install -y multicorn2_18       # PG 18
dnf install -y multicorn2_17       # PG 17
dnf install -y multicorn2_16       # PG 16
dnf install -y multicorn2_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-multicorn   # PG 19
apt install -y postgresql-18-multicorn   # PG 18
apt install -y postgresql-17-multicorn   # PG 17
apt install -y postgresql-16-multicorn   # PG 16
apt install -y postgresql-15-multicorn   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "multicorn";
```

## Usage

Sources:

- [README.md](https://github.com/ShaheedHaque/multicorn2/blob/91d26f01a3ab6da47770fe1a530d184e7ebe11ee/README.md)
- [multicorn.control](https://github.com/ShaheedHaque/multicorn2/blob/91d26f01a3ab6da47770fe1a530d184e7ebe11ee/multicorn.control)
- [CHANGELOG](https://github.com/ShaheedHaque/multicorn2/blob/91d26f01a3ab6da47770fe1a530d184e7ebe11ee/CHANGELOG)

`multicorn` 3.2 lets PostgreSQL query foreign data using Python classes derived from `multicorn.ForeignDataWrapper`. Install the matching `python3-multicorn` package on Debian and Ubuntu. The linked fork preserves the 3.2 source at `91d26f01`. An official move has not been confirmed.

### Define a Python FDW Class

Create a Python module (e.g., `myfdw.py`) accessible to the PostgreSQL process:

```python
from multicorn import ForeignDataWrapper

class MyFDW(ForeignDataWrapper):
    def __init__(self, options, columns):
        super().__init__(options, columns)
        self.options = options
        self.columns = columns

    def execute(self, quals, columns):
        """Yield rows as dictionaries. quals contains WHERE pushdown info."""
        yield {"id": 1, "name": "example"}
```

### Create Server and Foreign Table

```sql
CREATE EXTENSION multicorn;

CREATE SERVER multicorn_srv FOREIGN DATA WRAPPER multicorn
  OPTIONS (wrapper 'myfdw.MyFDW');

CREATE FOREIGN TABLE my_table (
  id integer,
  name text
)
SERVER multicorn_srv
OPTIONS (
  option1 'value1'
);

SELECT * FROM my_table;
```

The `wrapper` option specifies the fully qualified Python class name. Any additional options are passed to the class constructor's `options` parameter.

### Built-in FDW Examples

Multicorn ships with several example FDW implementations that can be used directly or as reference:

- **CsvFdw** -- read CSV files
- **ProcessFdw** -- execute system commands and parse output
- **GCalFdw** -- access Google Calendar
- **ImapFdw** -- query IMAP mailboxes
- **RssFdw** -- read RSS/Atom feeds

```sql
CREATE SERVER csv_srv FOREIGN DATA WRAPPER multicorn
  OPTIONS (wrapper 'multicorn.csvfdw.CsvFdw');

CREATE FOREIGN TABLE csvtest (
  col1 text,
  col2 text
)
SERVER csv_srv
OPTIONS (
  filename '/tmp/data.csv',
  skip_header '1',
  delimiter ','
);
```

### Version Notes

Multicorn 3.2 adds basic OFFSET/LIMIT pushdown and LDAP paging support, and fixes LDAP right-parenthesis escaping. Upstream 3.1 added PostgreSQL 18 and Python 3.13 support while dropping PostgreSQL versions before 14.

### Caveats

Upstream warns about mixing Multicorn with PL/Python under Python 3.12. On PostgreSQL 19, the PGSTY DEB revision `3.2-2PGSTY` fixes Python initialization and passed tests with either load order. On PostgreSQL 15–18, use separate sessions. Calling PL/Python after a foreign table query terminated a PostgreSQL 15 backend in testing. Use separate sessions on PostgreSQL 19 RPM builds until both orders have been verified there.
