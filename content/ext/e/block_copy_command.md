---
title: "block_copy_command"
linkTitle: "block_copy_command"
description: "Block COPY commands via a configurable ProcessUtility hook"
weight: 7440
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/rustwizard/block_copy_command">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">rustwizard/block_copy_command</div>
    <div class="ext-card__desc">https://github.com/rustwizard/block_copy_command</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/block_copy_command-0.1.5.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">block_copy_command-0.1.5.tar.gz</div>
    <div class="ext-card__desc">block_copy_command-0.1.5.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`block_copy_command`**](/ext/e/block_copy_command) | `0.1.5` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7440  | [**`block_copy_command`**](/ext/e/block_copy_command) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_command_fw`](/ext/e/pg_command_fw) [`noset`](/ext/e/noset) [`safeupdate`](/ext/e/safeupdate) [`pg_kpart`](/ext/e/pg_kpart) [`pgextwlist`](/ext/e/pgextwlist) [`supautils`](/ext/e/supautils) [`pg_strict`](/ext/e/pg_strict) [`plan_filter`](/ext/e/plan_filter) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires shared_preload_libraries = block_copy_command.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.5` | {{< pgvers "19,18,17,16,15" >}} | `block_copy_command` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.5` | {{< pgvers "19,18,17,16,15" >}} | `block_copy_command_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-block-copy-command` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el9.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el9.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el10.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| el10.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d12.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d12.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d13.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| d13.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u22.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u22.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u24.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u24.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u26.x86_64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
| u26.aarch64 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 | AVAIL PIGSTY 0.1.5 1 |
@ el9.x86_64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 885.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/block_copy_command_19-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 857.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/block_copy_command_19-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 886.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/block_copy_command_19-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 block_copy_command_19 block_copy_command_19-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 856.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/block_copy_command_19-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 595.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 520.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 595.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 520.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 663.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 615.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 653.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 607.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 651.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-block-copy-command postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 606.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-19-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 block_copy_command_18 block_copy_command_18-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 857.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/block_copy_command_18-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 block_copy_command_18 block_copy_command_18-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 771.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/block_copy_command_18-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 880.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/block_copy_command_18-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 850.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/block_copy_command_18-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 881.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/block_copy_command_18-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 block_copy_command_18 block_copy_command_18-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 850.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/block_copy_command_18-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 592.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 517.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 593.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 518.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 660.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 613.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 652.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 606.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 648.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-block-copy-command postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 603.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-18-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 block_copy_command_17 block_copy_command_17-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 854.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/block_copy_command_17-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 block_copy_command_17 block_copy_command_17-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 767.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/block_copy_command_17-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 876.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/block_copy_command_17-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 846.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/block_copy_command_17-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 876.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/block_copy_command_17-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 block_copy_command_17 block_copy_command_17-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 848.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/block_copy_command_17-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 589.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 517.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 589.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 516.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 656.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 611.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 649.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 604.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 645.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-block-copy-command postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 601.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-17-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 block_copy_command_16 block_copy_command_16-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 854.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/block_copy_command_16-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 block_copy_command_16 block_copy_command_16-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 766.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/block_copy_command_16-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 874.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/block_copy_command_16-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 844.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/block_copy_command_16-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 873.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/block_copy_command_16-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 block_copy_command_16 block_copy_command_16-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 844.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/block_copy_command_16-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 589.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 515.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 589.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 515.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 657.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 609.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 647.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 602.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 644.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-block-copy-command postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 599.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-16-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 block_copy_command_15 block_copy_command_15-0.1.5-3PIGSTY.el8.x86_64.rpm pigsty 0.1.5 843.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/block_copy_command_15-0.1.5-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 block_copy_command_15 block_copy_command_15-0.1.5-3PIGSTY.el8.aarch64.rpm pigsty 0.1.5 757.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/block_copy_command_15-0.1.5-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el9.x86_64.rpm pigsty 0.1.5 866.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/block_copy_command_15-0.1.5-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el9.aarch64.rpm pigsty 0.1.5 836.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/block_copy_command_15-0.1.5-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el10.x86_64.rpm pigsty 0.1.5 867.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/block_copy_command_15-0.1.5-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 block_copy_command_15 block_copy_command_15-0.1.5-4PGSTY.el10.aarch64.rpm pigsty 0.1.5 836.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/block_copy_command_15-0.1.5-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb pigsty 0.1.5 586.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb pigsty 0.1.5 512.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb pigsty 0.1.5 586.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb pigsty 0.1.5 512.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb pigsty 0.1.5 654.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb pigsty 0.1.5 607.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb pigsty 0.1.5 644.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb pigsty 0.1.5 598.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb pigsty 0.1.5 640.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-block-copy-command postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb pigsty 0.1.5 596.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/block-copy-command/postgresql-15-block-copy-command_0.1.5-4PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `block_copy_command` using `pig build`:

```bash
pig build pkg block_copy_command         # build RPM / DEB packages
```


## Install

You can install `block_copy_command` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install block_copy_command
```

