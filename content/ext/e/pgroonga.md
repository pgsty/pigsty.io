---
title: "pgroonga"
linkTitle: "pgroonga"
description: "Use Groonga as index, fast full text search platform for all languages!"
weight: 2110
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgroonga/pgroonga">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgroonga/pgroonga</div>
    <div class="ext-card__desc">https://github.com/pgroonga/pgroonga</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgroonga-4.1.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgroonga-4.1.1.tar.gz</div>
    <div class="ext-card__desc">pgroonga-4.1.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgroonga`**](/ext/e/pgroonga) | `4.1.1` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2110  | [**`pgroonga`**](/ext/e/pgroonga) | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 2111  | [**`pgroonga_database`**](/ext/e/pgroonga_database) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_search`](/ext/e/pg_search) [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_fts`](/ext/e/pg_fts) [`pg_bigm`](/ext/e/pg_bigm) [`zhparser`](/ext/e/zhparser) [`pg_tokenizer`](/ext/e/pg_tokenizer) [`pg_cjk_parser`](/ext/e/pg_cjk_parser) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`pg_jieba`](/ext/e/pg_jieba) [`dict_xsyn`](/ext/e/dict_xsyn) [`unaccent`](/ext/e/unaccent) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Groonga ≥16.1.9 on EL9/10, ≥16.1.8 on DEB (Debian 12 ≥16.0.5).


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.1` | {{< pgvers "19,18,17,16,15" >}} | `pgroonga` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.1` | {{< pgvers "19,18,17,16,15" >}} | `pgroonga_$v` | `groonga-libs`, `msgpack`, `xxhash-libs` |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgroonga` | `libgroonga0`, `libmsgpackc2 | libmsgpack-c2`, `libxxhash0` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el9.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el9.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el10.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el10.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d12.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d12.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d13.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d13.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u22.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u22.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u24.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u24.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u26.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u26.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
@ el9.x86_64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 253.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_19-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 244.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_19-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_19-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 245.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_19-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 185.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 166.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 187.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 167.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 202.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 194.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 197.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 189.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 198.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 188.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 253.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_18-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 230.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_18-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 253.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_18-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 245.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_18-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_18-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 246.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_18-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 186.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 166.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 187.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 167.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 202.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 194.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 197.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 190.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 198.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 188.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 253.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_17-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 230.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_17-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 252.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_17-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 244.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_17-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_17-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 246.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_17-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 186.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 166.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 187.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 167.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 202.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 194.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 196.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 189.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 198.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 188.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 251.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_16-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 228.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_16-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 250.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_16-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 243.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_16-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 254.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_16-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 243.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_16-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 184.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 165.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 184.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 166.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 199.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 192.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 194.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 187.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 196.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 186.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 250.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgroonga_15-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 228.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgroonga_15-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 249.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgroonga_15-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 242.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgroonga_15-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 253.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgroonga_15-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 243.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgroonga_15-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 183.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 164.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 184.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 165.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 199.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 191.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 194.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 186.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 196.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 186.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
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
CREATE EXTENSION "pgroonga";
```

## Usage

Sources:

- [PGroonga 4.1.1 release](https://github.com/pgroonga/pgroonga/releases/tag/4.1.1)
- [Extension control](https://github.com/pgroonga/pgroonga/blob/4.1.1/pgroonga.control)
- [SQL operators and functions](https://github.com/pgroonga/pgroonga/blob/4.1.1/data/pgroonga.sql)
- [Search tutorial](https://pgroonga.github.io/tutorial/)
- [Upgrade guide](https://pgroonga.github.io/upgrade/)
- [4.1.0 maintenance fixes](https://github.com/pgroonga/pgroonga/releases/tag/4.1.0)
- [Groonga 16.1.9](https://github.com/groonga/groonga/commit/de887589c276211128648c84a67d54fa43f92c6e)
- [Bookworm runtime](https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/g/groonga/libgroonga0_16.0.5-1_amd64.deb)
- [Noble runtime](https://repo.pigsty.io/apt/pgsql/noble/pool/main/g/groonga/libgroonga0_16.1.8-1_amd64.deb)

`pgroonga` 4.1.1 provides Groonga-backed indexes for multilingual full-text search. It installs the `pgroonga` access method and SQL operators; ordinary use does not require shared preload.

### Core Workflow

Install compatible PGroonga and Groonga libraries, then create the extension as an administrator:

```sql
CREATE EXTENSION pgroonga;
CREATE TABLE search_notes (id bigint PRIMARY KEY, body text);
CREATE INDEX search_notes_body_idx ON search_notes USING pgroonga (body);
INSERT INTO search_notes VALUES (1, 'PostgreSQL supports full text search');
SELECT id, body FROM search_notes WHERE body &@ 'PostgreSQL';
SELECT id, body, pgroonga_score(tableoid, ctid) AS score
FROM search_notes WHERE body &@~ 'PostgreSQL OR Groonga'
ORDER BY score DESC;
```

### Important Objects

- `&@` matches a keyword; `&@~` accepts Groonga query syntax. Supported LIKE/ILIKE searches can also use the index, with rechecks where required.
- `pgroonga_score(tableoid, ctid)` retrieves search scores. Confirm the intended index plan when using score-based ordering.
- `pgroonga_highlight_html()` and `pgroonga_query_extract_keywords()` produce highlighted search results; `pgroonga_snippet_html()` provides surrounding text.
- New in 4.0.9, `pgroonga_physical_table_names(partitioned_index, prefix)` returns a text array of Groonga command arguments identifying the physical tables behind partition indexes. This release also increments `pg_stat_user_indexes.idx_scan` for PGroonga scans.

### Maintenance and Privileges

The 4.1.1 control file declares neither trusted installation nor relocatability; do not assume ordinary users can install it or move it between schemas. Index creation and queries follow the relevant table privileges. Match the extension and Groonga libraries to the target PostgreSQL build and follow upstream upgrade guidance before replacing binaries.

PGroonga manages derived index files in addition to table data. Plan disk capacity and backup/recovery procedures accordingly. Use REINDEX for index repair where appropriate. The separate `pgroonga_database` module is a recovery tool for damaged internal Groonga databases and is not needed for normal searches. Do not disable sequential scans globally merely to force an index in production.

### Groonga and PostGIS Raster

On EL9 and EL10, the PGSTY 4.1.1-2 RPM requires Groonga 16.1.9 or newer. The local candidate uses Arrow and Arrow Compute 26.0.1. The Noble runtime also uses Arrow 26. Debian 12 packages Groonga 16.0.5 with Arrow 24. When combining PGroonga and PostGIS Raster in a backend, check the libraries used by both Groonga and GDAL. Older EL 8/9 combinations with mismatched Arrow libraries could crash on backend exit. Validate the installed builds together, including closing the session.

MeCab tokenization additionally needs the matching Groonga tokenizer plugin and dictionary. Installing the PostgreSQL extension alone does not supply every optional tokenizer; verify the requested tokenizer before building an index that names it.

### Version 4.1.0

Version 4.1.0 fixes another session running VACUUM/ANALYZE before CREATE INDEX commits, which could remove index data. An index already affected may need REINDEX. Direct Groonga calls can use `pgroonga_tuple_is_alive` in `post_filter` with Groonga 16.1.5 or later.

### 4.1.1 Administration

PostgreSQL 19 is supported. The superuser-only `pgroonga.enable_plugins` setting defaults to on; disabling it rejects new or altered index options that name Groonga plugins. Existing plugin indexes and REINDEX still work. This setting does not restrict `pgroonga_command`, whose execution privilege must be controlled separately. The release also supports `pg_rewind` with the WAL resource manager and allows the crash safer on standbys with that resource manager.
