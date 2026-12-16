---
title: "safeupdate"
linkTitle: "safeupdate"
description: "Require criteria for UPDATE and DELETE"
weight: 5820
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/eradman/pg-safeupdate">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">eradman/pg-safeupdate</div>
    <div class="ext-card__desc">https://github.com/eradman/pg-safeupdate</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg-safeupdate-1.7.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg-safeupdate-1.7.tar.gz</div>
    <div class="ext-card__desc">pg-safeupdate-1.7.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`safeupdate`**](/ext/e/safeupdate) | `1.7` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5820  | [**`safeupdate`**](/ext/e/safeupdate) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_strict`](/ext/e/pg_strict) [`pg_savior`](/ext/e/pg_savior) [`pg_drop_events`](/ext/e/pg_drop_events) [`table_log`](/ext/e/table_log) [`block_copy_command`](/ext/e/block_copy_command) [`pg_kpart`](/ext/e/pg_kpart) [`plan_filter`](/ext/e/plan_filter) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.7` | {{< pgvers "19,18,17,16,15" >}} | `safeupdate` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.7` | {{< pgvers "19,18,17,16,15" >}} | `safeupdate_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.7` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-safeupdate` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.7 2 | AVAIL PGDG 1.7 2 | AVAIL PGDG 1.7 3 | AVAIL PGDG 1.7 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.7 2 | AVAIL PGDG 1.7 2 | AVAIL PGDG 1.7 3 | AVAIL PGDG 1.7 4 |
