---
title: "biscuit"
linkTitle: "biscuit"
description: "IAM-LIKE pattern matching with bitmap indexing"
weight: 2180
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/CrystallineCore/Biscuit">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">CrystallineCore/Biscuit</div>
    <div class="ext-card__desc">https://github.com/CrystallineCore/Biscuit</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/Biscuit-3.1.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">Biscuit-3.1.1.tar.gz</div>
    <div class="ext-card__desc">Biscuit-3.1.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_biscuit`**](/ext/e/biscuit) | `3.1.1` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2180  | [**`biscuit`**](/ext/e/biscuit) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`plpgsql`](/ext/e/plpgsql) [`pg_trgm`](/ext/e/pg_trgm) [`pg_similarity`](/ext/e/pg_similarity) [`fuzzystrmatch`](/ext/e/fuzzystrmatch) [`smlar`](/ext/e/smlar) [`pg_bigm`](/ext/e/pg_bigm) [`pgpcre`](/ext/e/pgpcre) [`re2`](/ext/e/re2) [`pgroonga`](/ext/e/pgroonga) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> REINDEX 2.x and crash-recovered unlogged indexes; 3.0 format unchanged.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.1.1` | {{< pgvers "19,18,17,16" >}} | `pg_biscuit` | `plpgsql` |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.1.1` | {{< pgvers "19,18,17,16" >}} | `biscuit_$v` | - |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.1.1` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-biscuit` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.1.1 5 | AVAIL PIGSTY 3.1.1 5 | AVAIL PIGSTY 3.1.1 5 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.1.1 5 | AVAIL PIGSTY 3.1.1 5 | AVAIL PIGSTY 3.1.1 5 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 3.1.1 7 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 3.1.1 7 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 3.1.1 7 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 3.1.1 7 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | AVAIL PIGSTY 3.1.1 11 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | AVAIL PIGSTY 3.1.1 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGSTY.el9.x86_64.rpm pigsty 3.1.1 266.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/biscuit_19-3.1.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel9.9.x86_64.rpm pgdg 3.1.1 102.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/biscuit_19-3.1.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel9.8.x86_64.rpm pgdg 3.1.1 102.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/biscuit_19-3.1.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel9.7.x86_64.rpm pgdg 3.1.1 102.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/biscuit_19-3.1.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 97.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/biscuit_19-3.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 97.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/biscuit_19-3.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 97.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/biscuit_19-3.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGSTY.el9.aarch64.rpm pigsty 3.1.1 260.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/biscuit_19-3.1.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel9.9.aarch64.rpm pgdg 3.1.1 99.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/biscuit_19-3.1.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel9.8.aarch64.rpm pgdg 3.1.1 99.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/biscuit_19-3.1.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel9.7.aarch64.rpm pgdg 3.1.1 99.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/biscuit_19-3.1.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 94.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/biscuit_19-3.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 94.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/biscuit_19-3.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 94.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/biscuit_19-3.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGSTY.el10.x86_64.rpm pigsty 3.1.1 269.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/biscuit_19-3.1.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel10.3.x86_64.rpm pgdg 3.1.1 105.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/biscuit_19-3.1.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel10.2.x86_64.rpm pgdg 3.1.1 105.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/biscuit_19-3.1.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel10.1.x86_64.rpm pgdg 3.1.1 105.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/biscuit_19-3.1.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 100.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/biscuit_19-3.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 100.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/biscuit_19-3.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 100.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/biscuit_19-3.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGSTY.el10.aarch64.rpm pigsty 3.1.1 263.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/biscuit_19-3.1.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel10.3.aarch64.rpm pgdg 3.1.1 101.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/biscuit_19-3.1.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel10.2.aarch64.rpm pgdg 3.1.1 101.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/biscuit_19-3.1.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 biscuit_19 biscuit_19-3.1.1-1PGDG.rhel10.1.aarch64.rpm pgdg 3.1.1 101.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/biscuit_19-3.1.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 96.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/biscuit_19-3.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 96.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/biscuit_19-3.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 biscuit_19 biscuit_19-3.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 96.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/biscuit_19-3.0.0-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb pigsty 3.1.1 269.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb pigsty 3.1.1 261.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~trixie_amd64.deb pigsty 3.1.1 270.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~trixie_arm64.deb pigsty 3.1.1 262.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~jammy_amd64.deb pigsty 3.1.1 270.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~jammy_arm64.deb pigsty 3.1.1 264.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~noble_amd64.deb pigsty 3.1.1 262.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~noble_arm64.deb pigsty 3.1.1 257.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~resolute_amd64.deb pigsty 3.1.1 260.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-biscuit postgresql-19-biscuit_3.1.1-1PGSTY~resolute_arm64.deb pigsty 3.1.1 254.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-19-biscuit_3.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 biscuit_18 biscuit_18-3.1.1-1PGSTY.el8.x86_64.rpm pigsty 3.1.1 265.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/biscuit_18-3.1.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel8.10.x86_64.rpm pgdg 3.0.0 99.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/biscuit_18-3.0.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 3.0.0 99.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/biscuit_18-3.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 62.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/biscuit_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel8.10.x86_64.rpm pgdg 2.2.2 63.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/biscuit_18-2.2.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 biscuit_18 biscuit_18-3.1.1-1PGSTY.el8.aarch64.rpm pigsty 3.1.1 256.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/biscuit_18-3.1.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel8.10.aarch64.rpm pgdg 3.0.0 92.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/biscuit_18-3.0.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 3.0.0 92.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/biscuit_18-3.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 59.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/biscuit_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel8.10.aarch64.rpm pgdg 2.2.2 59.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/biscuit_18-2.2.2-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-3.1.1-1PGSTY.el9.x86_64.rpm pigsty 3.1.1 265.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/biscuit_18-3.1.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-3.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-3.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-3.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 97.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-3.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 97.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-3.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 62.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 62.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2.2 65.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-2.2.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2.2 65.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-2.2.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel9.6.x86_64.rpm pgdg 2.2.2 65.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/biscuit_18-2.2.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-3.1.1-1PGSTY.el9.aarch64.rpm pigsty 3.1.1 260.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/biscuit_18-3.1.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 94.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-3.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 95.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-3.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 95.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-3.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 94.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-3.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 94.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-3.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 61.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 61.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2.2 62.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-2.2.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2.2 62.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-2.2.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel9.6.aarch64.rpm pgdg 2.2.2 62.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/biscuit_18-2.2.2-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-3.1.1-1PGSTY.el10.x86_64.rpm pigsty 3.1.1 269.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/biscuit_18-3.1.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-3.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-3.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-3.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 100.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-3.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 100.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-3.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 64.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 64.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2.2 67.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-2.2.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2.2 67.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-2.2.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel10.0.x86_64.rpm pgdg 2.2.2 68.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/biscuit_18-2.2.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-3.1.1-1PGSTY.el10.aarch64.rpm pigsty 3.1.1 263.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/biscuit_18-3.1.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 96.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-3.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-3.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-3.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-3.0.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 96.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-3.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-3.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 96.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-3.0.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 63.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 63.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2.2 64.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-2.2.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2.2 64.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-2.2.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 biscuit_18 biscuit_18-2.2.2-1PGDG.rhel10.0.aarch64.rpm pgdg 2.2.2 64.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/biscuit_18-2.2.2-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb pigsty 3.1.1 269.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb pigsty 3.1.1 260.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~trixie_amd64.deb pigsty 3.1.1 269.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~trixie_arm64.deb pigsty 3.1.1 262.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~jammy_amd64.deb pigsty 3.1.1 269.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~jammy_arm64.deb pigsty 3.1.1 263.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~noble_amd64.deb pigsty 3.1.1 261.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~noble_arm64.deb pigsty 3.1.1 257.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~resolute_amd64.deb pigsty 3.1.1 260.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-biscuit postgresql-18-biscuit_3.1.1-1PGSTY~resolute_arm64.deb pigsty 3.1.1 254.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-18-biscuit_3.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 biscuit_17 biscuit_17-3.1.1-1PGSTY.el8.x86_64.rpm pigsty 3.1.1 265.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/biscuit_17-3.1.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel8.10.x86_64.rpm pgdg 3.0.0 99.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/biscuit_17-3.0.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 3.0.0 99.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/biscuit_17-3.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 62.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/biscuit_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel8.10.x86_64.rpm pgdg 2.2.2 63.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/biscuit_17-2.2.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 biscuit_17 biscuit_17-3.1.1-1PGSTY.el8.aarch64.rpm pigsty 3.1.1 256.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/biscuit_17-3.1.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel8.10.aarch64.rpm pgdg 3.0.0 92.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/biscuit_17-3.0.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 3.0.0 92.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/biscuit_17-3.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 59.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/biscuit_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel8.10.aarch64.rpm pgdg 2.2.2 59.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/biscuit_17-2.2.2-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-3.1.1-1PGSTY.el9.x86_64.rpm pigsty 3.1.1 265.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/biscuit_17-3.1.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-3.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-3.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-3.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 97.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-3.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 97.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-3.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 62.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 62.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2.2 65.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-2.2.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2.2 65.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-2.2.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel9.6.x86_64.rpm pgdg 2.2.2 65.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/biscuit_17-2.2.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-3.1.1-1PGSTY.el9.aarch64.rpm pigsty 3.1.1 259.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/biscuit_17-3.1.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 94.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-3.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 94.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-3.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 94.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-3.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 94.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-3.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 94.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-3.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 61.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 61.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2.2 62.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-2.2.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2.2 62.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-2.2.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel9.6.aarch64.rpm pgdg 2.2.2 62.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/biscuit_17-2.2.2-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-3.1.1-1PGSTY.el10.x86_64.rpm pigsty 3.1.1 269.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/biscuit_17-3.1.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-3.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-3.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-3.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 100.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-3.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 100.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-3.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 64.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 64.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2.2 68.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-2.2.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2.2 68.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-2.2.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel10.0.x86_64.rpm pgdg 2.2.2 68.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/biscuit_17-2.2.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-3.1.1-1PGSTY.el10.aarch64.rpm pigsty 3.1.1 262.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/biscuit_17-3.1.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-3.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-3.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-3.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-3.0.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 96.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-3.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-3.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 96.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-3.0.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 63.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 63.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2.2 64.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-2.2.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2.2 64.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-2.2.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 biscuit_17 biscuit_17-2.2.2-1PGDG.rhel10.0.aarch64.rpm pgdg 2.2.2 64.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/biscuit_17-2.2.2-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb pigsty 3.1.1 268.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb pigsty 3.1.1 260.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~trixie_amd64.deb pigsty 3.1.1 269.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~trixie_arm64.deb pigsty 3.1.1 261.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~jammy_amd64.deb pigsty 3.1.1 313.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~jammy_arm64.deb pigsty 3.1.1 308.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~noble_amd64.deb pigsty 3.1.1 260.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~noble_arm64.deb pigsty 3.1.1 256.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~resolute_amd64.deb pigsty 3.1.1 259.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-biscuit postgresql-17-biscuit_3.1.1-1PGSTY~resolute_arm64.deb pigsty 3.1.1 253.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-17-biscuit_3.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 biscuit_16 biscuit_16-3.1.1-1PGSTY.el8.x86_64.rpm pigsty 3.1.1 265.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/biscuit_16-3.1.1-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel8.10.x86_64.rpm pgdg 3.0.0 99.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/biscuit_16-3.0.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 3.0.0 99.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/biscuit_16-3.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 62.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/biscuit_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel8.10.x86_64.rpm pgdg 2.2.2 63.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/biscuit_16-2.2.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 biscuit_16 biscuit_16-3.1.1-1PGSTY.el8.aarch64.rpm pigsty 3.1.1 256.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/biscuit_16-3.1.1-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel8.10.aarch64.rpm pgdg 3.0.0 92.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/biscuit_16-3.0.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 3.0.0 92.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/biscuit_16-3.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 59.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/biscuit_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel8.10.aarch64.rpm pgdg 2.2.2 59.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/biscuit_16-2.2.2-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-3.1.1-1PGSTY.el9.x86_64.rpm pigsty 3.1.1 265.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/biscuit_16-3.1.1-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-3.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-3.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 97.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-3.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 3.0.0 97.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-3.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 3.0.0 97.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-3.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 62.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 62.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2.2 65.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-2.2.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2.2 65.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-2.2.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel9.6.x86_64.rpm pgdg 2.2.2 65.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/biscuit_16-2.2.2-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-3.1.1-1PGSTY.el9.aarch64.rpm pigsty 3.1.1 259.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/biscuit_16-3.1.1-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 3.0.0 94.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-3.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 94.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-3.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 94.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-3.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 3.0.0 94.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-3.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 3.0.0 94.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-3.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 61.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 61.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2.2 62.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-2.2.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2.2 62.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-2.2.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel9.6.aarch64.rpm pgdg 2.2.2 62.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/biscuit_16-2.2.2-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-3.1.1-1PGSTY.el10.x86_64.rpm pigsty 3.1.1 269.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/biscuit_16-3.1.1-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-3.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-3.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 100.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-3.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 3.0.0 100.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-3.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 3.0.0 100.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-3.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 64.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 64.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2.2 68.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-2.2.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2.2 68.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-2.2.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel10.0.x86_64.rpm pgdg 2.2.2 68.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/biscuit_16-2.2.2-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-3.1.1-1PGSTY.el10.aarch64.rpm pigsty 3.1.1 262.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/biscuit_16-3.1.1-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-3.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-3.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-3.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 96.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-3.0.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 3.0.0 96.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-3.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-3.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 3.0.0 96.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-3.0.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 63.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 63.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2.2 64.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-2.2.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2.2 64.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-2.2.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 biscuit_16 biscuit_16-2.2.2-1PGDG.rhel10.0.aarch64.rpm pgdg 2.2.2 64.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/biscuit_16-2.2.2-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb pigsty 3.1.1 268.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb pigsty 3.1.1 260.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~trixie_amd64.deb pigsty 3.1.1 269.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~trixie_arm64.deb pigsty 3.1.1 261.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~jammy_amd64.deb pigsty 3.1.1 312.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~jammy_arm64.deb pigsty 3.1.1 307.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~noble_amd64.deb pigsty 3.1.1 261.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~noble_arm64.deb pigsty 3.1.1 256.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~resolute_amd64.deb pigsty 3.1.1 259.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-biscuit postgresql-16-biscuit_3.1.1-1PGSTY~resolute_arm64.deb pigsty 3.1.1 253.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-biscuit/postgresql-16-biscuit_3.1.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_biscuit` using `pig build`:

