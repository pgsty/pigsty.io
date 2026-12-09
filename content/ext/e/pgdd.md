---
title: "pgdd"
linkTitle: "pgdd"
description: "Introspect pg data dictionary via standard SQL"
weight: 5130
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/rustprooflabs/pgdd">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">rustprooflabs/pgdd</div>
    <div class="ext-card__desc">https://github.com/rustprooflabs/pgdd</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgdd-0.6.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgdd-0.6.1.tar.gz</div>
    <div class="ext-card__desc">pgdd-0.6.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgdd`**](/ext/e/pgdd) | `0.6.1` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5130  | [**`pgdd`**](/ext/e/pgdd) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `dd` |
{.ext-table .wide .expand}

| **Related** | [`ddlx`](/ext/e/ddlx) [`pg_readme`](/ext/e/pg_readme) [`meta`](/ext/e/meta) [`pg_catcheck`](/ext/e/pg_catcheck) [`pg_checksums`](/ext/e/pg_checksums) [`pg_render`](/ext/e/pg_render) [`pg_get_functiondef`](/ext/e/pg_get_functiondef) [`amcheck`](/ext/e/amcheck) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`schedoc`](/ext/e/schedoc) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.6.1` | {{< pgvers "19,18,17,16,15" >}} | `pgdd` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.6.1` | {{< pgvers "19,18,17,16,15" >}} | `pgdd_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.6.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgdd` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| el9.aarch64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| el10.x86_64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| el10.aarch64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| d12.x86_64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 | AVAIL PIGSTY 0.6.1 1 |
@ el9.x86_64 19 pgdd_19 pgdd_19-0.6.1-4PGSTY.el9.x86_64.rpm pigsty 0.6.1 880.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgdd_19-0.6.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgdd_19 pgdd_19-0.6.1-4PGSTY.el9.aarch64.rpm pigsty 0.6.1 846.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgdd_19-0.6.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgdd_19 pgdd_19-0.6.1-4PGSTY.el10.x86_64.rpm pigsty 0.6.1 881.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgdd_19-0.6.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgdd_19 pgdd_19-0.6.1-4PGSTY.el10.aarch64.rpm pigsty 0.6.1 848.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgdd_19-0.6.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb pigsty 0.6.1 592.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb pigsty 0.6.1 518.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~trixie_amd64.deb pigsty 0.6.1 593.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~trixie_arm64.deb pigsty 0.6.1 518.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~jammy_amd64.deb pigsty 0.6.1 659.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~jammy_arm64.deb pigsty 0.6.1 613.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~noble_amd64.deb pigsty 0.6.1 657.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~noble_arm64.deb pigsty 0.6.1 605.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~resolute_amd64.deb pigsty 0.6.1 648.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgdd postgresql-19-pgdd_0.6.1-4PGSTY~resolute_arm64.deb pigsty 0.6.1 604.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-19-pgdd_0.6.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgdd_18 pgdd_18-0.6.1-3PIGSTY.el8.x86_64.rpm pigsty 0.6.1 846.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgdd_18-0.6.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgdd_18 pgdd_18-0.6.1-3PIGSTY.el8.aarch64.rpm pigsty 0.6.1 756.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgdd_18-0.6.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgdd_18 pgdd_18-0.6.1-4PGSTY.el9.x86_64.rpm pigsty 0.6.1 874.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgdd_18-0.6.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgdd_18 pgdd_18-0.6.1-4PGSTY.el9.aarch64.rpm pigsty 0.6.1 841.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgdd_18-0.6.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgdd_18 pgdd_18-0.6.1-4PGSTY.el10.x86_64.rpm pigsty 0.6.1 874.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgdd_18-0.6.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgdd_18 pgdd_18-0.6.1-4PGSTY.el10.aarch64.rpm pigsty 0.6.1 842.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgdd_18-0.6.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb pigsty 0.6.1 590.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb pigsty 0.6.1 515.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~trixie_amd64.deb pigsty 0.6.1 590.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~trixie_arm64.deb pigsty 0.6.1 516.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~jammy_amd64.deb pigsty 0.6.1 657.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~jammy_arm64.deb pigsty 0.6.1 611.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~noble_amd64.deb pigsty 0.6.1 655.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~noble_arm64.deb pigsty 0.6.1 604.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~resolute_amd64.deb pigsty 0.6.1 646.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgdd postgresql-18-pgdd_0.6.1-4PGSTY~resolute_arm64.deb pigsty 0.6.1 602.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-18-pgdd_0.6.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgdd_17 pgdd_17-0.6.1-3PIGSTY.el8.x86_64.rpm pigsty 0.6.1 843.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgdd_17-0.6.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgdd_17 pgdd_17-0.6.1-3PIGSTY.el8.aarch64.rpm pigsty 0.6.1 754.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgdd_17-0.6.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgdd_17 pgdd_17-0.6.1-4PGSTY.el9.x86_64.rpm pigsty 0.6.1 870.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgdd_17-0.6.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgdd_17 pgdd_17-0.6.1-4PGSTY.el9.aarch64.rpm pigsty 0.6.1 834.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgdd_17-0.6.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgdd_17 pgdd_17-0.6.1-4PGSTY.el10.x86_64.rpm pigsty 0.6.1 869.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgdd_17-0.6.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgdd_17 pgdd_17-0.6.1-4PGSTY.el10.aarch64.rpm pigsty 0.6.1 835.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgdd_17-0.6.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb pigsty 0.6.1 588.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb pigsty 0.6.1 513.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~trixie_amd64.deb pigsty 0.6.1 588.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~trixie_arm64.deb pigsty 0.6.1 514.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~jammy_amd64.deb pigsty 0.6.1 655.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~jammy_arm64.deb pigsty 0.6.1 608.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~noble_amd64.deb pigsty 0.6.1 646.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~noble_arm64.deb pigsty 0.6.1 600.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~resolute_amd64.deb pigsty 0.6.1 643.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgdd postgresql-17-pgdd_0.6.1-4PGSTY~resolute_arm64.deb pigsty 0.6.1 598.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-17-pgdd_0.6.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgdd_16 pgdd_16-0.6.1-3PIGSTY.el8.x86_64.rpm pigsty 0.6.1 841.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgdd_16-0.6.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgdd_16 pgdd_16-0.6.1-3PIGSTY.el8.aarch64.rpm pigsty 0.6.1 752.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgdd_16-0.6.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgdd_16 pgdd_16-0.6.1-4PGSTY.el9.x86_64.rpm pigsty 0.6.1 865.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgdd_16-0.6.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgdd_16 pgdd_16-0.6.1-4PGSTY.el9.aarch64.rpm pigsty 0.6.1 834.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgdd_16-0.6.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgdd_16 pgdd_16-0.6.1-4PGSTY.el10.x86_64.rpm pigsty 0.6.1 866.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgdd_16-0.6.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgdd_16 pgdd_16-0.6.1-4PGSTY.el10.aarch64.rpm pigsty 0.6.1 834.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgdd_16-0.6.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb pigsty 0.6.1 586.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb pigsty 0.6.1 513.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~trixie_amd64.deb pigsty 0.6.1 587.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~trixie_arm64.deb pigsty 0.6.1 513.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~jammy_amd64.deb pigsty 0.6.1 654.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~jammy_arm64.deb pigsty 0.6.1 608.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~noble_amd64.deb pigsty 0.6.1 645.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~noble_arm64.deb pigsty 0.6.1 599.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~resolute_amd64.deb pigsty 0.6.1 642.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgdd postgresql-16-pgdd_0.6.1-4PGSTY~resolute_arm64.deb pigsty 0.6.1 597.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-16-pgdd_0.6.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgdd_15 pgdd_15-0.6.1-3PIGSTY.el8.x86_64.rpm pigsty 0.6.1 831.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgdd_15-0.6.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgdd_15 pgdd_15-0.6.1-3PIGSTY.el8.aarch64.rpm pigsty 0.6.1 743.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgdd_15-0.6.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgdd_15 pgdd_15-0.6.1-4PGSTY.el9.x86_64.rpm pigsty 0.6.1 859.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgdd_15-0.6.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgdd_15 pgdd_15-0.6.1-4PGSTY.el9.aarch64.rpm pigsty 0.6.1 826.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgdd_15-0.6.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgdd_15 pgdd_15-0.6.1-4PGSTY.el10.x86_64.rpm pigsty 0.6.1 861.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgdd_15-0.6.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgdd_15 pgdd_15-0.6.1-4PGSTY.el10.aarch64.rpm pigsty 0.6.1 826.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgdd_15-0.6.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb pigsty 0.6.1 584.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb pigsty 0.6.1 511.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~trixie_amd64.deb pigsty 0.6.1 584.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~trixie_arm64.deb pigsty 0.6.1 512.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~jammy_amd64.deb pigsty 0.6.1 650.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~jammy_arm64.deb pigsty 0.6.1 605.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~noble_amd64.deb pigsty 0.6.1 640.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~noble_arm64.deb pigsty 0.6.1 595.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~resolute_amd64.deb pigsty 0.6.1 639.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgdd postgresql-15-pgdd_0.6.1-4PGSTY~resolute_arm64.deb pigsty 0.6.1 593.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgdd/postgresql-15-pgdd_0.6.1-4PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgdd` using `pig build`:

```bash
pig build pkg pgdd         # build RPM / DEB packages
```


## Install

You can install `pgdd` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgdd
```

```bash {tab="pig" value="pig"}
pig ext install -y pgdd -v 19  # PG 19
pig ext install -y pgdd -v 18  # PG 18
pig ext install -y pgdd -v 17  # PG 17
pig ext install -y pgdd -v 16  # PG 16
pig ext install -y pgdd -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgdd_19       # PG 19
dnf install -y pgdd_18       # PG 18
dnf install -y pgdd_17       # PG 17
dnf install -y pgdd_16       # PG 16
dnf install -y pgdd_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgdd   # PG 19
apt install -y postgresql-18-pgdd   # PG 18
apt install -y postgresql-17-pgdd   # PG 17
apt install -y postgresql-16-pgdd   # PG 16
apt install -y postgresql-15-pgdd   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgdd";
```




## Usage

> [pgdd: Introspect pg data dictionary via standard SQL](https://github.com/rustprooflabs/pgdd)

PgDD provides data dictionary views in the `dd` schema for introspecting database objects via standard SQL.

### Database Overview

```sql
SELECT * FROM dd.database;
```

Returns: `db_name`, `db_size`, `schema_count`, `table_count`, `size_in_tables`, `view_count`, `size_in_views`, `extension_count`.

### Schemas

```sql
SELECT s_name, table_count, view_count, function_count, size_plus_indexes, description
  FROM dd.schemas;
```

### Tables

```sql
SELECT t_name, size_pretty, rows, bytes_per_row
  FROM dd.tables
  WHERE s_name = 'public';
```

### Views

```sql
SELECT s_name, v_name, description FROM dd.views;
```

### Columns

```sql
SELECT source_type, s_name, t_name, c_name, data_type
  FROM dd.columns
  WHERE data_type LIKE 'int%';
```

### Functions

```sql
SELECT s_name, f_name, argument_data_types, result_data_types FROM dd.functions;
```

### Partitioned Tables

```sql
SELECT * FROM dd.partition_parents WHERE s_name = 'public';
SELECT * FROM dd.partition_children WHERE s_name = 'public';
```

The `partition_parents` view shows aggregate partition stats (count, total size, total rows). The `partition_children` view shows per-partition details with percentage calculations against the parent.

System objects are excluded by default. To include them, query the underlying functions directly: `SELECT * FROM dd.tables() WHERE system_object;`
