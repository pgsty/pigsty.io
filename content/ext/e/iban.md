---
title: "iban"
linkTitle: "iban"
description: "International Bank Account Number type with format and checksum validation"
weight: 3685
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/yorickdewid/PostgreSQL-IBAN">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">yorickdewid/PostgreSQL-IBAN</div>
    <div class="ext-card__desc">https://github.com/yorickdewid/PostgreSQL-IBAN</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/iban-1.2.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">iban-1.2.0.tar.gz</div>
    <div class="ext-card__desc">iban-1.2.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`iban`**](/ext/e/iban) | `1.2.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license gpl30orlater" href="/ext/license#gpl30orlater">GPL-3.0-or-later</a> | <a class="ext-badge ext-badge--lang cpp" href="/ext/language#cpp">C++</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3685  | [**`iban`**](/ext/e/iban) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`currency`](/ext/e/currency) [`pg_money`](/ext/e/pg_money) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL version 1.2.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "18,17,16,15" >}} | `iban` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "18,17,16,15" >}} | `iban_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-iban` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el9.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el9.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el10.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| el10.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d12.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d12.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d13.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| d13.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u22.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u22.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u24.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u24.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u26.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
| u26.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 | AVAIL PIGSTY 1.2.0 1 |
@ el8.x86_64 18 iban_18 iban_18-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/iban_18-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 iban_18 iban_18-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/iban_18-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 iban_18 iban_18-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 202.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/iban_18-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 iban_18 iban_18-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/iban_18-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 iban_18 iban_18-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 206.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/iban_18-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 iban_18 iban_18-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 203.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/iban_18-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 167.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 163.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 169.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 166.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 186.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 182.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 176.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 176.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-iban postgresql-18-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 174.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-18-iban_1.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 iban_17 iban_17-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/iban_17-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 iban_17 iban_17-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/iban_17-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 iban_17 iban_17-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 202.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/iban_17-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 iban_17 iban_17-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/iban_17-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 iban_17 iban_17-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 206.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/iban_17-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 iban_17 iban_17-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 203.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/iban_17-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 167.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 163.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 169.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 166.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 205.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 201.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 176.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 176.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-iban postgresql-17-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 174.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-17-iban_1.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 iban_16 iban_16-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/iban_16-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 iban_16 iban_16-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/iban_16-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 iban_16 iban_16-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 202.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/iban_16-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 iban_16 iban_16-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/iban_16-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 iban_16 iban_16-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 206.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/iban_16-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 iban_16 iban_16-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 203.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/iban_16-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 167.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 163.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 169.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 166.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 205.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 201.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 176.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 176.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-iban postgresql-16-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 174.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-16-iban_1.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 iban_15 iban_15-1.2.0-1PGSTY.el8.x86_64.rpm pigsty 1.2.0 199.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/iban_15-1.2.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 iban_15 iban_15-1.2.0-1PGSTY.el8.aarch64.rpm pigsty 1.2.0 194.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/iban_15-1.2.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 iban_15 iban_15-1.2.0-1PGSTY.el9.x86_64.rpm pigsty 1.2.0 203.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/iban_15-1.2.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 iban_15 iban_15-1.2.0-1PGSTY.el9.aarch64.rpm pigsty 1.2.0 198.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/iban_15-1.2.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 iban_15 iban_15-1.2.0-1PGSTY.el10.x86_64.rpm pigsty 1.2.0 207.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/iban_15-1.2.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 iban_15 iban_15-1.2.0-1PGSTY.el10.aarch64.rpm pigsty 1.2.0 204.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/iban_15-1.2.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~bookworm_amd64.deb pigsty 1.2.0 169.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~bookworm_arm64.deb pigsty 1.2.0 165.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~trixie_amd64.deb pigsty 1.2.0 171.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~trixie_arm64.deb pigsty 1.2.0 168.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~jammy_amd64.deb pigsty 1.2.0 205.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~jammy_arm64.deb pigsty 1.2.0 202.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~noble_amd64.deb pigsty 1.2.0 180.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~noble_arm64.deb pigsty 1.2.0 177.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~resolute_amd64.deb pigsty 1.2.0 177.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-iban postgresql-15-iban_1.2.0-1PGSTY~resolute_arm64.deb pigsty 1.2.0 175.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/iban/postgresql-15-iban_1.2.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `iban` using `pig build`:

```bash
pig build pkg iban         # build RPM / DEB packages
```


## Install

You can install `iban` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install iban
```

```bash {tab="pig" value="pig"}
pig ext install -y iban -v 18  # PG 18
pig ext install -y iban -v 17  # PG 17
pig ext install -y iban -v 16  # PG 16
pig ext install -y iban -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y iban_18       # PG 18
dnf install -y iban_17       # PG 17
dnf install -y iban_16       # PG 16
dnf install -y iban_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-iban   # PG 18
apt install -y postgresql-17-iban   # PG 17
apt install -y postgresql-16-iban   # PG 16
apt install -y postgresql-15-iban   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "iban";
```

## Usage

Sources:

- [Official README](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/README.md)
- [SQL 1.2](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/iban--1.2.sql)
- [Upgrade from 1.1](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/iban--1.1--1.2.sql)
- [Type and validator implementation](https://github.com/yorickdewid/PostgreSQL-IBAN/blob/6fa399864a71eb681ee2814e86686100ecfe095f/iban.cpp)

`iban` SQL 1.2, distributed as upstream 1.2.0, adds a validated International Bank Account Number type and `iban_validate(text)`. Country-specific BBAN structure and a mod-97 checksum reject malformed values; successful validation does not prove account existence, ownership or payment-network reachability. Upstream supports PostgreSQL 14–18.

### Store and Compare Values

```sql
CREATE EXTENSION iban;
CREATE TABLE beneficiaries (
    beneficiary_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_iban iban NOT NULL
);
INSERT INTO beneficiaries (account_iban)
VALUES ('gb82 west 1234 5698 7654 32');
SELECT account_iban, iban_validate(account_iban::text)
FROM beneficiaries ORDER BY account_iban;
CREATE INDEX beneficiaries_iban_idx ON beneficiaries (account_iban);
```

Text input is uppercased and plain spaces are removed, so the stored value in this example is GB82WEST12345698765432. Tabs, newlines and other whitespace are not removed. Input longer than 64 bytes is rejected; error output repeats at most 40 input bytes. Binary input is now validated and normalized by the same rules.

### Objects

- `iban_validate(text)` returns a validation result without storing a value.
- `iban` supports casts to text types and comparison operators. `iban_cmp(iban, iban)` provides byte-order comparison.
- Default btree and hash operator classes support ordering, equality, joins, grouping and keys; `iban_hash(iban)` and `iban_hash_extended(iban, bigint)` support hash operations.

### Upgrade and Validation Boundaries

Install matching files, ensure old-library sessions are replaced, then upgrade SQL and normalize rows stored by older versions:

```sql
ALTER EXTENSION iban UPDATE TO '1.2';
UPDATE beneficiaries SET account_iban = account_iban::text::iban;
```

Review existing values and uniqueness collisions before rewriting production data or creating unique indexes: older rows may retain lowercase or noncanonical representations. Country rules are compiled into the extension and may lag registry changes; verify the countries required by the application against this exact release.
