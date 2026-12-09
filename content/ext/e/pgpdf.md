---
title: "pgpdf"
linkTitle: "pgpdf"
description: "PDF type with meta admin & Full-Text Search"
weight: 3570
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Florents-Tselai/pgpdf">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">Florents-Tselai/pgpdf</div>
    <div class="ext-card__desc">https://github.com/Florents-Tselai/pgpdf</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgpdf-0.1.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgpdf-0.1.0.tar.gz</div>
    <div class="ext-card__desc">pgpdf-0.1.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgpdf`**](/ext/e/pgpdf) | `0.1.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3570  | [**`pgpdf`**](/ext/e/pgpdf) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_search`](/ext/e/pg_search) [`pg_textsearch`](/ext/e/pg_textsearch) [`byteamagic`](/ext/e/byteamagic) [`external_file`](/ext/e/external_file) [`pg_render`](/ext/e/pg_render) [`pg_readme`](/ext/e/pg_readme) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_fts`](/ext/e/pg_fts) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pgpdf` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pgpdf_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgpdf` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 3 |
| el9.x86_64 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 |
| el9.aarch64 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 |
| el10.x86_64 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 |
| el10.aarch64 | AVAIL PGDG 0.1.0 3 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 | AVAIL PGDG 0.1.0 6 |
| d12.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 |
@ el9.x86_64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel9.9.x86_64.rpm pgdg 0.1.0 17.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgpdf_19-0.1.0-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 17.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgpdf_19-0.1.0-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel9.7.x86_64.rpm pgdg 0.1.0 17.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgpdf_19-0.1.0-10PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel9.9.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgpdf_19-0.1.0-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgpdf_19-0.1.0-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel9.7.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgpdf_19-0.1.0-10PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel10.3.x86_64.rpm pgdg 0.1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgpdf_19-0.1.0-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgpdf_19-0.1.0-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel10.1.x86_64.rpm pgdg 0.1.0 17.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgpdf_19-0.1.0-10PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel10.3.aarch64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgpdf_19-0.1.0-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgpdf_19-0.1.0-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgpdf_19 pgpdf_19-0.1.0-10PGDG.rhel10.1.aarch64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgpdf_19-0.1.0-10PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb pigsty 0.1.0 25.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb pigsty 0.1.0 24.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb pigsty 0.1.0 25.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb pigsty 0.1.0 24.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb pigsty 0.1.0 26.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb pigsty 0.1.0 26.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~noble_amd64.deb pigsty 0.1.0 26.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~noble_arm64.deb pigsty 0.1.0 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb pigsty 0.1.0 26.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgpdf postgresql-19-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb pigsty 0.1.0 26.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-19-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel8.10.x86_64.rpm pgdg 0.1.0 16.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpdf_18-0.1.0-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-1PIGSTY.el8.x86_64.rpm pigsty 0.1.0 18.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgpdf_18-0.1.0-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-1PGDG.rhel8.x86_64.rpm pgdg 0.1.0 15.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgpdf_18-0.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel8.10.aarch64.rpm pgdg 0.1.0 16.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpdf_18-0.1.0-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-1PIGSTY.el8.aarch64.rpm pigsty 0.1.0 18.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgpdf_18-0.1.0-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-1PGDG.rhel8.aarch64.rpm pgdg 0.1.0 14.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgpdf_18-0.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel9.9.x86_64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpdf_18-0.1.0-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpdf_18-0.1.0-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel9.7.x86_64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpdf_18-0.1.0-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-4PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 15.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpdf_18-0.1.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-1PIGSTY.el9.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgpdf_18-0.1.0-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-1PGDG.rhel9.x86_64.rpm pgdg 0.1.0 15.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgpdf_18-0.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel9.9.aarch64.rpm pgdg 0.1.0 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpdf_18-0.1.0-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpdf_18-0.1.0-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel9.7.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpdf_18-0.1.0-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-4PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 15.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpdf_18-0.1.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-1PIGSTY.el9.aarch64.rpm pigsty 0.1.0 17.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgpdf_18-0.1.0-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-1PGDG.rhel9.aarch64.rpm pgdg 0.1.0 14.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgpdf_18-0.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel10.3.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpdf_18-0.1.0-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpdf_18-0.1.0-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel10.1.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpdf_18-0.1.0-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-4PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 15.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpdf_18-0.1.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-1PIGSTY.el10.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgpdf_18-0.1.0-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pgpdf_18 pgpdf_18-0.1.0-1PGDG.rhel10.x86_64.rpm pgdg 0.1.0 16.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgpdf_18-0.1.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel10.3.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpdf_18-0.1.0-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpdf_18-0.1.0-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-9PGDG.rhel10.1.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpdf_18-0.1.0-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-4PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpdf_18-0.1.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-1PIGSTY.el10.aarch64.rpm pigsty 0.1.0 17.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgpdf_18-0.1.0-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pgpdf_18 pgpdf_18-0.1.0-1PGDG.rhel10.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgpdf_18-0.1.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb pigsty 0.1.0 25.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb pigsty 0.1.0 24.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb pigsty 0.1.0 25.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb pigsty 0.1.0 24.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb pigsty 0.1.0 26.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb pigsty 0.1.0 26.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~noble_amd64.deb pigsty 0.1.0 26.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~noble_arm64.deb pigsty 0.1.0 25.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb pigsty 0.1.0 26.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgpdf postgresql-18-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb pigsty 0.1.0 26.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-18-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel8.10.x86_64.rpm pgdg 0.1.0 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpdf_17-0.1.0-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-1PIGSTY.el8.x86_64.rpm pigsty 0.1.0 18.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgpdf_17-0.1.0-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-1PGDG.rhel8.x86_64.rpm pgdg 0.1.0 15.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgpdf_17-0.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel8.10.aarch64.rpm pgdg 0.1.0 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpdf_17-0.1.0-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-1PIGSTY.el8.aarch64.rpm pigsty 0.1.0 18.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgpdf_17-0.1.0-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-1PGDG.rhel8.aarch64.rpm pgdg 0.1.0 14.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgpdf_17-0.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel9.9.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpdf_17-0.1.0-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpdf_17-0.1.0-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel9.7.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpdf_17-0.1.0-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-4PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 15.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpdf_17-0.1.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-1PIGSTY.el9.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgpdf_17-0.1.0-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-1PGDG.rhel9.x86_64.rpm pgdg 0.1.0 15.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgpdf_17-0.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel9.9.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpdf_17-0.1.0-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpdf_17-0.1.0-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel9.7.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpdf_17-0.1.0-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-4PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 15.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpdf_17-0.1.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-1PIGSTY.el9.aarch64.rpm pigsty 0.1.0 17.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgpdf_17-0.1.0-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-1PGDG.rhel9.aarch64.rpm pgdg 0.1.0 15.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgpdf_17-0.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel10.3.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpdf_17-0.1.0-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpdf_17-0.1.0-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel10.1.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpdf_17-0.1.0-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-4PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 16.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpdf_17-0.1.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-1PIGSTY.el10.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgpdf_17-0.1.0-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pgpdf_17 pgpdf_17-0.1.0-1PGDG.rhel10.x86_64.rpm pgdg 0.1.0 16.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgpdf_17-0.1.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel10.3.aarch64.rpm pgdg 0.1.0 16.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpdf_17-0.1.0-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 16.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpdf_17-0.1.0-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-9PGDG.rhel10.1.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpdf_17-0.1.0-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-4PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpdf_17-0.1.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-1PIGSTY.el10.aarch64.rpm pigsty 0.1.0 17.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgpdf_17-0.1.0-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pgpdf_17 pgpdf_17-0.1.0-1PGDG.rhel10.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgpdf_17-0.1.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb pigsty 0.1.0 25.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb pigsty 0.1.0 24.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb pigsty 0.1.0 25.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb pigsty 0.1.0 24.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb pigsty 0.1.0 27.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb pigsty 0.1.0 27.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~noble_amd64.deb pigsty 0.1.0 26.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~noble_arm64.deb pigsty 0.1.0 25.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb pigsty 0.1.0 26.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgpdf postgresql-17-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb pigsty 0.1.0 26.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-17-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel8.10.x86_64.rpm pgdg 0.1.0 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpdf_16-0.1.0-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-1PIGSTY.el8.x86_64.rpm pigsty 0.1.0 18.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgpdf_16-0.1.0-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-1PGDG.rhel8.x86_64.rpm pgdg 0.1.0 15.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpdf_16-0.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel8.10.aarch64.rpm pgdg 0.1.0 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpdf_16-0.1.0-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-1PIGSTY.el8.aarch64.rpm pigsty 0.1.0 18.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgpdf_16-0.1.0-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-1PGDG.rhel8.aarch64.rpm pgdg 0.1.0 14.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgpdf_16-0.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel9.9.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpdf_16-0.1.0-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpdf_16-0.1.0-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel9.7.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpdf_16-0.1.0-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-4PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 15.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpdf_16-0.1.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-1PIGSTY.el9.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgpdf_16-0.1.0-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-1PGDG.rhel9.x86_64.rpm pgdg 0.1.0 15.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgpdf_16-0.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel9.9.aarch64.rpm pgdg 0.1.0 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpdf_16-0.1.0-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpdf_16-0.1.0-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel9.7.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpdf_16-0.1.0-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-4PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 15.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpdf_16-0.1.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-1PIGSTY.el9.aarch64.rpm pigsty 0.1.0 17.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgpdf_16-0.1.0-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-1PGDG.rhel9.aarch64.rpm pgdg 0.1.0 15.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgpdf_16-0.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel10.3.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpdf_16-0.1.0-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpdf_16-0.1.0-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel10.1.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpdf_16-0.1.0-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-4PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 16.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpdf_16-0.1.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-1PIGSTY.el10.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgpdf_16-0.1.0-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pgpdf_16 pgpdf_16-0.1.0-1PGDG.rhel10.x86_64.rpm pgdg 0.1.0 16.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgpdf_16-0.1.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel10.3.aarch64.rpm pgdg 0.1.0 16.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpdf_16-0.1.0-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpdf_16-0.1.0-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-9PGDG.rhel10.1.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpdf_16-0.1.0-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-4PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpdf_16-0.1.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-1PIGSTY.el10.aarch64.rpm pigsty 0.1.0 17.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgpdf_16-0.1.0-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pgpdf_16 pgpdf_16-0.1.0-1PGDG.rhel10.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgpdf_16-0.1.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb pigsty 0.1.0 25.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb pigsty 0.1.0 24.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb pigsty 0.1.0 25.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb pigsty 0.1.0 24.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb pigsty 0.1.0 27.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb pigsty 0.1.0 27.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~noble_amd64.deb pigsty 0.1.0 26.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~noble_arm64.deb pigsty 0.1.0 25.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb pigsty 0.1.0 26.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgpdf postgresql-16-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb pigsty 0.1.0 26.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-16-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel8.10.x86_64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpdf_15-0.1.0-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-1PIGSTY.el8.x86_64.rpm pigsty 0.1.0 18.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgpdf_15-0.1.0-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-1PGDG.rhel8.x86_64.rpm pgdg 0.1.0 15.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgpdf_15-0.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel8.10.aarch64.rpm pgdg 0.1.0 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpdf_15-0.1.0-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-1PIGSTY.el8.aarch64.rpm pigsty 0.1.0 17.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgpdf_15-0.1.0-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-1PGDG.rhel8.aarch64.rpm pgdg 0.1.0 14.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgpdf_15-0.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel9.9.x86_64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpdf_15-0.1.0-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpdf_15-0.1.0-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel9.7.x86_64.rpm pgdg 0.1.0 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpdf_15-0.1.0-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-4PGDG.rhel9.8.x86_64.rpm pgdg 0.1.0 15.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpdf_15-0.1.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-1PIGSTY.el9.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgpdf_15-0.1.0-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-1PGDG.rhel9.x86_64.rpm pgdg 0.1.0 15.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgpdf_15-0.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel9.9.aarch64.rpm pgdg 0.1.0 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpdf_15-0.1.0-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpdf_15-0.1.0-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel9.7.aarch64.rpm pgdg 0.1.0 16.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpdf_15-0.1.0-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-4PGDG.rhel9.8.aarch64.rpm pgdg 0.1.0 15.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpdf_15-0.1.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-1PIGSTY.el9.aarch64.rpm pigsty 0.1.0 17.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgpdf_15-0.1.0-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-1PGDG.rhel9.aarch64.rpm pgdg 0.1.0 15.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgpdf_15-0.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel10.3.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpdf_15-0.1.0-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpdf_15-0.1.0-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel10.1.x86_64.rpm pgdg 0.1.0 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpdf_15-0.1.0-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-4PGDG.rhel10.2.x86_64.rpm pgdg 0.1.0 16.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpdf_15-0.1.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-1PIGSTY.el10.x86_64.rpm pigsty 0.1.0 18.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgpdf_15-0.1.0-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pgpdf_15 pgpdf_15-0.1.0-1PGDG.rhel10.x86_64.rpm pgdg 0.1.0 16.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgpdf_15-0.1.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel10.3.aarch64.rpm pgdg 0.1.0 16.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpdf_15-0.1.0-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpdf_15-0.1.0-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-9PGDG.rhel10.1.aarch64.rpm pgdg 0.1.0 16.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpdf_15-0.1.0-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-4PGDG.rhel10.2.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpdf_15-0.1.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-1PIGSTY.el10.aarch64.rpm pigsty 0.1.0 17.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgpdf_15-0.1.0-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pgpdf_15 pgpdf_15-0.1.0-1PGDG.rhel10.aarch64.rpm pgdg 0.1.0 15.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgpdf_15-0.1.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb pigsty 0.1.0 25.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb pigsty 0.1.0 24.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb pigsty 0.1.0 25.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb pigsty 0.1.0 24.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb pigsty 0.1.0 27.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb pigsty 0.1.0 27.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~noble_amd64.deb pigsty 0.1.0 26.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~noble_arm64.deb pigsty 0.1.0 25.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb pigsty 0.1.0 26.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgpdf postgresql-15-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb pigsty 0.1.0 26.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgpdf/postgresql-15-pgpdf_0.1.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgpdf` using `pig build`:

```bash
pig build pkg pgpdf         # build RPM / DEB packages
```


## Install

You can install `pgpdf` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgpdf
```

