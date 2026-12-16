---
title: "pgq_node"
linkTitle: "pgq_node"
description: "Node registration and watermark tracking for cascaded PgQ queues"
weight: 2655
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgq/pgq-node">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgq/pgq-node</div>
    <div class="ext-card__desc">https://github.com/pgq/pgq-node</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgq_node-3.5.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgq_node-3.5.1.tar.gz</div>
    <div class="ext-card__desc">pgq_node-3.5.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgq_node`**](/ext/e/pgq_node) | `3.5.1` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2655  | [**`pgq_node`**](/ext/e/pgq_node) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **Related** | [`pgq`](/ext/e/pgq) [`pgq`](/ext/e/pgq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Separate PgQ node release.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `3.5.1` | {{< pgvers "19,18,17,16,15" >}} | `pgq_node` | `pgq` |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.5.1` | {{< pgvers "19,18,17,16,15" >}} | `pgq_node_$v` | `pgq_$v` |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.5` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgq-node` | `postgresql-$v-pgq3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 | AVAIL PIGSTY 3.5 1 |
| el9.x86_64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| el9.aarch64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| el10.x86_64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| el10.aarch64 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 | AVAIL PIGSTY 3.5.1 1 |
| d12.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| d12.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| d13.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| d13.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u22.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u22.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u24.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u24.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u26.x86_64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
| u26.aarch64 | AVAIL PGDG 3.5 1 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 | AVAIL PGDG 3.5 3 |
@ el9.x86_64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgq_node_19-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pgq_node_19 pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgq_node_19-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg12+1_all.deb
@ d13.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg13+1_all.deb
@ u22.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u24.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u26.x86_64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-pgq-node postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-19-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ el8.x86_64 18 pgq_node_18 pgq_node_18-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgq_node_18-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pgq_node_18 pgq_node_18-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgq_node_18-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgq_node_18-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pgq_node_18 pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgq_node_18-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgq-node postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-18-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ el8.x86_64 17 pgq_node_17 pgq_node_17-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgq_node_17-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pgq_node_17 pgq_node_17-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgq_node_17-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgq_node_17-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pgq_node_17 pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgq_node_17-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgq-node postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-17-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ el8.x86_64 16 pgq_node_16 pgq_node_16-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgq_node_16-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pgq_node_16 pgq_node_16-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgq_node_16-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgq_node_16-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pgq_node_16 pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgq_node_16-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgq-node postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-16-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ el8.x86_64 15 pgq_node_15 pgq_node_15-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgq_node_15-3.5-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pgq_node_15 pgq_node_15-3.5-1PGSTY.el8.noarch.rpm pigsty 3.5 19.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgq_node_15-3.5-1PGSTY.el8.noarch.rpm
@ el9.x86_64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm pigsty 3.5.1 19.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgq_node_15-3.5.1-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pgq_node_15 pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm pigsty 3.5.1 19.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgq_node_15-3.5.1-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg12+1_all.deb
@ d13.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg13+1_all.deb
@ u22.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb pgdg 3.5 12.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg22.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb pgdg 3.5 12.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb pgdg 3.5 12.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg24.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb pgdg 3.5 12.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-11.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-10.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgq-node postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb pgdg 3.5 12.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgq-node/postgresql-15-pgq-node_3.5-9.pgdg26.04+1_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgq_node` using `pig build`:

```bash
pig build pkg pgq_node         # build RPM / DEB packages
```


## Install

You can install `pgq_node` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgq_node
```

```bash {tab="pig" value="pig"}
pig ext install -y pgq_node -v 19  # PG 19
pig ext install -y pgq_node -v 18  # PG 18
pig ext install -y pgq_node -v 17  # PG 17
pig ext install -y pgq_node -v 16  # PG 16
pig ext install -y pgq_node -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgq_node_19       # PG 19
dnf install -y pgq_node_18       # PG 18
dnf install -y pgq_node_17       # PG 17
dnf install -y pgq_node_16       # PG 16
dnf install -y pgq_node_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgq-node   # PG 19
apt install -y postgresql-18-pgq-node   # PG 18
apt install -y postgresql-17-pgq-node   # PG 17
apt install -y postgresql-16-pgq-node   # PG 16
apt install -y postgresql-15-pgq-node   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgq_node" CASCADE;  -- requires: pgq
```

## Usage

Sources:

- [pgq_node 3.5.1](https://github.com/pgq/pgq-node/releases/tag/v3.5.1)
- [Upstream README](https://github.com/pgq/pgq-node/blob/v3.5.1/README.rst)
- [Extension control file](https://github.com/pgq/pgq-node/blob/v3.5.1/pgq_node.control)
- [Installation SQL](https://github.com/pgq/pgq-node/blob/v3.5.1/structure/install.sql)
- [Node tables](https://github.com/pgq/pgq-node/blob/v3.5.1/structure/tables.sql)
- [Node information function](https://github.com/pgq/pgq-node/blob/v3.5.1/functions/pgq_node.get_node_info.sql)

`pgq_node` coordinates cascaded PgQ queues. The `pgq` extension manages queues, events and consumers. `pgq_node` records root, branch and leaf nodes, their providers, and the tick through which each subscriber has processed events.

### Install and inspect a node

Install both packages for the same PostgreSQL major. A superuser can enable both extensions with `CASCADE`. For a configured queue such as `orders`, query its node type, upstream provider and watermark.

```sql
CREATE EXTENSION pgq_node CASCADE;

SELECT extname, extversion FROM pg_extension
WHERE extname IN ('pgq', 'pgq_node');

SELECT node_name, node_type, provider_node, global_watermark
FROM pgq_node.get_node_info('orders');
```

The control file fixes the installation schema at `pg_catalog`. The node tables and functions live in the `pgq_node` schema. PgQ core and node support have independent releases. The packages specify a dependency on `pgq` with no core release number.

Version 3.5.1 sets `search_path` in `SECURITY DEFINER` functions. As of 2026-12-16, PGSTY supplies RPM 3.5.1 on EL9 and EL10 for PostgreSQL 15–19. EL8 RPMs for PostgreSQL 15–18 and PGDG DEBs for PostgreSQL 15–19 remain at 3.5. Check the installed versions of both extensions and the distributor’s revision notes before assuming the fix is present.
