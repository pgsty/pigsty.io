---
title: "pg_when"
linkTitle: "pg_when"
description: "Natural language time parsing for PostgreSQL"
weight: 1120
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/frectonz/pg-when">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">frectonz/pg-when</div>
    <div class="ext-card__desc">https://github.com/frectonz/pg-when</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_when-0.1.11.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_when-0.1.11.tar.gz</div>
    <div class="ext-card__desc">pg_when-0.1.11.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_when`**](/ext/e/pg_when) | `0.1.11` | <a class="ext-badge ext-badge--cate time" href="/ext/cate/time">TIME</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1120  | [**`pg_when`**](/ext/e/pg_when) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_cron`](/ext/e/pg_cron) [`pgcalendar`](/ext/e/pgcalendar) [`pg_rrule`](/ext/e/pg_rrule) [`cron_utils`](/ext/e/cron_utils) [`pgagent`](/ext/e/pgagent) [`pg_task`](/ext/e/pg_task) [`pg_dbms_job`](/ext/e/pg_dbms_job) [`pg_duration`](/ext/e/pg_duration) [`pg_bikram_sambat`](/ext/e/pg_bikram_sambat) [`pg_dispatch`](/ext/e/pg_dispatch) [`edtf_postgres`](/ext/e/edtf_postgres) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.11` | {{< pgvers "19,18,17,16,15" >}} | `pg_when` | - |
| [**RPM**](/ext/rpm#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.11` | {{< pgvers "19,18,17,16,15" >}} | `pg_when_$v` | - |
| [**DEB**](/ext/deb#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.11` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-when` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.10 1 | AVAIL PIGSTY 0.1.10 1 | AVAIL PIGSTY 0.1.10 1 | AVAIL PIGSTY 0.1.10 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.10 1 | AVAIL PIGSTY 0.1.10 1 | AVAIL PIGSTY 0.1.10 1 | AVAIL PIGSTY 0.1.10 1 |
| el9.x86_64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| el9.aarch64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| el10.x86_64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| el10.aarch64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| d12.x86_64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| d12.aarch64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| d13.x86_64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| d13.aarch64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| u22.x86_64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| u22.aarch64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| u24.x86_64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| u24.aarch64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| u26.x86_64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
| u26.aarch64 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 | AVAIL PIGSTY 0.1.11 1 |
@ el9.x86_64 19 pg_when_19 pg_when_19-0.1.11-1PGSTY.el9.x86_64.rpm pigsty 0.1.11 1.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_when_19-0.1.11-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_when_19 pg_when_19-0.1.11-1PGSTY.el9.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_when_19-0.1.11-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_when_19 pg_when_19-0.1.11-1PGSTY.el10.x86_64.rpm pigsty 0.1.11 1.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_when_19-0.1.11-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_when_19 pg_when_19-0.1.11-1PGSTY.el10.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_when_19-0.1.11-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb pigsty 0.1.11 815.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb pigsty 0.1.11 723.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~trixie_amd64.deb pigsty 0.1.11 814.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~trixie_arm64.deb pigsty 0.1.11 723.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~jammy_amd64.deb pigsty 0.1.11 904.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~jammy_arm64.deb pigsty 0.1.11 852.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~noble_amd64.deb pigsty 0.1.11 902.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~noble_arm64.deb pigsty 0.1.11 843.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~resolute_amd64.deb pigsty 0.1.11 889.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-when postgresql-19-pg-when_0.1.11-1PGSTY~resolute_arm64.deb pigsty 0.1.11 841.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-19-pg-when_0.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_when_18 pg_when_18-0.1.10-1PGSTY.el8.x86_64.rpm pigsty 0.1.10 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_when_18-0.1.10-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_when_18 pg_when_18-0.1.10-1PGSTY.el8.aarch64.rpm pigsty 0.1.10 973.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_when_18-0.1.10-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_when_18 pg_when_18-0.1.11-1PGSTY.el9.x86_64.rpm pigsty 0.1.11 1.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_when_18-0.1.11-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_when_18 pg_when_18-0.1.11-1PGSTY.el9.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_when_18-0.1.11-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_when_18 pg_when_18-0.1.11-1PGSTY.el10.x86_64.rpm pigsty 0.1.11 1.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_when_18-0.1.11-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_when_18 pg_when_18-0.1.11-1PGSTY.el10.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_when_18-0.1.11-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb pigsty 0.1.11 812.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb pigsty 0.1.11 724.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~trixie_amd64.deb pigsty 0.1.11 813.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~trixie_arm64.deb pigsty 0.1.11 724.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~jammy_amd64.deb pigsty 0.1.11 901.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~jammy_arm64.deb pigsty 0.1.11 850.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~noble_amd64.deb pigsty 0.1.11 895.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~noble_arm64.deb pigsty 0.1.11 842.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~resolute_amd64.deb pigsty 0.1.11 885.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-when postgresql-18-pg-when_0.1.11-1PGSTY~resolute_arm64.deb pigsty 0.1.11 839.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-18-pg-when_0.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_when_17 pg_when_17-0.1.10-1PGSTY.el8.x86_64.rpm pigsty 0.1.10 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_when_17-0.1.10-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_when_17 pg_when_17-0.1.10-1PGSTY.el8.aarch64.rpm pigsty 0.1.10 970.8KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_when_17-0.1.10-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_when_17 pg_when_17-0.1.11-1PGSTY.el9.x86_64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_when_17-0.1.11-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_when_17 pg_when_17-0.1.11-1PGSTY.el9.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_when_17-0.1.11-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_when_17 pg_when_17-0.1.11-1PGSTY.el10.x86_64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_when_17-0.1.11-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_when_17 pg_when_17-0.1.11-1PGSTY.el10.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_when_17-0.1.11-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb pigsty 0.1.11 809.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb pigsty 0.1.11 722.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~trixie_amd64.deb pigsty 0.1.11 810.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~trixie_arm64.deb pigsty 0.1.11 722.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~jammy_amd64.deb pigsty 0.1.11 898.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~jammy_arm64.deb pigsty 0.1.11 849.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~noble_amd64.deb pigsty 0.1.11 894.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~noble_arm64.deb pigsty 0.1.11 840.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~resolute_amd64.deb pigsty 0.1.11 883.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-when postgresql-17-pg-when_0.1.11-1PGSTY~resolute_arm64.deb pigsty 0.1.11 836.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-17-pg-when_0.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_when_16 pg_when_16-0.1.10-1PGSTY.el8.x86_64.rpm pigsty 0.1.10 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_when_16-0.1.10-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_when_16 pg_when_16-0.1.10-1PGSTY.el8.aarch64.rpm pigsty 0.1.10 969.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_when_16-0.1.10-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_when_16 pg_when_16-0.1.11-1PGSTY.el9.x86_64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_when_16-0.1.11-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_when_16 pg_when_16-0.1.11-1PGSTY.el9.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_when_16-0.1.11-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_when_16 pg_when_16-0.1.11-1PGSTY.el10.x86_64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_when_16-0.1.11-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_when_16 pg_when_16-0.1.11-1PGSTY.el10.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_when_16-0.1.11-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb pigsty 0.1.11 808.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb pigsty 0.1.11 719.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~trixie_amd64.deb pigsty 0.1.11 809.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~trixie_arm64.deb pigsty 0.1.11 719.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~jammy_amd64.deb pigsty 0.1.11 897.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~jammy_arm64.deb pigsty 0.1.11 848.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~noble_amd64.deb pigsty 0.1.11 895.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~noble_arm64.deb pigsty 0.1.11 837.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~resolute_amd64.deb pigsty 0.1.11 882.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-when postgresql-16-pg-when_0.1.11-1PGSTY~resolute_arm64.deb pigsty 0.1.11 835.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-16-pg-when_0.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_when_15 pg_when_15-0.1.10-1PGSTY.el8.x86_64.rpm pigsty 0.1.10 1.0MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_when_15-0.1.10-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_when_15 pg_when_15-0.1.10-1PGSTY.el8.aarch64.rpm pigsty 0.1.10 960.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_when_15-0.1.10-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_when_15 pg_when_15-0.1.11-1PGSTY.el9.x86_64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_when_15-0.1.11-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_when_15 pg_when_15-0.1.11-1PGSTY.el9.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_when_15-0.1.11-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_when_15 pg_when_15-0.1.11-1PGSTY.el10.x86_64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_when_15-0.1.11-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_when_15 pg_when_15-0.1.11-1PGSTY.el10.aarch64.rpm pigsty 0.1.11 1.1MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_when_15-0.1.11-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb pigsty 0.1.11 805.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb pigsty 0.1.11 719.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~trixie_amd64.deb pigsty 0.1.11 807.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~trixie_arm64.deb pigsty 0.1.11 719.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~jammy_amd64.deb pigsty 0.1.11 896.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~jammy_arm64.deb pigsty 0.1.11 844.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~noble_amd64.deb pigsty 0.1.11 886.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~noble_arm64.deb pigsty 0.1.11 835.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~resolute_amd64.deb pigsty 0.1.11 879.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-when postgresql-15-pg-when_0.1.11-1PGSTY~resolute_arm64.deb pigsty 0.1.11 832.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-when/postgresql-15-pg-when_0.1.11-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_when` using `pig build`:

```bash
pig build pkg pg_when         # build RPM / DEB packages
```


## Install

You can install `pg_when` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_when
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_when -v 19  # PG 19
pig ext install -y pg_when -v 18  # PG 18
pig ext install -y pg_when -v 17  # PG 17
pig ext install -y pg_when -v 16  # PG 16
pig ext install -y pg_when -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_when_19       # PG 19
dnf install -y pg_when_18       # PG 18
dnf install -y pg_when_17       # PG 17
dnf install -y pg_when_16       # PG 16
dnf install -y pg_when_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-when   # PG 19
apt install -y postgresql-18-pg-when   # PG 18
apt install -y postgresql-17-pg-when   # PG 17
apt install -y postgresql-16-pg-when   # PG 16
apt install -y postgresql-15-pg-when   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_when";
```

## Usage

Sources:

- [pg_when 0.1.11 on PGXN](https://pgxn.org/dist/pg_when/0.1.11/)
- [pg_when 0.1.11 README](https://api.pgxn.org/src/pg_when/pg_when-0.1.11/README.md)
- [pg_when 0.1.11 Cargo manifest](https://api.pgxn.org/src/pg_when/pg_when-0.1.11/Cargo.toml)
- [pg_when 0.1.11 control file](https://api.pgxn.org/src/pg_when/pg_when-0.1.11/pg_when.control)
- [pg_when 0.1.11 exported functions](https://api.pgxn.org/src/pg_when/pg_when-0.1.11/src/when_is.rs)
- [pg_when 0.1.11 relative-date implementation](https://api.pgxn.org/src/pg_when/pg_when-0.1.11/src/when_relative_date.rs)

`pg_when` 0.1.11 parses a constrained natural-language date and time expression and returns either a PostgreSQL `timestamptz` value or a Unix epoch value at a selected precision.

```sql
CREATE EXTENSION pg_when;

SELECT when_is('next friday at 8:00 pm in America/New_York');
SELECT seconds_at('5 days ago at this hour in Asia/Tokyo');
SELECT millis_at('in 2 months at midnight in UTC-8');
SELECT micros_at('December 31, 2026 at evening');
SELECT nanos_at('last monday at 22:30');
```

### Query Shape

A query can contain a date, a time, and a time zone, joined by `at` and `in`:

```sql
SELECT when_is('<date> at <time> in <timezone>');
SELECT when_is('<date>');
SELECT when_is('<date> in <timezone>');
SELECT when_is('<time>');
SELECT when_is('<time> in <timezone>');
SELECT when_is('<date> at <time>');
```

If the time zone is omitted, the parser uses UTC. Supported inputs include relative dates such as `tomorrow`, `last month`, and `5 days ago`; exact dates in common numeric and month-name forms; relative times such as `noon`, `midnight`, and `next hour`; clock times; IANA time-zone names; and UTC offsets.

### Function Index

- `when_is(text)` returns `timestamptz`.
- `seconds_at(text)` returns Unix epoch seconds.
- `millis_at(text)` returns Unix epoch milliseconds.
- `micros_at(text)` returns Unix epoch microseconds.
- `nanos_at(text)` returns Unix epoch nanoseconds.

### Compatibility and Boundaries

- The parser implements the documented grammar; it is not a general-purpose natural-language interpreter.
- Upstream 0.1.11 declares PostgreSQL 13–19 build features and pins pgrx 0.19.3. Server support in a particular binary package depends on that package's build.
- `pg_when` is not relocatable and its control file requires a superuser for `CREATE EXTENSION`.
- Invalid text raises an error. All five functions are `STRICT`, so a null input returns null; `nanos_at(text)` also errors when the epoch nanoseconds cannot fit in `bigint`.
- The 0.1.11 SQL functions are declared `IMMUTABLE`, but relative expressions such as `now`, `tomorrow`, and `5 days ago` read the wall clock. Do not use relative-input calls in expression indexes or generated columns, and do not rely on them being reevaluated in cached plans; only fully specified date, time, and time-zone inputs are time-independent.
