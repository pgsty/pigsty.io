---
title: "pgroonga_database"
linkTitle: "pgroonga_database"
description: "Recovery helper for removing a damaged PGroonga internal database"
weight: 2111
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgroonga/pgroonga">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgroonga/pgroonga</div>
    <div class="ext-card__desc">https://github.com/pgroonga/pgroonga</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgroonga-4.1.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgroonga-4.1.0.tar.gz</div>
    <div class="ext-card__desc">pgroonga-4.1.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgroonga`**](/ext/e/pgroonga) | `4.1.0` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2110  | [**`pgroonga`**](/ext/e/pgroonga) | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 2111  | [**`pgroonga_database`**](/ext/e/pgroonga_database) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_search`](/ext/e/pg_search) [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_fts`](/ext/e/pg_fts) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_rrf`](/ext/e/pg_rrf) [`psql_bm25s`](/ext/e/psql_bm25s) [`pgcontext`](/ext/e/pgcontext) [`vectorize`](/ext/e/vectorize) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Bundled with PGroonga. PG15-19 packages require Groonga >=16.1.8 (Debian 12: >=16.0.5).


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pgroonga` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pgroonga_$v` | `groonga-libs`, `msgpack`, `xxhash-libs` |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgroonga` | `libgroonga0`, `libmsgpackc2 | libmsgpack-c2`, `libxxhash0` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| el9.x86_64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| el9.aarch64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| el10.x86_64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| el10.aarch64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| d12.x86_64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| d12.aarch64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| d13.x86_64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| d13.aarch64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| u22.x86_64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| u22.aarch64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| u24.x86_64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| u24.aarch64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| u26.x86_64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
| u26.aarch64 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 | AVAIL PIGSTY 4.1.0 1 |
@ el9.x86_64 19 pgroonga_19 pgroonga_19-4.1.0-5PGSTY.el9.x86_64.rpm pigsty 4.1.0 248.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_19-4.1.0-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgroonga_19 pgroonga_19-4.1.0-5PGSTY.el9.aarch64.rpm pigsty 4.1.0 240.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_19-4.1.0-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgroonga_19 pgroonga_19-4.1.0-3PGSTY.el10.x86_64.rpm pigsty 4.1.0 250.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_19-4.1.0-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgroonga_19 pgroonga_19-4.1.0-3PGSTY.el10.aarch64.rpm pigsty 4.1.0 240.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_19-4.1.0-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb pigsty 4.1.0 181.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb pigsty 4.1.0 163.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb pigsty 4.1.0 183.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb pigsty 4.1.0 164.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb pigsty 4.1.0 198.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb pigsty 4.1.0 190.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~noble_amd64.deb pigsty 4.1.0 192.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~noble_arm64.deb pigsty 4.1.0 185.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb pigsty 4.1.0 194.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb pigsty 4.1.0 184.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgroonga_18 pgroonga_18-4.1.0-3PGSTY.el8.x86_64.rpm pigsty 4.1.0 247.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_18-4.1.0-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgroonga_18 pgroonga_18-4.1.0-3PGSTY.el8.aarch64.rpm pigsty 4.1.0 226.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_18-4.1.0-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgroonga_18 pgroonga_18-4.1.0-5PGSTY.el9.x86_64.rpm pigsty 4.1.0 247.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_18-4.1.0-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgroonga_18 pgroonga_18-4.1.0-5PGSTY.el9.aarch64.rpm pigsty 4.1.0 240.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_18-4.1.0-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgroonga_18 pgroonga_18-4.1.0-3PGSTY.el10.x86_64.rpm pigsty 4.1.0 250.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_18-4.1.0-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgroonga_18 pgroonga_18-4.1.0-3PGSTY.el10.aarch64.rpm pigsty 4.1.0 241.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_18-4.1.0-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb pigsty 4.1.0 182.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb pigsty 4.1.0 163.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb pigsty 4.1.0 182.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb pigsty 4.1.0 164.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb pigsty 4.1.0 197.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb pigsty 4.1.0 190.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~noble_amd64.deb pigsty 4.1.0 192.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~noble_arm64.deb pigsty 4.1.0 186.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb pigsty 4.1.0 194.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb pigsty 4.1.0 184.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgroonga_17 pgroonga_17-4.1.0-3PGSTY.el8.x86_64.rpm pigsty 4.1.0 248.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_17-4.1.0-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgroonga_17 pgroonga_17-4.1.0-3PGSTY.el8.aarch64.rpm pigsty 4.1.0 226.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_17-4.1.0-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgroonga_17 pgroonga_17-4.1.0-5PGSTY.el9.x86_64.rpm pigsty 4.1.0 247.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_17-4.1.0-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgroonga_17 pgroonga_17-4.1.0-5PGSTY.el9.aarch64.rpm pigsty 4.1.0 239.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_17-4.1.0-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgroonga_17 pgroonga_17-4.1.0-3PGSTY.el10.x86_64.rpm pigsty 4.1.0 250.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_17-4.1.0-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgroonga_17 pgroonga_17-4.1.0-3PGSTY.el10.aarch64.rpm pigsty 4.1.0 241.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_17-4.1.0-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb pigsty 4.1.0 181.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb pigsty 4.1.0 163.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb pigsty 4.1.0 182.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb pigsty 4.1.0 164.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb pigsty 4.1.0 197.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb pigsty 4.1.0 190.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~noble_amd64.deb pigsty 4.1.0 191.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~noble_arm64.deb pigsty 4.1.0 185.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb pigsty 4.1.0 194.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb pigsty 4.1.0 184.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgroonga_16 pgroonga_16-4.1.0-3PGSTY.el8.x86_64.rpm pigsty 4.1.0 245.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_16-4.1.0-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgroonga_16 pgroonga_16-4.1.0-3PGSTY.el8.aarch64.rpm pigsty 4.1.0 224.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_16-4.1.0-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgroonga_16 pgroonga_16-4.1.0-5PGSTY.el9.x86_64.rpm pigsty 4.1.0 245.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_16-4.1.0-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgroonga_16 pgroonga_16-4.1.0-5PGSTY.el9.aarch64.rpm pigsty 4.1.0 238.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_16-4.1.0-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgroonga_16 pgroonga_16-4.1.0-3PGSTY.el10.x86_64.rpm pigsty 4.1.0 248.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_16-4.1.0-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgroonga_16 pgroonga_16-4.1.0-3PGSTY.el10.aarch64.rpm pigsty 4.1.0 239.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_16-4.1.0-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb pigsty 4.1.0 179.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb pigsty 4.1.0 161.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb pigsty 4.1.0 180.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb pigsty 4.1.0 162.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb pigsty 4.1.0 195.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb pigsty 4.1.0 188.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~noble_amd64.deb pigsty 4.1.0 190.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~noble_arm64.deb pigsty 4.1.0 183.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb pigsty 4.1.0 191.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb pigsty 4.1.0 182.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgroonga_15 pgroonga_15-4.1.0-3PGSTY.el8.x86_64.rpm pigsty 4.1.0 245.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_15-4.1.0-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgroonga_15 pgroonga_15-4.1.0-3PGSTY.el8.aarch64.rpm pigsty 4.1.0 224.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_15-4.1.0-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgroonga_15 pgroonga_15-4.1.0-5PGSTY.el9.x86_64.rpm pigsty 4.1.0 244.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_15-4.1.0-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgroonga_15 pgroonga_15-4.1.0-5PGSTY.el9.aarch64.rpm pigsty 4.1.0 237.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_15-4.1.0-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgroonga_15 pgroonga_15-4.1.0-3PGSTY.el10.x86_64.rpm pigsty 4.1.0 248.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_15-4.1.0-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgroonga_15 pgroonga_15-4.1.0-3PGSTY.el10.aarch64.rpm pigsty 4.1.0 238.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_15-4.1.0-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb pigsty 4.1.0 179.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb pigsty 4.1.0 161.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb pigsty 4.1.0 180.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb pigsty 4.1.0 162.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb pigsty 4.1.0 194.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb pigsty 4.1.0 187.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~noble_amd64.deb pigsty 4.1.0 189.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~noble_arm64.deb pigsty 4.1.0 183.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb pigsty 4.1.0 191.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb pigsty 4.1.0 182.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.0-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgroonga` using `pig build`:

