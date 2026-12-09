---
title: "postcode"
linkTitle: "postcode"
description: "UK and international postal code types with validation and indexed prefix search"
weight: 3815
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/John-Cameron-Burns/pg-postcode">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">John-Cameron-Burns/pg-postcode</div>
    <div class="ext-card__desc">https://github.com/John-Cameron-Burns/pg-postcode</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/postcode-2.1.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">postcode-2.1.1.tar.gz</div>
    <div class="ext-card__desc">postcode-2.1.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`postcode`**](/ext/e/postcode) | `2.1.1` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license bsd2clause" href="/ext/license#bsd2clause">BSD-2-Clause</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3815  | [**`postcode`**](/ext/e/postcode) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`country`](/ext/e/country) [`address_standardizer`](/ext/e/address_standardizer) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL version 2.1.0.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postcode` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postcode_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-postcode` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el9.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el9.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el10.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| el10.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d12.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d12.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d13.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| d13.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u22.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u22.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u24.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u24.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u26.x86_64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
| u26.aarch64 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 | AVAIL PIGSTY 2.1.1 1 |
@ el9.x86_64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 225.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postcode_19-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 223.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postcode_19-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 227.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postcode_19-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 postcode_19 postcode_19-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 224.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postcode_19-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 216.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 213.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 217.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 215.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 227.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 225.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 221.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 220.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 219.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-postcode postgresql-19-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 218.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-19-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 222.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postcode_18-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 218.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postcode_18-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 224.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postcode_18-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 222.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postcode_18-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 225.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postcode_18-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 postcode_18 postcode_18-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 223.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postcode_18-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 215.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 211.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 216.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 225.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 224.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 219.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 219.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 218.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-postcode postgresql-18-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 217.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-18-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 222.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postcode_17-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 218.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postcode_17-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 224.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postcode_17-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 221.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postcode_17-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 225.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postcode_17-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 postcode_17 postcode_17-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 222.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postcode_17-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 214.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 211.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 215.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 236.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 235.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 219.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 218.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 218.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-postcode postgresql-17-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 216.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-17-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 222.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postcode_16-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 218.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postcode_16-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 224.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postcode_16-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 221.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postcode_16-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 225.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postcode_16-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 postcode_16 postcode_16-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 222.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postcode_16-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 214.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 211.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 215.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 236.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 234.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 219.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 218.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 218.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-postcode postgresql-16-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 216.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-16-postcode_2.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el8.x86_64.rpm pigsty 2.1.1 223.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postcode_15-2.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el8.aarch64.rpm pigsty 2.1.1 219.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postcode_15-2.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el9.x86_64.rpm pigsty 2.1.1 226.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postcode_15-2.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el9.aarch64.rpm pigsty 2.1.1 224.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postcode_15-2.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el10.x86_64.rpm pigsty 2.1.1 227.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postcode_15-2.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 postcode_15 postcode_15-2.1.1-1PGSTY.el10.aarch64.rpm pigsty 2.1.1 225.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postcode_15-2.1.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~bookworm_amd64.deb pigsty 2.1.1 215.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~bookworm_arm64.deb pigsty 2.1.1 212.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~trixie_amd64.deb pigsty 2.1.1 216.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~trixie_arm64.deb pigsty 2.1.1 213.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~jammy_amd64.deb pigsty 2.1.1 238.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~jammy_arm64.deb pigsty 2.1.1 236.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~noble_amd64.deb pigsty 2.1.1 221.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~noble_arm64.deb pigsty 2.1.1 220.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~resolute_amd64.deb pigsty 2.1.1 220.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-postcode postgresql-15-postcode_2.1.1-1PGSTY~resolute_arm64.deb pigsty 2.1.1 219.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postcode/postgresql-15-postcode_2.1.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `postcode` using `pig build`:

```bash
pig build pkg postcode         # build RPM / DEB packages
```


## Install

You can install `postcode` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install postcode
```

```bash {tab="pig" value="pig"}
pig ext install -y postcode -v 19  # PG 19
pig ext install -y postcode -v 18  # PG 18
pig ext install -y postcode -v 17  # PG 17
pig ext install -y postcode -v 16  # PG 16
pig ext install -y postcode -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postcode_19       # PG 19
dnf install -y postcode_18       # PG 18
dnf install -y postcode_17       # PG 17
dnf install -y postcode_16       # PG 16
dnf install -y postcode_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-postcode   # PG 19
apt install -y postgresql-18-postcode   # PG 18
apt install -y postgresql-17-postcode   # PG 17
apt install -y postgresql-16-postcode   # PG 16
apt install -y postgresql-15-postcode   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "postcode";
```

## Usage

Sources:

- [README.md](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/README.md)
- [postcode.control](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/postcode.control)
- [postcode--2.1.0.sql](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/postcode--2.1.0.sql)
- [META.json](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/META.json)
- [.github/workflows/test.yml](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/.github/workflows/test.yml)
- [CHANGELOG.md](https://github.com/John-Cameron-Burns/pg-postcode/blob/9cd4c6bc7fa83ebacfa7f76d864cc0671554ffa6/CHANGELOG.md)

`postcode` is distributed as 2.1.1 with SQL extension version 2.1.0. It is the maintained PGXN continuation of the original patchsoft project. It retains the compact UK `postcode` and delivery-point-suffix `dps` types and adds the 64-bit international `postal_code` type. The country-qualified text form distinguishes otherwise ambiguous national codes.

### Core Workflow

```sql
CREATE EXTENSION postcode;
SELECT 'SW1A 1AA'::postcode;
SELECT 'US-90210-1234'::postal_code, 'CA-K1A 0B1'::postal_code;
CREATE TABLE addresses (code postcode);
INSERT INTO addresses VALUES ('SW1A 1AA'), ('LS2 4AA');
SELECT * FROM addresses
WHERE code >= range_lower('SW1A') AND code < range_upper('SW1A');
```

### Operational Boundaries

`postcode` supports formatting, validation and B-tree indexing. Its `%` prefix filter can use planner support for constant fragments; `range_lower` and `range_upper` express explicit indexed bounds. Earlier 1.3.0 incorrectly registered prefix matching as B-tree equality, and the maintained series fixes that as well as a heap-overflow defect. Replace the library and run `ALTER EXTENSION postcode UPDATE`; merely replacing binaries does not repair SQL operator metadata.

For international values, `postal_code` requires a country code, such as the examples above. `country` extracts it; `postal_prefix`, `lower_bound` and `upper_bound` support prefixes. `is_valid_postal_code` and `to_postal_code` help ingest dirty input, and a country typmod can constrain a column. Format validation is not proof of allocation or address existence.

Upstream CI tests PostgreSQL 14–18. The Pigsty packages also pass the regression suite on PostgreSQL 19 with a build compatibility patch. Installation is superuser-only, the extension is relocatable and no preload is required. Existing UK types and stored values are retained by the additive 2.0 upgrade.

Version 2.1.0 adds `part`, `parts` and `prefix_of` to both postal types. Cast string literals explicitly because those overloads are ambiguous for untyped text. `postal_code_parts` lists available names. `to_char(postcode, text)` is deprecated but remains in 2.x. This release also fixes a use-after-free when compiling very large custom patterns; built-in patterns are not affected. Run `ALTER EXTENSION postcode UPDATE` after installing the new library; the 2.1 upgrade preserves existing stored values.
