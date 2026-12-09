---
title: "pg_textsearch"
linkTitle: "pg_textsearch"
description: "Full-text search with BM25 ranking"
weight: 2190
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/timescale/pg_textsearch">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">timescale/pg_textsearch</div>
    <div class="ext-card__desc">https://github.com/timescale/pg_textsearch</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_textsearch-1.6.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_textsearch-1.6.1.tar.gz</div>
    <div class="ext-card__desc">pg_textsearch-1.6.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_textsearch`**](/ext/e/pg_textsearch) | `1.6.1` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2190  | [**`pg_textsearch`**](/ext/e/pg_textsearch) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_search`](/ext/e/pg_search) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_fts`](/ext/e/pg_fts) [`pgroonga`](/ext/e/pgroonga) [`pg_rrf`](/ext/e/pg_rrf) [`psql_bm25s`](/ext/e/psql_bm25s) [`pgcontext`](/ext/e/pgcontext) [`vectorize`](/ext/e/vectorize) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> bm25 conflicts with pg_search/vchord_bm25; optional compaction needs pg_durable>=0.2.8.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.6.1` | {{< pgvers "19,18,17" >}} | `pg_textsearch` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.6.1` | {{< pgvers "19,18,17" >}} | `pg_textsearch_$v` | - |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.6.1` | {{< pgvers "19,18,17" >}} | `postgresql-$v-textsearch` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 5 | N/A PGDG - 0 | N/A PGDG - 0 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 5 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.x86_64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.aarch64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.x86_64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.aarch64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| d12.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.1 218.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 217.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 217.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 217.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el9.x86_64.rpm pigsty 1.5.1 2.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_textsearch_19-1.5.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.1 207.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 206.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 206.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 206.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el9.aarch64.rpm pigsty 1.5.1 2.0MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_textsearch_19-1.5.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.1 224.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 224.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 224.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 224.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el10.x86_64.rpm pigsty 1.5.1 2.0MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_textsearch_19-1.5.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.1 211.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 210.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 210.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 210.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el10.aarch64.rpm pigsty 1.5.1 1.9MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_textsearch_19-1.5.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~trixie_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~trixie_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~jammy_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~jammy_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~noble_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~noble_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~resolute_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~resolute_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.1 221.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.6.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 220.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 129.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.1 205.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.6.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 204.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 122.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.1 217.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 216.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 216.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 216.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.1 206.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 125.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 125.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.1 207.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 206.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 206.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 206.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.1 196.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 123.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 123.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.1 224.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 224.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 224.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 224.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.1 213.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 213.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 213.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 212.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 212.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 129.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 129.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.1 211.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 210.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 210.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 210.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.1 200.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 200.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 200.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 200.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 199.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 125.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 125.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~trixie_amd64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~trixie_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~jammy_amd64.deb pigsty 1.6.1 2.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~jammy_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~noble_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~noble_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~resolute_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~resolute_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.1 221.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.6.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 221.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 129.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.1 205.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.6.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 204.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 122.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.1 217.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 216.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 216.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 216.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.1 206.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 125.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 125.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.1 207.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 206.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 206.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 206.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.1 196.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 123.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 123.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.1 224.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 223.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 224.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 224.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.1 213.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 213.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 213.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 212.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 212.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 129.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 129.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.1 211.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 210.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 210.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 210.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.1 200.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 200.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 200.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 199.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 200.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 125.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 125.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~trixie_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~trixie_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~jammy_amd64.deb pigsty 1.6.1 2.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~jammy_arm64.deb pigsty 1.6.1 2.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~noble_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~noble_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~resolute_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~resolute_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_textsearch` using `pig build`:

```bash
pig build pkg pg_textsearch         # build RPM / DEB packages
```


## Install

You can install `pg_textsearch` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_textsearch
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_textsearch -v 19  # PG 19
pig ext install -y pg_textsearch -v 18  # PG 18
pig ext install -y pg_textsearch -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_textsearch_19       # PG 19
dnf install -y pg_textsearch_18       # PG 18
dnf install -y pg_textsearch_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-textsearch   # PG 19
apt install -y postgresql-18-textsearch   # PG 18
apt install -y postgresql-17-textsearch   # PG 17
```


**Preload**:

```ini
shared_preload_libraries = 'pg_textsearch'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_textsearch";
```

## Usage

Sources:

