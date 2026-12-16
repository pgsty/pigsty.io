---
title: "pg_lock_tree"
linkTitle: "pg_lock_tree"
description: "Readable lock-wait trees with root blockers, sampled history and alerts"
weight: 5320
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/apjapj/pg_lock_tree">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">apjapj/pg_lock_tree</div>
    <div class="ext-card__desc">https://github.com/apjapj/pg_lock_tree</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_lock_tree-1.5.2.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_lock_tree-1.5.2.tar.gz</div>
    <div class="ext-card__desc">pg_lock_tree-1.5.2.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_lock_tree`**](/ext/e/pg_lock_tree) | `1.5.2` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5320  | [**`pg_lock_tree`**](/ext/e/pg_lock_tree) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pgrowlocks`](/ext/e/pgrowlocks) [`pg_savior`](/ext/e/pg_savior) [`pg_stat_statements`](/ext/e/pg_stat_statements) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Schedule sampling externally.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_lock_tree` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_lock_tree_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-lock-tree` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el9.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el10.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el10.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d12.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d12.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d13.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d13.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u22.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u22.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u24.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u24.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u26.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u26.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
@ el9.x86_64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_lock_tree` using `pig build`:

```bash
pig build pkg pg_lock_tree         # build RPM / DEB packages
```


## Install

You can install `pg_lock_tree` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_lock_tree
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_lock_tree -v 19  # PG 19
pig ext install -y pg_lock_tree -v 18  # PG 18
pig ext install -y pg_lock_tree -v 17  # PG 17
pig ext install -y pg_lock_tree -v 16  # PG 16
pig ext install -y pg_lock_tree -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_lock_tree_19       # PG 19
dnf install -y pg_lock_tree_18       # PG 18
dnf install -y pg_lock_tree_17       # PG 17
dnf install -y pg_lock_tree_16       # PG 16
dnf install -y pg_lock_tree_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-lock-tree   # PG 19
apt install -y postgresql-18-pg-lock-tree   # PG 18
apt install -y postgresql-17-pg-lock-tree   # PG 17
apt install -y postgresql-16-pg-lock-tree   # PG 16
apt install -y postgresql-15-pg-lock-tree   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_lock_tree";
```

## Usage

Sources:

- [Changelog](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/CHANGELOG.md)
- [pg_lock_tree--1.5.1--1.5.2.sql](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/pg_lock_tree--1.5.1--1.5.2.sql)
- [README](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/README.md)
- [Control](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/pg_lock_tree.control)
- [Install and grants](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/INSTALL.md)
- [Install SQL](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/pg_lock_tree--1.5.2.sql)

`pg_lock_tree` 1.5.2 is a pure SQL extension for readable lock-wait trees and root blockers. Upstream tests PostgreSQL 14–19. A superuser installs it; no library, preload or restart is required.

### Inspect a Queue

```sql
CREATE EXTENSION pg_lock_tree;
SELECT * FROM lock_tree_text();
SELECT * FROM lock_tree_roots();
SELECT command FROM lock_tree_command();
```

The command helper returns SQL for review and executes none of it. Do not feed its complete output into an automatic execution command. Prepared transactions can block sessions without a live backend to terminate. The wide and summary readers help with large queues; sampled history and NOTIFY alerts are optional.

### Grants and Maintenance

Monitoring requires both the extension's object/function grants and pg_read_all_stats; pg_monitor alone is insufficient. History readers need their additional grants. Schedule sampling, alerts, retention and archive maintenance outside PostgreSQL's extension; there is no built-in worker. Query text in history may contain sensitive literals. Review the supplied upgrade SQL and installation grant matrix before replacing an existing installation.

### Upgrade to 1.5.2

Version 1.5.2 adds PGXN distribution and does not change SQL objects. Install the matching SQL files and apply `ALTER EXTENSION pg_lock_tree UPDATE TO '1.5.2'`.
