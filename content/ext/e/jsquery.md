---
title: "jsquery"
linkTitle: "jsquery"
description: "data type for jsonb inspection"
weight: 2770
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgrespro/jsquery">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">postgrespro/jsquery</div>
    <div class="ext-card__desc">https://github.com/postgrespro/jsquery</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/jsquery-1.2-f43eabd.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">jsquery-1.2-f43eabd.tar.gz</div>
    <div class="ext-card__desc">jsquery-1.2-f43eabd.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`jsquery`**](/ext/e/jsquery) | `1.2` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2770  | [**`jsquery`**](/ext/e/jsquery) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pgbson`](/ext/e/pgbson) [`pgjq`](/ext/e/pgjq) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`pg_projection`](/ext/e/pg_projection) [`documentdb`](/ext/e/documentdb) [`mongo_fdw`](/ext/e/mongo_fdw) [`jsonb_plperl`](/ext/e/jsonb_plperl) [`jsonb_plpython3u`](/ext/e/jsonb_plpython3u) [`jsonb_plperlu`](/ext/e/jsonb_plperlu) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `jsquery` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `jsquery_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-jsquery` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 | AVAIL PGDG 1.2 2 |
| el9.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| el9.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| el10.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| el10.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 | AVAIL PGDG 1.2 5 |
| d12.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| d12.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| d13.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| d13.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u22.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u22.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u24.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u24.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u26.x86_64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
| u26.aarch64 | AVAIL PGDG 1.2 1 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 | AVAIL PGDG 1.2 3 |
@ el9.x86_64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 126.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/jsquery_19-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 124.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/jsquery_19-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 127.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/jsquery_19-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 jsquery_19 jsquery_19-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 125.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/jsquery_19-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 118.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 115.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 115.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-jsquery postgresql-19-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 113.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-19-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 50.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/jsquery_18-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel8.x86_64.rpm pgdg 1.2 49.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/jsquery_18-1.2-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 47.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/jsquery_18-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel8.aarch64.rpm pgdg 1.2 46.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/jsquery_18-1.2-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 49.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 49.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 49.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 48.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel9.x86_64.rpm pgdg 1.2 48.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/jsquery_18-1.2-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 48.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 48.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 48.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 47.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel9.aarch64.rpm pgdg 1.2 47.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/jsquery_18-1.2-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 50.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 50.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 50.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 49.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 50.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/jsquery_18-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 49.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 49.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 49.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 48.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 jsquery_18 jsquery_18-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 48.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/jsquery_18-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 123.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 123.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 120.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 120.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 123.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 123.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 120.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 120.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 118.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 123.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 123.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 115.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 120.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 120.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 122.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 122.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 115.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 119.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 119.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 121.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 121.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 113.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 118.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-jsquery postgresql-18-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 118.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-18-jsquery_1.2-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 50.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/jsquery_17-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel8.x86_64.rpm pgdg 1.2 49.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/jsquery_17-1.2-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 47.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/jsquery_17-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel8.aarch64.rpm pgdg 1.2 46.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/jsquery_17-1.2-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 49.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 49.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 49.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 48.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel9.x86_64.rpm pgdg 1.2 48.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/jsquery_17-1.2-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 48.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 48.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 48.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 47.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 jsquery_17 jsquery_17-1.2-2PGDG.rhel9.aarch64.rpm pgdg 1.2 47.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/jsquery_17-1.2-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 50.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 50.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 50.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 49.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 jsquery_17 jsquery_17-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 50.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/jsquery_17-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 49.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 49.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 49.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 48.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 jsquery_17 jsquery_17-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 48.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/jsquery_17-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 123.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 123.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 120.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 120.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 123.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 123.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 120.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 120.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 125.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 131.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 130.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 122.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 128.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 127.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 122.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 122.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 115.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 119.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 119.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 121.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 121.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 113.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 118.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-jsquery postgresql-17-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 118.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-17-jsquery_1.2-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 50.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/jsquery_16-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel8.x86_64.rpm pgdg 1.2 49.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/jsquery_16-1.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 47.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/jsquery_16-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel8.aarch64.rpm pgdg 1.2 46.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/jsquery_16-1.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 49.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 49.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 49.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 48.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel9.x86_64.rpm pgdg 1.2 48.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/jsquery_16-1.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 48.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 48.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 48.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 47.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 jsquery_16 jsquery_16-1.2-1PGDG.rhel9.aarch64.rpm pgdg 1.2 47.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/jsquery_16-1.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 50.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 50.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 50.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 49.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 jsquery_16 jsquery_16-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 49.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/jsquery_16-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 49.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 49.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 49.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 48.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 jsquery_16 jsquery_16-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 48.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/jsquery_16-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 118.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 123.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 122.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 115.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 120.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 119.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 118.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 123.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 123.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 115.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 120.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 120.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 125.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 130.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 130.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 122.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 127.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 127.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 117.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 122.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 122.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 114.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 119.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 119.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 116.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 121.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 121.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 112.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 117.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-jsquery postgresql-16-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 118.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-16-jsquery_1.2-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel8.10.x86_64.rpm pgdg 1.2 51.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/jsquery_15-1.2-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel8.x86_64.rpm pgdg 1.2 50.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/jsquery_15-1.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel8.10.aarch64.rpm pgdg 1.2 48.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/jsquery_15-1.2-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel8.aarch64.rpm pgdg 1.2 47.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/jsquery_15-1.2-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.9.x86_64.rpm pgdg 1.2 52.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.8.x86_64.rpm pgdg 1.2 52.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.7.x86_64.rpm pgdg 1.2 52.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel9.8.x86_64.rpm pgdg 1.2 51.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel9.x86_64.rpm pgdg 1.2 51.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/jsquery_15-1.2-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.9.aarch64.rpm pgdg 1.2 50.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.8.aarch64.rpm pgdg 1.2 50.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel9.7.aarch64.rpm pgdg 1.2 50.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel9.8.aarch64.rpm pgdg 1.2 50.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 jsquery_15 jsquery_15-1.2-1PGDG.rhel9.aarch64.rpm pgdg 1.2 49.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/jsquery_15-1.2-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.3.x86_64.rpm pgdg 1.2 53.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.2.x86_64.rpm pgdg 1.2 53.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.1.x86_64.rpm pgdg 1.2 53.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel10.2.x86_64.rpm pgdg 1.2 52.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 jsquery_15 jsquery_15-1.2-4PGDG.rhel10.x86_64.rpm pgdg 1.2 52.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/jsquery_15-1.2-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.3.aarch64.rpm pgdg 1.2 51.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.2.aarch64.rpm pgdg 1.2 51.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-10PGDG.rhel10.1.aarch64.rpm pgdg 1.2 51.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-6PGDG.rhel10.2.aarch64.rpm pgdg 1.2 50.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 jsquery_15 jsquery_15-1.2-4PGDG.rhel10.aarch64.rpm pgdg 1.2 50.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/jsquery_15-1.2-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg12+1_amd64.deb pgdg 1.2 119.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+2_amd64.deb pgdg 1.2 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+1_amd64.deb pgdg 1.2 124.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg12+1_arm64.deb pgdg 1.2 116.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+2_arm64.deb pgdg 1.2 121.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg12+1_arm64.deb pgdg 1.2 120.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg13+1_amd64.deb pgdg 1.2 119.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+2_amd64.deb pgdg 1.2 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+1_amd64.deb pgdg 1.2 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg13+1_arm64.deb pgdg 1.2 116.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+2_arm64.deb pgdg 1.2 121.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg13+1_arm64.deb pgdg 1.2 121.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg22.04+1_amd64.deb pgdg 1.2 127.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+2_amd64.deb pgdg 1.2 132.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+1_amd64.deb pgdg 1.2 132.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg22.04+1_arm64.deb pgdg 1.2 124.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+2_arm64.deb pgdg 1.2 129.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg22.04+1_arm64.deb pgdg 1.2 129.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg24.04+1_amd64.deb pgdg 1.2 119.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+2_amd64.deb pgdg 1.2 124.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+1_amd64.deb pgdg 1.2 124.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg24.04+1_arm64.deb pgdg 1.2 116.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+2_arm64.deb pgdg 1.2 121.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg24.04+1_arm64.deb pgdg 1.2 121.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg26.04+1_amd64.deb pgdg 1.2 118.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+2_amd64.deb pgdg 1.2 123.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+1_amd64.deb pgdg 1.2 123.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-4.pgdg26.04+1_arm64.deb pgdg 1.2 114.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+2_arm64.deb pgdg 1.2 119.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-jsquery postgresql-15-jsquery_1.2-3.pgdg26.04+1_arm64.deb pgdg 1.2 119.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/j/jsquery/postgresql-15-jsquery_1.2-3.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM packages for `jsquery` using `pig build`:

```bash
pig build pkg jsquery         # build RPM packages
```


## Install

You can install `jsquery` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install jsquery
```

