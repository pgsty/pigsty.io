---
title: "ddlx"
linkTitle: "ddlx"
description: "DDL eXtractor functions"
weight: 5080
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/lacanoid/pgddl">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">lacanoid/pgddl</div>
    <div class="ext-card__desc">https://github.com/lacanoid/pgddl</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgddl-0.32.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgddl-0.32.tar.gz</div>
    <div class="ext-card__desc">pgddl-0.32.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_ddlx`**](/ext/e/ddlx) | `0.32` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5080  | [**`ddlx`**](/ext/e/ddlx) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_readme`](/ext/e/pg_readme) [`pgdd`](/ext/e/pgdd) [`meta`](/ext/e/meta) [`pg_catcheck`](/ext/e/pg_catcheck) [`pg_get_functiondef`](/ext/e/pg_get_functiondef) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`pg_render`](/ext/e/pg_render) [`schedoc`](/ext/e/schedoc) [`pg_query_rewrite`](/ext/e/pg_query_rewrite) [`pgpdf`](/ext/e/pgpdf) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Upstream 0.31 tag is marked prerelease, as were the previously packaged 0.30 and 0.29 tags.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.32` | {{< pgvers "19,18,17,16,15" >}} | `pg_ddlx` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.32` | {{< pgvers "19,18,17,16,15" >}} | `ddlx_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.32` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-ddlx` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.32 4 | AVAIL PIGSTY 0.32 5 | AVAIL PIGSTY 0.32 8 | AVAIL PIGSTY 0.32 10 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.32 4 | AVAIL PIGSTY 0.32 5 | AVAIL PIGSTY 0.32 8 | AVAIL PIGSTY 0.32 10 |
| el9.x86_64 | AVAIL PIGSTY 0.32 4 | AVAIL PIGSTY 0.32 9 | AVAIL PIGSTY 0.32 10 | AVAIL PIGSTY 0.32 13 | AVAIL PIGSTY 0.32 15 |
| el9.aarch64 | AVAIL PIGSTY 0.32 4 | AVAIL PIGSTY 0.32 9 | AVAIL PIGSTY 0.32 10 | AVAIL PIGSTY 0.32 13 | AVAIL PIGSTY 0.32 15 |
| el10.x86_64 | AVAIL PIGSTY 0.32 4 | AVAIL PIGSTY 0.32 9 | AVAIL PIGSTY 0.32 10 | AVAIL PIGSTY 0.32 10 | AVAIL PIGSTY 0.32 10 |
| el10.aarch64 | AVAIL PIGSTY 0.32 4 | AVAIL PIGSTY 0.32 9 | AVAIL PIGSTY 0.32 10 | AVAIL PIGSTY 0.32 10 | AVAIL PIGSTY 0.32 10 |
| d12.x86_64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| d12.aarch64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| d13.x86_64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| d13.aarch64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| u22.x86_64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| u22.aarch64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| u24.x86_64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| u24.aarch64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| u26.x86_64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
| u26.aarch64 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 | AVAIL PIGSTY 0.32 1 |
@ el9.x86_64 19 ddlx_19 ddlx_19-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ddlx_19-0.32-1PGSTY.el9.noarch.rpm
@ el9.x86_64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/ddlx_19-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/ddlx_19-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/ddlx_19-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 ddlx_19 ddlx_19-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ddlx_19-0.32-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/ddlx_19-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/ddlx_19-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/ddlx_19-0.32-1PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 ddlx_19 ddlx_19-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ddlx_19-0.32-1PGSTY.el10.noarch.rpm
@ el10.x86_64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/ddlx_19-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/ddlx_19-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/ddlx_19-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 ddlx_19 ddlx_19-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ddlx_19-0.32-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/ddlx_19-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/ddlx_19-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 ddlx_19 ddlx_19-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/ddlx_19-0.32-1PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-ddlx postgresql-19-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-19-ddlx_0.32-1PGSTY~resolute_all.deb
@ el8.x86_64 18 ddlx_18 ddlx_18-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/ddlx_18-0.32-1PGSTY.el8.noarch.rpm
@ el8.x86_64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 35.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/ddlx_18-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/ddlx_18-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 ddlx_18 ddlx_18-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/ddlx_18-0.30-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 ddlx_18 ddlx_18-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/ddlx_18-0.32-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 35.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/ddlx_18-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/ddlx_18-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 ddlx_18 ddlx_18-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/ddlx_18-0.30-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ddlx_18-0.32-1PGSTY.el9.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 ddlx_18 ddlx_18-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/ddlx_18-0.30-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ddlx_18-0.32-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 ddlx_18 ddlx_18-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/ddlx_18-0.30-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ddlx_18-0.32-1PGSTY.el10.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 ddlx_18 ddlx_18-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/ddlx_18-0.30-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ddlx_18-0.32-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 ddlx_18 ddlx_18-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/ddlx_18-0.30-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-ddlx postgresql-18-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-18-ddlx_0.32-1PGSTY~resolute_all.deb
@ el8.x86_64 17 ddlx_17 ddlx_17-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/ddlx_17-0.32-1PGSTY.el8.noarch.rpm
@ el8.x86_64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 35.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/ddlx_17-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/ddlx_17-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 ddlx_17 ddlx_17-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/ddlx_17-0.30-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 17 ddlx_17 ddlx_17-0.29-1PGDG.rhel8.noarch.rpm pgdg 0.29 32.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/ddlx_17-0.29-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 ddlx_17 ddlx_17-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/ddlx_17-0.32-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 35.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/ddlx_17-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/ddlx_17-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 ddlx_17 ddlx_17-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/ddlx_17-0.30-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 ddlx_17 ddlx_17-0.29-1PGDG.rhel8.noarch.rpm pgdg 0.29 32.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/ddlx_17-0.29-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ddlx_17-0.32-1PGSTY.el9.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.30-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 17 ddlx_17 ddlx_17-0.29-1PGDG.rhel9.noarch.rpm pgdg 0.29 30.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/ddlx_17-0.29-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ddlx_17-0.32-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.30-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 ddlx_17 ddlx_17-0.29-1PGDG.rhel9.noarch.rpm pgdg 0.29 30.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/ddlx_17-0.29-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ddlx_17-0.32-1PGSTY.el10.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.30-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 17 ddlx_17 ddlx_17-0.29-1PGDG.rhel10.noarch.rpm pgdg 0.29 31.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/ddlx_17-0.29-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ddlx_17-0.32-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.30-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 ddlx_17 ddlx_17-0.29-1PGDG.rhel10.noarch.rpm pgdg 0.29 31.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/ddlx_17-0.29-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 29.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-ddlx postgresql-17-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-17-ddlx_0.32-1PGSTY~resolute_all.deb
@ el8.x86_64 16 ddlx_16 ddlx_16-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/ddlx_16-0.32-1PGSTY.el8.noarch.rpm
@ el8.x86_64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 35.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/ddlx_16-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/ddlx_16-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 ddlx_16 ddlx_16-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/ddlx_16-0.30-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 ddlx_16 ddlx_16-0.29-1PGDG.rhel8.noarch.rpm pgdg 0.29 32.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/ddlx_16-0.29-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 ddlx_16 ddlx_16-0.27-1PGDG.rhel8.noarch.rpm pgdg 0.27 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/ddlx_16-0.27-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 ddlx_16 ddlx_16-0.26-1PGDG.rhel8.noarch.rpm pgdg 0.26 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/ddlx_16-0.26-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 16 ddlx_16 ddlx_16-0.24-1PGDG.rhel8.noarch.rpm pgdg 0.24 30.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/ddlx_16-0.24-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/ddlx_16-0.32-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 34.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/ddlx_16-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/ddlx_16-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/ddlx_16-0.30-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.29-1PGDG.rhel8.noarch.rpm pgdg 0.29 32.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/ddlx_16-0.29-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.27-1PGDG.rhel8.noarch.rpm pgdg 0.27 31.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/ddlx_16-0.27-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.26-1PGDG.rhel8.noarch.rpm pgdg 0.26 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/ddlx_16-0.26-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 ddlx_16 ddlx_16-0.24-1PGDG.rhel8.noarch.rpm pgdg 0.24 30.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/ddlx_16-0.24-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ddlx_16-0.32-1PGSTY.el9.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.30-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.29-1PGDG.rhel9.noarch.rpm pgdg 0.29 30.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.29-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.27-1PGDG.rhel9.noarch.rpm pgdg 0.27 30.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.27-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.26-1PGDG.rhel9.noarch.rpm pgdg 0.26 29.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.26-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 16 ddlx_16 ddlx_16-0.24-1PGDG.rhel9.noarch.rpm pgdg 0.24 28.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/ddlx_16-0.24-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ddlx_16-0.32-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.30-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.29-1PGDG.rhel9.noarch.rpm pgdg 0.29 30.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.29-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.27-1PGDG.rhel9.noarch.rpm pgdg 0.27 30.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.27-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.26-1PGDG.rhel9.noarch.rpm pgdg 0.26 29.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.26-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 ddlx_16 ddlx_16-0.24-1PGDG.rhel9.noarch.rpm pgdg 0.24 28.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/ddlx_16-0.24-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ddlx_16-0.32-1PGSTY.el10.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.30-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 16 ddlx_16 ddlx_16-0.29-1PGDG.rhel10.noarch.rpm pgdg 0.29 31.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/ddlx_16-0.29-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ddlx_16-0.32-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.30-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 ddlx_16 ddlx_16-0.29-1PGDG.rhel10.noarch.rpm pgdg 0.29 31.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/ddlx_16-0.29-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-ddlx postgresql-16-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 26.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-16-ddlx_0.32-1PGSTY~resolute_all.deb
@ el8.x86_64 15 ddlx_15 ddlx_15-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/ddlx_15-0.32-1PGSTY.el8.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 34.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.30-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.29-1PGDG.rhel8.noarch.rpm pgdg 0.29 32.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.29-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.27-1PGDG.rhel8.noarch.rpm pgdg 0.27 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.27-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.26-1PGDG.rhel8.noarch.rpm pgdg 0.26 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.26-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.24-1PGDG.rhel8.noarch.rpm pgdg 0.24 30.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.24-1PGDG.rhel8.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.23-1.rhel8.noarch.rpm pgdg 0.23 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.23-1.rhel8.noarch.rpm
@ el8.x86_64 15 ddlx_15 ddlx_15-0.22-1.rhel8.noarch.rpm pgdg 0.22 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/ddlx_15-0.22-1.rhel8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.32-1PGSTY.el8.noarch.rpm pigsty 0.32 32.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/ddlx_15-0.32-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel8.10.noarch.rpm pgdg 0.32 34.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.32-1PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel8.10.noarch.rpm pgdg 0.30 34.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.30-5PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.30-1PGDG.rhel8.noarch.rpm pgdg 0.30 33.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.30-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.29-1PGDG.rhel8.noarch.rpm pgdg 0.29 32.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.29-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.27-1PGDG.rhel8.noarch.rpm pgdg 0.27 31.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.27-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.26-1PGDG.rhel8.noarch.rpm pgdg 0.26 30.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.26-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.24-1PGDG.rhel8.noarch.rpm pgdg 0.24 30.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.24-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.23-1.rhel8.noarch.rpm pgdg 0.23 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.23-1.rhel8.noarch.rpm
@ el8.aarch64 15 ddlx_15 ddlx_15-0.22-1.rhel8.noarch.rpm pgdg 0.22 29.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/ddlx_15-0.22-1.rhel8.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ddlx_15-0.32-1PGSTY.el9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.30-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.29-1PGDG.rhel9.noarch.rpm pgdg 0.29 30.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.29-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.27-1PGDG.rhel9.noarch.rpm pgdg 0.27 30.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.27-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.26-1PGDG.rhel9.noarch.rpm pgdg 0.26 29.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.26-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.24-1PGDG.rhel9.noarch.rpm pgdg 0.24 28.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.24-1PGDG.rhel9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.23-1.rhel9.noarch.rpm pgdg 0.23 28.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.23-1.rhel9.noarch.rpm
@ el9.x86_64 15 ddlx_15 ddlx_15-0.22-1.rhel9.noarch.rpm pgdg 0.22 29.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/ddlx_15-0.22-1.rhel9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.32-1PGSTY.el9.noarch.rpm pigsty 0.32 31.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ddlx_15-0.32-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel9.9.noarch.rpm pgdg 0.32 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.32-1PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel9.8.noarch.rpm pgdg 0.32 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.32-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel9.7.noarch.rpm pgdg 0.32 32.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.32-1PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel9.9.noarch.rpm pgdg 0.30 31.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.30-5PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.30-5PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel9.7.noarch.rpm pgdg 0.30 31.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.30-5PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.30-2PGDG.rhel9.8.noarch.rpm pgdg 0.30 31.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.30-2PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.30-1PGDG.rhel9.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.30-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.29-1PGDG.rhel9.noarch.rpm pgdg 0.29 30.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.29-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.27-1PGDG.rhel9.noarch.rpm pgdg 0.27 30.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.27-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.26-1PGDG.rhel9.noarch.rpm pgdg 0.26 29.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.26-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.24-1PGDG.rhel9.noarch.rpm pgdg 0.24 28.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.24-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.23-1.rhel9.noarch.rpm pgdg 0.23 28.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.23-1.rhel9.noarch.rpm
@ el9.aarch64 15 ddlx_15 ddlx_15-0.22-1.rhel9.noarch.rpm pgdg 0.22 28.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/ddlx_15-0.22-1.rhel9.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ddlx_15-0.32-1PGSTY.el10.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.30-1PGDG.rhel10.noarch.rpm
@ el10.x86_64 15 ddlx_15 ddlx_15-0.29-1PGDG.rhel10.noarch.rpm pgdg 0.29 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/ddlx_15-0.29-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.32-1PGSTY.el10.noarch.rpm pigsty 0.32 31.3KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ddlx_15-0.32-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel10.3.noarch.rpm pgdg 0.32 32.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.32-1PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel10.2.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.32-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.32-1PGDG.rhel10.1.noarch.rpm pgdg 0.32 32.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.32-1PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel10.3.noarch.rpm pgdg 0.30 32.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.30-5PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel10.2.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.30-5PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.30-5PGDG.rhel10.1.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.30-5PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.30-2PGDG.rhel10.2.noarch.rpm pgdg 0.30 31.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.30-2PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.30-1PGDG.rhel10.noarch.rpm pgdg 0.30 32.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.30-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 ddlx_15 ddlx_15-0.29-1PGDG.rhel10.noarch.rpm pgdg 0.29 31.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/ddlx_15-0.29-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~bookworm_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~trixie_all.deb pigsty 0.32 28.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~jammy_all.deb pigsty 0.32 26.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 25.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~noble_all.deb pigsty 0.32 25.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 25.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-ddlx postgresql-15-ddlx_0.32-1PGSTY~resolute_all.deb pigsty 0.32 25.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/ddlx/postgresql-15-ddlx_0.32-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_ddlx` using `pig build`:

