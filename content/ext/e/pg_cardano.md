---
title: "pg_cardano"
linkTitle: "pg_cardano"
description: "A suite of Cardano-related tools"
weight: 2920
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/cardano-community/pg_cardano">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">cardano-community/pg_cardano</div>
    <div class="ext-card__desc">https://github.com/cardano-community/pg_cardano</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_cardano-1.3.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_cardano-1.3.0.tar.gz</div>
    <div class="ext-card__desc">pg_cardano-1.3.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_cardano`**](/ext/e/pg_cardano) | `1.3.0` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2920  | [**`pg_cardano`**](/ext/e/pg_cardano) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pgsodium`](/ext/e/pgsodium) [`pgcrypto`](/ext/e/pgcrypto) [`shacrypt`](/ext/e/shacrypt) [`cryptint`](/ext/e/cryptint) [`pguecc`](/ext/e/pguecc) [`pgcryptokey`](/ext/e/pgcryptokey) [`hashlib`](/ext/e/hashlib) [`md5hash`](/ext/e/md5hash) [`hashtypes`](/ext/e/hashtypes) [`xxhash`](/ext/e/xxhash) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_cardano` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_cardano_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-cardano` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| el9.x86_64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| el9.aarch64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| el10.x86_64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| el10.aarch64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| d12.x86_64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| d12.aarch64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| d13.x86_64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| d13.aarch64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| u22.x86_64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| u22.aarch64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| u24.x86_64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| u24.aarch64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| u26.x86_64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
| u26.aarch64 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 | AVAIL PIGSTY 1.3.0 1 |
@ el9.x86_64 19 pg_cardano_19 pg_cardano_19-1.3.0-1PGSTY.el9.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_cardano_19-1.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_cardano_19 pg_cardano_19-1.3.0-1PGSTY.el9.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_cardano_19-1.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_cardano_19 pg_cardano_19-1.3.0-1PGSTY.el10.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_cardano_19-1.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_cardano_19 pg_cardano_19-1.3.0-1PGSTY.el10.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_cardano_19-1.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb pigsty 1.3.0 1021.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb pigsty 1.3.0 866.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb pigsty 1.3.0 1022.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb pigsty 1.3.0 867.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb pigsty 1.3.0 1022.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb pigsty 1.3.0 1011.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-cardano postgresql-19-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb pigsty 1.3.0 1008.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-19-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_cardano_18 pg_cardano_18-1.3.0-1PGSTY.el8.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_cardano_18-1.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_cardano_18 pg_cardano_18-1.3.0-1PGSTY.el8.aarch64.rpm pigsty 1.3.0 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_cardano_18-1.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_cardano_18 pg_cardano_18-1.3.0-1PGSTY.el9.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_cardano_18-1.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_cardano_18 pg_cardano_18-1.3.0-1PGSTY.el9.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_cardano_18-1.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_cardano_18 pg_cardano_18-1.3.0-1PGSTY.el10.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_cardano_18-1.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_cardano_18 pg_cardano_18-1.3.0-1PGSTY.el10.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_cardano_18-1.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb pigsty 1.3.0 1019.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb pigsty 1.3.0 864.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb pigsty 1.3.0 1021.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb pigsty 1.3.0 865.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb pigsty 1.3.0 1020.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb pigsty 1.3.0 1009.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-cardano postgresql-18-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb pigsty 1.3.0 1006.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-18-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_cardano_17 pg_cardano_17-1.3.0-1PGSTY.el8.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_cardano_17-1.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_cardano_17 pg_cardano_17-1.3.0-1PGSTY.el8.aarch64.rpm pigsty 1.3.0 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_cardano_17-1.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_cardano_17 pg_cardano_17-1.3.0-1PGSTY.el9.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_cardano_17-1.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_cardano_17 pg_cardano_17-1.3.0-1PGSTY.el9.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_cardano_17-1.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_cardano_17 pg_cardano_17-1.3.0-1PGSTY.el10.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_cardano_17-1.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_cardano_17 pg_cardano_17-1.3.0-1PGSTY.el10.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_cardano_17-1.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb pigsty 1.3.0 1017.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb pigsty 1.3.0 862.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb pigsty 1.3.0 1017.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb pigsty 1.3.0 863.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb pigsty 1.3.0 1019.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb pigsty 1.3.0 1006.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-cardano postgresql-17-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb pigsty 1.3.0 1005.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-17-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_cardano_16 pg_cardano_16-1.3.0-1PGSTY.el8.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_cardano_16-1.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_cardano_16 pg_cardano_16-1.3.0-1PGSTY.el8.aarch64.rpm pigsty 1.3.0 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_cardano_16-1.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_cardano_16 pg_cardano_16-1.3.0-1PGSTY.el9.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_cardano_16-1.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_cardano_16 pg_cardano_16-1.3.0-1PGSTY.el9.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_cardano_16-1.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_cardano_16 pg_cardano_16-1.3.0-1PGSTY.el10.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_cardano_16-1.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_cardano_16 pg_cardano_16-1.3.0-1PGSTY.el10.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_cardano_16-1.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb pigsty 1.3.0 1016.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb pigsty 1.3.0 861.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb pigsty 1.3.0 1016.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb pigsty 1.3.0 862.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb pigsty 1.3.0 1017.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb pigsty 1.3.0 1006.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-cardano postgresql-16-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb pigsty 1.3.0 1002.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-16-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_cardano_15 pg_cardano_15-1.3.0-1PGSTY.el8.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_cardano_15-1.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_cardano_15 pg_cardano_15-1.3.0-1PGSTY.el8.aarch64.rpm pigsty 1.3.0 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_cardano_15-1.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_cardano_15 pg_cardano_15-1.3.0-1PGSTY.el9.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_cardano_15-1.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_cardano_15 pg_cardano_15-1.3.0-1PGSTY.el9.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_cardano_15-1.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_cardano_15 pg_cardano_15-1.3.0-1PGSTY.el10.x86_64.rpm pigsty 1.3.0 1.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_cardano_15-1.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_cardano_15 pg_cardano_15-1.3.0-1PGSTY.el10.aarch64.rpm pigsty 1.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_cardano_15-1.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb pigsty 1.3.0 1013.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb pigsty 1.3.0 859.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb pigsty 1.3.0 1013.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb pigsty 1.3.0 860.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb pigsty 1.3.0 1014.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb pigsty 1.3.0 1002.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb pigsty 1.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-cardano postgresql-15-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb pigsty 1.3.0 999.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-cardano/postgresql-15-pg-cardano_1.3.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_cardano` using `pig build`:

```bash
pig build pkg pg_cardano         # build RPM / DEB packages
```


## Install

You can install `pg_cardano` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_cardano
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_cardano -v 19  # PG 19
pig ext install -y pg_cardano -v 18  # PG 18
pig ext install -y pg_cardano -v 17  # PG 17
pig ext install -y pg_cardano -v 16  # PG 16
pig ext install -y pg_cardano -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_cardano_19       # PG 19
dnf install -y pg_cardano_18       # PG 18
dnf install -y pg_cardano_17       # PG 17
dnf install -y pg_cardano_16       # PG 16
dnf install -y pg_cardano_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-cardano   # PG 19
apt install -y postgresql-18-pg-cardano   # PG 18
apt install -y postgresql-17-pg-cardano   # PG 17
apt install -y postgresql-16-pg-cardano   # PG 16
apt install -y postgresql-15-pg-cardano   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_cardano";
```

