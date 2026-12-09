---
title: "pg_statecharts_dev"
linkTitle: "pg_statecharts_dev"
description: "SCXML import and migration tooling for pg_statecharts"
weight: 2696
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/kronor-io/statecharts">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">kronor-io/statecharts</div>
    <div class="ext-card__desc">https://github.com/kronor-io/statecharts</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_statecharts-0.2.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_statecharts-0.2.0.tar.gz</div>
    <div class="ext-card__desc">pg_statecharts-0.2.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_statecharts`**](/ext/e/pg_statecharts) | `0.2.0` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2695  | [**`pg_statecharts`**](/ext/e/pg_statecharts) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `fsm` |
| 2696  | [**`pg_statecharts_dev`**](/ext/e/pg_statecharts_dev) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `fsm` |
{.ext-table .wide .expand}

| **Related** | [`pg_statecharts`](/ext/e/pg_statecharts) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Development tooling; server file privileges


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.0` | {{< pgvers "19,18,17,16" >}} | `pg_statecharts` | `pg_statecharts` |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.0` | {{< pgvers "19,18,17,16" >}} | `pg_statecharts_dev_$v` | `pg_statecharts_$v` |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.0` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-statecharts-dev` | `postgresql-$v-pg-statecharts` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | AVAIL PIGSTY 0.1.0 1 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | AVAIL PIGSTY 0.2.0 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_statecharts_dev_19 pg_statecharts_dev_19-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statecharts_dev_19-0.2.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_statecharts_dev_19 pg_statecharts_dev_19-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statecharts_dev_19-0.2.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_statecharts_dev_19 pg_statecharts_dev_19-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statecharts_dev_19-0.2.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_statecharts_dev_19 pg_statecharts_dev_19-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statecharts_dev_19-0.2.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-statecharts-dev postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-19-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_statecharts_dev_18 pg_statecharts_dev_18-0.1.0-1PGSTY.el8.noarch.rpm pigsty 0.1.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_statecharts_dev_18-0.1.0-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pg_statecharts_dev_18 pg_statecharts_dev_18-0.1.0-1PGSTY.el8.noarch.rpm pigsty 0.1.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_statecharts_dev_18-0.1.0-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pg_statecharts_dev_18 pg_statecharts_dev_18-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statecharts_dev_18-0.2.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_statecharts_dev_18 pg_statecharts_dev_18-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statecharts_dev_18-0.2.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pg_statecharts_dev_18 pg_statecharts_dev_18-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statecharts_dev_18-0.2.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_statecharts_dev_18 pg_statecharts_dev_18-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statecharts_dev_18-0.2.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-statecharts-dev postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-18-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_statecharts_dev_17 pg_statecharts_dev_17-0.1.0-1PGSTY.el8.noarch.rpm pigsty 0.1.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_statecharts_dev_17-0.1.0-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pg_statecharts_dev_17 pg_statecharts_dev_17-0.1.0-1PGSTY.el8.noarch.rpm pigsty 0.1.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_statecharts_dev_17-0.1.0-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pg_statecharts_dev_17 pg_statecharts_dev_17-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statecharts_dev_17-0.2.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_statecharts_dev_17 pg_statecharts_dev_17-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statecharts_dev_17-0.2.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pg_statecharts_dev_17 pg_statecharts_dev_17-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statecharts_dev_17-0.2.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_statecharts_dev_17 pg_statecharts_dev_17-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statecharts_dev_17-0.2.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-statecharts-dev postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-17-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_statecharts_dev_16 pg_statecharts_dev_16-0.1.0-1PGSTY.el8.noarch.rpm pigsty 0.1.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_statecharts_dev_16-0.1.0-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pg_statecharts_dev_16 pg_statecharts_dev_16-0.1.0-1PGSTY.el8.noarch.rpm pigsty 0.1.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_statecharts_dev_16-0.1.0-1PGSTY.el8.noarch.rpm
@ el9.x86_64 16 pg_statecharts_dev_16 pg_statecharts_dev_16-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_statecharts_dev_16-0.2.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_statecharts_dev_16 pg_statecharts_dev_16-0.2.0-1PGSTY.el9.noarch.rpm pigsty 0.2.0 21.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_statecharts_dev_16-0.2.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pg_statecharts_dev_16 pg_statecharts_dev_16-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_statecharts_dev_16-0.2.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_statecharts_dev_16 pg_statecharts_dev_16-0.2.0-1PGSTY.el10.noarch.rpm pigsty 0.2.0 22.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_statecharts_dev_16-0.2.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb pigsty 0.2.0 21.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb pigsty 0.2.0 21.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-statecharts-dev postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb pigsty 0.2.0 21.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-statecharts/postgresql-16-pg-statecharts-dev_0.2.0-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_statecharts` using `pig build`:

