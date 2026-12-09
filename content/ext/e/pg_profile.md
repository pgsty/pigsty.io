---
title: "pg_profile"
linkTitle: "pg_profile"
description: "PostgreSQL load profile repository and report builder"
weight: 6000
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/zubkov-andrei/pg_profile">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">zubkov-andrei/pg_profile</div>
    <div class="ext-card__desc">https://github.com/zubkov-andrei/pg_profile</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_profile-4.16.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_profile-4.16.tar.gz</div>
    <div class="ext-card__desc">pg_profile-4.16.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_profile`**](/ext/e/pg_profile) | `4.16` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6000  | [**`pg_profile`**](/ext/e/pg_profile) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`dblink`](/ext/e/dblink) [`plpgsql`](/ext/e/plpgsql) [`pg_stat_monitor`](/ext/e/pg_stat_monitor) [`powa`](/ext/e/powa) [`pg_wait_sampling`](/ext/e/pg_wait_sampling) [`pgsentinel`](/ext/e/pgsentinel) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pg_store_plans`](/ext/e/pg_store_plans) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`pg_track_settings`](/ext/e/pg_track_settings) [`pg_track_optimizer`](/ext/e/pg_track_optimizer) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL-only; requires dblink and plpgsql.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.16` | {{< pgvers "19,18,17,16,15" >}} | `pg_profile` | `dblink`, `plpgsql` |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.16` | {{< pgvers "19,18,17,16,15" >}} | `pg_profile_$v` | `postgresql$v-contrib` |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.16` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-profile` | `postgresql-contrib-$v` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.16 6 | AVAIL PGDG 4.16 8 | AVAIL PGDG 4.16 10 | AVAIL PGDG 4.16 10 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.16 6 | AVAIL PGDG 4.16 8 | AVAIL PGDG 4.16 10 | AVAIL PGDG 4.16 10 |
