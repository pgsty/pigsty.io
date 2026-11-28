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
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_strict-1.0.5.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_strict-1.0.5.tar.gz</div>
    <div class="ext-card__desc">pg_strict-1.0.5.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_strict`**](/ext/e/pg_strict) | `1.0.5` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5830  | [**`pg_strict`**](/ext/e/pg_strict) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`safeupdate`](/ext/e/safeupdate) [`pg_savior`](/ext/e/pg_savior) [`pg_drop_events`](/ext/e/pg_drop_events) [`table_log`](/ext/e/table_log) [`block_copy_command`](/ext/e/block_copy_command) [`pg_kpart`](/ext/e/pg_kpart) [`plan_filter`](/ext/e/plan_filter) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.5` | {{< pgvers "19,18,17,16,15" >}} | `pg_strict` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.5` | {{< pgvers "19,18,17,16,15" >}} | `pg_strict_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-strict` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| el9.x86_64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| el9.aarch64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| el10.x86_64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| el10.aarch64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| d12.x86_64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| d12.aarch64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| d13.x86_64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| d13.aarch64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| u22.x86_64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| u22.aarch64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| u24.x86_64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| u24.aarch64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| u26.x86_64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
| u26.aarch64 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 | AVAIL PIGSTY 1.0.5 1 |
@ el9.x86_64 19 pg_strict_19 pg_strict_19-1.0.5-4PGSTY.el9.x86_64.rpm pigsty 1.0.5 887.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_19-1.0.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_strict_19 pg_strict_19-1.0.5-4PGSTY.el9.aarch64.rpm pigsty 1.0.5 857.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_19-1.0.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_strict_19 pg_strict_19-1.0.5-4PGSTY.el10.x86_64.rpm pigsty 1.0.5 888.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_19-1.0.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_strict_19 pg_strict_19-1.0.5-4PGSTY.el10.aarch64.rpm pigsty 1.0.5 857.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_19-1.0.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb pigsty 1.0.5 602.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb pigsty 1.0.5 525.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb pigsty 1.0.5 602.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb pigsty 1.0.5 524.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb pigsty 1.0.5 670.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb pigsty 1.0.5 620.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~noble_amd64.deb pigsty 1.0.5 661.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~noble_arm64.deb pigsty 1.0.5 614.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb pigsty 1.0.5 658.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-strict postgresql-19-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb pigsty 1.0.5 613.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-19-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_strict_18 pg_strict_18-1.0.5-3PIGSTY.el8.x86_64.rpm pigsty 1.0.5 863.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_18-1.0.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_strict_18 pg_strict_18-1.0.5-3PIGSTY.el8.aarch64.rpm pigsty 1.0.5 776.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_18-1.0.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_strict_18 pg_strict_18-1.0.5-4PGSTY.el9.x86_64.rpm pigsty 1.0.5 882.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_18-1.0.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_strict_18 pg_strict_18-1.0.5-4PGSTY.el9.aarch64.rpm pigsty 1.0.5 851.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_18-1.0.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_strict_18 pg_strict_18-1.0.5-4PGSTY.el10.x86_64.rpm pigsty 1.0.5 883.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_18-1.0.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_strict_18 pg_strict_18-1.0.5-4PGSTY.el10.aarch64.rpm pigsty 1.0.5 853.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_18-1.0.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb pigsty 1.0.5 600.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb pigsty 1.0.5 523.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb pigsty 1.0.5 600.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb pigsty 1.0.5 524.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb pigsty 1.0.5 666.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb pigsty 1.0.5 618.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~noble_amd64.deb pigsty 1.0.5 659.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~noble_arm64.deb pigsty 1.0.5 612.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb pigsty 1.0.5 656.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-strict postgresql-18-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb pigsty 1.0.5 610.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-18-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_strict_17 pg_strict_17-1.0.5-3PIGSTY.el8.x86_64.rpm pigsty 1.0.5 860.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_17-1.0.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_strict_17 pg_strict_17-1.0.5-3PIGSTY.el8.aarch64.rpm pigsty 1.0.5 773.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_17-1.0.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_strict_17 pg_strict_17-1.0.5-4PGSTY.el9.x86_64.rpm pigsty 1.0.5 877.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_17-1.0.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_strict_17 pg_strict_17-1.0.5-4PGSTY.el9.aarch64.rpm pigsty 1.0.5 845.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_17-1.0.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_strict_17 pg_strict_17-1.0.5-4PGSTY.el10.x86_64.rpm pigsty 1.0.5 878.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_17-1.0.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_strict_17 pg_strict_17-1.0.5-4PGSTY.el10.aarch64.rpm pigsty 1.0.5 846.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_17-1.0.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb pigsty 1.0.5 598.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb pigsty 1.0.5 521.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb pigsty 1.0.5 597.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb pigsty 1.0.5 521.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb pigsty 1.0.5 664.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb pigsty 1.0.5 615.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~noble_amd64.deb pigsty 1.0.5 657.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~noble_arm64.deb pigsty 1.0.5 608.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb pigsty 1.0.5 653.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-strict postgresql-17-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb pigsty 1.0.5 607.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-17-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_strict_16 pg_strict_16-1.0.5-3PIGSTY.el8.x86_64.rpm pigsty 1.0.5 859.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_16-1.0.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_strict_16 pg_strict_16-1.0.5-3PIGSTY.el8.aarch64.rpm pigsty 1.0.5 771.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_16-1.0.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_strict_16 pg_strict_16-1.0.5-4PGSTY.el9.x86_64.rpm pigsty 1.0.5 876.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_16-1.0.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_strict_16 pg_strict_16-1.0.5-4PGSTY.el9.aarch64.rpm pigsty 1.0.5 847.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_16-1.0.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_strict_16 pg_strict_16-1.0.5-4PGSTY.el10.x86_64.rpm pigsty 1.0.5 876.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_16-1.0.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_strict_16 pg_strict_16-1.0.5-4PGSTY.el10.aarch64.rpm pigsty 1.0.5 845.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_16-1.0.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb pigsty 1.0.5 596.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb pigsty 1.0.5 521.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb pigsty 1.0.5 596.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb pigsty 1.0.5 521.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb pigsty 1.0.5 664.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb pigsty 1.0.5 614.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~noble_amd64.deb pigsty 1.0.5 655.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~noble_arm64.deb pigsty 1.0.5 607.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb pigsty 1.0.5 652.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-strict postgresql-16-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb pigsty 1.0.5 606.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-16-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_strict_15 pg_strict_15-1.0.5-3PIGSTY.el8.x86_64.rpm pigsty 1.0.5 850.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_strict_15-1.0.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_strict_15 pg_strict_15-1.0.5-3PIGSTY.el8.aarch64.rpm pigsty 1.0.5 762.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_strict_15-1.0.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_strict_15 pg_strict_15-1.0.5-4PGSTY.el9.x86_64.rpm pigsty 1.0.5 869.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_strict_15-1.0.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_strict_15 pg_strict_15-1.0.5-4PGSTY.el9.aarch64.rpm pigsty 1.0.5 835.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_strict_15-1.0.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_strict_15 pg_strict_15-1.0.5-4PGSTY.el10.x86_64.rpm pigsty 1.0.5 870.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_strict_15-1.0.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_strict_15 pg_strict_15-1.0.5-4PGSTY.el10.aarch64.rpm pigsty 1.0.5 835.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_strict_15-1.0.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb pigsty 1.0.5 593.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb pigsty 1.0.5 517.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb pigsty 1.0.5 593.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb pigsty 1.0.5 517.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb pigsty 1.0.5 661.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb pigsty 1.0.5 611.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~noble_amd64.deb pigsty 1.0.5 653.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~noble_arm64.deb pigsty 1.0.5 604.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb pigsty 1.0.5 649.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-strict postgresql-15-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb pigsty 1.0.5 602.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-strict/postgresql-15-pg-strict_1.0.5-4PGSTY~resolute_arm64.deb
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
shared_preload_libraries = 'pg_strict';
```


