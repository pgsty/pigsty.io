---
title: "pg_promise_guard"
linkTitle: "pg_promise_guard"
description: "Detect unenforced constraints, invalid indexes and disabled triggers in the PostgreSQL catalogs"
weight: 5310
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Manuelreyesbravo/pg_promise_guard">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">Manuelreyesbravo/pg_promise_guard</div>
    <div class="ext-card__desc">https://github.com/Manuelreyesbravo/pg_promise_guard</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_promise_guard-0.2.12.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_promise_guard-0.2.12.tar.gz</div>
    <div class="ext-card__desc">pg_promise_guard-0.2.12.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_promise_guard`**](/ext/e/pg_promise_guard) | `0.2.12` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5310  | [**`pg_promise_guard`**](/ext/e/pg_promise_guard) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `promise_guard` |
{.ext-table .wide .expand}

| **Related** | [`amcheck`](/ext/e/amcheck) [`pgtap`](/ext/e/pgtap) [`pg_permissions`](/ext/e/pg_permissions) [`pg_qualstats`](/ext/e/pg_qualstats) [`pg_checksums`](/ext/e/pg_checksums) [`pg_living_assertions`](/ext/e/pg_living_assertions) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> watch() optionally uses pg_living_assertions >= 0.5.6.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.12` | {{< pgvers "19,18,17,16,15" >}} | `pg_promise_guard` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.12` | {{< pgvers "19,18,17,16,15" >}} | `pg_promise_guard_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.12` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-promise-guard` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el9.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el9.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el10.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el10.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d12.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d12.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d13.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d13.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u22.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u22.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u24.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u24.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u26.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u26.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
@ el9.x86_64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_promise_guard` using `pig build`:

```bash
pig build pkg pg_promise_guard         # build RPM / DEB packages
```


## Install

You can install `pg_promise_guard` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_promise_guard
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_promise_guard -v 19  # PG 19
pig ext install -y pg_promise_guard -v 18  # PG 18
pig ext install -y pg_promise_guard -v 17  # PG 17
pig ext install -y pg_promise_guard -v 16  # PG 16
pig ext install -y pg_promise_guard -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_promise_guard_19       # PG 19
dnf install -y pg_promise_guard_18       # PG 18
dnf install -y pg_promise_guard_17       # PG 17
dnf install -y pg_promise_guard_16       # PG 16
dnf install -y pg_promise_guard_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-promise-guard   # PG 19
apt install -y postgresql-18-pg-promise-guard   # PG 18
apt install -y postgresql-17-pg-promise-guard   # PG 17
apt install -y postgresql-16-pg-promise-guard   # PG 16
apt install -y postgresql-15-pg-promise-guard   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_promise_guard";
```

## Usage

Sources:

- [CHANGELOG 0.2.12](https://github.com/Manuelreyesbravo/pg_promise_guard/blob/v0.2.12/CHANGELOG.md)
- [pg_promise_guard--0.2.11--0.2.12.sql](https://github.com/Manuelreyesbravo/pg_promise_guard/blob/v0.2.12/pg_promise_guard--0.2.11--0.2.12.sql)
- [README.md](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/README.md)
- [pg_promise_guard.control](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/pg_promise_guard.control)
- [CHANGELOG.md](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/CHANGELOG.md)
- [pg_promise_guard--0.2.10--0.2.11.sql](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/pg_promise_guard--0.2.10--0.2.11.sql)

`pg_promise_guard` 0.2.11 scans system catalogs for declared guarantees that are no longer fully enforced. It optionally uses `pg_living_assertions` 0.5.6 or later for `watch()`, uses pure SQL and needs no preload.

### Core Workflow

```sql
CREATE EXTENSION pg_promise_guard;

SELECT * FROM promise_guard.promise_breaks;
SELECT promise_guard.promises_kept();
SELECT promise_guard.promises_kept('app');
SELECT * FROM promise_guard.check_promises('app');
```

```sql
CREATE EXTENSION pg_living_assertions;
SELECT promise_guard.watch('public');
SELECT * FROM living_assertions.status;
```

### 0.2.10 Dependency Boundary

Version 0.2.10 makes `pg_living_assertions` optional at installation time. Ordinary catalog checks work without it; `promise_guard.watch()` reports a clear dependency error until it is installed. Monitoring roles may still use the checks under the documented grants. Existing installations retain the dependency recorded when they were created.

### Operational Boundaries

`promise_guard.check_promises()` returns breaches and gaps; `promise_guard.promises_kept()` is false only for breaches, and `promise_guard.watch()` records the verdict in living assertions. Only READ COMMITTED is accepted, and nonexistent schemas raise errors. Disabled triggers, unenforced constraints and inactive policies/rules can be breaches. Replica-only triggers, unvalidated history and a ready-but-invalid unique index can be gaps; failed indexes that accept duplicates remain breaches. Only objects of superuser-owned extensions are excluded. Old watches from before 0.2.7 should be retired and recreated to adopt catalog-first name resolution. The scan does not prove physical integrity or audit all privileges. The 0.2.11 source documents tests on PostgreSQL 11–19. Current Apache-2.0 licensing starts at 0.2.3.

### Current Compatibility

Version 0.2.11 updates documentation and tested compatibility without changing SQL objects. Upstream records PostgreSQL 11–19 coverage. The supplied 0.2.10-to-0.2.11 SQL update advances the extension version only; keep the earlier role and dependency requirements above.

### Upgrading to 0.2.12

Upstream 0.2.12 refines `promises_kept()` for invalid unique indexes on partitioned tables and for invalid indexes whose key a valid unique index already enforces. Consumers that filter by finding type should also recognize `disabled_constraint_trigger`.

```sql
ALTER EXTENSION pg_promise_guard UPDATE TO '0.2.12';
```
