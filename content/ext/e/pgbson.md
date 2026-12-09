---
title: "pgbson"
linkTitle: "pgbson"
description: "BSON data type and accessor functions for PostgreSQL"
weight: 3910
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/buzzm/postgresbson">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">buzzm/postgresbson</div>
    <div class="ext-card__desc">https://github.com/buzzm/postgresbson</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/postgresbson-2.2.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">postgresbson-2.2.0.tar.gz</div>
    <div class="ext-card__desc">postgresbson-2.2.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgbson`**](/ext/e/pgbson) | `2.2.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3910  | [**`pgbson`**](/ext/e/pgbson) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pgjq`](/ext/e/pgjq) [`jsquery`](/ext/e/jsquery) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`pg_projection`](/ext/e/pg_projection) [`hstore`](/ext/e/hstore) [`jsonb_plperl`](/ext/e/jsonb_plperl) [`documentdb`](/ext/e/documentdb) [`jsonb_plpython3u`](/ext/e/jsonb_plpython3u) [`jsonb_plperlu`](/ext/e/jsonb_plperlu) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGXN bson 2.2.0; SQL 2.2; upgrade library then extension; no REINDEX.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.2.0` | {{< pgvers "19,18,17,16,15" >}} | `pgbson` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresbson_$v` | `libbson` |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgbson` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.2.0 4 | AVAIL PGDG 2.2.0 4 | AVAIL PGDG 2.2.0 4 | AVAIL PGDG 2.2.0 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.2.0 4 | AVAIL PGDG 2.2.0 4 | AVAIL PGDG 2.2.0 4 | AVAIL PGDG 2.2.0 4 |