**Create Extension**:

```sql
CREATE EXTENSION pg_strict;
```




## Usage

Source: [README](https://github.com/spa5k/pg_strict/blob/master/README.md), [Release v1.0.5](https://github.com/spa5k/pg_strict/releases/tag/v1.0.5), [API source](https://github.com/spa5k/pg_strict/blob/master/src/api.rs)

`pg_strict` blocks or warns on `UPDATE` and `DELETE` statements that omit a `WHERE` clause. It installs a `post_parse_analyze_hook`, so it must be loaded from `shared_preload_libraries`.

### Required setup

```sql
-- postgresql.conf
shared_preload_libraries = 'pg_strict'

CREATE EXTENSION pg_strict;
```

### GUCs

- `pg_strict.require_where_on_update`
- `pg_strict.require_where_on_delete`

Each setting supports `off`, `warn`, and `on`.

```sql
SET pg_strict.require_where_on_update = 'on';
SET pg_strict.require_where_on_delete = 'warn';
```

### Helper functions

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

- `pg_strict_set_update_mode(mode)` and `pg_strict_set_delete_mode(mode)` provide generic mode setters.
- `SET LOCAL` works for one-off bulk operations inside a transaction.

### Caveats

- Enforcement is presence-based, not intent-based: any non-null `WHERE` clause satisfies the rule.
- Only `UPDATE` and `DELETE` are checked.
- Current upstream release is `1.0.5`; upstream documents PostgreSQL 13 through 18, while the Pigsty package row in `db/extension.csv` covers PostgreSQL 14 through 18.
- The Pigsty note about `pgrx` 0.17.0 is packaging/build metadata, not a documented user-facing feature change.