## Usage

Sources:

- [1.3.0 release](https://github.com/cardano-community/pg_cardano/releases/tag/v1.3.0)
- [1.3.0 decoder reference](https://github.com/cardano-community/pg_cardano/blob/v1.3.0/README.md)
- [1.3.0 control](https://github.com/cardano-community/pg_cardano/blob/v1.3.0/pg_cardano.control)
- [1.2.3 to 1.3.0 upgrade SQL](https://github.com/cardano-community/pg_cardano/blob/v1.3.0/sql/pg_cardano--1.2.3--1.3.0.sql)
- [1.2.3 release](https://github.com/cardano-community/pg_cardano/releases/tag/v1.2.3)
- [1.2.2 release](https://github.com/cardano-community/pg_cardano/releases/tag/V1.2.2)

`pg_cardano` 1.3.0 provides Cardano-oriented binary and cryptographic functions from the cardano-community repository. This release documents PostgreSQL 15–19 and pgrx 0.20.1.

### Core Workflow

Installation requires a superuser; the extension is non-relocatable and does not need preload. Its functions are exposed in the `cardano` schema.

```sql
CREATE EXTENSION pg_cardano;
SELECT cardano.base58_encode('Cardano'::bytea);
SELECT cardano.base58_decode('3Z6ioYHE3x');
SELECT cardano.bech32_encode('ada', 'is amazing'::bytea);
SELECT cardano.blake2b_hash('Cardano is amazing!'::bytea, 32);
SELECT cardano.cbor_decode_jsonb('\xa1616101'::bytea);
SELECT cardano.cbor_encode_jsonb('{"a": 1}'::jsonb);
```

### Functions and Boundaries

The API covers Base58 and Bech32 encoding/decoding, CBOR and JSONB conversion, Blake2b hashing, Ed25519 signing/verification, CIP-105/CIP-129 dRep helpers, Shelley address construction/parsing, asset-name conversion and CIP-88 validation.

The simple CBOR conversion is intentionally lossy for some constructs. Use `cardano.cbor_decode_jsonb_ext` and `cardano.cbor_encode_jsonb_ext` with their documented typed JSON representation when structural preservation matters. Cryptographic functions do not provide key storage or access control; restrict sensitive inputs and application privileges separately.

Select binaries matching the PostgreSQL major and CPU architecture. Check the actual installed SQL update paths before updating an existing database; the same source version on two forks is not evidence that their installation files are interchangeable.


### 1.2.2 Verification Fixes

The release tightens CIP-88 pool-key authorization, pool identifiers, nonce validation, COSE witnesses and signed-payload checks, while processing CBOR natively in this path. Recheck application expectations for previously accepted malformed registrations. Install matching binaries; the supplied 1.2.1-to-1.2.2 SQL transition has no object changes.

```sql
ALTER EXTENSION pg_cardano UPDATE TO '1.2.2';
```

### 1.2.3 Registration Validation

CIP-88 pool registration and signed payload maps now require integer keys. Unknown integer keys remain accepted. Install matching files and apply `ALTER EXTENSION pg_cardano UPDATE TO '1.2.3'` from 1.2.2.

### Transaction Decoder in 1.3.0

`cardano.tx_decode(bytea [, boolean])` decodes transaction CBOR from every supported era, from Byron through Dijkstra; `cardano.tx_output(bytea,integer [, boolean])` decodes one output. The `_text` variants return JSON text, `cardano.tx_hash(bytea)` computes its transaction ID, and `cardano.tx_decode_error(bytea)` returns a decoding diagnosis. Inputs match the bytes stored in `tx_cbor.bytes` by cardano-db-sync; no era argument is needed. Existing functions are unchanged.

In an existing 1.2.3 database, install the 1.3.0 files and apply the supplied upgrade SQL to register the decoder functions. An out-of-range output index returns NULL. To check transaction bytes without raising a decoding error, use `cardano.tx_decode_error`, which returns NULL on valid input.

```sql
ALTER EXTENSION pg_cardano UPDATE TO '1.3.0';
```
