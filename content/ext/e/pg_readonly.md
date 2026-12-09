---
title: "pg_readonly"
linkTitle: "pg_readonly"
description: "cluster database read only"
weight: 5120
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pierreforstmann/pg_readonly">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pierreforstmann/pg_readonly</div>
    <div class="ext-card__desc">https://github.com/pierreforstmann/pg_readonly</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_readonly-1.0.6.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_readonly-1.0.6.tar.gz</div>
    <div class="ext-card__desc">pg_readonly-1.0.6.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_readonly`**](/ext/e/pg_readonly) | `1.0.6` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5120  | [**`pg_readonly`**](/ext/e/pg_readonly) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`plan_filter`](/ext/e/plan_filter) [`pg_kpart`](/ext/e/pg_kpart) [`prioritize`](/ext/e/prioritize) [`qos`](/ext/e/qos) [`pg_permissions`](/ext/e/pg_permissions) [`set_user`](/ext/e/set_user) [`pg_roast`](/ext/e/pg_roast) [`pg_command_fw`](/ext/e/pg_command_fw) [`pg_hint_plan`](/ext/e/pg_hint_plan) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.0.6` | {{< pgvers "19,18,17,16,15" >}} | `pg_readonly` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.6` | {{< pgvers "19,18,17,16,15" >}} | `pg_readonly_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.6` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-readonly` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.0.6 5 | AVAIL PGDG 1.0.6 5 | AVAIL PGDG 1.0.6 5 | AVAIL PGDG 1.0.6 6 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.0.6 5 | AVAIL PGDG 1.0.6 5 | AVAIL PGDG 1.0.6 5 | AVAIL PGDG 1.0.6 5 |