```bash
pig build pkg pg_statecharts         # build RPM / DEB packages
```


## Install

You can install `pg_statecharts` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_statecharts
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_statecharts -v 19  # PG 19
pig ext install -y pg_statecharts -v 18  # PG 18
pig ext install -y pg_statecharts -v 17  # PG 17
pig ext install -y pg_statecharts -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_statecharts_dev_19       # PG 19
dnf install -y pg_statecharts_dev_18       # PG 18
dnf install -y pg_statecharts_dev_17       # PG 17
dnf install -y pg_statecharts_dev_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-statecharts-dev   # PG 19
apt install -y postgresql-18-pg-statecharts-dev   # PG 18
apt install -y postgresql-17-pg-statecharts-dev   # PG 17
apt install -y postgresql-16-pg-statecharts-dev   # PG 16
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_statecharts_dev" CASCADE;  -- requires: pg_statecharts
```

## Usage

Sources:

- [Official source](https://api.pgxn.org/src/pg_statecharts_dev/pg_statecharts_dev-0.2.0/README.md)
- [Official source](https://api.pgxn.org/src/pg_statecharts_dev/pg_statecharts_dev-0.2.0/pg_statecharts_dev.control)
- [Official source](https://api.pgxn.org/src/pg_statecharts_dev/pg_statecharts_dev-0.2.0/sql/upgrade/pg_statecharts_dev--0.1.0--0.2.0.sql)

- [Official source](https://github.com/kronor-io/statecharts/blob/472349e864440c39a30863a0db815050391804c7/pg_statecharts_dev/README.md)
- [Official source](https://github.com/kronor-io/statecharts/blob/472349e864440c39a30863a0db815050391804c7/pg_statecharts_dev/pg_statecharts_dev.control)
- [Official source](https://github.com/kronor-io/statecharts/blob/472349e864440c39a30863a0db815050391804c7/pg_statecharts/README.md)

`pg_statecharts_dev` 0.2.0 is the development companion to `pg_statecharts`. It imports SCXML definitions and generates Sqitch migrations. The production state-machine runtime does not need this file-access tooling.

### Core Workflow

After installing the runtime and its dependency, enable the companion:

```sql
CREATE EXTENSION pg_statecharts_dev;
SELECT * FROM fsm.import_scxml_files(
  source_path => '/repo/statecharts',
  recursive => false,
  on_conflict_do_nothing => false
);
```

The source directory is on the database host. Statechart callbacks must exist with the expected signatures. Parse or validation failures roll back the import transaction instead of accepting part of a chart.

### Migration Generation

```sql
SELECT fsm.gen_statechart_sqitch_migrations(
  source_path => '/repo/statecharts',
  sqitch_plan_file_path => '/repo/sqitch/sqitch.plan',
  recursive => false
);
```

Create the destination directories before generation and make them accessible to the database OS user. The generator writes deploy, revert and verify scripts, updates the plan, and can overwrite existing generated chart files. Review the changes before using them as application migrations.

### Permissions and Boundaries

Server file reads require `pg_read_server_files`; writes require `pg_write_server_files`. These are broad privileges, not a sandbox restricted to the supplied path. Restrict the extension and roles to a controlled development database. It shares the `fsm` schema, is pure SQL and requires no preload; PostgreSQL 16–18 are the documented test targets.

Use the runtime's current semantic-version helpers in generated migrations. For old migrations that cast to the removed semver type, follow the upstream migration guide; regenerating every historical chart can introduce callback-order failures. Deploy reviewed generated SQL to production without installing this companion there.

### Paired 0.2.0 Upgrade

Keep this companion and `pg_statecharts` on the same release. Install both sets of SQL files, update the runtime first, then run `ALTER EXTENSION pg_statecharts_dev UPDATE;`. The companion's 0.1.0 to 0.2.0 script makes no object changes; its version follows the runtime. Review runtime positional calls before upgrading because the runtime moved the shard argument to the end. A dependency declaration alone does not enforce matching extension versions.