```bash {tab="pig" value="pig"}
pig ext install -y block_copy_command -v 19  # PG 19
pig ext install -y block_copy_command -v 18  # PG 18
pig ext install -y block_copy_command -v 17  # PG 17
pig ext install -y block_copy_command -v 16  # PG 16
pig ext install -y block_copy_command -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y block_copy_command_19       # PG 19
dnf install -y block_copy_command_18       # PG 18
dnf install -y block_copy_command_17       # PG 17
dnf install -y block_copy_command_16       # PG 16
dnf install -y block_copy_command_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-block-copy-command   # PG 19
apt install -y postgresql-18-block-copy-command   # PG 18
apt install -y postgresql-17-block-copy-command   # PG 17
apt install -y postgresql-16-block-copy-command   # PG 16
apt install -y postgresql-15-block-copy-command   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'block_copy_command'
```


**Create Extension**:

```sql
CREATE EXTENSION "block_copy_command";
```




## Usage

- Source: [README](https://github.com/rustwizard/block_copy_command/blob/master/README.md)

`block_copy_command` installs a `ProcessUtility` hook that intercepts `COPY` statements. The hook is cluster-wide once the library is loaded, while `CREATE EXTENSION` only registers metadata in a database.

### Enable It

```conf
shared_preload_libraries = 'block_copy_command'
```

```sql
CREATE EXTENSION block_copy_command;
```

### Blocking Rules

By default, non-superusers cannot run `COPY TO` or `COPY FROM`:

```sql
COPY my_table TO STDOUT;
COPY my_table FROM STDIN;
COPY (SELECT * FROM my_table) TO '/tmp/out.csv';
```

Priority is documented as:

- `block_copy_command.blocked_roles`: always blocked, even superusers.
- `block_copy_command.block_program = on`: blocks `COPY ... PROGRAM` for everyone.
- `block_copy_command.enabled = off`: allows `COPY` for roles not in `blocked_roles`.
- Superusers otherwise bypass direction blocking.
- `block_copy_command.block_to` and `block_copy_command.block_from` control export/import blocking for non-superusers.

### Main Settings

- `block_copy_command.enabled`: master switch for non-superuser blocking.
- `block_copy_command.block_to`: block `COPY TO`.
- `block_copy_command.block_from`: block `COPY FROM`.
- `block_copy_command.block_program`: block `COPY TO/FROM PROGRAM` for all users.
- `block_copy_command.hint`: append a custom `HINT` to blocked-command errors.
- `block_copy_command.blocked_roles`: comma-separated always-blocked roles.
- `block_copy_command.audit_log_enabled`: write intercepted events to the audit table.

### Audit And Caveats

Allowed and blocked attempts are intercepted, and the extension defines `block_copy_command.audit_log` plus server-log entries for blocked events. The README notes one important caveat: blocked audit rows are inserted before the error is raised, so they are rolled back with the transaction. In practice, PostgreSQL server logs are the authoritative record for blocked `COPY` attempts.