| el9.x86_64 | AVAIL PGDG 2.2.0 3 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 |
| el9.aarch64 | AVAIL PGDG 2.2.0 3 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 |
| el10.x86_64 | AVAIL PGDG 2.2.0 3 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 |
| el10.aarch64 | AVAIL PGDG 2.2.0 3 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 | AVAIL PGDG 2.2.0 8 |
| d12.x86_64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 | AVAIL PIGSTY 2.2.0 1 |
@ el9.x86_64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/postgresbson_19-2.2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/postgresbson_19-2.2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/postgresbson_19-2.2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/postgresbson_19-2.2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/postgresbson_19-2.2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/postgresbson_19-2.2.0-3PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/postgresbson_19-2.2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/postgresbson_19-2.2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/postgresbson_19-2.2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.2.0 37.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/postgresbson_19-2.2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 37.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/postgresbson_19-2.2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 postgresbson_19 postgresbson_19-2.2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 37.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/postgresbson_19-2.2.0-3PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb pigsty 2.2.0 46.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb pigsty 2.2.0 45.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~trixie_amd64.deb pigsty 2.2.0 46.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~trixie_arm64.deb pigsty 2.2.0 45.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~jammy_amd64.deb pigsty 2.2.0 48.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~jammy_arm64.deb pigsty 2.2.0 47.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~noble_amd64.deb pigsty 2.2.0 47.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~noble_arm64.deb pigsty 2.2.0 47.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~resolute_amd64.deb pigsty 2.2.0 47.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgbson postgresql-19-pgbson_2.2.0-1PGSTY~resolute_arm64.deb pigsty 2.2.0 47.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-19-pgbson_2.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/postgresbson_18-2.2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/postgresbson_18-2.2.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-1PGSTY.el8.x86_64.rpm pigsty 2.2.0 54.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgresbson_18-2.2.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/postgresbson_18-2.2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/postgresbson_18-2.2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/postgresbson_18-2.2.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-1PGSTY.el8.aarch64.rpm pigsty 2.2.0 54.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgresbson_18-2.2.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/postgresbson_18-2.2.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgresbson_18-2.2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgresbson_18-2.2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgresbson_18-2.2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-2PGSTY.el9.x86_64.rpm pigsty 2.2.0 54.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postgresbson_18-2.2.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgresbson_18-2.2.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgresbson_18-2.2.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgresbson_18-2.2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/postgresbson_18-2.2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgresbson_18-2.2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgresbson_18-2.2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgresbson_18-2.2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-2PGSTY.el9.aarch64.rpm pigsty 2.2.0 54.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postgresbson_18-2.2.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgresbson_18-2.2.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgresbson_18-2.2.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgresbson_18-2.2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/postgresbson_18-2.2.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgresbson_18-2.2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgresbson_18-2.2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgresbson_18-2.2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-2PGSTY.el10.x86_64.rpm pigsty 2.2.0 55.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postgresbson_18-2.2.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgresbson_18-2.2.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgresbson_18-2.2.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgresbson_18-2.2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/postgresbson_18-2.2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.2.0 37.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgresbson_18-2.2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgresbson_18-2.2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgresbson_18-2.2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-2PGSTY.el10.aarch64.rpm pigsty 2.2.0 55.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postgresbson_18-2.2.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgresbson_18-2.2.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-2PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgresbson_18-2.2.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgresbson_18-2.2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresbson_18 postgresbson_18-2.2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/postgresbson_18-2.2.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb pigsty 2.2.0 46.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb pigsty 2.2.0 45.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~trixie_amd64.deb pigsty 2.2.0 46.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~trixie_arm64.deb pigsty 2.2.0 45.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~jammy_amd64.deb pigsty 2.2.0 48.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~jammy_arm64.deb pigsty 2.2.0 47.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~noble_amd64.deb pigsty 2.2.0 47.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~noble_arm64.deb pigsty 2.2.0 47.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~resolute_amd64.deb pigsty 2.2.0 47.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgbson postgresql-18-pgbson_2.2.0-1PGSTY~resolute_arm64.deb pigsty 2.2.0 47.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-18-pgbson_2.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/postgresbson_17-2.2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/postgresbson_17-2.2.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-1PGSTY.el8.x86_64.rpm pigsty 2.2.0 54.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgresbson_17-2.2.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/postgresbson_17-2.2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/postgresbson_17-2.2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/postgresbson_17-2.2.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-1PGSTY.el8.aarch64.rpm pigsty 2.2.0 54.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgresbson_17-2.2.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/postgresbson_17-2.2.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresbson_17-2.2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresbson_17-2.2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresbson_17-2.2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-2PGSTY.el9.x86_64.rpm pigsty 2.2.0 55.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postgresbson_17-2.2.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresbson_17-2.2.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresbson_17-2.2.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresbson_17-2.2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresbson_17-2.2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgresbson_17-2.2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgresbson_17-2.2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgresbson_17-2.2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-2PGSTY.el9.aarch64.rpm pigsty 2.2.0 54.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postgresbson_17-2.2.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgresbson_17-2.2.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgresbson_17-2.2.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgresbson_17-2.2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/postgresbson_17-2.2.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgresbson_17-2.2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgresbson_17-2.2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgresbson_17-2.2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-2PGSTY.el10.x86_64.rpm pigsty 2.2.0 55.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postgresbson_17-2.2.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgresbson_17-2.2.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgresbson_17-2.2.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgresbson_17-2.2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/postgresbson_17-2.2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgresbson_17-2.2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgresbson_17-2.2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgresbson_17-2.2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-2PGSTY.el10.aarch64.rpm pigsty 2.2.0 55.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postgresbson_17-2.2.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgresbson_17-2.2.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-2PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgresbson_17-2.2.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgresbson_17-2.2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresbson_17 postgresbson_17-2.2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/postgresbson_17-2.2.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb pigsty 2.2.0 45.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb pigsty 2.2.0 45.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~trixie_amd64.deb pigsty 2.2.0 46.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~trixie_arm64.deb pigsty 2.2.0 45.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~jammy_amd64.deb pigsty 2.2.0 49.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~jammy_arm64.deb pigsty 2.2.0 48.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~noble_amd64.deb pigsty 2.2.0 47.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~noble_arm64.deb pigsty 2.2.0 47.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~resolute_amd64.deb pigsty 2.2.0 47.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgbson postgresql-17-pgbson_2.2.0-1PGSTY~resolute_arm64.deb pigsty 2.2.0 47.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-17-pgbson_2.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/postgresbson_16-2.2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/postgresbson_16-2.2.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-1PGSTY.el8.x86_64.rpm pigsty 2.2.0 54.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgresbson_16-2.2.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/postgresbson_16-2.2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/postgresbson_16-2.2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/postgresbson_16-2.2.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-1PGSTY.el8.aarch64.rpm pigsty 2.2.0 54.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgresbson_16-2.2.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/postgresbson_16-2.2.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgresbson_16-2.2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgresbson_16-2.2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgresbson_16-2.2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-2PGSTY.el9.x86_64.rpm pigsty 2.2.0 55.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postgresbson_16-2.2.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgresbson_16-2.2.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgresbson_16-2.2.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgresbson_16-2.2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/postgresbson_16-2.2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgresbson_16-2.2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgresbson_16-2.2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgresbson_16-2.2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-2PGSTY.el9.aarch64.rpm pigsty 2.2.0 54.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postgresbson_16-2.2.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgresbson_16-2.2.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgresbson_16-2.2.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgresbson_16-2.2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/postgresbson_16-2.2.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgresbson_16-2.2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgresbson_16-2.2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgresbson_16-2.2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-2PGSTY.el10.x86_64.rpm pigsty 2.2.0 55.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postgresbson_16-2.2.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgresbson_16-2.2.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgresbson_16-2.2.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgresbson_16-2.2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/postgresbson_16-2.2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgresbson_16-2.2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgresbson_16-2.2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgresbson_16-2.2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-2PGSTY.el10.aarch64.rpm pigsty 2.2.0 55.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postgresbson_16-2.2.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgresbson_16-2.2.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-2PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgresbson_16-2.2.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgresbson_16-2.2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresbson_16 postgresbson_16-2.2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/postgresbson_16-2.2.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb pigsty 2.2.0 45.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb pigsty 2.2.0 45.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~trixie_amd64.deb pigsty 2.2.0 46.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~trixie_arm64.deb pigsty 2.2.0 45.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~jammy_amd64.deb pigsty 2.2.0 49.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~jammy_arm64.deb pigsty 2.2.0 48.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~noble_amd64.deb pigsty 2.2.0 47.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~noble_arm64.deb pigsty 2.2.0 47.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~resolute_amd64.deb pigsty 2.2.0 47.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgbson postgresql-16-pgbson_2.2.0-1PGSTY~resolute_arm64.deb pigsty 2.2.0 47.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-16-pgbson_2.2.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/postgresbson_15-2.2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/postgresbson_15-2.2.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-1PGSTY.el8.x86_64.rpm pigsty 2.2.0 54.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/postgresbson_15-2.2.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.2.0 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/postgresbson_15-2.2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/postgresbson_15-2.2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/postgresbson_15-2.2.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-1PGSTY.el8.aarch64.rpm pigsty 2.2.0 53.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/postgresbson_15-2.2.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.2.0 36.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/postgresbson_15-2.2.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgresbson_15-2.2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgresbson_15-2.2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgresbson_15-2.2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-2PGSTY.el9.x86_64.rpm pigsty 2.2.0 55.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/postgresbson_15-2.2.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgresbson_15-2.2.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgresbson_15-2.2.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgresbson_15-2.2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.2.0 36.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/postgresbson_15-2.2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgresbson_15-2.2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgresbson_15-2.2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgresbson_15-2.2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-2PGSTY.el9.aarch64.rpm pigsty 2.2.0 54.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/postgresbson_15-2.2.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgresbson_15-2.2.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgresbson_15-2.2.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgresbson_15-2.2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.2.0 36.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/postgresbson_15-2.2.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgresbson_15-2.2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgresbson_15-2.2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgresbson_15-2.2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-2PGSTY.el10.x86_64.rpm pigsty 2.2.0 55.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/postgresbson_15-2.2.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgresbson_15-2.2.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgresbson_15-2.2.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.2.0 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgresbson_15-2.2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/postgresbson_15-2.2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.2.0 37.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgresbson_15-2.2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgresbson_15-2.2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 37.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgresbson_15-2.2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-2PGSTY.el10.aarch64.rpm pigsty 2.2.0 54.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/postgresbson_15-2.2.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgresbson_15-2.2.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-2PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgresbson_15-2.2.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgresbson_15-2.2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresbson_15 postgresbson_15-2.2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.2.0 36.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/postgresbson_15-2.2.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb pigsty 2.2.0 45.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb pigsty 2.2.0 45.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~trixie_amd64.deb pigsty 2.2.0 45.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~trixie_arm64.deb pigsty 2.2.0 45.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~jammy_amd64.deb pigsty 2.2.0 49.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~jammy_arm64.deb pigsty 2.2.0 48.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~noble_amd64.deb pigsty 2.2.0 47.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~noble_arm64.deb pigsty 2.2.0 46.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~resolute_amd64.deb pigsty 2.2.0 47.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgbson postgresql-15-pgbson_2.2.0-1PGSTY~resolute_arm64.deb pigsty 2.2.0 47.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/postgresbson/postgresql-15-pgbson_2.2.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgbson` using `pig build`:

```bash
pig build pkg pgbson         # build RPM / DEB packages
```


## Install

You can install `pgbson` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgbson
```