| el9.x86_64 | AVAIL PGDG 4.16 3 | AVAIL PGDG 4.16 11 | AVAIL PGDG 4.16 13 | AVAIL PGDG 4.16 15 | AVAIL PGDG 4.16 15 |
| el9.aarch64 | AVAIL PGDG 4.16 3 | AVAIL PGDG 4.16 11 | AVAIL PGDG 4.16 13 | AVAIL PGDG 4.16 15 | AVAIL PGDG 4.16 15 |
| el10.x86_64 | AVAIL PGDG 4.16 3 | AVAIL PGDG 4.16 11 | AVAIL PGDG 4.16 12 | AVAIL PGDG 4.16 12 | AVAIL PGDG 4.16 12 |
| el10.aarch64 | AVAIL PGDG 4.16 3 | AVAIL PGDG 4.16 11 | AVAIL PGDG 4.16 12 | AVAIL PGDG 4.16 12 | AVAIL PGDG 4.16 12 |
| d12.x86_64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| d12.aarch64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| d13.x86_64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| d13.aarch64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| u22.x86_64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| u22.aarch64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| u24.x86_64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| u24.aarch64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| u26.x86_64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
| u26.aarch64 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 | AVAIL PIGSTY 4.16 1 |
@ el9.x86_64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_profile_19-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_profile_19-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_profile_19-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_profile_19-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_profile_19-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_profile_19-4.16-2PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_profile_19-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_profile_19-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_profile_19-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_profile_19-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_profile_19-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pg_profile_19 pg_profile_19-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_profile_19-4.16-2PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 199.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 199.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-profile postgresql-19-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-19-pg-profile_4.16-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_profile_18-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_profile_18-4.16-1PGSTY.el8.noarch.rpm
@ el8.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_profile_18-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 221.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_profile_18-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_profile_18-4.11-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 18 pg_profile_18 pg_profile_18-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_profile_18-4.10-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_profile_18-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_profile_18-4.16-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_profile_18-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 220.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_profile_18-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_profile_18-4.11-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pg_profile_18 pg_profile_18-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_profile_18-4.10-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_profile_18-4.16-1PGSTY.el9.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 197.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.11-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 18 pg_profile_18 pg_profile_18-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_profile_18-4.10-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_profile_18-4.16-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 196.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.11-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pg_profile_18 pg_profile_18-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_profile_18-4.10-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_profile_18-4.16-1PGSTY.el10.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.11-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 18 pg_profile_18 pg_profile_18-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_profile_18-4.10-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_profile_18-4.16-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.11-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pg_profile_18 pg_profile_18-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_profile_18-4.10-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-profile postgresql-18-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-18-pg-profile_4.16-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_profile_17-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_profile_17-4.16-1PGSTY.el8.noarch.rpm
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_profile_17-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 221.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_profile_17-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_profile_17-4.11-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_profile_17-4.10-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.8-1PGDG.rhel8.noarch.rpm pgdg 4.8 130.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_profile_17-4.8-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 17 pg_profile_17 pg_profile_17-4.7-1PGDG.rhel8.noarch.rpm pgdg 4.7 130.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_profile_17-4.7-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_profile_17-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_profile_17-4.16-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_profile_17-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 220.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_profile_17-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_profile_17-4.11-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_profile_17-4.10-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.8-1PGDG.rhel8.noarch.rpm pgdg 4.8 130.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_profile_17-4.8-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pg_profile_17 pg_profile_17-4.7-1PGDG.rhel8.noarch.rpm pgdg 4.7 130.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_profile_17-4.7-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_profile_17-4.16-1PGSTY.el9.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 197.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.11-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.10-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.8-1PGDG.rhel9.noarch.rpm pgdg 4.8 117.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.8-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 17 pg_profile_17 pg_profile_17-4.7-1PGDG.rhel9.noarch.rpm pgdg 4.7 115.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_profile_17-4.7-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_profile_17-4.16-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 196.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.11-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.10-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.8-1PGDG.rhel9.noarch.rpm pgdg 4.8 117.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.8-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pg_profile_17 pg_profile_17-4.7-1PGDG.rhel9.noarch.rpm pgdg 4.7 115.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_profile_17-4.7-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_profile_17-4.16-1PGSTY.el10.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.11-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.10-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 17 pg_profile_17 pg_profile_17-4.8-1PGDG.rhel10.noarch.rpm pgdg 4.8 117.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_profile_17-4.8-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_profile_17-4.16-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.11-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.10-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pg_profile_17 pg_profile_17-4.8-1PGDG.rhel10.noarch.rpm pgdg 4.8 117.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_profile_17-4.8-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 199.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 199.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-profile postgresql-17-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-17-pg-profile_4.16-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_profile_16-4.16-1PGSTY.el8.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 221.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.11-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.10-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.8-1PGDG.rhel8.noarch.rpm pgdg 4.8 130.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.8-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.7-1PGDG.rhel8.noarch.rpm pgdg 4.7 130.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.7-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.6-1PGDG.rhel8.noarch.rpm pgdg 4.6 119.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.6-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 pg_profile_16 pg_profile_16-4.4-1PGDG.rhel8.noarch.rpm pgdg 4.4 109.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_profile_16-4.4-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_profile_16-4.16-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 220.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.11-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.10-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.8-1PGDG.rhel8.noarch.rpm pgdg 4.8 130.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.8-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.7-1PGDG.rhel8.noarch.rpm pgdg 4.7 130.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.7-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.6-1PGDG.rhel8.noarch.rpm pgdg 4.6 119.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.6-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_profile_16 pg_profile_16-4.4-1PGDG.rhel8.noarch.rpm pgdg 4.4 109.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_profile_16-4.4-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_profile_16-4.16-1PGSTY.el9.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 197.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.11-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.10-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.8-1PGDG.rhel9.noarch.rpm pgdg 4.8 117.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.8-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.7-1PGDG.rhel9.noarch.rpm pgdg 4.7 115.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.7-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.6-1PGDG.rhel9.noarch.rpm pgdg 4.6 107.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.6-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 pg_profile_16 pg_profile_16-4.4-1PGDG.rhel9.noarch.rpm pgdg 4.4 99.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_profile_16-4.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_profile_16-4.16-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 196.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.11-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.10-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.8-1PGDG.rhel9.noarch.rpm pgdg 4.8 117.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.8-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.7-1PGDG.rhel9.noarch.rpm pgdg 4.7 115.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.7-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.6-1PGDG.rhel9.noarch.rpm pgdg 4.6 107.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.6-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_profile_16 pg_profile_16-4.4-1PGDG.rhel9.noarch.rpm pgdg 4.4 99.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_profile_16-4.4-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_profile_16-4.16-1PGSTY.el10.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.11-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.10-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 16 pg_profile_16 pg_profile_16-4.8-1PGDG.rhel10.noarch.rpm pgdg 4.8 117.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_profile_16-4.8-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_profile_16-4.16-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.11-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.10-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_profile_16 pg_profile_16-4.8-1PGDG.rhel10.noarch.rpm pgdg 4.8 117.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_profile_16-4.8-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-profile postgresql-16-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-16-pg-profile_4.16-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_profile_15-4.16-1PGSTY.el8.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 221.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.11-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.10-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.8-1PGDG.rhel8.noarch.rpm pgdg 4.8 130.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.8-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.7-1PGDG.rhel8.noarch.rpm pgdg 4.7 130.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.7-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.6-1PGDG.rhel8.noarch.rpm pgdg 4.6 119.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.6-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 pg_profile_15 pg_profile_15-4.4-1PGDG.rhel8.noarch.rpm pgdg 4.4 109.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_profile_15-4.4-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.16-2PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGSTY.el8.noarch.rpm pigsty 4.16 244.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_profile_15-4.16-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel8.10.noarch.rpm pgdg 4.16 222.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.16-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel8.10.noarch.rpm pgdg 4.15 220.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.15-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel8.noarch.rpm pgdg 4.11 214.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.11-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.10-1PGDG.rhel8.noarch.rpm pgdg 4.10 214.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.10-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.8-1PGDG.rhel8.noarch.rpm pgdg 4.8 130.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.8-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.7-1PGDG.rhel8.noarch.rpm pgdg 4.7 130.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.7-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.6-1PGDG.rhel8.noarch.rpm pgdg 4.6 119.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.6-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_profile_15 pg_profile_15-4.4-1PGDG.rhel8.noarch.rpm pgdg 4.4 109.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_profile_15-4.4-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_profile_15-4.16-1PGSTY.el9.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 197.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.11-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.10-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.8-1PGDG.rhel9.noarch.rpm pgdg 4.8 117.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.8-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.7-1PGDG.rhel9.noarch.rpm pgdg 4.7 115.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.7-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.6-1PGDG.rhel9.noarch.rpm pgdg 4.6 107.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.6-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 pg_profile_15 pg_profile_15-4.4-1PGDG.rhel9.noarch.rpm pgdg 4.4 99.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_profile_15-4.4-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel9.9.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.16-2PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.16-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.16-2PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGSTY.el9.noarch.rpm pigsty 4.16 223.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_profile_15-4.16-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel9.8.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.16-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel9.7.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.16-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel9.8.noarch.rpm pgdg 4.15 201.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.15-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel9.7.noarch.rpm pgdg 4.15 201.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.15-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel9.8.noarch.rpm pgdg 4.11 198.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.11-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel9.noarch.rpm pgdg 4.11 196.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.11-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.10-1PGDG.rhel9.noarch.rpm pgdg 4.10 196.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.10-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.8-1PGDG.rhel9.noarch.rpm pgdg 4.8 117.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.8-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.7-1PGDG.rhel9.noarch.rpm pgdg 4.7 115.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.7-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.6-1PGDG.rhel9.noarch.rpm pgdg 4.6 107.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.6-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_profile_15 pg_profile_15-4.4-1PGDG.rhel9.noarch.rpm pgdg 4.4 99.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_profile_15-4.4-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.7KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_profile_15-4.16-1PGSTY.el10.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.11-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.10-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 15 pg_profile_15 pg_profile_15-4.8-1PGDG.rhel10.noarch.rpm pgdg 4.8 117.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_profile_15-4.8-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel10.3.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.16-2PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel10.2.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.16-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.16-2PGDG.rhel10.1.noarch.rpm pgdg 4.16 202.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.16-2PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGSTY.el10.noarch.rpm pigsty 4.16 223.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_profile_15-4.16-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel10.2.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.16-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.16-1PGDG.rhel10.1.noarch.rpm pgdg 4.16 203.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.16-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel10.2.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.15-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.15-1PGDG.rhel10.1.noarch.rpm pgdg 4.15 201.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.15-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel10.2.noarch.rpm pgdg 4.11 198.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.11-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.11-1PGDG.rhel10.noarch.rpm pgdg 4.11 197.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.11-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.10-1PGDG.rhel10.noarch.rpm pgdg 4.10 197.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.10-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_profile_15 pg_profile_15-4.8-1PGDG.rhel10.noarch.rpm pgdg 4.8 117.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_profile_15-4.8-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~bookworm_all.deb pigsty 4.16 198.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~trixie_all.deb pigsty 4.16 198.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~jammy_all.deb pigsty 4.16 198.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~noble_all.deb pigsty 4.16 197.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-profile postgresql-15-pg-profile_4.16-1PGSTY~resolute_all.deb pigsty 4.16 197.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-profile/postgresql-15-pg-profile_4.16-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_profile` using `pig build`:

```bash
pig build pkg pg_profile         # build RPM / DEB packages
```


## Install

You can install `pg_profile` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_profile
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_profile -v 19  # PG 19
pig ext install -y pg_profile -v 18  # PG 18
pig ext install -y pg_profile -v 17  # PG 17
pig ext install -y pg_profile -v 16  # PG 16
pig ext install -y pg_profile -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_profile_19       # PG 19
dnf install -y pg_profile_18       # PG 18
dnf install -y pg_profile_17       # PG 17
dnf install -y pg_profile_16       # PG 16
dnf install -y pg_profile_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-profile   # PG 19
apt install -y postgresql-18-pg-profile   # PG 18
apt install -y postgresql-17-pg-profile   # PG 17
apt install -y postgresql-16-pg-profile   # PG 16
apt install -y postgresql-15-pg-profile   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_profile" CASCADE;  -- requires: dblink, plpgsql
```