| el9.x86_64 | AVAIL PGDG 1.7 3 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 6 | AVAIL PGDG 1.7 7 |
| el9.aarch64 | AVAIL PGDG 1.7 3 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 6 | AVAIL PGDG 1.7 7 |
| el10.x86_64 | AVAIL PGDG 1.7 3 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 |
| el10.aarch64 | AVAIL PGDG 1.7 3 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 | AVAIL PGDG 1.7 5 |
| d12.x86_64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| d12.aarch64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| d13.x86_64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| d13.aarch64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| u22.x86_64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| u22.aarch64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| u24.x86_64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| u24.aarch64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| u26.x86_64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
| u26.aarch64 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 | AVAIL PIGSTY 1.7 1 |
@ el9.x86_64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel9.9.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/safeupdate_19-1.7-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel9.8.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/safeupdate_19-1.7-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel9.7.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/safeupdate_19-1.7-4PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel9.9.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/safeupdate_19-1.7-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel9.8.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/safeupdate_19-1.7-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel9.7.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/safeupdate_19-1.7-4PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel10.3.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/safeupdate_19-1.7-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel10.2.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/safeupdate_19-1.7-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel10.1.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/safeupdate_19-1.7-4PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel10.3.aarch64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/safeupdate_19-1.7-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel10.2.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/safeupdate_19-1.7-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 safeupdate_19 safeupdate_19-1.7-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/safeupdate_19-1.7-4PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb pigsty 1.7 9.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb pigsty 1.7 9.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-safeupdate postgresql-19-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb pigsty 1.7 9.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-19-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel8.10.x86_64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/safeupdate_18-1.7-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 safeupdate_18 safeupdate_18-1.5-2PGDG.rhel8.x86_64.rpm pgdg 1.5 13.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/safeupdate_18-1.5-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel8.10.aarch64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/safeupdate_18-1.7-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 safeupdate_18 safeupdate_18-1.5-2PGDG.rhel8.aarch64.rpm pgdg 1.5 13.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/safeupdate_18-1.5-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel9.9.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/safeupdate_18-1.7-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel9.8.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/safeupdate_18-1.7-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel9.7.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/safeupdate_18-1.7-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 safeupdate_18 safeupdate_18-1.5-4PGDG.rhel9.8.x86_64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/safeupdate_18-1.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 safeupdate_18 safeupdate_18-1.5-2PGDG.rhel9.x86_64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/safeupdate_18-1.5-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel9.9.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/safeupdate_18-1.7-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel9.8.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/safeupdate_18-1.7-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel9.7.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/safeupdate_18-1.7-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 safeupdate_18 safeupdate_18-1.5-4PGDG.rhel9.8.aarch64.rpm pgdg 1.5 12.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/safeupdate_18-1.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 safeupdate_18 safeupdate_18-1.5-2PGDG.rhel9.aarch64.rpm pgdg 1.5 12.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/safeupdate_18-1.5-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel10.3.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/safeupdate_18-1.7-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel10.2.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/safeupdate_18-1.7-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel10.1.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/safeupdate_18-1.7-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 safeupdate_18 safeupdate_18-1.5-4PGDG.rhel10.2.x86_64.rpm pgdg 1.5 12.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/safeupdate_18-1.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 safeupdate_18 safeupdate_18-1.5-2PGDG.rhel10.x86_64.rpm pgdg 1.5 13.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/safeupdate_18-1.5-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel10.3.aarch64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/safeupdate_18-1.7-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel10.2.aarch64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/safeupdate_18-1.7-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 safeupdate_18 safeupdate_18-1.7-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/safeupdate_18-1.7-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 safeupdate_18 safeupdate_18-1.5-4PGDG.rhel10.2.aarch64.rpm pgdg 1.5 13.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/safeupdate_18-1.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 safeupdate_18 safeupdate_18-1.5-2PGDG.rhel10.aarch64.rpm pgdg 1.5 13.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/safeupdate_18-1.5-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb pigsty 1.7 9.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb pigsty 1.7 9.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-safeupdate postgresql-18-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb pigsty 1.7 9.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-18-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel8.10.x86_64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/safeupdate_17-1.7-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 safeupdate_17 safeupdate_17-1.5-1PGDG.rhel8.x86_64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/safeupdate_17-1.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel8.10.aarch64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/safeupdate_17-1.7-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 safeupdate_17 safeupdate_17-1.5-1PGDG.rhel8.aarch64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/safeupdate_17-1.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel9.9.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/safeupdate_17-1.7-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel9.8.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/safeupdate_17-1.7-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel9.7.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/safeupdate_17-1.7-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 safeupdate_17 safeupdate_17-1.5-4PGDG.rhel9.8.x86_64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/safeupdate_17-1.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 safeupdate_17 safeupdate_17-1.5-1PGDG.rhel9.x86_64.rpm pgdg 1.5 12.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/safeupdate_17-1.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel9.9.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/safeupdate_17-1.7-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel9.8.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/safeupdate_17-1.7-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel9.7.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/safeupdate_17-1.7-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 safeupdate_17 safeupdate_17-1.5-4PGDG.rhel9.8.aarch64.rpm pgdg 1.5 12.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/safeupdate_17-1.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 safeupdate_17 safeupdate_17-1.5-1PGDG.rhel9.aarch64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/safeupdate_17-1.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel10.3.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/safeupdate_17-1.7-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel10.2.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/safeupdate_17-1.7-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel10.1.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/safeupdate_17-1.7-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 safeupdate_17 safeupdate_17-1.5-4PGDG.rhel10.2.x86_64.rpm pgdg 1.5 12.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/safeupdate_17-1.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 safeupdate_17 safeupdate_17-1.5-2PGDG.rhel10.x86_64.rpm pgdg 1.5 13.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/safeupdate_17-1.5-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel10.3.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/safeupdate_17-1.7-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel10.2.aarch64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/safeupdate_17-1.7-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 safeupdate_17 safeupdate_17-1.7-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/safeupdate_17-1.7-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 safeupdate_17 safeupdate_17-1.5-4PGDG.rhel10.2.aarch64.rpm pgdg 1.5 13.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/safeupdate_17-1.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 safeupdate_17 safeupdate_17-1.5-2PGDG.rhel10.aarch64.rpm pgdg 1.5 13.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/safeupdate_17-1.5-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb pigsty 1.7 9.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb pigsty 1.7 9.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb pigsty 1.7 9.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-safeupdate postgresql-17-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb pigsty 1.7 9.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-17-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel8.10.x86_64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/safeupdate_16-1.7-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 safeupdate_16 safeupdate_16-1.5-1PGDG.rhel8.x86_64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/safeupdate_16-1.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 safeupdate_16 safeupdate_16-1.4.2-2PGDG.rhel8.x86_64.rpm pgdg 1.4.2 13.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/safeupdate_16-1.4.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel8.10.aarch64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/safeupdate_16-1.7-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 safeupdate_16 safeupdate_16-1.5-1PGDG.rhel8.aarch64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/safeupdate_16-1.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 safeupdate_16 safeupdate_16-1.4.2-2PGDG.rhel8.aarch64.rpm pgdg 1.4.2 13.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/safeupdate_16-1.4.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel9.9.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/safeupdate_16-1.7-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel9.8.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/safeupdate_16-1.7-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel9.7.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/safeupdate_16-1.7-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 safeupdate_16 safeupdate_16-1.5-4PGDG.rhel9.8.x86_64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/safeupdate_16-1.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 safeupdate_16 safeupdate_16-1.5-1PGDG.rhel9.x86_64.rpm pgdg 1.5 12.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/safeupdate_16-1.5-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 safeupdate_16 safeupdate_16-1.4.2-2PGDG.rhel9.x86_64.rpm pgdg 1.4.2 12.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/safeupdate_16-1.4.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel9.9.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/safeupdate_16-1.7-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel9.8.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/safeupdate_16-1.7-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel9.7.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/safeupdate_16-1.7-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 safeupdate_16 safeupdate_16-1.5-4PGDG.rhel9.8.aarch64.rpm pgdg 1.5 12.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/safeupdate_16-1.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 safeupdate_16 safeupdate_16-1.5-1PGDG.rhel9.aarch64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/safeupdate_16-1.5-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 safeupdate_16 safeupdate_16-1.4.2-2PGDG.rhel9.aarch64.rpm pgdg 1.4.2 12.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/safeupdate_16-1.4.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel10.3.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/safeupdate_16-1.7-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel10.2.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/safeupdate_16-1.7-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel10.1.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/safeupdate_16-1.7-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 safeupdate_16 safeupdate_16-1.5-4PGDG.rhel10.2.x86_64.rpm pgdg 1.5 12.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/safeupdate_16-1.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 safeupdate_16 safeupdate_16-1.5-2PGDG.rhel10.x86_64.rpm pgdg 1.5 13.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/safeupdate_16-1.5-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel10.3.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/safeupdate_16-1.7-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel10.2.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/safeupdate_16-1.7-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 safeupdate_16 safeupdate_16-1.7-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/safeupdate_16-1.7-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 safeupdate_16 safeupdate_16-1.5-4PGDG.rhel10.2.aarch64.rpm pgdg 1.5 13.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/safeupdate_16-1.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 safeupdate_16 safeupdate_16-1.5-2PGDG.rhel10.aarch64.rpm pgdg 1.5 13.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/safeupdate_16-1.5-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb pigsty 1.7 9.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb pigsty 1.7 9.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb pigsty 1.7 9.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-safeupdate postgresql-16-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb pigsty 1.7 9.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-16-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel8.10.x86_64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/safeupdate_15-1.7-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 safeupdate_15 safeupdate_15-1.5-1PGDG.rhel8.x86_64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/safeupdate_15-1.5-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 safeupdate_15 safeupdate_15-1.4-1.rhel8.x86_64.rpm pgdg 1.4 17.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/safeupdate_15-1.4-1.rhel8.x86_64.rpm
@ el8.aarch64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel8.10.aarch64.rpm pgdg 1.7 14.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/safeupdate_15-1.7-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 safeupdate_15 safeupdate_15-1.5-1PGDG.rhel8.aarch64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/safeupdate_15-1.5-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 safeupdate_15 safeupdate_15-1.4.2-1.rhel8.aarch64.rpm pgdg 1.4.2 13.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/safeupdate_15-1.4.2-1.rhel8.aarch64.rpm
@ el8.aarch64 15 safeupdate_15 safeupdate_15-1.4-1.rhel8.aarch64.rpm pgdg 1.4 17.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/safeupdate_15-1.4-1.rhel8.aarch64.rpm
@ el9.x86_64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel9.9.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/safeupdate_15-1.7-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel9.8.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/safeupdate_15-1.7-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel9.7.x86_64.rpm pgdg 1.7 13.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/safeupdate_15-1.7-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 safeupdate_15 safeupdate_15-1.5-4PGDG.rhel9.8.x86_64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/safeupdate_15-1.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 safeupdate_15 safeupdate_15-1.5-1PGDG.rhel9.x86_64.rpm pgdg 1.5 12.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/safeupdate_15-1.5-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 safeupdate_15 safeupdate_15-1.4.2-1.rhel9.x86_64.rpm pgdg 1.4.2 12.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/safeupdate_15-1.4.2-1.rhel9.x86_64.rpm
@ el9.x86_64 15 safeupdate_15 safeupdate_15-1.4-1.rhel9.x86_64.rpm pgdg 1.4 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/safeupdate_15-1.4-1.rhel9.x86_64.rpm
@ el9.aarch64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel9.9.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/safeupdate_15-1.7-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel9.8.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/safeupdate_15-1.7-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel9.7.aarch64.rpm pgdg 1.7 13.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/safeupdate_15-1.7-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 safeupdate_15 safeupdate_15-1.5-4PGDG.rhel9.8.aarch64.rpm pgdg 1.5 12.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/safeupdate_15-1.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 safeupdate_15 safeupdate_15-1.5-1PGDG.rhel9.aarch64.rpm pgdg 1.5 12.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/safeupdate_15-1.5-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 safeupdate_15 safeupdate_15-1.4.2-1.rhel9.aarch64.rpm pgdg 1.4.2 12.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/safeupdate_15-1.4.2-1.rhel9.aarch64.rpm
@ el9.aarch64 15 safeupdate_15 safeupdate_15-1.4-1.rhel9.aarch64.rpm pgdg 1.4 17.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/safeupdate_15-1.4-1.rhel9.aarch64.rpm
@ el10.x86_64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel10.3.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/safeupdate_15-1.7-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel10.2.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/safeupdate_15-1.7-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel10.1.x86_64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/safeupdate_15-1.7-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 safeupdate_15 safeupdate_15-1.5-4PGDG.rhel10.2.x86_64.rpm pgdg 1.5 13.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/safeupdate_15-1.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 safeupdate_15 safeupdate_15-1.5-2PGDG.rhel10.x86_64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/safeupdate_15-1.5-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel10.3.aarch64.rpm pgdg 1.7 13.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/safeupdate_15-1.7-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel10.2.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/safeupdate_15-1.7-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 safeupdate_15 safeupdate_15-1.7-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7 13.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/safeupdate_15-1.7-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 safeupdate_15 safeupdate_15-1.5-4PGDG.rhel10.2.aarch64.rpm pgdg 1.5 13.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/safeupdate_15-1.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 safeupdate_15 safeupdate_15-1.5-2PGDG.rhel10.aarch64.rpm pgdg 1.5 13.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/safeupdate_15-1.5-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb pigsty 1.7 8.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb pigsty 1.7 8.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb pigsty 1.7 9.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb pigsty 1.7 9.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb pigsty 1.7 9.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb pigsty 1.7 9.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-safeupdate postgresql-15-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb pigsty 1.7 9.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-safeupdate/postgresql-15-pg-safeupdate_1.7-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `safeupdate` using `pig build`:

```bash
pig build pkg safeupdate         # build RPM / DEB packages
```


## Install

You can install `safeupdate` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install safeupdate
```

```bash {tab="pig" value="pig"}
pig ext install -y safeupdate -v 19  # PG 19
pig ext install -y safeupdate -v 18  # PG 18
pig ext install -y safeupdate -v 17  # PG 17
pig ext install -y safeupdate -v 16  # PG 16
pig ext install -y safeupdate -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y safeupdate_19       # PG 19
dnf install -y safeupdate_18       # PG 18
dnf install -y safeupdate_17       # PG 17
dnf install -y safeupdate_16       # PG 16
dnf install -y safeupdate_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-safeupdate   # PG 19
apt install -y postgresql-18-pg-safeupdate   # PG 18
apt install -y postgresql-17-pg-safeupdate   # PG 17
apt install -y postgresql-16-pg-safeupdate   # PG 16
apt install -y postgresql-15-pg-safeupdate   # PG 15
```


Follow the usage guide to load or enable this extension and check whether a restart is required.





## Usage

> [safeupdate: Require criteria for UPDATE and DELETE](https://github.com/eradman/pg-safeupdate)

The `safeupdate` extension prevents accidental mass data changes by raising an error whenever `UPDATE` or `DELETE` statements are executed without a `WHERE` clause.

### Activation

```sql
-- Per-session
LOAD 'safeupdate';

-- Per-database (persistent)
ALTER DATABASE mydb SET session_preload_libraries = 'safeupdate';

-- Global (all databases, requires restart)
-- shared_preload_libraries = 'safeupdate'   -- in postgresql.conf
```

### Behavior

```sql
-- Blocked: UPDATE without WHERE
UPDATE rack SET fan_speed = 70;
-- ERROR: UPDATE requires a WHERE clause

-- Blocked: DELETE without WHERE
DELETE FROM rack;
-- ERROR: DELETE requires a WHERE clause

-- Allowed: with WHERE clause
UPDATE rack SET fan_speed = 90 WHERE fan_speed = 70;

-- Workaround: explicit always-true condition
UPDATE rack SET fan_speed = 90 WHERE 1 = 1;
```

### Administrative Override

```sql
-- Temporarily disable protection in current session
SET safeupdate.enabled = 0;
```

CTE-based modifications without WHERE conditions are also blocked. The extension is particularly useful with PostgREST or other systems that provide direct write access to the database.
