---
title: "mongo_fdw"
linkTitle: "mongo_fdw"
description: "foreign data wrapper for MongoDB access"
weight: 8700
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/mongo_fdw">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">EnterpriseDB/mongo_fdw</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/mongo_fdw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/mongo_fdw-REL-5_6_0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">mongo_fdw-REL-5_6_0.tar.gz</div>
    <div class="ext-card__desc">mongo_fdw-REL-5_6_0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`mongo_fdw`**](/ext/e/mongo_fdw) | `5.6.0` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license lgpl30" href="/ext/license#lgpl30">LGPL-3.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8700  | [**`mongo_fdw`**](/ext/e/mongo_fdw) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`documentdb`](/ext/e/documentdb) [`pg_projection`](/ext/e/pg_projection) [`pgbson`](/ext/e/pgbson) [`jsquery`](/ext/e/jsquery) [`pgjq`](/ext/e/pgjq) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`redis_fdw`](/ext/e/redis_fdw) [`etcd_fdw`](/ext/e/etcd_fdw) [`rdf_fdw`](/ext/e/rdf_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.6.0` | {{< pgvers "19,18,17,16,15" >}} | `mongo_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.6.0` | {{< pgvers "19,18,17,16,15" >}} | `mongo_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `5.6.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-mongo-fdw` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 5 | AVAIL PGDG 5.6.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 5 | AVAIL PGDG 5.6.0 5 |