| el9.x86_64 | AVAIL PGDG 1.0.6 3 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 12 |
| el9.aarch64 | AVAIL PGDG 1.0.6 3 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 |
| el10.x86_64 | AVAIL PGDG 1.0.6 3 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 |
| el10.aarch64 | AVAIL PGDG 1.0.6 3 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 | AVAIL PGDG 1.0.6 11 |
| d12.x86_64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| d12.aarch64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| d13.x86_64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| d13.aarch64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| u22.x86_64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| u22.aarch64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| u24.x86_64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| u24.aarch64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| u26.x86_64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
| u26.aarch64 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 | AVAIL PIGSTY 1.0.6 1 |
@ el9.x86_64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_readonly_19-1.0.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_readonly_19-1.0.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_readonly_19-1.0.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 17.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_readonly_19-1.0.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 17.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_readonly_19-1.0.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 17.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_readonly_19-1.0.6-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_readonly_19-1.0.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_readonly_19-1.0.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_readonly_19-1.0.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_readonly_19-1.0.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_readonly_19-1.0.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_readonly_19 pg_readonly_19-1.0.6-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_readonly_19-1.0.6-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb pigsty 1.0.6 16.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb pigsty 1.0.6 16.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb pigsty 1.0.6 16.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb pigsty 1.0.6 16.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb pigsty 1.0.6 16.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb pigsty 1.0.6 17.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb pigsty 1.0.6 17.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb pigsty 1.0.6 17.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-readonly postgresql-19-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb pigsty 1.0.6 17.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-19-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readonly_18-1.0.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 17.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readonly_18-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.5 17.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readonly_18-1.0.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readonly_18-1.0.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.3-5PGDG.rhel8.x86_64.rpm pgdg 1.0.3 16.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readonly_18-1.0.3-5PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 18.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readonly_18-1.0.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 17.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readonly_18-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.5 17.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readonly_18-1.0.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.4 16.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readonly_18-1.0.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.3-5PGDG.rhel8.aarch64.rpm pgdg 1.0.3 16.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readonly_18-1.0.3-5PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 16.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.5 16.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.5 16.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.4 16.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.4 16.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel9.6.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.3-5PGDG.rhel9.x86_64.rpm pgdg 1.0.3 16.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readonly_18-1.0.3-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 16.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.5 16.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.5 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.4 15.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.4 15.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel9.6.aarch64.rpm pgdg 1.0.4 15.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.3-5PGDG.rhel9.aarch64.rpm pgdg 1.0.3 16.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readonly_18-1.0.3-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.5 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.5 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel10.0.x86_64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 pg_readonly_18 pg_readonly_18-1.0.3-5PGDG.rhel10.x86_64.rpm pgdg 1.0.3 16.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readonly_18-1.0.3-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.6-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 17.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.5 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.5 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.4 16.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.4-1PGDG.rhel10.0.aarch64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 pg_readonly_18 pg_readonly_18-1.0.3-5PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readonly_18-1.0.3-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb pigsty 1.0.6 16.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb pigsty 1.0.6 16.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb pigsty 1.0.6 16.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb pigsty 1.0.6 17.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb pigsty 1.0.6 16.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb pigsty 1.0.6 16.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-readonly postgresql-18-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb pigsty 1.0.6 17.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-18-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readonly_17-1.0.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 17.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readonly_17-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.5 17.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readonly_17-1.0.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readonly_17-1.0.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.3-4PGDG.rhel8.x86_64.rpm pgdg 1.0.3 16.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readonly_17-1.0.3-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 18.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readonly_17-1.0.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 17.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readonly_17-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.5 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readonly_17-1.0.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readonly_17-1.0.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.3-4PGDG.rhel8.aarch64.rpm pgdg 1.0.3 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readonly_17-1.0.3-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel9.6.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.3-4PGDG.rhel9.x86_64.rpm pgdg 1.0.3 16.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readonly_17-1.0.3-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.5 16.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.5 16.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.4 15.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.4 15.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel9.6.aarch64.rpm pgdg 1.0.4 16.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.3-4PGDG.rhel9.aarch64.rpm pgdg 1.0.3 16.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readonly_17-1.0.3-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel10.0.x86_64.rpm pgdg 1.0.4 16.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 pg_readonly_17 pg_readonly_17-1.0.3-5PGDG.rhel10.x86_64.rpm pgdg 1.0.3 17.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readonly_17-1.0.3-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 17.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.6-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 17.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.5 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.5 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.4-1PGDG.rhel10.0.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 pg_readonly_17 pg_readonly_17-1.0.3-5PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readonly_17-1.0.3-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb pigsty 1.0.6 16.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb pigsty 1.0.6 19.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb pigsty 1.0.6 19.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb pigsty 1.0.6 17.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb pigsty 1.0.6 17.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb pigsty 1.0.6 17.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-readonly postgresql-17-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb pigsty 1.0.6 17.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-17-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readonly_16-1.0.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 17.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readonly_16-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.5 17.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readonly_16-1.0.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readonly_16-1.0.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.3-2.rhel8.1.x86_64.rpm pgdg 1.0.3 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readonly_16-1.0.3-2.rhel8.1.x86_64.rpm
@ el8.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 18.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readonly_16-1.0.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 17.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readonly_16-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.5 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readonly_16-1.0.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readonly_16-1.0.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.3-2.rhel8.1.aarch64.rpm pgdg 1.0.3 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readonly_16-1.0.3-2.rhel8.1.aarch64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel9.6.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.3-2.rhel9.1.x86_64.rpm pgdg 1.0.3 16.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readonly_16-1.0.3-2.rhel9.1.x86_64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.5 16.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.5 16.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.4 15.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.4 15.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel9.6.aarch64.rpm pgdg 1.0.4 16.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.3-2.rhel9.1.aarch64.rpm pgdg 1.0.3 16.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readonly_16-1.0.3-2.rhel9.1.aarch64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel10.0.x86_64.rpm pgdg 1.0.4 16.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 pg_readonly_16 pg_readonly_16-1.0.3-5PGDG.rhel10.x86_64.rpm pgdg 1.0.3 17.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readonly_16-1.0.3-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 18.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 17.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.6-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 17.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.5 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.5 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.4-1PGDG.rhel10.0.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 pg_readonly_16 pg_readonly_16-1.0.3-5PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readonly_16-1.0.3-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb pigsty 1.0.6 16.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb pigsty 1.0.6 16.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb pigsty 1.0.6 19.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb pigsty 1.0.6 19.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb pigsty 1.0.6 17.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb pigsty 1.0.6 17.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb pigsty 1.0.6 17.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-readonly postgresql-16-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb pigsty 1.0.6 17.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-16-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 18.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readonly_15-1.0.6-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 17.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readonly_15-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.5 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readonly_15-1.0.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readonly_15-1.0.4-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.3-1.rhel8.x86_64.rpm pgdg 1.0.3 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readonly_15-1.0.3-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.1-1.rhel8.x86_64.rpm pgdg 1.0.1 29.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readonly_15-1.0.1-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 18.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readonly_15-1.0.6-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 17.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readonly_15-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.5 17.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readonly_15-1.0.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.4 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readonly_15-1.0.4-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.3-1.rhel8.aarch64.rpm pgdg 1.0.3 30.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readonly_15-1.0.3-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.6-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.6-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.6-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.6 17.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.6-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.6 17.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.6-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.5 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.5 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.4-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.4 16.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.4-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel9.6.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.4-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.3-1.rhel9.x86_64.rpm pgdg 1.0.3 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.3-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.1-1.rhel9.x86_64.rpm pgdg 1.0.1 29.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readonly_15-1.0.1-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.6-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.6-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.6-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.6-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.6 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.6-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.5 16.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.4 15.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.4-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.4 15.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.4-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel9.6.aarch64.rpm pgdg 1.0.4 16.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.4-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.3-1.rhel9.aarch64.rpm pgdg 1.0.3 31.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readonly_15-1.0.3-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.6-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.6-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.6-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.6 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.6-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.6 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.6-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.5 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.5 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.4-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.4-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel10.0.x86_64.rpm pgdg 1.0.4 16.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.4-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 pg_readonly_15 pg_readonly_15-1.0.3-5PGDG.rhel10.x86_64.rpm pgdg 1.0.3 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readonly_15-1.0.3-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.6-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.6-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-5PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.6-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.6 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.6-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.6-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.6 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.6-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.5 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.5-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.5 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.4-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.4-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.4-1PGDG.rhel10.0.aarch64.rpm pgdg 1.0.4 16.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.4-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 pg_readonly_15 pg_readonly_15-1.0.3-5PGDG.rhel10.aarch64.rpm pgdg 1.0.3 16.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readonly_15-1.0.3-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb pigsty 1.0.6 17.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb pigsty 1.0.6 17.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb pigsty 1.0.6 17.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb pigsty 1.0.6 17.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb pigsty 1.0.6 20.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb pigsty 1.0.6 20.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb pigsty 1.0.6 17.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb pigsty 1.0.6 17.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb pigsty 1.0.6 17.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-readonly postgresql-15-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb pigsty 1.0.6 17.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readonly/postgresql-15-pg-readonly_1.0.6-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_readonly` using `pig build`:

```bash
pig build pkg pg_readonly         # build RPM / DEB packages
```


## Install

You can install `pg_readonly` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_readonly
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_readonly -v 19  # PG 19
pig ext install -y pg_readonly -v 18  # PG 18
pig ext install -y pg_readonly -v 17  # PG 17
pig ext install -y pg_readonly -v 16  # PG 16
pig ext install -y pg_readonly -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_readonly_19       # PG 19
dnf install -y pg_readonly_18       # PG 18
dnf install -y pg_readonly_17       # PG 17
dnf install -y pg_readonly_16       # PG 16
dnf install -y pg_readonly_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-readonly   # PG 19
apt install -y postgresql-18-pg-readonly   # PG 18
apt install -y postgresql-17-pg-readonly   # PG 17
apt install -y postgresql-16-pg-readonly   # PG 16
apt install -y postgresql-15-pg-readonly   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_readonly'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_readonly";
```




