---
title: "pg_readme_test_extension"
linkTitle: "pg_readme_test_extension"
description: "Fixture extension used to test pg_readme document generation"
weight: 4301
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/bigsmoke/pg_readme/tree/master/pg_readme_test_extension">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">master/pg_readme_test_extension</div>
    <div class="ext-card__desc">https://github.com/bigsmoke/pg_readme/tree/master/pg_readme_test_extension</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_readme-0.7.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_readme-0.7.1.tar.gz</div>
    <div class="ext-card__desc">pg_readme-0.7.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_readme`**](/ext/e/pg_readme) | `0.7.1` | <a class="ext-badge ext-badge--cate util" href="/ext/cate/util">UTIL</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4300  | [**`pg_readme`**](/ext/e/pg_readme) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 4301  | [**`pg_readme_test_extension`**](/ext/e/pg_readme_test_extension) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_readme`](/ext/e/pg_readme) [`schedoc`](/ext/e/schedoc) [`ddlx`](/ext/e/ddlx) [`pgpdf`](/ext/e/pgpdf) [`pg_render`](/ext/e/pg_render) [`pgdd`](/ext/e/pgdd) [`meta`](/ext/e/meta) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Test fixture; control default_version=forever; no hstore dependency. Catalog 0.7.1; PGDG RPM/PIGSTY DEB.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#util) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `0.7.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_readme` | - |
