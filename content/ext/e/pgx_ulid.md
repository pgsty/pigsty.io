---
title: "pgx_ulid"
linkTitle: "pgx_ulid"
description: "ulid type and methods"
weight: 4510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pksunkara/pgx_ulid">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pksunkara/pgx_ulid</div>
    <div class="ext-card__desc">https://github.com/pksunkara/pgx_ulid</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgx_ulid-0.3.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgx_ulid-0.3.1.tar.gz</div>
    <div class="ext-card__desc">pgx_ulid-0.3.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgx_ulid`**](/ext/e/pgx_ulid) | `0.3.1` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4510  | [**`pgx_ulid`**](/ext/e/pgx_ulid) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_uuidv7`](/ext/e/pg_uuidv7) [`sequential_uuids`](/ext/e/sequential_uuids) [`snowflake`](/ext/e/snowflake) [`pg_idkit`](/ext/e/pg_idkit) [`pg_uuid_v8`](/ext/e/pg_uuid_v8) [`uuid-ossp`](/ext/e/uuid-ossp) [`typeid`](/ext/e/typeid) [`permuteseq`](/ext/e/permuteseq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Only monotonic generation requires preload.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.1` | {{< pgvers "19,18,17,16,15" >}} | `pgx_ulid` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.1` | {{< pgvers "19,18,17,16,15" >}} | `pgx_ulid_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgx-ulid` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el9.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el10.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el10.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d12.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
@ el9.x86_64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 263.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgx_ulid_19-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 253.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgx_ulid_19-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 263.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgx_ulid_19-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 254.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgx_ulid_19-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 213.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 189.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 213.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 189.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 234.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 220.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 232.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 220.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 231.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 219.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 254.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgx_ulid_18-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 233.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgx_ulid_18-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 259.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgx_ulid_18-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 250.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgx_ulid_18-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 260.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgx_ulid_18-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 251.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgx_ulid_18-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 211.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 187.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 211.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 187.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 231.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 218.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 229.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 217.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 228.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 217.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 250.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgx_ulid_17-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 230.3KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgx_ulid_17-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 256.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgx_ulid_17-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 247.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgx_ulid_17-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 256.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgx_ulid_17-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 247.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgx_ulid_17-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 209.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 185.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 209.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 185.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 228.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 215.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 226.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 214.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 225.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 214.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 249.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgx_ulid_16-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 228.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgx_ulid_16-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 254.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgx_ulid_16-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 245.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgx_ulid_16-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 254.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgx_ulid_16-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 245.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgx_ulid_16-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 207.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 184.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 208.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 185.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 227.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 214.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 225.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 213.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 224.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 213.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgx_ulid_15-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 223.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgx_ulid_15-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 249.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgx_ulid_15-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 239.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgx_ulid_15-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 249.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgx_ulid_15-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 240.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgx_ulid_15-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 204.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 181.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 204.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 182.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 223.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 211.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 221.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 209.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 220.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 209.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgx_ulid` using `pig build`:

```bash
pig build pkg pgx_ulid         # build RPM / DEB packages
```


## Install

You can install `pgx_ulid` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgx_ulid
```

```bash {tab="pig" value="pig"}
pig ext install -y pgx_ulid -v 19  # PG 19
pig ext install -y pgx_ulid -v 18  # PG 18
pig ext install -y pgx_ulid -v 17  # PG 17
pig ext install -y pgx_ulid -v 16  # PG 16
pig ext install -y pgx_ulid -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgx_ulid_19       # PG 19
dnf install -y pgx_ulid_18       # PG 18
dnf install -y pgx_ulid_17       # PG 17
dnf install -y pgx_ulid_16       # PG 16
dnf install -y pgx_ulid_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgx-ulid   # PG 19
apt install -y postgresql-18-pgx-ulid   # PG 18
apt install -y postgresql-17-pgx-ulid   # PG 17
apt install -y postgresql-16-pgx-ulid   # PG 16
apt install -y postgresql-15-pgx-ulid   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgx_ulid";
```

## Usage

Sources:

- [Upgrade SQL](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/sql/pgx_ulid--0.3.0--0.3.1.sql)

- [README.md](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/README.md)
- [pgx_ulid.control](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/pgx_ulid.control)
- [Cargo.toml](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/Cargo.toml)
- [LICENSE](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/LICENSE)

`pgx_ulid` 0.3.1 provides a binary `ulid` type, generators and casts to and from `timestamp` and `uuid`. The tag uses pgrx 0.20.1 and offers PostgreSQL 15–19 build features. The control file establishes the canonical extension name even though one README example uses the shorter name ulid.

### Generate and Query IDs

```sql
CREATE EXTENSION pgx_ulid;
SELECT gen_ulid();
CREATE TABLE users (
  id ulid NOT NULL DEFAULT gen_ulid() PRIMARY KEY,
  name text NOT NULL
);
ALTER TABLE users
ADD COLUMN created_at timestamp GENERATED ALWAYS AS (id::timestamp) STORED;
SELECT * FROM users
WHERE id BETWEEN '2023-09-15'::timestamp::ulid
            AND '2023-09-16'::timestamp::ulid;
```

Installation requires a superuser. Ordinary generation and casts do not need preload. Casting a timestamp to ULID creates a zero-filled value with the timestamp prefix; choose interval boundaries appropriate to the application's query.

### Monotonic Generation

Only the monotonic generator requires shared memory. Preserve other preload entries, add the library and restart:

```ini
shared_preload_libraries = 'pgx_ulid'
```

```sql
SELECT gen_monotonic_ulid();
```

`gen_monotonic_ulid()` uses shared memory and an LWLock to retain the last generated value. It can raise an error on overflow. This is an instance-local generator, not a cross-cluster ordering guarantee. Installing another binary version is separate from migrating an existing database; inspect the available extension update paths before changing SQL objects.

### Version 0.3.1

The release adds an implicit cast from exactly 16 bytes to `ulid`; invalid lengths raise an error. Generators and min/max aggregates are now declared parallel safe, and the B-tree operator family enables index deduplication. After installing matching files and replacing sessions that loaded the old library, apply the supplied SQL update; preloaded instances require a restart.

```sql
ALTER EXTENSION pgx_ulid UPDATE TO '0.3.1';
SELECT decode('0186cb6525d781da815c7e25a6bfe7db', 'hex')::ulid;
```

The tag includes both 0.2.3-to-0.3.0 and 0.3.0-to-0.3.1 update scripts. Verify that the installed package includes the required path before updating an older database.