## Usage

> [pg_readonly: cluster database read only](https://github.com/pierreforstmann/pg_readonly)

pg_readonly sets all databases in a PostgreSQL cluster to read-only mode at the SQL level. It must be loaded via `shared_preload_libraries`. The read-only status is managed in shared memory with a global flag (not persisted across restarts).

### Check Read-Only Status

```sql
SELECT get_cluster_readonly();
-- Returns false (read-write) or true (read-only)
```

### Set Cluster Read-Only

```sql
SELECT set_cluster_readonly();
```

In read-only mode, SELECT statements are allowed (unless they call writing functions), but DML (INSERT, UPDATE, DELETE), DDL (including TRUNCATE), and DCL (GRANT, REVOKE) are blocked:

```sql
SELECT * FROM t;              -- OK
UPDATE t SET x = 33;          -- ERROR: pg_readonly: invalid statement because cluster is read-only
CREATE TABLE tmp(c text);     -- ERROR: pg_readonly: invalid statement because cluster is read-only
```

Note: `set_cluster_readonly()` terminates all open transactions.

### Set Cluster Read-Write

```sql
SELECT unset_cluster_readonly();
```

Note: background processes (checkpointer, bgwriter, walwriter, autovacuum) continue running in read-only mode -- the restriction is at the SQL statement level only.
