---
title: "jsonb_plruby"
linkTitle: "jsonb_plruby"
description: "Transform between jsonb and native Ruby data for PL/Ruby"
weight: 3161
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/commandprompt/plruby">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">commandprompt/plruby</div>
    <div class="ext-card__desc">https://github.com/commandprompt/plruby</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/plruby-2.5.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">plruby-2.5.0.tar.gz</div>
    <div class="ext-card__desc">plruby-2.5.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`plruby`**](/ext/e/plruby) | `1.0` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3160  | [**`plruby`**](/ext/e/plruby) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
| 3161  | [**`jsonb_plruby`**](/ext/e/jsonb_plruby) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 3162  | [**`hstore_plruby`**](/ext/e/hstore_plruby) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 3163  | [**`ltree_plruby`**](/ext/e/ltree_plruby) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`plruby`](/ext/e/plruby) [`plruby`](/ext/e/plruby) [`hstore_plruby`](/ext/e/hstore_plruby) [`ltree_plruby`](/ext/e/ltree_plruby) [`jsonb_plperl`](/ext/e/jsonb_plperl) [`jsonb_plpython3u`](/ext/e/jsonb_plpython3u) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Extension control default_version is 1.0; shipped in the PL/Ruby 2.5.0 package.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0` | {{< pgvers "18,17,16,15" >}} | `plruby` | `plruby` |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.5.0` | {{< pgvers "18,17,16,15" >}} | `plruby_$v` | `ruby-libs` |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.5.0` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-plruby` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el9.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el9.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el10.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| el10.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d12.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d12.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d13.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d13.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u22.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u22.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u24.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u24.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u26.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u26.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
@ el8.x86_64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.8KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/plruby_18-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 136.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/plruby_18-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/plruby_18-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 143.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/plruby_18-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/plruby_18-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 plruby_18 plruby_18-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 139.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/plruby_18-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 122.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 119.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 136.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 134.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 128.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 126.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-plruby postgresql-18-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 124.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-18-plruby_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/plruby_17-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 136.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/plruby_17-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/plruby_17-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 143.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/plruby_17-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/plruby_17-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 plruby_17 plruby_17-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 138.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/plruby_17-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 121.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 119.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 154.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 151.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 127.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 125.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-plruby postgresql-17-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 124.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-17-plruby_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/plruby_16-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 136.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/plruby_16-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/plruby_16-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 143.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/plruby_16-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/plruby_16-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 plruby_16 plruby_16-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 139.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/plruby_16-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 122.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 119.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 153.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 150.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 127.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 125.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-plruby postgresql-16-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 124.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-16-plruby_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el8.x86_64.rpm pigsty 2.5.0 138.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/plruby_15-2.5.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el8.aarch64.rpm pigsty 2.5.0 135.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/plruby_15-2.5.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el9.x86_64.rpm pigsty 2.5.0 145.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/plruby_15-2.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el9.aarch64.rpm pigsty 2.5.0 144.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/plruby_15-2.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el10.x86_64.rpm pigsty 2.5.0 140.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/plruby_15-2.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 plruby_15 plruby_15-2.5.0-1PGSTY.el10.aarch64.rpm pigsty 2.5.0 139.7KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/plruby_15-2.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 124.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 122.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 121.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 118.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 153.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 151.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 129.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 128.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 126.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-plruby postgresql-15-plruby_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 125.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/plruby/postgresql-15-plruby_2.5.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `plruby` using `pig build`:

```bash
pig build pkg plruby         # build RPM / DEB packages
```


## Install

You can install `plruby` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install plruby
```

```bash {tab="pig" value="pig"}
pig ext install -y plruby -v 18  # PG 18
pig ext install -y plruby -v 17  # PG 17
pig ext install -y plruby -v 16  # PG 16
pig ext install -y plruby -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y plruby_18       # PG 18
dnf install -y plruby_17       # PG 17
dnf install -y plruby_16       # PG 16
dnf install -y plruby_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-plruby   # PG 18
apt install -y postgresql-17-plruby   # PG 17
apt install -y postgresql-16-plruby   # PG 16
apt install -y postgresql-15-plruby   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "jsonb_plruby" CASCADE;  -- requires: plruby
```

## Usage

Sources:

- [PL/Ruby v2.5.0 README](https://github.com/commandprompt/plruby/blob/v2.5.0/README.md)
- [jsonb_plruby v1.0 control file](https://github.com/commandprompt/plruby/blob/v2.5.0/jsonb_plruby/jsonb_plruby.control)
- [jsonb_plruby v1.0 extension SQL](https://github.com/commandprompt/plruby/blob/v2.5.0/jsonb_plruby/jsonb_plruby--1.0.sql)

`jsonb_plruby` installs a PostgreSQL transform between `jsonb` and native Ruby values for the `plruby` language. A transformed `jsonb` argument becomes a Ruby `Hash`, `Array`, `String`, `Integer`, `Float`, `true`, `false`, or `nil`; compatible Ruby values can be returned directly as `jsonb`.

### Install and Use the Transform

```sql
CREATE EXTENSION plruby;
CREATE EXTENSION jsonb_plruby;

CREATE FUNCTION ruby_mark_processed(jsonb)
RETURNS jsonb
LANGUAGE plruby
TRANSFORM FOR TYPE jsonb
AS $$
  value = args[0]
  value['processed'] = true
  value
$$;

SELECT ruby_mark_processed('{"id": 42}'::jsonb);
```

The transform is used only by functions that declare `TRANSFORM FOR TYPE jsonb`. Other PL/Ruby functions keep the language's ordinary JSONB conversion behavior.

### Objects and Caveats

- `jsonb_to_plruby(internal)` implements SQL-to-Ruby conversion.
- `plruby_to_jsonb(internal)` implements Ruby-to-SQL conversion.
- The extension version is `1.0`, it requires `plruby`, and it is relocatable.
- Ruby `Hash` keys returned to PostgreSQL must be valid JSON object keys, and numeric/special values must be representable by PostgreSQL `jsonb`. Test nested values and numeric limits explicitly.
- PL/Ruby remains untrusted. Installing this transform does not sandbox Ruby code or reduce the privileges required to create PL/Ruby functions.