```bash {tab="pig" value="pig"}
pig ext install -y jsquery -v 19  # PG 19
pig ext install -y jsquery -v 18  # PG 18
pig ext install -y jsquery -v 17  # PG 17
pig ext install -y jsquery -v 16  # PG 16
pig ext install -y jsquery -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y jsquery_19       # PG 19
dnf install -y jsquery_18       # PG 18
dnf install -y jsquery_17       # PG 17
dnf install -y jsquery_16       # PG 16
dnf install -y jsquery_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-jsquery   # PG 19
apt install -y postgresql-18-jsquery   # PG 18
apt install -y postgresql-17-jsquery   # PG 17
apt install -y postgresql-16-jsquery   # PG 16
apt install -y postgresql-15-jsquery   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "jsquery";
```




## Usage

> [jsquery: data type for jsonb inspection](https://github.com/postgrespro/jsquery)

JsQuery provides a query language for JSONB data, similar to what tsquery does for full-text search. It offers a concise way to search nested objects and arrays with index support via GIN.

### Operators

| Operator | Description |
|----------|-------------|
| `@@` | Match operator: test whether a jsonb value matches a jsquery expression |

### Query Syntax

Expressions follow the pattern `path operator value`:

**Binary operators:**
- `=` (equality), `>`, `>=`, `<`, `<=` (comparison)
- `IN` (list membership)
- `&&` (overlap), `@>` (contains), `<@` (contained in)

**Unary operators:**
- `= *` (existence check)
- `IS ARRAY`, `IS NUMERIC`, `IS OBJECT`, `IS STRING`, `IS BOOLEAN` (type checking)

### Path Expressions

| Symbol | Meaning |
|--------|---------|
| `#` | Any array index |
| `#N` | Specific array index N |
| `%` | Any object key |
| `*` | Any sequence of keys/indexes |
| `@#` | Array/object length |
| `$` | Entire document |

"Every" semantics (all elements must match):
- `#:` -- all array elements
- `%:` -- all object keys
- `*:` -- all nested paths

### Examples

Simple value matching:

```sql
SELECT * FROM jsonb_table WHERE data @@ 'name = "Alice"';
SELECT * FROM jsonb_table WHERE data @@ 'age > 21';
SELECT * FROM jsonb_table WHERE data @@ 'tags.#: IS STRING';
```

Logical combinations:

```sql
SELECT * FROM jsonb_table WHERE data @@ 'a = 1 AND (b = 2 OR c = 3)';
```

Array element matching (find array elements where both conditions hold):

```sql
SELECT * FROM jsonb_table WHERE data @@ '#(a = 1 AND b = 2)';
```

Object key range matching:

```sql
SELECT * FROM jsonb_table WHERE data @@ '%($ >= 10 AND $ <= 20)';
```

### GIN Indexing

Two operator classes for different query patterns:

```sql
-- Best for range and exact searches when full path is known
CREATE INDEX ON jsonb_table USING gin (data jsonb_path_value_ops);

-- Best for exact value searches; supports % and * in paths
CREATE INDEX ON jsonb_table USING gin (data jsonb_value_path_ops);
```

Optimizer hints for index usage:

```sql
SELECT * FROM jsonb_table WHERE data @@ 'x = 1 /*-- index */ AND y = 2';
SELECT * FROM jsonb_table WHERE data @@ 'x = 1 /*-- noindex */ AND y = 2';
```

### Schema Validation via CHECK Constraints

```sql
CREATE TABLE documents (
    id serial PRIMARY KEY,
    data jsonb CHECK (data @@ 'name IS STRING AND similar_ids.#: IS NUMERIC'::jsquery)
);
```