```bash {tab="pig" value="pig"}
pig ext install -y pgbson -v 19  # PG 19
pig ext install -y pgbson -v 18  # PG 18
pig ext install -y pgbson -v 17  # PG 17
pig ext install -y pgbson -v 16  # PG 16
pig ext install -y pgbson -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postgresbson_19       # PG 19
dnf install -y postgresbson_18       # PG 18
dnf install -y postgresbson_17       # PG 17
dnf install -y postgresbson_16       # PG 16
dnf install -y postgresbson_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgbson   # PG 19
apt install -y postgresql-18-pgbson   # PG 18
apt install -y postgresql-17-pgbson   # PG 17
apt install -y postgresql-16-pgbson   # PG 16
apt install -y postgresql-15-pgbson   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgbson";
```

## Usage

Sources:

- [pgbson 2.2.0 README](https://api.pgxn.org/src/bson/bson-2.2.0/README.md)
- [pgbson 2.2 control file](https://api.pgxn.org/src/bson/bson-2.2.0/pgbson.control)
- [pgbson 2.2 SQL API](https://api.pgxn.org/src/bson/bson-2.2.0/pgbson--2.2.sql)

`pgbson` adds a BSON data type, typed dot-path accessors, JSON-style navigation, casts, comparison operators, and btree/hash indexing. The PGXN distribution release is `2.2.0`, while the SQL extension version is `2.2`. Use BSON when binary round-trip fidelity or BSON-specific scalar types matter; use `jsonb` when PostgreSQL-native JSON indexing is the primary requirement.

### Install and Store BSON

```sql
CREATE EXTENSION pgbson;
SELECT pgbson_version();

CREATE TABLE events (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  payload bson NOT NULL
);

INSERT INTO events (payload)
VALUES ('{"user":{"name":"Ada"},"attempt":3}'::jsonb::bson);
```

The native module depends on `libbson`. The implicit `bytea`-to-`bson` cast validates BSON input, while the reverse cast preserves the binary representation.

### Extract Values

Typed accessors avoid materializing each intermediate document:

```sql
SELECT bson_get_string(payload, 'user.name'),
       bson_get_int32(payload, 'attempt')
FROM events;
```

Other typed getters cover 64-bit integers, doubles, decimals, datetimes, binary values, booleans, embedded BSON documents, and JSONB arrays. A missing path or a type mismatch returns `NULL`, so validate the expected BSON schema at ingestion when those cases must be distinguished.

Version 2.1 adds a type-agnostic terminal extractor:

```sql
SELECT bson_get_value(payload, 'user.name')
FROM events;
-- { "_" : "Ada" }
```

`bson_get_value` always wraps the selected scalar, array, or document under the key `_`. Remove exactly that one wrapper in the caller. It intentionally has no chainable `->` equivalent.

### Navigate, Compare, and Index

```sql
SELECT payload->'user'->>'name'
FROM events;

CREATE INDEX events_user_name_idx
ON events (bson_get_string(payload, 'user.name'));

CREATE INDEX events_payload_btree_idx ON events (payload);
CREATE INDEX events_payload_hash_idx ON events USING hash (payload);
```

Version 2.1 provides logical comparison operators `=`, `<>`, `<`, `<=`, `>`, and `>=`; `==` and `<<>>` perform binary equality and inequality. The default btree operator class uses logical BSON comparison, while the hash operator class uses binary equality. Choose intentionally when field order or byte identity matters.

### Upgrade and Caveats

```sql
ALTER EXTENSION pgbson UPDATE TO '2.2';
```

- Installing a 2.1 shared library does not update an existing 2.0 extension's SQL objects; run the extension update after installing the files.
- The 2.1 shared library fixes a backend crash when `bson_get_bson()` or `->` resolves to a scalar endpoint. Earlier binaries should be replaced even when an application does not yet use the new 2.1 SQL function.
- BSON-to-JSON/JSONB casts use Extended JSON. BSON and JSONB have different type, equality, and ordering semantics, so conversion is not lossless for every workflow.
- In 2.1, `->>` on a BSON datetime includes the trailing `Z`; `bson_get_datetime()` is unchanged. Check clients that compare the old text form.
- BSON top-level values are documents, not bare arrays or scalars. `bson_get_value` uses its `_` wrapper to return any nested shape within that restriction.

### Binary Fixes in 2.1.1

Distribution 2.1.1 retains SQL version 2.1: install the new library and reconnect, with no SQL extension update for an existing 2.1 installation. It fixes the BSON binary receive function reading the wrong memory and crashing a backend, affecting binary COPY and drivers sending binary parameters; text input was unaffected. `bson_get_datetime` now returns NULL for dates outside PostgreSQL timestamp range. Truncation at embedded NUL in `bson_get_string` and `->>` is newly documented, not new behavior.

### Current Upgrade Boundary in 2.2.0

Distribution 2.2.0 installs SQL version 2.2. Comparison functions now use C implementations, removing comparison hijacking through same-name functions on `search_path`. Install the new library before applying the SQL update above; existing indexes do not need rebuilding for this change. The release includes 2.1.2 fixes for libbson compatibility, encoding conversion and invalid input handling. Invalid UTF-8 validation still depends on the libbson version: old key validation does not establish full string-value validation. Use matching library and SQL files; the earlier 2.1.1 no-SQL-update note does not apply to this upgrade.