```bash {tab="pig" value="pig"}
pig ext install -y pgpdf -v 19  # PG 19
pig ext install -y pgpdf -v 18  # PG 18
pig ext install -y pgpdf -v 17  # PG 17
pig ext install -y pgpdf -v 16  # PG 16
pig ext install -y pgpdf -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgpdf_19       # PG 19
dnf install -y pgpdf_18       # PG 18
dnf install -y pgpdf_17       # PG 17
dnf install -y pgpdf_16       # PG 16
dnf install -y pgpdf_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgpdf   # PG 19
apt install -y postgresql-18-pgpdf   # PG 18
apt install -y postgresql-17-pgpdf   # PG 17
apt install -y postgresql-16-pgpdf   # PG 16
apt install -y postgresql-15-pgpdf   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgpdf";
```




## Usage

The actual PDF parsing is done by [poppler](https://poppler.freedesktop.org).

This allows you to work with PDFs in an ACID-compliant way.
The usual alternative relies on external scripts or services which can easily
make your data ingestion pipeline brittle and leave your raw data out-of-sync.

- [Full Text Search on PDFs With Postgres](https://tselai.com/full-text-search-pdf-postgres)
- [pgpdf: pdf type for Postgres](https://tselai.com/pgpdf-pdf-type-postgres)

Download some PDFs.

```sh
wget https://wiki.postgresql.org/images/e/ea/PostgreSQL_Introduction.pdf -O /tmp/pgintro.pdf
wget https://pdfobject.com/pdf/sample.pdf -O /tmp/sample.pdf
```

You can create a `pdf` type, by casting either a `text` filepath or `bytea` column.

```sql
CREATE EXTENSION pgpdf;
SELECT '/tmp/pgintro.pdf'::pdf;
```

```sql
                                       pdf                                        
----------------------------------------------------------------------------------
 PostgreSQL Introduction                                                         +
 Digoal.Zhou                                                                     +
 7/20/2011Catalog                                                                +
  PostgreSQL Origin 
```

If you don’t have the PDF file in your filesystem, but have already stored its content in a `bytea` column, you can just cast it to `pdf`.

```sql
SELECT pg_read_binary_file('/tmp/pgintro.pdf')::bytea::pdf;
```

--------

## Examples

Create a table with a `pdf` column:

```sql
CREATE TABLE pdfs(name text primary key, doc pdf);

INSERT INTO pdfs VALUES ('pgintro', '/tmp/pgintro.pdf');
INSERT INTO pdfs VALUES ('pgintro', '/tmp/sample.pdf');
```

Parsing and validation should happen automatically.
The files will be read from the disk only once!

> [!NOTE]
> The filepath should be accessible by the `postgres` process / user!
> That's different than the user running psql.
> If you don't understand what this means, as your DBA!

### String Functions and Operators

Standard Postgres [String Functions and Operators](https://www.postgresql.org/docs/17/functions-string.html)
should work as usual:

```sql
SELECT 'Below is the PDF we received ' || '/tmp/pgintro.pdf'::pdf;
```

```sql
SELECT upper('/tmp/pgintro.pdf'::pdf::text);
```

```sql
SELECT name
FROM pdfs
WHERE doc::text LIKE '%Postgres%';
```

### Full-Text Search (FTS)

You can also perform full-text search (FTS), since you can work on a `pdf` file like normal text.

```sql
SELECT '/tmp/pgintro.pdf'::pdf::text @@ to_tsquery('postgres');
```

```sql
 ?column? 
----------
 t
(1 row)
```

```sql
SELECT '/tmp/pgintro.pdf'::pdf::text @@ to_tsquery('oracle');
```

```sql
 ?column? 
----------
 f
(1 row)
```

### Document similarity with `pg_trgm`

You can use [pg_trgm](https://postgresql.org/docs/17/interactive/pgtrgm.html)
to get the similarity between two documents:

```sql
CREATE EXTENSION pg_trgm;

SELECT similarity('/tmp/pgintro.pdf'::pdf::text, '/tmp/sample.pdf'::pdf::text);
```

### Metadata

The following functions are available:

- `pdf_title(pdf) → text`
- `pdf_author(pdf) → text`
- `pdf_num_pages(pdf) → integer`

  Total number of pages in the document
- `pdf_page(pdf, integer) → text`

  Get the i-th page as text
- `pdf_creator(pdf) → text`
- `pdf_keywords(pdf) → text`
- `pdf_metadata(pdf) → text`
- `pdf_version(pdf) → text`
- `pdf_subject(pdf) → text`
- `pdf_creation(pdf) → timestamp`
- `pdf_modification(pdf) → timestamp`

```sql
SELECT pdf_title('/tmp/pgintro.pdf');
```

```sql
        pdf_title        
-------------------------
 PostgreSQL Introduction
(1 row)
```

```sql
SELECT pdf_author('/tmp/pgintro.pdf');
```

```sql
 pdf_author 
------------
 周正中
(1 row)
```

Getting a subset of pages

```sql
SELECT pdf_num_pages('/tmp/pgintro.pdf');
```

```sql
 pdf_num_pages 
---------------
            24
(1 row)
```

```sql
SELECT pdf_page('/tmp/pgintro.pdf', 1);
```

```sql
           pdf_page           
------------------------------
 Catalog                     +
  PostgreSQL Origin         +
  Layout                    +
  Features                  +
  Enterprise Class Attribute+
  Case
(1 row)
```

```sql
SELECT pdf_subject('/tmp/pgintro.pdf');
```

```sql
 pdf_subject 
-------------
 
(1 row)
```

```sql
SELECT pdf_creation('/tmp/pgintro.pdf');
```

```sql
       pdf_creation       
--------------------------
 Wed Jul 20 11:13:37 2011
(1 row)
```

```sql
SELECT pdf_modification('/tmp/pgintro.pdf');
```

```sql
     pdf_modification     
--------------------------
 Wed Jul 20 11:13:37 2011
(1 row)
```

```sql
SELECT pdf_creator('/tmp/pgintro.pdf');
```

```sql
            pdf_creator             
------------------------------------
 Microsoft® Office PowerPoint® 2007
(1 row)
```

```sql
SELECT pdf_metadata('/tmp/pgintro.pdf');
```

```sql
 pdf_metadata 
--------------
 
(1 row)
```

```sql
SELECT pdf_version('/tmp/pgintro.pdf');
```

```sql
 pdf_version 
-------------
 PDF-1.5
(1 row)
```

## Installation

Install [poppler](https://poppler.freedesktop.org) dependencies

**Linux**
```bash
sudo apt install -y libpoppler-glib-dev pkg-config
```

**Homebrew/MacOS**

```bash
brew install poppler pkgconf
```

```bash
cd /tmp
git clone https://github.com/Florents-Tselai/pgpdf.git
cd pgpdf
make
make install # may need sudo
```

After the installation, in a session:

```sql
CREATE EXTENSION pgpdf;
```

### Docker

Get the [Docker image](https://hub.docker.com/r/florents/pgpdf) with:

```sh
docker pull florents/pgpdf:pg17
```

This adds pgpdf to the [Postgres image](https://hub.docker.com/_/postgres) (replace `17` with your Postgres server version, and run it the same way).

Run the image in a container.

```sh
docker run --name pgpdf -p 5432:5432 -e POSTGRES_PASSWORD=pass florents/pgpdf:pg17
```

Through another terminal, connect to the running server (container).

```sh
PGPASSWORD=pass psql -h localhost -p 5432 -U postgres
```

> [!WARNING]
> Reading arbitrary binary data (PDF) into your database can pose security risks.
> Only use this for files you trust.