```bash
pig build pkg pg_biscuit         # build RPM / DEB packages
```


## Install

You can install `pg_biscuit` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_biscuit
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_biscuit -v 19  # PG 19
pig ext install -y pg_biscuit -v 18  # PG 18
pig ext install -y pg_biscuit -v 17  # PG 17
pig ext install -y pg_biscuit -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y biscuit_19       # PG 19
dnf install -y biscuit_18       # PG 18
dnf install -y biscuit_17       # PG 17
dnf install -y biscuit_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-biscuit   # PG 19
apt install -y postgresql-18-biscuit   # PG 18
apt install -y postgresql-17-biscuit   # PG 17
apt install -y postgresql-16-biscuit   # PG 16
```


**Create Extension**:

```sql
CREATE EXTENSION "biscuit" CASCADE;  -- requires: plpgsql
```

## Usage

Sources:

- [Biscuit 3.1.0 README](https://api.pgxn.org/src/biscuit/biscuit-3.1.1/README.md)
- [Biscuit 3.1.0 CHANGELOG](https://api.pgxn.org/src/biscuit/biscuit-3.1.1/CHANGELOG.md)
- [Biscuit 3.1.0 SQL](https://api.pgxn.org/src/biscuit/biscuit-3.1.1/sql/biscuit--3.1.0.sql)
- [Biscuit 3.0.0 to 3.1.0 SQL](https://api.pgxn.org/src/biscuit/biscuit-3.1.1/sql/biscuit--3.0.0--3.1.0.sql)
- [Biscuit 3.0.0 on PGXN](https://pgxn.org/dist/biscuit/3.0.0/)
- [Biscuit 3.0.0 release](https://github.com/CrystallineCore/Biscuit/releases/tag/v3.0.0)
- [Biscuit 3.0.0 README](https://github.com/CrystallineCore/Biscuit/blob/v3.0.0/README.md)
- [Biscuit 3.0.0 changelog](https://github.com/CrystallineCore/Biscuit/blob/v3.0.0/CHANGELOG.md)
- [Biscuit 3.0.0 metadata](https://api.pgxn.org/dist/biscuit/3.0.0/META.json)
- [Biscuit 3.0.0 control file](https://github.com/CrystallineCore/Biscuit/blob/v3.0.0/biscuit.control)
- [Biscuit 3.0.0 Makefile](https://github.com/CrystallineCore/Biscuit/blob/v3.0.0/Makefile)
- [Biscuit 3.0.0 installation SQL](https://github.com/CrystallineCore/Biscuit/blob/v3.0.0/sql/biscuit.sql)
- [Biscuit 2.5.0 to 3.0.0 upgrade SQL](https://github.com/CrystallineCore/Biscuit/blob/v3.0.0/sql/biscuit--2.5.0--3.0.0.sql)

`biscuit` 3.1.0 is a PostgreSQL 16+ positional-bitmap index access method for exact `LIKE` and `ILIKE` filtering. It is strongest for anchored patterns, `_` wildcards, length predicates, and multi-column conjunctions. Version 3.0.0 stores index state in WAL-logged relation pages, so crash recovery, point-in-time recovery, physical replication, and hot-standby reads use PostgreSQL's ordinary recovery path. It does not require `shared_preload_libraries` or a restart.

The project remains under active development and recommends representative staging tests. Its per-connection memory, write amplification, and cache-reload behavior make it best suited to read-mostly analytical workloads rather than continuously updated OLTP tables or very large connection pools.

### Build and Query an Index

Load the data first, then create the index. The default `biscuit_ops` supports both case-sensitive and case-insensitive predicates. Use `biscuit_like_ops` or `biscuit_ilike_ops` when only one mode is required, avoiding the unused structure set.

```sql
CREATE EXTENSION biscuit;

