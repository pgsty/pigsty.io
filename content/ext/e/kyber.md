---
title: "kyber"
linkTitle: "kyber"
description: "Live queries that stream changes to SELECT results"
weight: 2845
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/reylosql/kyber">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">reylosql/kyber</div>
    <div class="ext-card__desc">https://github.com/reylosql/kyber</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/kyber-0.3.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">kyber-0.3.0.tar.gz</div>
    <div class="ext-card__desc">kyber-0.3.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`kyber`**](/ext/e/kyber) | `0.3.0` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2845  | [**`kyber`**](/ext/e/kyber) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **Related** | [`pg_ivm`](/ext/e/pg_ivm) [`pg_trickle`](/ext/e/pg_trickle) [`pg_incremental`](/ext/e/pg_incremental) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PG14–18 require wal_level=logical.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.0` | {{< pgvers "19,18,17,16,15" >}} | `kyber` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.0` | {{< pgvers "19,18,17,16,15" >}} | `kyber_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-kyber` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el9.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el10.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| el10.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d12.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 |
@ el9.x86_64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/kyber_19-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/kyber_19-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/kyber_19-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 kyber_19 kyber_19-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/kyber_19-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-kyber postgresql-19-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-19-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/kyber_18-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/kyber_18-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/kyber_18-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 kyber_18 kyber_18-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/kyber_18-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-kyber postgresql-18-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-18-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/kyber_17-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/kyber_17-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/kyber_17-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 kyber_17 kyber_17-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/kyber_17-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-kyber postgresql-17-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-17-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/kyber_16-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/kyber_16-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/kyber_16-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 kyber_16 kyber_16-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/kyber_16-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-kyber postgresql-16-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-16-kyber_0.3.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/kyber_15-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/kyber_15-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/kyber_15-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 kyber_15 kyber_15-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/kyber_15-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 1.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 1.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-kyber postgresql-15-kyber_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 1.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/k/kyber/postgresql-15-kyber_0.3.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `kyber` using `pig build`:

```bash
pig build pkg kyber         # build RPM / DEB packages
```


## Install

You can install `kyber` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install kyber
```

```bash {tab="pig" value="pig"}
pig ext install -y kyber -v 19  # PG 19
pig ext install -y kyber -v 18  # PG 18
pig ext install -y kyber -v 17  # PG 17
pig ext install -y kyber -v 16  # PG 16
pig ext install -y kyber -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y kyber_19       # PG 19
dnf install -y kyber_18       # PG 18
dnf install -y kyber_17       # PG 17
dnf install -y kyber_16       # PG 16
dnf install -y kyber_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-kyber   # PG 19
apt install -y postgresql-18-kyber   # PG 18
apt install -y postgresql-17-kyber   # PG 17
apt install -y postgresql-16-kyber   # PG 16
apt install -y postgresql-15-kyber   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "kyber";
```

## Usage

Sources:

- [README.md](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/README.md)
- [kyber.control](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/kyber.control)
- [kyber--0.2.0--0.3.0.sql](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/sql/kyber--0.2.0--0.3.0.sql)
- [kyber--0.3.0.sql](https://github.com/reylosql/kyber/blob/482f4135f621a20712481359f67d24609e255f71/extension/sql/kyber--0.3.0.sql)

`kyber` turns a `SELECT` into a live query. A background worker decodes committed WAL changes, reruns affected queries under the subscriber's role, and sends edits to the client. Use it to keep a result set up to date without repeatedly fetching every row.

### Server setup

Install as a superuser in each database. The installation script creates the `kyber` schema and fails if it already exists. PostgreSQL 14–18 require `wal_level = logical` and a restart if the setting changes. On PostgreSQL 19, the first subscription enables logical decoding at the default `wal_level = replica`. Live queries work without preloading. To preload, add `kyber` to `shared_preload_libraries` and restart.

Allow one background worker and one temporary logical replication slot per active database in `max_worker_processes` and `max_replication_slots`. Set `max_slot_wal_keep_size` to limit WAL retention if a worker falls behind.

### Watch one row

Run this in a fresh database with `psql` in autocommit mode. Use channel `821` for this example alone. The update must commit before the worker can report it.

```sql
CREATE EXTENSION kyber;
CREATE TABLE public.todos (id int PRIMARY KEY, title text);
INSERT INTO public.todos VALUES (1, 'before');

SELECT id, epoch
FROM kyber.subscribe(821, 'SELECT id, title FROM public.todos ORDER BY id')
\gset watch_

SELECT seq, body FROM kyber.next(821, 0, 10000, :watch_epoch)
WHERE sub = :watch_id
\gset first_
\echo :first_body

UPDATE public.todos SET title = 'after' WHERE id = 1;
SELECT seq, body FROM kyber.next(821, :first_seq, 10000, :watch_epoch)
WHERE sub = :watch_id;

SELECT kyber.unsubscribe(:watch_id);
```

The first body contains `rows` with the title `before`. The second contains `edits` that change it to `after`. Pass the last processed `seq` to `kyber.next` to acknowledge those messages and keep the `epoch` returned by `kyber.subscribe`. Each call waits up to 10 seconds here. If a client loses its backlog, subscribe again for a fresh snapshot.

### Deadlines and upgrades

Inspect the worker with `kyber.server()`. Set `kyber.expires_at` before subscribing to bound a subscription by the server clock. Use a timestamp with time zone or Unix seconds. Milliseconds are rejected. An empty setting leaves the subscription without a deadline.

Before upgrading from 0.2.0, check foreign keys referencing `kyber.connections` or `kyber.proxies`. Referencing columns must be `uuid` or a domain over it. Check that table owners have `REFERENCES (id)` for new keys. Install the new files, restart PostgreSQL and run `ALTER EXTENSION kyber UPDATE TO '0.3.0'` in each database.
