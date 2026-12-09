---
title: "pg_strict"
linkTitle: "pg_strict"
description: "Prevent dangerous UPDATE and DELETE without WHERE clause"
weight: 5830
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/spa5k/pg_strict">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">spa5k/pg_strict</div>
    <div class="ext-card__desc">https://github.com/spa5k/pg_strict</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_strict-1.1.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_strict-1.1.0.tar.gz</div>
    <div class="ext-card__desc">pg_strict-1.1.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_strict`**](/ext/e/pg_strict) | `1.1.0` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5830  | [**`pg_strict`**](/ext/e/pg_strict) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`safeupdate`](/ext/e/safeupdate) [`pg_savior`](/ext/e/pg_savior) [`pg_drop_events`](/ext/e/pg_drop_events) [`table_log`](/ext/e/table_log) [`block_copy_command`](/ext/e/block_copy_command) [`pg_kpart`](/ext/e/pg_kpart) [`plan_filter`](/ext/e/plan_filter) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> No SQL update path from 1.0.5.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_strict` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_strict_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-strict` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el9.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el9.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el10.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| el10.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d12.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d12.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d13.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| d13.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u22.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u22.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u24.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u24.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u26.x86_64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
| u26.aarch64 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 | AVAIL PIGSTY 1.1.0 1 |
@ el9.x86_64 19 pg_strict_19 pg_strict_19-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 754.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_19-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_strict_19 pg_strict_19-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 717.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_19-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_strict_19 pg_strict_19-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 757.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_19-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_strict_19 pg_strict_19-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 718.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_19-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 602.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 524.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 602.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 524.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 670.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 621.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 662.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 614.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 658.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 612.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-19-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_strict_18 pg_strict_18-1.1.0-1PGSTY.el8.x86_64.rpm pigsty 1.1.0 732.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_18-1.1.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_strict_18 pg_strict_18-1.1.0-1PGSTY.el8.aarch64.rpm pigsty 1.1.0 669.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_18-1.1.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_strict_18 pg_strict_18-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 752.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_18-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_strict_18 pg_strict_18-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 713.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_18-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_strict_18 pg_strict_18-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 755.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_18-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_strict_18 pg_strict_18-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 714.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_18-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 600.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 523.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 599.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 524.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 666.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 618.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 659.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 612.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 656.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 610.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-18-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_strict_17 pg_strict_17-1.1.0-1PGSTY.el8.x86_64.rpm pigsty 1.1.0 729.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_17-1.1.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_strict_17 pg_strict_17-1.1.0-1PGSTY.el8.aarch64.rpm pigsty 1.1.0 666.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_17-1.1.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_strict_17 pg_strict_17-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 747.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_17-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_strict_17 pg_strict_17-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 709.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_17-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_strict_17 pg_strict_17-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 747.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_17-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_strict_17 pg_strict_17-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 710.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_17-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 597.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 520.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 597.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 520.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 664.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 615.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 657.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 608.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 653.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 607.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-17-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_strict_16 pg_strict_16-1.1.0-1PGSTY.el8.x86_64.rpm pigsty 1.1.0 728.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_16-1.1.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_strict_16 pg_strict_16-1.1.0-1PGSTY.el8.aarch64.rpm pigsty 1.1.0 664.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_16-1.1.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_strict_16 pg_strict_16-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 743.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_16-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_strict_16 pg_strict_16-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 708.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_16-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_strict_16 pg_strict_16-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 747.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_16-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_strict_16 pg_strict_16-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 708.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_16-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 596.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 521.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 596.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 520.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 663.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 614.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 655.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 607.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 652.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 606.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-16-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_strict_15 pg_strict_15-1.1.0-1PGSTY.el8.x86_64.rpm pigsty 1.1.0 723.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_15-1.1.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_strict_15 pg_strict_15-1.1.0-1PGSTY.el8.aarch64.rpm pigsty 1.1.0 658.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_15-1.1.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_strict_15 pg_strict_15-1.1.0-1PGSTY.el9.x86_64.rpm pigsty 1.1.0 738.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_15-1.1.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_strict_15 pg_strict_15-1.1.0-1PGSTY.el9.aarch64.rpm pigsty 1.1.0 702.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_15-1.1.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_strict_15 pg_strict_15-1.1.0-1PGSTY.el10.x86_64.rpm pigsty 1.1.0 737.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_15-1.1.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_strict_15 pg_strict_15-1.1.0-1PGSTY.el10.aarch64.rpm pigsty 1.1.0 703.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_15-1.1.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb pigsty 1.1.0 593.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb pigsty 1.1.0 518.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb pigsty 1.1.0 594.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb pigsty 1.1.0 517.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb pigsty 1.1.0 660.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb pigsty 1.1.0 611.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~noble_amd64.deb pigsty 1.1.0 653.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~noble_arm64.deb pigsty 1.1.0 604.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb pigsty 1.1.0 649.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb pigsty 1.1.0 602.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-15-pg-strict_1.1.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_strict` using `pig build`:

```bash
pig build pkg pg_strict         # build RPM / DEB packages
```


## Install

You can install `pg_strict` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_strict
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_strict -v 19  # PG 19
pig ext install -y pg_strict -v 18  # PG 18
pig ext install -y pg_strict -v 17  # PG 17
pig ext install -y pg_strict -v 16  # PG 16
pig ext install -y pg_strict -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_strict_19       # PG 19
dnf install -y pg_strict_18       # PG 18
dnf install -y pg_strict_17       # PG 17
dnf install -y pg_strict_16       # PG 16
dnf install -y pg_strict_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-strict   # PG 19
apt install -y postgresql-18-pg-strict   # PG 18
apt install -y postgresql-17-pg-strict   # PG 17
apt install -y postgresql-16-pg-strict   # PG 16
apt install -y postgresql-15-pg-strict   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_strict'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_strict";
```

## Usage

Sources:


- [README.md](https://github.com/spa5k/pg_strict/blob/v1.1.0/README.md)
- [pg_strict.control](https://github.com/spa5k/pg_strict/blob/v1.1.0/pg_strict.control)
- [Cargo.toml](https://github.com/spa5k/pg_strict/blob/v1.1.0/Cargo.toml)
- [src/api.rs](https://github.com/spa5k/pg_strict/blob/v1.1.0/src/api.rs)
- [src/lib.rs](https://github.com/spa5k/pg_strict/blob/v1.1.0/src/lib.rs)
- [src/guc.rs](https://github.com/spa5k/pg_strict/blob/v1.1.0/src/guc.rs)

`pg_strict` 1.1.0 warns or blocks top-level UPDATE and DELETE statements without a WHERE clause. Current builds support PostgreSQL 15–19; PostgreSQL 13/14 users need the older 1.0.5 release.

### Enable the Hook

Append the library to the existing preload list, restart PostgreSQL and create the extension with the required administrator privileges:

```ini
shared_preload_libraries = 'pg_strict'
```

```sql
CREATE EXTENSION pg_strict;
SET pg_strict.require_where_on_update = 'on';
SET pg_strict.require_where_on_delete = 'warn';
```

Both settings accept `off`, `warn` and `on`; they default to `off`. `SET LOCAL` scopes a setting to the current transaction. Preserve existing preload libraries when enabling the hook.

### Inspect and Validate

```sql
SELECT pg_strict_version();
SELECT * FROM pg_strict_config();
SELECT pg_strict_check_where_clause('DELETE FROM t', 'DELETE');
SELECT pg_strict_validate_update('UPDATE t SET x = 1 WHERE id = 42');
SELECT pg_strict_validate_delete('DELETE FROM t WHERE id = 42');
SELECT pg_strict_enable_update();
SELECT pg_strict_warn_delete();
SELECT pg_strict_disable_delete();
```

`pg_strict_set_update_mode(mode)` and `pg_strict_set_delete_mode(mode)` set the corresponding mode. The helpers inspect statement shape; they do not execute a safe simulation of the update or prove its affected-row count.

### Limits and Upgrade

Enforcement is presence-based: any non-null WHERE clause satisfies it, including conditions that match every row. It is not an authorization boundary or a general safeguard for every nested statement shape. Version 1.1.0 updates hook compatibility for PostgreSQL 19; install the matching major's library, restart preloaded processes and use the supplied SQL files. Test representative application statements before relying on it.