```bash
pig build pkg pg_ddlx         # build RPM / DEB packages
```


## Install

You can install `pg_ddlx` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_ddlx
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_ddlx -v 19  # PG 19
pig ext install -y pg_ddlx -v 18  # PG 18
pig ext install -y pg_ddlx -v 17  # PG 17
pig ext install -y pg_ddlx -v 16  # PG 16
pig ext install -y pg_ddlx -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y ddlx_19       # PG 19
dnf install -y ddlx_18       # PG 18
dnf install -y ddlx_17       # PG 17
dnf install -y ddlx_16       # PG 16
dnf install -y ddlx_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-ddlx   # PG 19
apt install -y postgresql-18-ddlx   # PG 18
apt install -y postgresql-17-ddlx   # PG 17
apt install -y postgresql-16-ddlx   # PG 16
apt install -y postgresql-15-ddlx   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "ddlx";
```




## Usage

> [ddlx: DDL eXtractor functions](https://github.com/lacanoid/pgddl)

ddlx is a SQL-only extension that generates DDL scripts from PostgreSQL system catalogs. It provides three main functions that accept an OID and work with all `reg*` object identifier types.

### Core Functions

```sql
-- Generate CREATE statement for an object
SELECT ddlx_create('my_table'::regclass);
SELECT ddlx_create('my_type'::regtype);
SELECT ddlx_create('my_function'::regproc);
SELECT ddlx_create(current_role::regrole);

