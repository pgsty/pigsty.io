---
title: "pg_base58"
linkTitle: "pg_base58"
description: "Base58 Encoder/Decoder Extension for PostgreSQL"
weight: 4830
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Fell-x27/pg_base58">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">Fell-x27/pg_base58</div>
    <div class="ext-card__desc">https://github.com/Fell-x27/pg_base58</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_base58-0.0.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_base58-0.0.1.tar.gz</div>
    <div class="ext-card__desc">pg_base58-0.0.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_base58`**](/ext/e/pg_base58) | `0.0.1` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4830  | [**`pg_base58`**](/ext/e/pg_base58) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`base36`](/ext/e/base36) [`base62`](/ext/e/base62) [`pg_hashids`](/ext/e/pg_hashids) [`url_encode`](/ext/e/url_encode) [`pg_slug_gen`](/ext/e/pg_slug_gen) [`typeid`](/ext/e/typeid) [`pgqr`](/ext/e/pgqr) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_base58` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_base58_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.0.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-base58` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el9.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el10.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| el10.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d12.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 | AVAIL PIGSTY 0.0.1 1 |
@ el9.x86_64 19 pg_base58_19 pg_base58_19-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 886.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_base58_19-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_base58_19 pg_base58_19-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 847.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_base58_19-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_base58_19 pg_base58_19-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 887.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_base58_19-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_base58_19 pg_base58_19-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 850.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_base58_19-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb pigsty 0.0.1 602.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb pigsty 0.0.1 525.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb pigsty 0.0.1 602.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb pigsty 0.0.1 524.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb pigsty 0.0.1 671.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb pigsty 0.0.1 618.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~noble_amd64.deb pigsty 0.0.1 662.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~noble_arm64.deb pigsty 0.0.1 612.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb pigsty 0.0.1 657.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-base58 postgresql-19-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb pigsty 0.0.1 609.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-19-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_base58_18 pg_base58_18-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 850.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_base58_18-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_base58_18 pg_base58_18-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 763.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_base58_18-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_base58_18 pg_base58_18-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 881.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_base58_18-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_base58_18 pg_base58_18-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 841.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_base58_18-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_base58_18 pg_base58_18-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 881.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_base58_18-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_base58_18 pg_base58_18-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 843.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_base58_18-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb pigsty 0.0.1 600.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb pigsty 0.0.1 522.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb pigsty 0.0.1 600.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb pigsty 0.0.1 524.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb pigsty 0.0.1 669.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb pigsty 0.0.1 615.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~noble_amd64.deb pigsty 0.0.1 658.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~noble_arm64.deb pigsty 0.0.1 609.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb pigsty 0.0.1 655.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-base58 postgresql-18-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb pigsty 0.0.1 607.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-18-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_base58_17 pg_base58_17-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 847.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_base58_17-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_base58_17 pg_base58_17-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 760.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_base58_17-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_base58_17 pg_base58_17-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 879.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_base58_17-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_base58_17 pg_base58_17-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 837.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_base58_17-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_base58_17 pg_base58_17-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 877.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_base58_17-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_base58_17 pg_base58_17-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 838.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_base58_17-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb pigsty 0.0.1 597.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb pigsty 0.0.1 521.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb pigsty 0.0.1 597.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb pigsty 0.0.1 520.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb pigsty 0.0.1 664.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb pigsty 0.0.1 612.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~noble_amd64.deb pigsty 0.0.1 657.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~noble_arm64.deb pigsty 0.0.1 607.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb pigsty 0.0.1 653.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-base58 postgresql-17-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb pigsty 0.0.1 604.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-17-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_base58_16 pg_base58_16-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 846.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_base58_16-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_base58_16 pg_base58_16-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 758.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_base58_16-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_base58_16 pg_base58_16-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 874.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_base58_16-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_base58_16 pg_base58_16-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 835.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_base58_16-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_base58_16 pg_base58_16-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 875.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_base58_16-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_base58_16 pg_base58_16-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 836.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_base58_16-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb pigsty 0.0.1 596.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb pigsty 0.0.1 519.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb pigsty 0.0.1 596.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb pigsty 0.0.1 520.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb pigsty 0.0.1 664.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb pigsty 0.0.1 612.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~noble_amd64.deb pigsty 0.0.1 656.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~noble_arm64.deb pigsty 0.0.1 605.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb pigsty 0.0.1 651.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-base58 postgresql-16-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb pigsty 0.0.1 603.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-16-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_base58_15 pg_base58_15-0.0.1-4PIGSTY.el8.x86_64.rpm pigsty 0.0.1 836.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_base58_15-0.0.1-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_base58_15 pg_base58_15-0.0.1-4PIGSTY.el8.aarch64.rpm pigsty 0.0.1 749.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_base58_15-0.0.1-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_base58_15 pg_base58_15-0.0.1-5PGSTY.el9.x86_64.rpm pigsty 0.0.1 869.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_base58_15-0.0.1-5PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_base58_15 pg_base58_15-0.0.1-5PGSTY.el9.aarch64.rpm pigsty 0.0.1 827.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_base58_15-0.0.1-5PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_base58_15 pg_base58_15-0.0.1-5PGSTY.el10.x86_64.rpm pigsty 0.0.1 869.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_base58_15-0.0.1-5PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_base58_15 pg_base58_15-0.0.1-5PGSTY.el10.aarch64.rpm pigsty 0.0.1 828.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_base58_15-0.0.1-5PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb pigsty 0.0.1 593.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb pigsty 0.0.1 516.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb pigsty 0.0.1 594.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb pigsty 0.0.1 517.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb pigsty 0.0.1 660.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb pigsty 0.0.1 609.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~noble_amd64.deb pigsty 0.0.1 651.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~noble_arm64.deb pigsty 0.0.1 602.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb pigsty 0.0.1 648.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-base58 postgresql-15-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb pigsty 0.0.1 600.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-base58/postgresql-15-pg-base58_0.0.1-6PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_base58` using `pig build`:

```bash
pig build pkg pg_base58         # build RPM / DEB packages
```


## Install

You can install `pg_base58` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_base58
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_base58 -v 19  # PG 19
pig ext install -y pg_base58 -v 18  # PG 18
pig ext install -y pg_base58 -v 17  # PG 17
pig ext install -y pg_base58 -v 16  # PG 16
pig ext install -y pg_base58 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_base58_19       # PG 19
dnf install -y pg_base58_18       # PG 18
dnf install -y pg_base58_17       # PG 17
dnf install -y pg_base58_16       # PG 16
dnf install -y pg_base58_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-base58   # PG 19
apt install -y postgresql-18-pg-base58   # PG 18
apt install -y postgresql-17-pg-base58   # PG 17
apt install -y postgresql-16-pg-base58   # PG 16
apt install -y postgresql-15-pg-base58   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_base58";
```




## Usage

> [pg_base58: base58 encoding/decoding for PostgreSQL](https://github.com/Fell-x27/pg_base58)

Provides functions to encode and decode data using Base58 encoding.

```sql
CREATE EXTENSION pg_base58;
```

### Functions

| Function | Description |
|---|---|
| `base58_encode(bytea)` | Encode bytea data to Base58 text |
| `base58_decode(text)` | Decode Base58 text back to bytea |

### Examples

```sql
-- Encode a string to Base58
SELECT base58_encode('hello'::bytea);
-- 'Cn8eVZg'

-- Decode a Base58 string back
SELECT base58_decode('Cn8eVZg');
-- '\x68656c6c6f'  (i.e., 'hello')

-- Round-trip
SELECT convert_from(base58_decode(base58_encode('hello'::bytea)), 'UTF8');
-- 'hello'
```