```bash
pig build pkg pgroonga         # build RPM / DEB packages
```


## Install

You can install `pgroonga` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgroonga
```

```bash {tab="pig" value="pig"}
pig ext install -y pgroonga -v 19  # PG 19
pig ext install -y pgroonga -v 18  # PG 18
pig ext install -y pgroonga -v 17  # PG 17
pig ext install -y pgroonga -v 16  # PG 16
pig ext install -y pgroonga -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgroonga_19       # PG 19
dnf install -y pgroonga_18       # PG 18
dnf install -y pgroonga_17       # PG 17
dnf install -y pgroonga_16       # PG 16
dnf install -y pgroonga_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgroonga   # PG 19
apt install -y postgresql-18-pgroonga   # PG 18
apt install -y postgresql-17-pgroonga   # PG 17
apt install -y postgresql-16-pgroonga   # PG 16
apt install -y postgresql-15-pgroonga   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgroonga_database";
```

## Usage

Sources:

- [pgroonga_database.control](https://github.com/pgroonga/pgroonga/blob/47d0252f76dccbdc2ebeee9ed6cf941dd9552bcc/pgroonga_database.control)
- [data/pgroonga_database.sql](https://github.com/pgroonga/pgroonga/blob/47d0252f76dccbdc2ebeee9ed6cf941dd9552bcc/data/pgroonga_database.sql)
- [src/pgroonga-database.c](https://github.com/pgroonga/pgroonga/blob/47d0252f76dccbdc2ebeee9ed6cf941dd9552bcc/src/pgroonga-database.c)

- [Version 4.1.0 SQL](https://github.com/pgroonga/pgroonga/blob/4.1.0/data/pgroonga_database.sql)
- [Version 4.1.0 control](https://github.com/pgroonga/pgroonga/blob/4.1.0/pgroonga_database.control)
- [Version 4.1.0 implementation](https://github.com/pgroonga/pgroonga/blob/4.1.0/src/pgroonga-database.c)
- [Official recovery procedure](https://pgroonga.github.io/reference/functions/pgroonga-database-remove.html)

`pgroonga_database` 4.1.0 is a recovery-only helper for a damaged internal PGroonga database. It provides one SQL function that removes PGroonga files from database and applicable tablespace directories. It does not provide the search access method.

### Recovery Workflow

Normal index corruption may be repairable with REINDEX alone. Use this module only when the internal Groonga database itself is damaged and a planned rebuild is necessary. Arrange a recovery window and disconnect every session using PGroonga before proceeding; remaining sessions may crash when their files are removed.

In a fresh administrative connection that has not opened any PGroonga index:

```sql
CREATE EXTENSION pgroonga_database;
SELECT pgroonga_database_remove();
```

Disconnect that connection immediately afterward. In another fresh connection, run REINDEX for **every** PGroonga index to recreate the internal database from PostgreSQL table data. Resume application traffic only after rebuilding and checking all affected indexes.

### Return Value and Boundaries

`pgroonga_database_remove()` returns true when it reaches the end of its cleanup loop. If a tablespace ownership check fails, the loop stops and the function can still return true; this result alone does not prove that every location was cleaned. Other failures can raise errors. It removes the internal files directly; it neither exports them nor rebuilds indexes. Do not use other PGroonga features in the cleanup connection. This is not a routine vacuum, an uninstall command, or an action that can be made safe merely by wrapping the call in a SQL transaction.

The control file does not mark the extension trusted or relocatable. The C implementation checks tablespace ownership when traversing locations. Use an administrator who owns the required locations and verify that the cleanup and full reindex completed. The module has no preload requirement; enable it only for the recovery task.

### Version 4.1.0

The 4.1.0 control version is synchronized with PGroonga. The recovery helper remains a destructive file-removal operation; the disconnect/rebuild procedure above is unchanged.
