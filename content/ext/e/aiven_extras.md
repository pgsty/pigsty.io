---
title: "aiven_extras"
linkTitle: "aiven_extras"
description: "Aiven PostgreSQL extras for non-superuser access to selected database features."
weight: 7015
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/aiven/aiven-extras">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">aiven/aiven-extras</div>
    <div class="ext-card__desc">https://github.com/aiven/aiven-extras</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/aiven-extras-1.1.22.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">aiven-extras-1.1.22.tar.gz</div>
    <div class="ext-card__desc">aiven-extras-1.1.22.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`aiven_extras`**](/ext/e/aiven_extras) | `1.1.22` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7015  | [**`aiven_extras`**](/ext/e/aiven_extras) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `aiven_extras` |
{.ext-table .wide .expand}

| **Related** | [`supautils`](/ext/e/supautils) [`set_user`](/ext/e/set_user) [`pg_permissions`](/ext/e/pg_permissions) [`auto_explain`](/ext/e/auto_explain) [`pglogical`](/ext/e/pglogical) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires dblink library.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.22` | {{< pgvers "18,17,16,15" >}} | `aiven_extras` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.22` | {{< pgvers "18,17,16,15" >}} | `aiven_extras_$v` | `postgresql$v-contrib` |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.22` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-aiven-extras` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| el9.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| el10.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| el10.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d12.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d12.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d13.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| d13.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u22.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u22.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u24.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u24.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u26.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
| u26.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 | AVAIL PIGSTY 1.1.22 1 |
@ el9.x86_64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/aiven_extras_18-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/aiven_extras_18-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/aiven_extras_18-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 aiven_extras_18 aiven_extras_18-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/aiven_extras_18-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-aiven-extras postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-18-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/aiven_extras_17-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/aiven_extras_17-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/aiven_extras_17-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 aiven_extras_17 aiven_extras_17-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/aiven_extras_17-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 20.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 20.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-aiven-extras postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-17-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/aiven_extras_16-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/aiven_extras_16-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/aiven_extras_16-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 aiven_extras_16 aiven_extras_16-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/aiven_extras_16-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-aiven-extras postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-16-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
@ el9.x86_64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el9.x86_64.rpm pigsty 1.1.22 32.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/aiven_extras_15-1.1.22-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el9.aarch64.rpm pigsty 1.1.22 32.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/aiven_extras_15-1.1.22-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el10.x86_64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/aiven_extras_15-1.1.22-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 aiven_extras_15 aiven_extras_15-1.1.22-1PGSTY.el10.aarch64.rpm pigsty 1.1.22 32.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/aiven_extras_15-1.1.22-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb pigsty 1.1.22 16.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb pigsty 1.1.22 16.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb pigsty 1.1.22 19.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb pigsty 1.1.22 17.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-aiven-extras postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb pigsty 1.1.22 17.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/a/aiven-extras/postgresql-15-aiven-extras_1.1.22-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `aiven_extras` using `pig build`:

```bash
pig build pkg aiven_extras         # build RPM / DEB packages
```


## Install

You can install `aiven_extras` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install aiven_extras
```

```bash {tab="pig" value="pig"}
pig ext install -y aiven_extras -v 18  # PG 18
pig ext install -y aiven_extras -v 17  # PG 17
pig ext install -y aiven_extras -v 16  # PG 16
pig ext install -y aiven_extras -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y aiven_extras_18       # PG 18
dnf install -y aiven_extras_17       # PG 17
dnf install -y aiven_extras_16       # PG 16
dnf install -y aiven_extras_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-aiven-extras   # PG 18
apt install -y postgresql-17-aiven-extras   # PG 17
apt install -y postgresql-16-aiven-extras   # PG 16
apt install -y postgresql-15-aiven-extras   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "aiven_extras";
```

## Usage

Sources:

- [Aiven Extras README for 1.1.22](https://github.com/aiven/aiven-extras/blob/1.1.22/README.md)
- [Control template for 1.1.22](https://github.com/aiven/aiven-extras/blob/1.1.22/aiven_extras.control.in)
- [Build version for 1.1.22](https://github.com/aiven/aiven-extras/blob/1.1.22/Makefile)
- [Installation SQL and default privileges](https://github.com/aiven/aiven-extras/blob/1.1.22/sql/aiven_extras.sql)

`aiven_extras` is an Aiven-maintained collection of narrowly scoped wrappers for operations that normally require elevated PostgreSQL privileges. After a privileged operator installs it, eligible non-superusers can administer selected logical-replication objects, configure session-local `auto_explain`, adjust selected pgaudit settings, and run controlled dblink operations. It installs into the fixed `aiven_extras` schema and does not grant general superuser access.

### Logical Replication Workflow

Installation requires the server-side `dblink` library. Use a role with `REPLICATION` for the replication connection to the publisher. Qualify table names with their schemas and restrict wrapper grants to the roles that need them.

```sql
CREATE EXTENSION aiven_extras;

SELECT aiven_extras.pg_create_publication(
  'pub1', 'INSERT,UPDATE', 'public.foo', 'public.bar'
);

SELECT * FROM aiven_extras.pg_list_all_subscriptions();
```

The replication surface includes `pg_create_publication`, `pg_create_publication_for_all_tables`, `pg_create_subscription`, `pg_drop_subscription`, `pg_alter_subscription_enable`, `pg_alter_subscription_disable`, `pg_alter_subscription_refresh_publication`, `pg_list_all_subscriptions`, and `pg_stat_replication_list`. Subscription creation still performs network and replication-slot work; it is not made transactional by the wrapper.

### Session Diagnostics

`auto_explain_load` loads `auto_explain` for the current session. The `set_auto_explain_*` family then changes that session's settings only.

```sql
SELECT aiven_extras.auto_explain_load();
SELECT aiven_extras.set_auto_explain_log_min_duration('2000');
SELECT aiven_extras.set_auto_explain_log_analyze('on');
```

Other exposed helpers include `claim_public_schema_ownership`, `dblink_record_execute`, `dblink_slot_create_or_drop`, `explain_statement`, `session_replication_role`, `set_pgaudit_parameter`, and `set_pgaudit_role_parameter`.

### Operational Notes

- On a fresh install of `1.1.22` on PostgreSQL 15–18, `PUBLIC` has schema `USAGE` but cannot execute any `SECURITY DEFINER` function, including `auto_explain_load` and `pg_list_all_subscriptions`. Grant execution per function as needed.
- On PostgreSQL 15 this restriction also covers the wrappers for creating, enabling and disabling subscriptions. On PostgreSQL 16–18 those three wrappers are executable by default and run as `SECURITY INVOKER`, so the caller needs the underlying privileges. Prefer native `CREATE SUBSCRIPTION`.
- Subscription connection strings can contain credentials. Keep them out of logs, query history, and error-reporting pipelines, and prefer provider-supported secret handling.
- Enabling plan analysis can add execution overhead and expose query text or values in logs. Use `auto_explain` selectively, especially with analysis enabled.
