---
title: "pg_lion_citext"
linkTitle: "pg_lion_citext"
description: "Case-insensitive citext operator class for lion indexes"
weight: 2716
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/cgkanchi/pg_lion">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">cgkanchi/pg_lion</div>
    <div class="ext-card__desc">https://github.com/cgkanchi/pg_lion</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_lion-0.3.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_lion-0.3.0.tar.gz</div>
    <div class="ext-card__desc">pg_lion-0.3.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_lion`**](/ext/e/pg_lion) | `0.3.0` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2715  | [**`pg_lion`**](/ext/e/pg_lion) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 2716  | [**`pg_lion_citext`**](/ext/e/pg_lion_citext) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 2717  | [**`pg_lion_vector`**](/ext/e/pg_lion_vector) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_lion`](/ext/e/pg_lion) [`citext`](/ext/e/citext) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.0` | {{< pgvers "19,18,17,16" >}} | `pg_lion` | `pg_lion`, `citext` |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.0` | {{< pgvers "19,18,17,16" >}} | `pg_lion_$v` | `postgresql$v-contrib` |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.0` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-lion` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | AVAIL PIGSTY 0.3.0 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_lion_19 pg_lion_19-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lion_19-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_lion_19 pg_lion_19-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lion_19-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_lion_19 pg_lion_19-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 2.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lion_19-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_lion_19 pg_lion_19-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lion_19-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 2.8MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 2.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-lion postgresql-19-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-19-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_lion_18 pg_lion_18-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 2.8MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_lion_18-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_lion_18 pg_lion_18-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_lion_18-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_lion_18 pg_lion_18-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lion_18-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_lion_18 pg_lion_18-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lion_18-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_lion_18 pg_lion_18-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 2.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lion_18-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_lion_18 pg_lion_18-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lion_18-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 2.8MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-lion postgresql-18-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-18-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_lion_17 pg_lion_17-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 2.8MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_lion_17-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_lion_17 pg_lion_17-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_lion_17-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_lion_17 pg_lion_17-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lion_17-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_lion_17 pg_lion_17-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lion_17-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_lion_17 pg_lion_17-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 2.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lion_17-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_lion_17 pg_lion_17-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lion_17-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 3.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 3.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 2.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-lion postgresql-17-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-17-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_lion_16 pg_lion_16-0.3.0-1PGSTY.el8.x86_64.rpm pigsty 0.3.0 2.8MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_lion_16-0.3.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_lion_16 pg_lion_16-0.3.0-1PGSTY.el8.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_lion_16-0.3.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_lion_16 pg_lion_16-0.3.0-1PGSTY.el9.x86_64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lion_16-0.3.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_lion_16 pg_lion_16-0.3.0-1PGSTY.el9.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lion_16-0.3.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_lion_16 pg_lion_16-0.3.0-1PGSTY.el10.x86_64.rpm pigsty 0.3.0 2.7MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lion_16-0.3.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_lion_16 pg_lion_16-0.3.0-1PGSTY.el10.aarch64.rpm pigsty 0.3.0 2.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lion_16-0.3.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb pigsty 0.3.0 2.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb pigsty 0.3.0 3.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb pigsty 0.3.0 3.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~noble_amd64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~noble_arm64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb pigsty 0.3.0 2.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-lion postgresql-16-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb pigsty 0.3.0 2.6MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lion/postgresql-16-pg-lion_0.3.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_lion` using `pig build`:

```bash
pig build pkg pg_lion         # build RPM / DEB packages
```


## Install

You can install `pg_lion` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_lion
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_lion -v 19  # PG 19
pig ext install -y pg_lion -v 18  # PG 18
pig ext install -y pg_lion -v 17  # PG 17
pig ext install -y pg_lion -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_lion_19       # PG 19
dnf install -y pg_lion_18       # PG 18
dnf install -y pg_lion_17       # PG 17
dnf install -y pg_lion_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-lion   # PG 19
apt install -y postgresql-18-pg-lion   # PG 18
apt install -y postgresql-17-pg-lion   # PG 17
apt install -y postgresql-16-pg-lion   # PG 16
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_lion_citext" CASCADE;  -- requires: pg_lion, citext
```

## Usage

Sources:

- [README](https://github.com/cgkanchi/pg_lion/blob/v0.3.0/README.md)
- [Reference](https://github.com/cgkanchi/pg_lion/blob/v0.3.0/docs/REFERENCE.md)
- [Control file](https://github.com/cgkanchi/pg_lion/blob/v0.3.0/pg_lion_citext.control)
- [Extension SQL](https://github.com/cgkanchi/pg_lion/blob/v0.3.0/pg_lion_citext--0.3.0.sql)

`pg_lion_citext` 0.3.0 registers the `citext_ops` operator class for case-insensitive text keys in `lion` indexes. It is a SQL companion shipped with `pg_lion`, with no separate shared library.

### Core Workflow

Create `citext` and `pg_lion` first, then enable the companion. Its default operator class uses `citext` hashing and comparison functions for equality, inequality and ranges (`=`, `<>`, `<`, `<=`, `>=`, `>`).

```sql
CREATE EXTENSION citext;
CREATE EXTENSION pg_lion;
CREATE EXTENSION pg_lion_citext;
CREATE TABLE lion_contacts (email citext);
INSERT INTO lion_contacts VALUES ('Ada@example.com'), ('ADA@example.com');
CREATE INDEX lion_email ON lion_contacts USING lion (email);
SELECT count(*) FROM lion_contacts WHERE email = 'ada@example.com';
```

The example returns two rows in the count because both spellings compare equal. Applications keep using ordinary `citext` predicates.

### Operational Boundaries

Requires PostgreSQL 16 or later and superuser installation. Case folding and ordering follow `citext` semantics. Use matching files from the parent distribution. The parent indexes retain their visibility, `VACUUM`, and optional custom-WAL preload requirements. This companion does not enable preloading or change existing indexes by itself.
