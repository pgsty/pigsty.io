---
title: "bm25_native"
linkTitle: "bm25_native"
description: "Native PostgreSQL BM25/BM25F ranked full-text index access method."
weight: 2195
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgexperts/pgx-bm25">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgexperts/pgx-bm25</div>
    <div class="ext-card__desc">https://github.com/pgexperts/pgx-bm25</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgx-bm25-1.0.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgx-bm25-1.0.1.tar.gz</div>
    <div class="ext-card__desc">pgx-bm25-1.0.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgx-bm25`**](/ext/e/bm25_native) | `1.0` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2195  | [**`bm25_native`**](/ext/e/bm25_native) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_search`](/ext/e/pg_search) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`pg_fts`](/ext/e/pg_fts) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 1.0.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.0` | {{< pgvers "19,18,17" >}} | `pgx-bm25` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.1` | {{< pgvers "19,18,17" >}} | `pgx-bm25_$v` | - |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17" >}} | `postgresql-$v-pgx-bm25` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | N/A PGDG - 0 | N/A PGDG - 0 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.x86_64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.aarch64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.x86_64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.aarch64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| d12.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 343.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 343.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 343.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 336.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 336.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 336.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 349.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 349.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 349.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 342.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 342.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 342.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 591.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 574.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 593.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 575.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 635.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 625.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 621.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 613.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 619.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 610.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 360.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 349.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 343.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 343.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 343.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 342.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 336.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 336.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 336.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 336.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 336.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 336.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 335.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 335.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 349.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 350.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 349.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 349.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 349.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 349.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 348.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 348.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 341.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 341.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 341.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 341.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 341.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 341.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 340.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 340.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 591.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 574.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 592.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 575.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 635.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 625.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 621.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 612.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 619.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 609.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 360.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 349.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 343.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 343.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 343.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 342.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 336.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 336.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 336.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 336.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 336.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 336.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 335.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 335.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 350.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 350.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 349.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 349.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 349.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 349.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 349.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 349.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 341.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 341.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 341.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 340.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 340.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 340.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 340.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 340.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 591.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 573.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 592.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 575.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 715.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 705.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 621.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 612.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 618.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 609.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the DEB packages for `pgx-bm25` using `pig build`:

```bash
pig build pkg pgx-bm25         # build DEB packages
```


## Install

You can install `pgx-bm25` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgx-bm25
```

```bash {tab="pig" value="pig"}
pig ext install -y pgx-bm25 -v 19  # PG 19
pig ext install -y pgx-bm25 -v 18  # PG 18
pig ext install -y pgx-bm25 -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgx-bm25_19       # PG 19
dnf install -y pgx-bm25_18       # PG 18
dnf install -y pgx-bm25_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgx-bm25   # PG 19
apt install -y postgresql-18-pgx-bm25   # PG 18
apt install -y postgresql-17-pgx-bm25   # PG 17
```


**Create Extension**:

```sql
CREATE EXTENSION "bm25_native";
```

## Usage

Sources:

- [README.md](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/README.md)
- [bm25_native--1.0.sql](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/bm25_native--1.0.sql)
- [Makefile](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/Makefile)
- [bm25_native.control](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/bm25_native.control)

`bm25_native` supplies a native full-text index with BM25 ranking, stored in PostgreSQL index pages and maintained through normal WAL and vacuum machinery. Release v1.0.1 installs SQL extension version 1.0 on PostgreSQL 17–19.

### Core Workflow

```sql
CREATE EXTENSION bm25_native;
CREATE TABLE bm25_demo (id integer PRIMARY KEY, body text);
INSERT INTO bm25_demo VALUES (1, 'quick fox'), (2, 'quiet database');
CREATE INDEX ON bm25_demo USING bm25_native (body);
SELECT id, bm25_score(ctid) AS score
FROM bm25_demo
WHERE body @@@ 'quick fox'
ORDER BY body &@@ 'quick fox'
LIMIT 10;
```

### Operational Boundaries

Pair `@@@` matching with `&@@` ordering for indexed top-k search. Ordering alone does not produce a useful ranked index scan. `bm25_score` reads the current ranked scan; use its query-qualified form, and table identity when required, if several ranked scans or partition children can be involved. The JSONB query builders include `bm25_term`, `bm25_boolean`, `bm25_phrase`, `bm25_wildcard` and `bm25_boost`. Multi-column index matching can differ from applying the operator as a scalar filter, including under row security; unsupported scoped or phrase filters raise an error. Installation requires a superuser and the extension cannot be relocated. Follow the versioned format-compatibility and maintenance instructions before upgrading indexes.
