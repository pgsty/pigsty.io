---
title: "documentdb_extended_rum"
linkTitle: "documentdb_extended_rum"
description: "DocumentDB Extended RUM index access method"
weight: 9030
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/documentdb/documentdb">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">documentdb/documentdb</div>
    <div class="ext-card__desc">https://github.com/documentdb/documentdb</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/documentdb-1.2-0.tar.gz intelrdfpmath-applied-2.0u3-1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">documentdb-1.2-0.tar.gz intelrdfpmath-applied-2.0u3-1.tar.gz</div>
    <div class="ext-card__desc">documentdb-1.2-0.tar.gz intelrdfpmath-applied-2.0u3-1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`documentdb`**](/ext/e/documentdb) | `1.2` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9000  | [**`documentdb`**](/ext/e/documentdb) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `documentdb_api` |
| 9010  | [**`documentdb_core`**](/ext/e/documentdb_core) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `documentdb_core` |
| 9030  | [**`documentdb_extended_rum`**](/ext/e/documentdb_extended_rum) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | `documentdb_extended_rum_catalog` |
{.ext-table .wide .expand}

| **Related** | [`documentdb`](/ext/e/documentdb) [`rum`](/ext/e/rum) [`pg_projection`](/ext/e/pg_projection) [`jsquery`](/ext/e/jsquery) [`pgbson`](/ext/e/pgbson) [`mongo_fdw`](/ext/e/mongo_fdw) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`pgjq`](/ext/e/pgjq) [`hll`](/ext/e/hll) [`roaringbitmap`](/ext/e/roaringbitmap) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 1.2-0. RPM requires external RUM on PG15–17.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `documentdb` | `documentdb` |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `documentdb_$v` | `postgresql$v-contrib`, `pg_cron_$v`, `pgvector_$v`, `rum_$v`, `postgis37_$v` |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-documentdb` | `postgresql-$v-cron`, `postgresql-$v-pgvector`, `postgresql-$v-rum`, `postgresql-$v-postgis-3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el9.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el9.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el10.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el10.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| d12.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| d12.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| d13.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
| d13.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
| u22.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u22.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u24.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u24.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u26.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
| u26.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
@ el9.x86_64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/documentdb_19-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/documentdb_19-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/documentdb_19-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/documentdb_19-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/documentdb_18-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/documentdb_18-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/documentdb_18-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/documentdb_18-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/documentdb_18-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/documentdb_18-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.2MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.2MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/documentdb_17-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/documentdb_17-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/documentdb_17-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/documentdb_17-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/documentdb_17-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/documentdb_17-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.5MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 6.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.2MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.2MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/documentdb_16-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/documentdb_16-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/documentdb_16-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/documentdb_16-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/documentdb_16-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/documentdb_16-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.5MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 6.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.2MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.2MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/documentdb_15-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/documentdb_15-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/documentdb_15-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/documentdb_15-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/documentdb_15-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/documentdb_15-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~bookworm_amd64.deb pigsty 0.117 5.6MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~bookworm_arm64.deb pigsty 0.117 5.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~trixie_amd64.deb pigsty 0.117 5.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~trixie_arm64.deb pigsty 0.117 5.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~jammy_amd64.deb pigsty 0.117 6.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~jammy_arm64.deb pigsty 0.117 6.2MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~noble_amd64.deb pigsty 0.117 5.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~noble_arm64.deb pigsty 0.117 5.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.5MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~resolute_amd64.deb pigsty 0.117 5.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.3MiB https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~resolute_arm64.deb pigsty 0.117 5.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `documentdb` using `pig build`:

```bash
pig build pkg documentdb         # build RPM / DEB packages
```


## Install