CREATE INDEX message_body_biscuit_idx
ON message USING biscuit (body biscuit_like_ops);

ANALYZE message;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, body
FROM message
WHERE body LIKE 'timeout%';
```

Expression and multi-column indexes are supported. The query must use expressions and operators compatible with the chosen operator class. Check representative plans after loading statistics, especially for unanchored patterns.

### Operator Classes and Query Boundaries

- `biscuit_ops` is the default text operator class and indexes `LIKE`, `NOT LIKE`, `ILIKE`, and `NOT ILIKE`.
- `biscuit_like_ops` indexes only `LIKE` and `NOT LIKE`.
- `biscuit_ilike_ops` indexes only `ILIKE` and `NOT ILIKE`.

Biscuit is a filtering index: it does not provide ordered, backward, index-only, or unique scans, cannot back `CLUSTER`, and does not support similarity search, fuzzy search, or general locale-aware collation. A B-tree with `text_pattern_ops` is usually a better fit for selective prefix lookups, while `pg_trgm` is designed for unanchored substring, regular-expression, and similarity searches.

### Diagnostics and Configuration

Important inspection objects include `biscuit_indexes`, `biscuit_status`, `biscuit_index_stats(oid)`, `biscuit_index_memory_size()`, `biscuit_pending_list_stats(oid)`, and `biscuit_pending_list_usage`. The memory function reports the current backend's session-local copy. `total_pending_bytes` is refreshed during `VACUUM`, so pending-list figures can lag live writes by up to one vacuum cycle.

- `biscuit.delta_compaction_slots` defaults to 20000 and controls how many pending rows are tolerated before compaction. It is a privileged setting because raising it can increase reload work for other sessions.
- `biscuit.diag_scan_trace` defaults to off and emits verbose per-scan candidate accounting. Enable it only for a focused reproducer.

Every backend lazily loads its own copy of an index and keeps it for the connection lifetime. A committed write invalidates other cached copies; their next access reloads the index rather than refreshing it incrementally. Size pools for this memory behavior and avoid interleaving frequent writes with latency-sensitive reads.

Live-index `INSERT` and `UPDATE` generate substantial WAL; monitor `pg_wal`, replication lag, and replication-slot retention, and consider a bounded `max_slot_wal_keep_size`. Bulk loading before index creation is substantially cheaper. `VACUUM` drains pending work but does not shrink the index; use `REINDEX` to reclaim index space.

### Upgrade to 3.0.0

Version 3.0.0 is an incompatible on-disk format change. Updating the extension catalog does not convert existing index pages: every Biscuit index created under 2.x must be rebuilt. Plan enough maintenance time and WAL capacity for the rebuild.

```sql
ALTER EXTENSION biscuit UPDATE TO '3.0.0';