-- Generate DROP statement
SELECT ddlx_drop('my_table'::regclass);

-- Generate full DDL script with dependency tree
SELECT ddlx_script('my_table'::regclass);
SELECT ddlx_script('my_enum');
SELECT ddlx_script(current_role::regrole);
```

### Options

Options are passed as a text array (e.g., `'{ine,nodcl}'`):

```sql
SELECT ddlx_create('my_table'::regclass, '{ine}');        -- add IF NOT EXISTS
SELECT ddlx_create('my_type'::regtype, '{noowner}');       -- omit ALTER SET OWNER
SELECT ddlx_script('my_table'::regclass, '{drop}');        -- include DROP statements
```

Available options: `drop`, `nodrop`, `owner`, `noowner`, `nogrants`, `nodcl`, `noalter`, `ine` (IF NOT EXISTS), `ie` (IF EXISTS), `ext`, `lite`, `nowrap`, `nopartitions`, `comments`, `nocomments`, `nostorage`, `noconstraints`, `noindexes`, `nosettings`, `notriggers`, `grantor`, `data`.

### For Objects Without reg* Types

```sql
SELECT ddlx_create(oid) FROM pg_foreign_data_wrapper WHERE fdwname = 'postgres_fdw';
SELECT ddlx_create(oid) FROM pg_database WHERE datname = current_database();
```

### Additional Functions

```sql
-- Identify any object by OID
SELECT * FROM ddlx_identify(oid);

-- Describe columns of a class
SELECT * FROM ddlx_describe('my_table'::regclass);

-- Get individual definition parts
SELECT * FROM ddlx_definitions(oid);

-- Generate pre-data creation statements only
SELECT ddlx_createonly('my_table'::regclass);

-- Generate post-data alteration statements
SELECT ddlx_alter('my_table'::regclass);

-- Search function/view bodies by regex
SELECT ddlx_create(objid) FROM ddlx_apropos('users');

-- Get GRANT statements
SELECT ddlx_grants('my_table'::regclass);
```