| el9.x86_64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 11 | AVAIL PGDG 5.6.0 13 |
| el9.aarch64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 11 | AVAIL PGDG 5.6.0 11 |
| el10.x86_64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 |
| el10.aarch64 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 | AVAIL PGDG 5.6.0 10 |
| d12.x86_64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| d12.aarch64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| d13.x86_64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
| d13.aarch64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
| u22.x86_64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u22.aarch64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u24.x86_64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u24.aarch64 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 | AVAIL PIGSTY 5.6.0 1 |
| u26.x86_64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
| u26.aarch64 | AVAIL PGDG 5.6.0 2 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 | AVAIL PGDG 5.6.0 4 |
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el9.x86_64.rpm pigsty 5.5.3 128.0KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/mongo_fdw_19-5.5.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el9.aarch64.rpm pigsty 5.5.3 125.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/mongo_fdw_19-5.5.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/mongo_fdw_19-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el10.x86_64.rpm pigsty 5.5.3 129.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/mongo_fdw_19-5.5.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/mongo_fdw_19-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 mongo_fdw_19 mongo_fdw_19-5.5.3-1PGSTY.el10.aarch64.rpm pigsty 5.5.3 126.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/mongo_fdw_19-5.5.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 119.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 115.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_amd64.deb pigsty 5.6.0 119.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_arm64.deb pigsty 5.6.0 115.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 130.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 128.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 124.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 118.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_amd64.deb pigsty 5.6.0 123.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 114.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-mongo-fdw postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_arm64.deb pigsty 5.6.0 121.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-19-mongo-fdw_5.6.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 58.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 54.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/mongo_fdw_18-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 55.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 52.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/mongo_fdw_18-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 53.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 53.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 53.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 52.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/mongo_fdw_18-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 51.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 50.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 50.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/mongo_fdw_18-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 54.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 54.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 54.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 53.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/mongo_fdw_18-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 52.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 mongo_fdw_18 mongo_fdw_18-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/mongo_fdw_18-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 118.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 114.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 113.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 114.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 109.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 109.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 110.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 130.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 127.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 123.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 118.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 112.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 112.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 118.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 114.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 108.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 108.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-mongo-fdw postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 115.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-18-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 57.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 54.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/mongo_fdw_17-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 55.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 52.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/mongo_fdw_17-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 52.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 52.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/mongo_fdw_17-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 51.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 50.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 50.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/mongo_fdw_17-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 54.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 54.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 54.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 53.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/mongo_fdw_17-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 52.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 51.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 mongo_fdw_17 mongo_fdw_17-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 52.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/mongo_fdw_17-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 118.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 114.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 113.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 113.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 109.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 109.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 109.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 150.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 147.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 123.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 117.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 111.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 111.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 117.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 113.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 108.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 108.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-mongo-fdw postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 115.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-17-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 57.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 55.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 54.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel8.x86_64.rpm pgdg 5.5.1 74.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/mongo_fdw_16-5.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 55.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 53.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 52.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel8.aarch64.rpm pgdg 5.5.1 70.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/mongo_fdw_16-5.5.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 55.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 55.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 55.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 52.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 52.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 52.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel9.x86_64.rpm pgdg 5.5.1 65.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/mongo_fdw_16-5.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 53.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 53.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 53.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 51.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 51.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 51.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 50.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 50.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.1-1PGDG.rhel9.aarch64.rpm pgdg 5.5.1 63.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/mongo_fdw_16-5.5.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 56.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 56.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 56.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 53.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 53.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 53.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 53.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/mongo_fdw_16-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 54.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 54.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 54.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 52.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 53.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 52.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 52.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 mongo_fdw_16 mongo_fdw_16-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 52.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/mongo_fdw_16-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 118.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 114.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 119.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 112.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 113.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 114.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 109.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 109.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 109.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 149.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 146.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 123.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 121.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 117.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 111.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 111.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 117.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 113.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 107.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 107.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-mongo-fdw postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 115.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-16-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.6.0 59.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 56.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel8.10.x86_64.rpm pgdg 5.5.3 56.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel8.x86_64.rpm pgdg 5.5.3 56.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.3-2PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel8.x86_64.rpm pgdg 5.5.1 77.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.0-1.rhel8.x86_64.rpm pgdg 5.5.0 74.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.5.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.4.0-1.rhel8.x86_64.rpm pgdg 5.4.0 74.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/mongo_fdw_15-5.4.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.6.0 56.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 54.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel8.10.aarch64.rpm pgdg 5.5.3 54.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel8.aarch64.rpm pgdg 5.5.3 53.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.3-2PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel8.aarch64.rpm pgdg 5.5.1 73.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/mongo_fdw_15-5.5.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 5.6.0 58.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.6.0 58.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.6.0 58.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.9.x86_64.rpm pgdg 5.5.3 56.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 56.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 55.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 55.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.7.x86_64.rpm pgdg 5.5.3 55.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel9.8.x86_64.rpm pgdg 5.5.3 55.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel9.x86_64.rpm pgdg 5.5.3 55.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.3-2PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel9.x86_64.rpm pgdg 5.5.1 79.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.0-1.rhel9.x86_64.rpm pgdg 5.5.0 75.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.5.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.4.0-1.rhel9.x86_64.rpm pgdg 5.4.0 76.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/mongo_fdw_15-5.4.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.6.0 56.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.9.aarch64.rpm pgdg 5.5.3 53.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 54.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 54.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 53.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel9.7.aarch64.rpm pgdg 5.5.3 53.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel9.8.aarch64.rpm pgdg 5.5.3 53.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel9.aarch64.rpm pgdg 5.5.3 53.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.3-2PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.1-1PGDG.rhel9.aarch64.rpm pgdg 5.5.1 75.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/mongo_fdw_15-5.5.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 5.6.0 59.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.6.0 59.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.6.0 59.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.3.x86_64.rpm pgdg 5.5.3 57.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 57.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 57.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 56.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.1.x86_64.rpm pgdg 5.5.3 56.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel10.2.x86_64.rpm pgdg 5.5.3 56.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel10.x86_64.rpm pgdg 5.5.3 56.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/mongo_fdw_15-5.5.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 5.6.0 57.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.6.0 57.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.6.0 57.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.3.aarch64.rpm pgdg 5.5.3 54.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 54.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-7PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 54.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 54.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-6PGDG.rhel10.1.aarch64.rpm pgdg 5.5.3 54.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-3PGDG.rhel10.2.aarch64.rpm pgdg 5.5.3 54.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 mongo_fdw_15 mongo_fdw_15-5.5.3-2PGDG.rhel10.aarch64.rpm pgdg 5.5.3 54.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/mongo_fdw_15-5.5.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb pigsty 5.6.0 119.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb pigsty 5.6.0 115.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb pgdg 5.6.0 120.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb pgdg 5.5.3 113.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb pgdg 5.5.3 113.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb pigsty 5.5.3 114.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb pgdg 5.6.0 115.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb pgdg 5.5.3 110.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb pgdg 5.5.3 110.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb pigsty 5.5.3 110.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb pigsty 5.6.0 151.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb pigsty 5.6.0 148.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb pigsty 5.6.0 124.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb pigsty 5.6.0 123.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb pgdg 5.6.0 119.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb pgdg 5.5.3 113.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb pgdg 5.5.3 113.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb pigsty 5.5.3 119.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb pgdg 5.6.0 115.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.6.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb pgdg 5.5.3 109.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb pgdg 5.5.3 109.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-mongo-fdw postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb pigsty 5.5.3 117.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/m/mongo-fdw/postgresql-15-mongo-fdw_5.5.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `mongo_fdw` using `pig build`:

```bash
pig build pkg mongo_fdw         # build RPM / DEB packages
```


## Install

You can install `mongo_fdw` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install mongo_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y mongo_fdw -v 19  # PG 19
pig ext install -y mongo_fdw -v 18  # PG 18
pig ext install -y mongo_fdw -v 17  # PG 17
pig ext install -y mongo_fdw -v 16  # PG 16
pig ext install -y mongo_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y mongo_fdw_19       # PG 19
dnf install -y mongo_fdw_18       # PG 18
dnf install -y mongo_fdw_17       # PG 17
dnf install -y mongo_fdw_16       # PG 16
dnf install -y mongo_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-mongo-fdw   # PG 19
apt install -y postgresql-18-mongo-fdw   # PG 18
apt install -y postgresql-17-mongo-fdw   # PG 17
apt install -y postgresql-16-mongo-fdw   # PG 16
apt install -y postgresql-15-mongo-fdw   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "mongo_fdw";
```

## Usage

Sources:

- [Official source](https://github.com/EnterpriseDB/mongo_fdw/blob/REL-5_6_0/README.md)
- [Official source](https://github.com/EnterpriseDB/mongo_fdw/blob/REL-5_6_0/mongo_fdw.control)
- [Official source](https://github.com/EnterpriseDB/mongo_fdw/blob/REL-5_6_0/mongo_fdw--1.1.sql)
- [Official source](https://github.com/EnterpriseDB/mongo_fdw/releases/tag/REL-5_6_0)

`mongo_fdw` 5.6.0 reads and writes MongoDB collections from PostgreSQL 14–19. Its SQL/control version remains 1.1. Install the matching MongoDB client libraries and create the extension as a superuser; shared preload is unnecessary.

### Map a Collection

For an existing collection, configure an account with the intended remote privileges:

```sql
CREATE EXTENSION mongo_fdw;
CREATE SERVER mongo_server FOREIGN DATA WRAPPER mongo_fdw
  OPTIONS (address '127.0.0.1', port '27017');
CREATE USER MAPPING FOR CURRENT_USER SERVER mongo_server
  OPTIONS (username 'mongo_user', password 'replace_with_remote_password');
CREATE FOREIGN TABLE warehouse (
  _id name, warehouse_id integer, warehouse_name text
) SERVER mongo_server OPTIONS (database 'mydb', collection 'warehouse');
SELECT warehouse_id, warehouse_name FROM warehouse;
```

The first foreign-table column must be `_id` of type `name`. Let MongoDB create valid identifiers rather than inventing short ObjectId strings. Column types must match the BSON representation. Use `INSERT`, `UPDATE` and `DELETE` only with the expected remote permissions and identifier mapping; remote writes are not a substitute for a distributed transaction protocol.

### Connection and Planning

Server options include `authentication_database`, `replica_set`, `read_preference` and TLS certificate settings. Restrict user-mapping credentials and verify the remote certificate. The foreign-table options `database` and `collection` select data. This FDW does not implement `IMPORT FOREIGN SCHEMA`.

Join, aggregate, ordering and limit pushdown are controlled by the server/table options and session GUCs. `mongo_fdw.log_remote_query` helps diagnose pushed queries. BSON text requires UTF8. Quote nested or uppercase field names; field names starting with a dollar sign or containing one after a dot are unsupported.

### Changes and Upgrade Checks

5.6.0 fixes URI-option injection and short-identifier out-of-bounds reads. Cursor failures now raise errors rather than silently returning no rows. BSON doubles converted to integer types round to the nearest integer; non-finite and out-of-range input raises an error. Test applications that depended on truncation or hidden errors.

Aggregate pushdown can bypass that integer-input validation: non-finite source values may survive in a remote aggregate. Set `mongo_fdw.enable_aggregate_pushdown` to `false` when local validation is required. Install the new binary and reconnect sessions; the SQL version stays 1.1. Verify row counts, identifiers and query plans against representative remote data after upgrading.