SELECT schema_name, index_name
FROM biscuit_indexes;

REINDEX INDEX CONCURRENTLY public.message_body_biscuit_idx;
```

The unpatched upstream 3.0.0 archive ships and installs only the `2.5.0--3.0.0` step, while earlier stable packages exposed catalog versions `2.4.0` or `2.4.1`. Pigsty's 3.0.0 RPM and DEB packages restore that missing catalog path before applying the upstream step. For another source build or package, inspect `pg_extension_update_paths('biscuit')` before `ALTER EXTENSION`; regardless of the available SQL path, the mandatory `REINDEX` or `REINDEX CONCURRENTLY` remains a separate manual operation.

### Version 3.1.0

Version 3.1.0 adds `~`, `!~`, `~*`, and `!~*` operator-class entries, but only regexes exactly reducible to a `LIKE` glob are candidates for acceleration. Anchors, literals, dots, and selected repetition forms are supported; alternation, bracket classes, groups, and backreferences are not. Unsupported expressions retain PostgreSQL semantics and normally use a sequential scan. Case-sensitive `~` and `!~` can be exact. `~*` is limited to pure-ASCII patterns under a suitable collation and needs an executor recheck; `!~*` is not accelerated. Narrow operator classes retain their case-sensitivity boundary.

```sql
ALTER EXTENSION biscuit UPDATE TO '3.1.0';
SELECT id, body FROM message WHERE body ~ '^timeout.*$';
```

The update from 3.0.0 adds SQL operator-family entries without changing the index format, so it does not require a format rebuild. The earlier 2.x-to-3.0.0 rebuild requirement above still applies. This release fixes HOT-chain and partial-index build correctness, anchored-match recovery, and pending-list memory safety. Unlogged Biscuit indexes still require `REINDEX` after crash recovery.

### Version 3.1.1

Version 3.1.1 adds PostgreSQL 19 support while retaining PostgreSQL 16–18. From 3.1.0, deploy the new shared library; this patch needs neither ALTER EXTENSION nor REINDEX because it changes neither SQL objects nor the disk format. Recycle sessions that already loaded the older library, or restart through the normal maintenance procedure. `SELECT biscuit_version();` reports the loaded library version. This does not remove the older 2.x migration or crash-recovery requirements above.