## Usage

> [pg_profile: historical performance profiling tool for PostgreSQL](https://github.com/zubkov-andrei/pg_profile)

pg_profile collects periodic samples of PostgreSQL statistics and generates detailed historical performance reports. It depends on `pg_stat_statements` and optionally uses `pg_stat_kcache` and `pg_wait_sampling` for additional metrics.

### Taking Samples

Samples must be taken periodically (e.g., via cron). Each sample captures the current state of statistics:

```sql
SELECT profile.take_sample();
```

### Generating Reports

Build a report between two sample IDs to analyze performance during that interval:

```sql
-- Regular report between samples 1 and 2
SELECT profile.get_report(1, 2);

-- Differential report comparing two intervals
SELECT profile.get_diffreport(1, 2, 3, 4);
```

### Managing Servers

pg_profile can collect statistics from remote clusters:

```sql
-- Define a remote server
SELECT profile.create_server('remote', 'host=remote_host dbname=postgres');

-- List defined servers
SELECT * FROM profile.show_servers();

-- Enable/disable a server
SELECT profile.enable_server('remote');
SELECT profile.disable_server('remote');
```

### Baselines

Baselines protect sample ranges from automatic cleanup:

```sql
-- Create a baseline preserving samples 10 through 20
SELECT profile.create_baseline('incident_2024', 10, 20);

-- List baselines
SELECT * FROM profile.show_baselines();

-- Drop a baseline
SELECT profile.drop_baseline('incident_2024');
```

### Retention

Control how long samples are kept:

```sql
-- Set retention to 7 days for the local server
SELECT profile.set_server_max_sample_age('local', 7);
```

### Sample Information

```sql
-- Show available samples
SELECT * FROM profile.show_samples();

-- Show time spent taking samples (requires pg_profile.track_sample_timings = on)
SELECT * FROM v_sample_timings;
```

### Recommended Settings

```ini
track_activities = on
track_counts = on
track_io_timing = on
track_wal_io_timing = on      # PG 14+
track_functions = all
```