| [**RPM**](/ext/rpm#util) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.7.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_readme_$v` | - |
| [**DEB**](/ext/deb#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.7.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-readme` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 3 |
| el9.x86_64 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 |
| el9.aarch64 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 |
| el10.x86_64 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 |
| el10.aarch64 | AVAIL PGDG 0.7.1 3 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 | AVAIL PGDG 0.7.1 7 |
| d12.x86_64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 | AVAIL PIGSTY 0.7.1 1 |
@ el9.x86_64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_readme_19-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_readme_19-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_readme_19-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_readme_19-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_readme_19-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_readme_19-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_readme_19-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_readme_19-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_readme_19-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_readme_19-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_readme_19-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pg_readme_19 pg_readme_19-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_readme_19-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-readme postgresql-19-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-19-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readme_18-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readme_18-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_readme_18-0.7.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readme_18-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readme_18-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_readme_18-0.7.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readme_18-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readme_18-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readme_18-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readme_18-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readme_18-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readme_18-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_readme_18-0.7.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readme_18-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readme_18-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readme_18-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readme_18-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readme_18-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readme_18-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_readme_18-0.7.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readme_18-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readme_18-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readme_18-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readme_18-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readme_18-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readme_18-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_readme_18-0.7.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readme_18-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readme_18-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readme_18-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readme_18-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_readme_18 pg_readme_18-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readme_18-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readme_18-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pg_readme_18 pg_readme_18-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_readme_18-0.7.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-readme postgresql-18-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-18-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readme_17-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readme_17-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_readme_17-0.7.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readme_17-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readme_17-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_readme_17-0.7.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readme_17-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readme_17-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readme_17-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readme_17-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readme_17-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readme_17-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_readme_17-0.7.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readme_17-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readme_17-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readme_17-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readme_17-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readme_17-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readme_17-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_readme_17-0.7.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readme_17-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readme_17-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readme_17-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readme_17-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readme_17-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readme_17-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_readme_17-0.7.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readme_17-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readme_17-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readme_17-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readme_17-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_readme_17 pg_readme_17-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readme_17-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readme_17-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pg_readme_17 pg_readme_17-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_readme_17-0.7.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-readme postgresql-17-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-17-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readme_16-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readme_16-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_readme_16-0.7.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readme_16-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readme_16-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_readme_16-0.7.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readme_16-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readme_16-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readme_16-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readme_16-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readme_16-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readme_16-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_readme_16-0.7.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readme_16-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readme_16-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readme_16-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readme_16-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readme_16-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readme_16-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_readme_16-0.7.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readme_16-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readme_16-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readme_16-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readme_16-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readme_16-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readme_16-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_readme_16-0.7.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readme_16-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readme_16-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readme_16-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readme_16-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_readme_16 pg_readme_16-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readme_16-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readme_16-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pg_readme_16 pg_readme_16-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_readme_16-0.7.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-readme postgresql-16-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-16-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readme_15-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readme_15-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_readme_15-0.7.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 33.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readme_15-0.7.1-4PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel8.10.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readme_15-0.7.1-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel8.noarch.rpm pgdg 0.7.0 31.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_readme_15-0.7.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readme_15-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readme_15-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readme_15-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readme_15-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readme_15-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readme_15-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_readme_15-0.7.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel9.9.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readme_15-0.7.1-4PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readme_15-0.7.1-4PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readme_15-0.7.1-4PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readme_15-0.7.1-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel9.7.noarch.rpm pgdg 0.7.1 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readme_15-0.7.1-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.7.0 30.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readme_15-0.7.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel9.noarch.rpm pgdg 0.7.0 30.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_readme_15-0.7.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readme_15-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readme_15-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readme_15-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readme_15-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readme_15-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readme_15-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_readme_15-0.7.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel10.3.noarch.rpm pgdg 0.7.1 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readme_15-0.7.1-4PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readme_15-0.7.1-4PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-4PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readme_15-0.7.1-4PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readme_15-0.7.1-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_readme_15 pg_readme_15-0.7.1-1PGDG.rhel10.1.noarch.rpm pgdg 0.7.1 31.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readme_15-0.7.1-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.7.0 31.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readme_15-0.7.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pg_readme_15 pg_readme_15-0.7.0-1PGDG.rhel10.noarch.rpm pgdg 0.7.0 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_readme_15-0.7.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~bookworm_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~trixie_all.deb pigsty 0.7.1 19.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~jammy_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~noble_all.deb pigsty 0.7.1 20.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-readme postgresql-15-pg-readme_0.7.1-1PGSTY~resolute_all.deb pigsty 0.7.1 20.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-readme/postgresql-15-pg-readme_0.7.1-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_readme` using `pig build`:

```bash
pig build pkg pg_readme         # build RPM / DEB packages
```


## Install

You can install `pg_readme` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_readme
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_readme -v 19  # PG 19
pig ext install -y pg_readme -v 18  # PG 18
pig ext install -y pg_readme -v 17  # PG 17
pig ext install -y pg_readme -v 16  # PG 16
pig ext install -y pg_readme -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_readme_19       # PG 19
dnf install -y pg_readme_18       # PG 18
dnf install -y pg_readme_17       # PG 17
dnf install -y pg_readme_16       # PG 16
dnf install -y pg_readme_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-readme   # PG 19
apt install -y postgresql-18-pg-readme   # PG 18
apt install -y postgresql-17-pg-readme   # PG 17
apt install -y postgresql-16-pg-readme   # PG 16
apt install -y postgresql-15-pg-readme   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_readme_test_extension";
```

## Usage

Sources:

- [pg_readme 0.7.1 README](https://api.pgxn.org/src/pg_readme/pg_readme-0.7.1/README.md)
- [Test-extension control file](https://api.pgxn.org/src/pg_readme/pg_readme-0.7.1/pg_readme_test_extension/pg_readme_test_extension.control)
- [Test-extension SQL fixture](https://api.pgxn.org/src/pg_readme/pg_readme-0.7.1/pg_readme_test_extension/pg_readme_test_extension--forever.sql)
- [Pigsty package matrix](https://pgext.cloud/ext/pg_readme_test_extension)

`pg_readme_test_extension` is the bundled integration-test fixture for `pg_readme`. It installs commented domains, types, tables, views, routines, triggers, and processing instructions so upstream can verify `pg_extension_readme()`. It is not an application feature or a production dependency.

### Exercise the Fixture

```sql
CREATE EXTENSION pg_readme CASCADE;
CREATE EXTENSION pg_readme_test_extension;

SELECT pg_extension_readme('pg_readme_test_extension'::name);
```

Use the output to test or demonstrate the generator, then remove the fixture from a disposable database:

```sql
DROP EXTENSION pg_readme_test_extension;
```

### Boundary and Caveats

- The upstream distribution version is 0.7.1, but this fixture's control version is deliberately the literal `forever`.
- The fixture ships with `pg_readme`; current Pigsty DEB packages are 0.7.1 and RPM packages remain 0.7.0. The extension version stays `forever` on both sides.
- It is relocatable, does not require `hstore` itself, and creates sample objects with generic names. Install it only where those objects cannot collide with real application schemas.
- Its SQL surface exists to cover generator behavior and can change as tests evolve. Do not build application code against the fixture objects.
