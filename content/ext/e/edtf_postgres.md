---
title: "edtf_postgres"
linkTitle: "edtf_postgres"
description: "EDTF validation, normalization, date bounds, and temporal relations"
weight: 1130
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/monumental-archive/edtf/tree/v2.0.4/crates/edtf-postgres">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">crates/edtf-postgres</div>
    <div class="ext-card__desc">https://github.com/monumental-archive/edtf/tree/v2.0.4/crates/edtf-postgres</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/edtf_postgres-2.0.4.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">edtf_postgres-2.0.4.tar.gz</div>
    <div class="ext-card__desc">edtf_postgres-2.0.4.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`edtf_postgres`**](/ext/e/edtf_postgres) | `2.0.4` | <a class="ext-badge ext-badge--cate time" href="/ext/cate/time">TIME</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1130  | [**`edtf_postgres`**](/ext/e/edtf_postgres) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_when`](/ext/e/pg_when) [`pgcalendar`](/ext/e/pgcalendar) [`pg_rrule`](/ext/e/pg_rrule) [`pg_duration`](/ext/e/pg_duration) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> No SQL upgrade path from 2.0.1 to 2.0.4.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.4` | {{< pgvers "19,18,17,16,15" >}} | `edtf_postgres` | - |
| [**RPM**](/ext/rpm#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.4` | {{< pgvers "19,18,17,16,15" >}} | `edtf_postgres_$v` | - |
| [**DEB**](/ext/deb#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.4` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-edtf-postgres` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el9.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el9.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el10.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el10.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d12.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d12.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d13.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d13.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u22.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u22.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u24.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u24.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u26.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u26.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
@ el9.x86_64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/edtf_postgres_19-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/edtf_postgres_19-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/edtf_postgres_19-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/edtf_postgres_19-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/edtf_postgres_18-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/edtf_postgres_18-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/edtf_postgres_18-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/edtf_postgres_18-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/edtf_postgres_18-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/edtf_postgres_18-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/edtf_postgres_17-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/edtf_postgres_17-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/edtf_postgres_17-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/edtf_postgres_17-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/edtf_postgres_17-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/edtf_postgres_17-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/edtf_postgres_16-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/edtf_postgres_16-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/edtf_postgres_16-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/edtf_postgres_16-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/edtf_postgres_16-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/edtf_postgres_16-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/edtf_postgres_15-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/edtf_postgres_15-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/edtf_postgres_15-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/edtf_postgres_15-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/edtf_postgres_15-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/edtf_postgres_15-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `edtf_postgres` using `pig build`:

```bash
pig build pkg edtf_postgres         # build RPM / DEB packages
```


## Install

You can install `edtf_postgres` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install edtf_postgres
```

```bash {tab="pig" value="pig"}
pig ext install -y edtf_postgres -v 19  # PG 19
pig ext install -y edtf_postgres -v 18  # PG 18
pig ext install -y edtf_postgres -v 17  # PG 17
pig ext install -y edtf_postgres -v 16  # PG 16
pig ext install -y edtf_postgres -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y edtf_postgres_19       # PG 19
dnf install -y edtf_postgres_18       # PG 18
dnf install -y edtf_postgres_17       # PG 17
dnf install -y edtf_postgres_16       # PG 16
dnf install -y edtf_postgres_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-edtf-postgres   # PG 19
apt install -y postgresql-18-edtf-postgres   # PG 18
apt install -y postgresql-17-edtf-postgres   # PG 17
apt install -y postgresql-16-edtf-postgres   # PG 16
apt install -y postgresql-15-edtf-postgres   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "edtf_postgres";
```

## Usage

Sources:

- [2.0.4 extension README](https://github.com/monumental-archive/edtf/blob/v2.0.4/crates/edtf-postgres/README.md)
- [2.0.4 control](https://github.com/monumental-archive/edtf/blob/v2.0.4/crates/edtf-postgres/edtf_postgres.control)
- [Upstream SQL upgrade scripts](https://github.com/monumental-archive/edtf/tree/v2.0.4/crates/edtf-postgres/sql)
- [2.0.4 changelog](https://github.com/monumental-archive/edtf/blob/v2.0.4/CHANGELOG.md)

`edtf_postgres` 2.0.4 validates and normalizes Extended Date/Time Format expressions, calculates date bounds and compares temporal relations for ISO 8601-2:2019 Annex A.

### Enable and Query

Release 2.0.4 supports PostgreSQL 15–19. The extension is trusted and relocatable: a role with database `CREATE` privilege can install it. No preload is required.

```sql
CREATE EXTENSION edtf_postgres;
SELECT edtf_valid('1985-04-12');
SELECT edtf_level('1985-04-12/..');
SELECT edtf_canonical('1985-04-12');
SELECT edtf_min('1985-04'), edtf_max('1985-04');
SELECT edtf_relation('1985', '1986');
```

The SQL interface operates on text and derived dates. It does not introduce a stored EDTF base type. Preserve the original input when qualifiers or uncertainty matter, and use derived bounds only for the intended query semantics.

### Version 2.0 Boundaries

Version 1.3.5 is the final release with PostgreSQL 14 support. In 2.0.0, `edtf_min` and `edtf_max` return negative or positive infinity for bounds outside PostgreSQL's finite date range, replacing the earlier NULL result. Bounds in years at or before zero are corrected. Review application predicates and any stored derived values when adopting the release.

Y-prefixed years with 19 or more digits are rejected. Normalization and interpretation of ambiguous ranges also change in this major release; revalidate representative historical inputs before replacing existing normalized output.

### Upgrading to 2.0.4

Upstream first published the 2.0.1 and 2.0.2 registry changes in 2.0.3, including the fix for unspaced date ranges. Release 2.0.4 updates dependencies. The tagged SQL scripts provide a path from 2.0.0 through 2.0.3 to 2.0.4 and a direct path from 2.0.3. A database already on 2.0.1 or 2.0.2 has no outgoing script to reach 2.0.4.

After installing the new files, inspect the paths available on the server:

```sql
SELECT source, target, path
FROM pg_extension_update_paths('edtf_postgres')
WHERE target = '2.0.4' AND source IN ('2.0.0', '2.0.1', '2.0.2', '2.0.3')
ORDER BY source;
```

Run `ALTER EXTENSION edtf_postgres UPDATE TO '2.0.4'` only when a path exists for the installed version. If none exists, retain dependent objects and plan a supported migration before changing the database.