- [1.6.1 README](https://github.com/timescale/pg_textsearch/blob/v1.6.1/README.md)
- [1.6.1 control](https://github.com/timescale/pg_textsearch/blob/v1.6.1/pg_textsearch.control)
- [1.6.1 SQL](https://github.com/timescale/pg_textsearch/blob/v1.6.1/sql/pg_textsearch--1.6.1.sql)
- [1.6.1 upgrade guide](https://github.com/timescale/pg_textsearch/blob/v1.6.1/UPGRADING.md)
- [1.6.1 release](https://github.com/timescale/pg_textsearch/releases/tag/v1.6.1)

`pg_textsearch` 1.6.1 provides BM25-ranked text search on PostgreSQL 17–19 through the `bm25` access method and `<@>` operator.

### Enable and Query

An administrator must add the library to the existing preload list and restart PostgreSQL. Installation requires elevated privileges.

```ini
shared_preload_libraries = 'pg_textsearch'
```

```sql
CREATE EXTENSION pg_textsearch;
CREATE TABLE documents (id bigserial PRIMARY KEY, content text);
INSERT INTO documents(content) VALUES
    ('PostgreSQL is a database system'),
    ('BM25 ranks full text search results');
CREATE INDEX docs_idx ON documents USING bm25(content)
WITH (text_config = 'english');

SELECT id, content <@> 'database system' AS score
FROM documents
ORDER BY content <@> 'database system'
LIMIT 5;
```

Scores are negative BM25 values: lower values rank first. Use an explicit index for partial indexes, ambiguous expressions, prepared or dynamic query text, and PL/pgSQL. Standalone scoring needs SELECT permission on the indexed table or columns.

```sql
SELECT id FROM documents
ORDER BY content <@> to_bm25query('database system', 'docs_idx')
LIMIT 5;
```

### Filtering and Index Options

`text_config` is required; `k1` defaults to 1.2 and `b` to 0.75. Immutable text expressions, text-like arrays, partial indexes and partitioned tables are supported. Repeat indexed expressions in queries and supply a matching predicate for partial indexes. A parser such as `zhparser` is an optional dependency for Chinese text.

```sql
SET default_text_search_config = 'english';
SELECT id FROM documents
WHERE content @@ to_tsquery('english', 'database & !mysql')
ORDER BY content <@> 'database'
LIMIT 5;
```

Boolean queries support AND/OR/NOT, phrases, prefixes and weights. Phrase and weight checks can require table-row rechecks. The text-search configuration must match the index. If it changes while using a cached Boolean plan, deallocate and prepare the statement again.

In 1.6.0, eligible constant Boolean predicates run inside ranked scans when every match is guaranteed to contain a ranking term. Other forms, including generic plans with unknown terms, retain PostgreSQL filtering and sorting. Post-filtered ranked scans expand their scoring batch until enough rows qualify or matches run out. Inspect EXPLAIN; a small LIMIT does not guarantee little work.

### Maintenance and Boundaries

The durable memtable lives in WAL-logged index pages. Shared-memory caching is optional; `pg_textsearch.memory_limit` defaults to 2GB and is an approximate admission budget, not a hard bound. `pg_textsearch.default_limit` defaults to 1000 and sets the initial batch when no SQL limit is available. Spills and serial VACUUM can perform synchronous compaction.

```sql
SELECT bm25_spill_index('docs_idx');
SELECT bm25_force_merge('docs_idx');
```

Mutating maintenance functions require index ownership and do not operate on partitioned parent indexes or during recovery. Published physical merges are not undone by ROLLBACK. Optional managed background compaction has additional upstream setup requirements; inline/manual modes do not require it. Querying hot standbys need `hot_standby_feedback = on` to delay physical page reuse for active snapshots.

The `bm25` access-method name conflicts with other providers such as `pg_search` and `vchord_bm25`. RLS hides rows but BM25 corpus statistics still reflect all indexed rows. Superusers can set `pg_textsearch.allow_rls` to off to reject new or rebuilt combinations with RLS; this does not disable existing indexes.

### Upgrade to 1.6.1

Install matching libraries and SQL files, restart PostgreSQL, then update every database:

```sql
ALTER EXTENSION pg_textsearch UPDATE TO '1.6.1';
```

Version 1.6.1 fixes score reuse with ordered scans, correlated filters and RLS, standalone scoring during concurrent VACUUM, and parallel builds of partial expression indexes. Upgrading from 1.6.0 requires no REINDEX. The following repair guidance concerns older affected indexes. Earlier parallel builds involving HOT chains could omit rows, and interrupted VACUUM could leave incorrect counts or bitmaps. Rebuild affected indexes; upgrading binaries and SQL cannot repair their contents.

```sql
REINDEX INDEX docs_idx;
```

Standard REINDEX blocks writes. Check all intervening upgrade notes for older indexes: pre-1.3 unspilled data needs handling under the old binary, pre-1.5 indexes can omit empty or stopword-only documents from negative Boolean queries, and version-9 headers cannot be read by pre-1.5 servers. Upgrade replicas before new binaries modify index headers; a binary downgrade does not reverse that change.
