---
title: "pg_fts"
linkTitle: "pg_fts"
description: "Full-text search with BM25 and BM25F ranking"
weight: 2230
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://codeberg.org/gregburd/pg_fts">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">https://codeberg.org/gregburd/pg_fts</div>
    <div class="ext-card__desc">https://codeberg.org/gregburd/pg_fts</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_fts-1.18.6.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_fts-1.18.6.tar.gz</div>
    <div class="ext-card__desc">pg_fts-1.18.6.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_fts`**](/ext/e/pg_fts) | `1.18.6` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2230  | [**`pg_fts`**](/ext/e/pg_fts) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_search`](/ext/e/pg_search) [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_rrf`](/ext/e/pg_rrf) [`pgroonga`](/ext/e/pgroonga) [`psql_bm25s`](/ext/e/psql_bm25s) [`pgcontext`](/ext/e/pgcontext) [`vectorize`](/ext/e/vectorize) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> REINDEX indexes from <=1.10.0.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.18.6` | {{< pgvers "19,18,17" >}} | `pg_fts` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.18.6` | {{< pgvers "19,18,17" >}} | `pg_fts_$v` | - |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.18.6` | {{< pgvers "19,18,17" >}} | `postgresql-$v-pg-fts` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | AVAIL PIGSTY 1.18.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_fts_19 pg_fts_19-1.18.6-1PGSTY.el9.x86_64.rpm pigsty 1.18.6 628.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_fts_19-1.18.6-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_fts_19 pg_fts_19-1.18.6-1PGSTY.el9.aarch64.rpm pigsty 1.18.6 621.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_fts_19-1.18.6-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_fts_19 pg_fts_19-1.18.6-1PGSTY.el10.x86_64.rpm pigsty 1.18.6 635.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_fts_19-1.18.6-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_fts_19 pg_fts_19-1.18.6-1PGSTY.el10.aarch64.rpm pigsty 1.18.6 625.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_fts_19-1.18.6-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~bookworm_amd64.deb pigsty 1.18.6 659.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~bookworm_arm64.deb pigsty 1.18.6 639.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~trixie_amd64.deb pigsty 1.18.6 662.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~trixie_arm64.deb pigsty 1.18.6 642.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~jammy_amd64.deb pigsty 1.18.6 662.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~jammy_arm64.deb pigsty 1.18.6 651.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~noble_amd64.deb pigsty 1.18.6 650.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~noble_arm64.deb pigsty 1.18.6 640.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~resolute_amd64.deb pigsty 1.18.6 643.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-fts postgresql-19-pg-fts_1.18.6-1PGSTY~resolute_arm64.deb pigsty 1.18.6 635.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fts/postgresql-19-pg-fts_1.18.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_fts_18 pg_fts_18-1.18.6-1PGSTY.el8.x86_64.rpm pigsty 1.18.6 670.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_fts_18-1.18.6-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_fts_18 pg_fts_18-1.18.6-1PGSTY.el8.aarch64.rpm pigsty 1.18.6 652.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_fts_18-1.18.6-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_fts_18 pg_fts_18-1.18.6-1PGSTY.el9.x86_64.rpm pigsty 1.18.6 627.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_fts_18-1.18.6-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_fts_18 pg_fts_18-1.18.6-1PGSTY.el9.aarch64.rpm pigsty 1.18.6 621.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_fts_18-1.18.6-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_fts_18 pg_fts_18-1.18.6-1PGSTY.el10.x86_64.rpm pigsty 1.18.6 634.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_fts_18-1.18.6-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_fts_18 pg_fts_18-1.18.6-1PGSTY.el10.aarch64.rpm pigsty 1.18.6 625.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_fts_18-1.18.6-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~bookworm_amd64.deb pigsty 1.18.6 659.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~bookworm_arm64.deb pigsty 1.18.6 639.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~trixie_amd64.deb pigsty 1.18.6 662.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~trixie_arm64.deb pigsty 1.18.6 642.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~jammy_amd64.deb pigsty 1.18.6 662.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~jammy_arm64.deb pigsty 1.18.6 652.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~noble_amd64.deb pigsty 1.18.6 649.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~noble_arm64.deb pigsty 1.18.6 641.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~resolute_amd64.deb pigsty 1.18.6 643.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-fts postgresql-18-pg-fts_1.18.6-1PGSTY~resolute_arm64.deb pigsty 1.18.6 635.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fts/postgresql-18-pg-fts_1.18.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_fts_17 pg_fts_17-1.18.6-1PGSTY.el8.x86_64.rpm pigsty 1.18.6 670.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_fts_17-1.18.6-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_fts_17 pg_fts_17-1.18.6-1PGSTY.el8.aarch64.rpm pigsty 1.18.6 652.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_fts_17-1.18.6-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_fts_17 pg_fts_17-1.18.6-1PGSTY.el9.x86_64.rpm pigsty 1.18.6 627.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_fts_17-1.18.6-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_fts_17 pg_fts_17-1.18.6-1PGSTY.el9.aarch64.rpm pigsty 1.18.6 621.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_fts_17-1.18.6-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_fts_17 pg_fts_17-1.18.6-1PGSTY.el10.x86_64.rpm pigsty 1.18.6 634.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_fts_17-1.18.6-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_fts_17 pg_fts_17-1.18.6-1PGSTY.el10.aarch64.rpm pigsty 1.18.6 625.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_fts_17-1.18.6-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~bookworm_amd64.deb pigsty 1.18.6 659.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~bookworm_arm64.deb pigsty 1.18.6 639.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~trixie_amd64.deb pigsty 1.18.6 662.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~trixie_arm64.deb pigsty 1.18.6 642.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~jammy_amd64.deb pigsty 1.18.6 696.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~jammy_arm64.deb pigsty 1.18.6 682.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~noble_amd64.deb pigsty 1.18.6 649.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~noble_arm64.deb pigsty 1.18.6 640.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~resolute_amd64.deb pigsty 1.18.6 643.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-fts postgresql-17-pg-fts_1.18.6-1PGSTY~resolute_arm64.deb pigsty 1.18.6 635.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-fts/postgresql-17-pg-fts_1.18.6-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_fts` using `pig build`:

```bash
pig build pkg pg_fts         # build RPM / DEB packages
```


## Install

You can install `pg_fts` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_fts
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_fts -v 19  # PG 19
pig ext install -y pg_fts -v 18  # PG 18
pig ext install -y pg_fts -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_fts_19       # PG 19
dnf install -y pg_fts_18       # PG 18
dnf install -y pg_fts_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-fts   # PG 19
apt install -y postgresql-18-pg-fts   # PG 18
apt install -y postgresql-17-pg-fts   # PG 17
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_fts";
```

## Usage

Sources:

- [CHANGELOG.md](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.6/CHANGELOG.md)
- [pg_fts.control](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.6/pg_fts.control)
- [pg_fts--1.18.5--1.18.6.sql](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.6/pg_fts--1.18.5--1.18.6.sql)
- [README.md](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.5/README.md)
- [pg_fts.control](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.5/pg_fts.control)
- [CHANGELOG.md](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.5/CHANGELOG.md)
- [pg_fts--1.18.4--1.18.5.sql](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.5/pg_fts--1.18.4--1.18.5.sql)
- [pg_fts--1.18.5.sql](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.5/pg_fts--1.18.5.sql)
- [pg_fts--1.16.0--1.17.0.sql](https://api.pgxn.org/src/pg_fts/pg_fts-1.18.5/pg_fts--1.16.0--1.17.0.sql)

`pg_fts` 1.18.6 provides full-text search with BM25/BM25F ranking and the dedicated fts inverted index. PostgreSQL 17, 18 and 19 are supported; 19 is tested against the 19.0 release. The control is trusted and relocatable, and basic use needs no shared preload. Correct first-query ranked planning has the preload requirement below.

### Search and Rank

```sql
CREATE EXTENSION pg_fts;
CREATE TABLE docs (id bigint, body text);
CREATE INDEX docs_fts ON docs USING fts (to_ftsdoc('english', body));
SELECT id FROM docs
 WHERE to_ftsdoc('english', body) @@@ to_ftsquery('english', 'quick fox')
 ORDER BY to_ftsdoc('english', body) <=> to_ftsquery('english', 'quick fox')
 LIMIT 10;
SELECT fts_merge('docs_fts');
SELECT fts_vacuum('docs_fts');
```

### Objects and Queries

`ftsdoc` and `ftsquery` represent analyzed documents and queries. `to_ftsdoc()` and `to_ftsquery()` construct them; `@@@` matches documents and `<=>` orders relevance distance. The match predicate is required for an indexed KNN ordering scan. Queries support boolean terms, phrases, prefix, fuzzy and regular-expression matching. Multi-column documents support BM25F field weighting. `fts_count()` and ordinary count queries can use exact index counting; `fts_search()` exposes direct ranked results. Regex/long-fuzzy acceleration is opt-in through `trigrams = on`.

### Maintenance and Privileges

Pending inserts are immediately searchable; merging is not a visibility prerequisite. `fts_merge()` compacts segments and `fts_vacuum()` reclaims physical space. Both write WAL, require index ownership and must run on a primary. Large pending documents can temporarily consume substantial space, so merge and reclaim periodically during bulk ingestion. `fts_search()` and `fts_anomalous_docs()` expose indexed content and are revoked from PUBLIC by default; widen access only deliberately. Regular table-query visibility and direct helper access are different permission surfaces.

### Upgrade to 1.10.0

After installing matching files, run `ALTER EXTENSION pg_fts UPDATE TO '1.10.0'`. Version 1.10.0 shares each segment's document-length array across backends by default and adds `fts_shared_doclen_stats()` to inspect the shared cache. A superuser can change `pg_fts.shared_doclen`; unavailable shared memory falls back to a private copy. There is no on-disk format change and no REINDEX requirement. Earlier delete-ranking and posting-block fixes remain included; distinguish shared-cache memory from fallback per-backend copies when planning capacity.

### Version 1.11.0

Version 1.11.0 fixes wrong-result cases and concurrent insert/VACUUM/merge failures. Ranked traversal uses best-first block ordering; `pg_fts.bestfirst` defaults on. The index format is unchanged and the SQL upgrade adds no objects. REINDEX is not required merely to upgrade, but it repairs index entries already left or lost by the earlier bugs.

### Version 1.12.0

Version 1.12.0 caches the segment dictionary index in each backend, charging it against `pg_fts.doclen_cache_mb`; a segment that does not fit falls back to the page-chain lookup. Changes to that budget now take effect without waiting for a segment-directory change. There is no index-format change, no new SQL object and no REINDEX requirement. A cancellation or error during cache reconstruction can leave memory allocated until that backend exits; this known limitation does not change query results.

### Compound Proximity and 1.13.0 Fixes

Queries now support unordered `w/N`, ordered `p/N`, exact-gap `<N>`, adjacency `<->`, and same-position `<0>`. Either operand can be a term, phrase, OR group or another proximity group; direct AND/NOT operands are rejected. Quoted phrases preserve removed-stopword gaps. Ranked prefix, fuzzy and regex searches now include all matching rows, and pending documents participate in ranking; expansion-only matches can still score zero because scores use literal query terms.

This release fixes malformed binary-query crashes, non-ASCII fuzzy matching and a positional-scan double free during concurrent merges. Install matching files and run `ALTER EXTENSION pg_fts UPDATE TO '1.13.0'`; no index-format change or routine REINDEX is required.

### 1.14.0 Vacuum and Write-Load Fixes

Version 1.14.0 bounds posting-list vacuum batches by `maintenance_work_mem` and skips tail truncation during parallel VACUUM. Deferred free space remains reusable and can be reclaimed by a later non-parallel VACUUM or `fts_vacuum()`. The new `fts_matchsel` estimator improves ranked-search plan selection. `pg_fts.pending_flush_threshold` defaults to 20000 pending documents; 0 disables insert-triggered flushing. The insert path attempts the maintenance lock without waiting.

Install matching files and run `ALTER EXTENSION pg_fts UPDATE TO '1.14.0'` to rewire the match operators. Index format is unchanged; routine REINDEX is unnecessary.

### Counting and Maintenance Fixes in 1.14.1

1.14.1 prevents the exact-count fast path from using partial, invalid or snapshot-ineligible new indexes, and corrects selectivity estimates inflated by pending documents. VACUUM no longer evacuates tail pages when it cannot acquire the truncation lock, avoiding index growth under concurrent readers; bounded memory batches also cover configurations without the document-length sidecar. Install matching files and run `ALTER EXTENSION pg_fts UPDATE TO '1.14.1'`. The upgrade from 1.14.0 changes neither SQL objects nor index format and needs no routine REINDEX.

### 1.14.2: Rebuild Indexes Written Before 1.11.0

Version 1.14.2 changes documentation and the extension version only; its SQL upgrade is a no-op. Rebuild every index that received writes under 1.10.0 or earlier with REINDEX. Those versions could leave false matches after aborted or dead pending inserts, and omit rows inserted during a flush. An in-place extension update, VACUUM, fts_merge or fts_vacuum cannot repair that old state. A clean result from probing a few terms is not proof that the index is sound. Indexes built and written only by 1.11.0 or later do not need this historical repair.

### 1.14.3 Fixes and Remaining Race

Version 1.14.3 fixes a ranked-scan backend crash during frequent concurrent pending-list flushes and an out-of-bounds read when a BM25 scorer receives a short document-frequency array. It also corrects pending-document frequencies, partial-index plan estimates and some boolean-query work. Install matching files, replace old-library sessions and run the no-op SQL upgrade to 1.14.3. Formats and SQL objects are unchanged; the historical REINDEX requirement above still applies.

The concurrent-flush race described for 1.14.3 was fixed in 1.15.0: publishing the segment and removing its pending pages now happen in one metapage update, preventing that window from returning a pending row twice or double-counting ranking statistics. The same change closes the associated crash window.

### 1.15.1 Configured-Analyzer Repair

Version 1.15.1 fixes configured-analyzer chunked reparsing that could split HTML markup at the 16,383-position boundary. It changes neither the on-disk index format nor SQL objects, and its SQL upgrade is a no-op. For documents written by 1.15.0 whose markup crosses that boundary, recompute the stored `ftsdoc` and REINDEX the expression index. Data from 1.14.3 or earlier still needs the historical repair described in the 1.15.0 upgrade notice.

### 1.16.0 Decoder and Compaction Fixes

Version 1.16.0 validates frame-of-reference decoding bounds and permits compaction of a lone packed segment that contains tombstones. The SQL upgrade adds no objects and the index format is unchanged, so this upgrade alone needs no REINDEX. Replace old-library sessions and apply the versioned SQL upgrade; historical index and stored `ftsdoc` repairs described above still apply to data written by affected older releases.

### 1.17.0 Delete Ranking and PostgreSQL 19

Version 1.17.0 removes tombstoned rows from the document count and average length after VACUUM or a merge, so rankings converge toward a REINDEX of the live rows. Existing segments retain the old average until cleanup; `fts_index_segments()` reports tombstones. Replace the library and apply the versioned SQL upgrade. The index format is unchanged, but review indexes with deletes and recheck score baselines.

### Version 1.18.0

Version 1.18.0 validates PostgreSQL 19.0 support and fixes an autovacuum-worker assertion failure caused by using the wrong I/O buffer-ring context on assertion-enabled servers. It updates sparsemap without changing the index format or SQL objects. Deploy matching files, replace sessions using the old library and run `ALTER EXTENSION pg_fts UPDATE TO '1.18.0';`. This release adds no REINDEX requirement; the historical data and index repairs described above still apply.

### Wide Filters in 1.18.1

Version 1.18.1 removes an allocation-size failure for broad boolean filters over large corpora. Such filters still retain memory proportional to the matching set, so bound concurrent whole-corpus filters on memory-limited hosts. SQL objects, scoring and disk format are unchanged; `ALTER EXTENSION pg_fts UPDATE TO '1.18.1'` needs no new REINDEX from 1.18.0.

### 1.18.3: Ranked Query Planning

The 1.18.2 and 1.18.3 fixes rewrite eligible canonical and commuted ascending distance sorts over a bitmap heap scan into the index ordering scan, restoring corpus-based BM25 ordering. Phrase queries also avoid three oversized allocation failures. A brand-new backend can still plan its first ranked query before loading the planner hook. Add `pg_fts` to the existing `shared_preload_libraries` and restart if every query, including the first, must use that fix. Confirm the plan with EXPLAIN.

Descending sorts, select-list distance evaluation and queries forced away from the index retain the corpus-free fallback score. Install matching files and apply `ALTER EXTENSION pg_fts UPDATE TO '1.18.3'`; SQL objects and index format are unchanged and no new REINDEX is required. Historical data repairs above remain necessary.

### 1.18.4: Phrase Memory Budget

`pg_fts.phrase_pos_budget_mb` bounds positional decoding per segment for phrase and NEAR queries; its default is 256 MB and 0 disables the limit. When the estimated decode exceeds the budget, the query uses AND candidates followed by heap adjacency rechecks. The release also bounds memory retained during those rechecks. It changes neither SQL objects, index format nor scoring. Install matching files, replace old-library sessions and apply `ALTER EXTENSION pg_fts UPDATE TO '1.18.4'`; no additional routine REINDEX is required.

### 1.18.5: Query Text in Error Logs

Version 1.18.5 stops `to_ftsquery()` and the `ftsquery` input function from embedding the complete search text in parse-error messages. Errors now report a generic message and the failure position. PostgreSQL can still log the failing SQL statement according to `log_min_error_statement` and parameter logging settings; this fix does not make statement logging private. Install matching files, replace sessions using the old library and apply `ALTER EXTENSION pg_fts UPDATE TO '1.18.5'`. SQL objects, disk format and scoring are unchanged, with no new REINDEX requirement.

### Upgrade to 1.18.6

The vendored sparsemap fixes in 1.18.6 preserve SQL objects, the disk format and scoring. Install the matching files, replace sessions holding the old library and apply `ALTER EXTENSION pg_fts UPDATE TO '1.18.6'`. The patch adds no REINDEX requirement.