You can install `documentdb` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install documentdb
```

```bash {tab="pig" value="pig"}
pig ext install -y documentdb -v 19  # PG 19
pig ext install -y documentdb -v 18  # PG 18
pig ext install -y documentdb -v 17  # PG 17
pig ext install -y documentdb -v 16  # PG 16
pig ext install -y documentdb -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y documentdb_19       # PG 19
dnf install -y documentdb_18       # PG 18
dnf install -y documentdb_17       # PG 17
dnf install -y documentdb_16       # PG 16
dnf install -y documentdb_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-documentdb   # PG 19
apt install -y postgresql-18-documentdb   # PG 18
apt install -y postgresql-17-documentdb   # PG 17
apt install -y postgresql-16-documentdb   # PG 16
apt install -y postgresql-15-documentdb   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_cron, pg_documentdb_core, pg_documentdb, pg_documentdb_extended_rum'
```


**Create Extension**:

```sql
CREATE EXTENSION "documentdb_extended_rum" CASCADE;  -- requires: documentdb
```

## Usage

Sources:

- [DocumentDB Extended RUM README](https://github.com/documentdb/documentdb/blob/v1.0-0/pg_documentdb_extended_rum/README.md)
- [`documentdb_extended_rum` control file](https://github.com/documentdb/documentdb/blob/v1.0-0/pg_documentdb_extended_rum/documentdb_extended_rum.control)
- [Access-method SQL definitions](https://github.com/documentdb/documentdb/blob/v1.0-0/pg_documentdb_extended_rum/sql/documentdb_extended_rum--0.106-0.sql)
- [DocumentDB v1.0-0 changelog](https://github.com/documentdb/documentdb/blob/v1.0-0/CHANGELOG.md)
- [DocumentDB 1.2 release](https://github.com/documentdb/documentdb/releases/tag/v1.2-0)
- [1.2 control](https://github.com/documentdb/documentdb/blob/v1.2-0/pg_documentdb_extended_rum/documentdb_extended_rum.control)
- [1.1 to 1.2 SQL](https://github.com/documentdb/documentdb/blob/v1.2-0/pg_documentdb_extended_rum/sql/documentdb_extended_rum--1.1-0--1.2-0.sql)
- [Official upgrade procedure](https://github.com/documentdb/documentdb/blob/v1.2-0/packaging/README.md)

`documentdb_extended_rum` is DocumentDB's extended RUM index access method. It is an implementation component selected by DocumentDB's indexing layer, not a general-purpose application index or a replacement for installing `documentdb`.

### Configure and Install

The library can only be initialized from `shared_preload_libraries`. Preload it after the base DocumentDB libraries and restart PostgreSQL:

```ini
shared_preload_libraries = 'pg_cron, pg_documentdb_core, pg_documentdb, pg_documentdb_extended_rum'
documentdb.rum_library_load_option = 'require_documentdb_extended_rum'
```

Then install the extension using the same release as the base stack:

```sql
CREATE EXTENSION documentdb CASCADE;
CREATE EXTENSION documentdb_extended_rum;
```

DocumentDB deployment tooling normally owns this configuration. Existing databases should follow the release-specific upgrade procedure rather than switching an index handler ad hoc.

### Important Objects

- `documentdb_extended_rum` is the index access method registered by the extension.
- `documentdb_extended_rum_catalog` contains BSON operator families and classes used by DocumentDB.
- `documentdb.rum_library_load_option = 'require_documentdb_extended_rum'` directs the DocumentDB index layer to the adapter.
- The implementation is a RUM fork whose on-disk layout and content are designed to remain backward compatible with upstream RUM while changing query and volatile paths for document workloads.

### Operational Boundaries

Install and upgrade this component with matching `documentdb` and `documentdb_core` binaries. Do not build indexes with its internal operator classes directly unless following upstream development guidance; create and manage indexes through the DocumentDB APIs so metadata stays consistent.

In 1.0-0, `documentdb.rum_library_load_option` continues to default to `require_documentdb_extended_rum`. The release fixes concurrent root-split handling in vacuum, restores vacuum delays and interrupt checks, and enables targeted posting-tree pruning and empty entry-leaf pruning by default. Apply the matching upgrade SQL and validate existing indexes through supported DocumentDB operations.

### DocumentDB 1.2 changes

The 1.2 source supplies SQL version `1.2-0` for this component. Back up and upgrade it with the matching DocumentDB API/core stack; upgraded data cannot be safely downgraded to 1.0. The release fixes rightmost leaf splits that could overflow a page with large index terms. Reclaiming orphaned empty posting-tree leaves during vacuum cleanup is separately gated by `documentdb_rum.enable_vacuum_cleanup_posting_tree_pruning`, which is off by default. Do not assume this optional cleanup runs merely because the extension was upgraded.
