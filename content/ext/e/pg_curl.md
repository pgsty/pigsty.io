---
title: "pg_curl"
linkTitle: "pg_curl"
description: "Run curl actions for data transfer in URL syntax"
weight: 4090
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/RekGRpth/pg_curl">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">RekGRpth/pg_curl</div>
    <div class="ext-card__desc">https://github.com/RekGRpth/pg_curl</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_curl-2.5.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_curl-2.5.0.tar.gz</div>
    <div class="ext-card__desc">pg_curl-2.5.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_curl`**](/ext/e/pg_curl) | `2.5.0` | <a class="ext-badge ext-badge--cate util" href="/ext/cate/util">UTIL</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4090  | [**`pg_curl`**](/ext/e/pg_curl) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`http`](/ext/e/http) [`pg_net`](/ext/e/pg_net) [`omni_httpc`](/ext/e/omni_httpc) [`pg_graphql`](/ext/e/pg_graphql) [`documentdb`](/ext/e/documentdb) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 2.5; no upstream 2.4.1 upgrade edge.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_curl` | - |
| [**RPM**](/ext/rpm#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_curl_$v` | - |
| [**DEB**](/ext/deb#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.5.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-curl` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 4 | AVAIL PIGSTY 2.5.0 5 | AVAIL PIGSTY 2.5.0 5 | AVAIL PIGSTY 2.5.0 5 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.5.0 4 | AVAIL PIGSTY 2.5.0 5 | AVAIL PIGSTY 2.5.0 5 | AVAIL PIGSTY 2.5.0 5 |
| el9.x86_64 | AVAIL PIGSTY 2.5.0 4 | AVAIL PIGSTY 2.5.0 8 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 |
| el9.aarch64 | AVAIL PIGSTY 2.5.0 4 | AVAIL PIGSTY 2.5.0 8 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 |
| el10.x86_64 | AVAIL PIGSTY 2.5.0 4 | AVAIL PIGSTY 2.5.0 8 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 |
| el10.aarch64 | AVAIL PIGSTY 2.5.0 4 | AVAIL PIGSTY 2.5.0 8 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 | AVAIL PIGSTY 2.5.0 9 |
| d12.x86_64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 | AVAIL PIGSTY 2.5.0 1 |
@ el9.x86_64 19 pg_curl_19 pg_curl_19-2.5.0-2PGSTY.el9.x86_64.rpm pigsty 2.5.0 139.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_curl_19-2.5.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_curl_19-2.4.5-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_curl_19-2.4.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_curl_19-2.4.5-4PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_curl_19 pg_curl_19-2.5.0-2PGSTY.el9.aarch64.rpm pigsty 2.5.0 137.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_curl_19-2.5.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.5 45.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_curl_19-2.4.5-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 45.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_curl_19-2.4.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 45.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_curl_19-2.4.5-4PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_curl_19 pg_curl_19-2.5.0-2PGSTY.el10.x86_64.rpm pigsty 2.5.0 142.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_curl_19-2.5.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_curl_19-2.4.5-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_curl_19-2.4.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_curl_19-2.4.5-4PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_curl_19 pg_curl_19-2.5.0-2PGSTY.el10.aarch64.rpm pigsty 2.5.0 140.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_curl_19-2.5.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.5 46.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_curl_19-2.4.5-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 46.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_curl_19-2.4.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_curl_19 pg_curl_19-2.4.5-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 46.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_curl_19-2.4.5-4PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 122.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 120.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 123.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 121.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 138.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 135.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 131.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 130.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 133.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-curl postgresql-19-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 132.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-19-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_curl_18 pg_curl_18-2.5.0-2PGSTY.el8.x86_64.rpm pigsty 2.5.0 136.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_curl_18-2.5.0-2PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 45.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_curl_18-2.4.5-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 44.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_curl_18-2.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_curl_18 pg_curl_18-2.4.4-1PGDG.rhel8.x86_64.rpm pgdg 2.4.4 43.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_curl_18-2.4.4-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_curl_18 pg_curl_18-2.5.0-2PGSTY.el8.aarch64.rpm pigsty 2.5.0 134.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_curl_18-2.5.0-2PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_curl_18-2.4.5-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_curl_18-2.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_curl_18 pg_curl_18-2.4.4-1PGDG.rhel8.aarch64.rpm pgdg 2.4.4 42.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_curl_18-2.4.4-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.5.0-2PGSTY.el9.x86_64.rpm pigsty 2.5.0 139.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_curl_18-2.5.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_curl_18-2.4.5-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_curl_18-2.4.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_curl_18-2.4.5-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 46.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_curl_18-2.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 46.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_curl_18-2.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 2.4.4 45.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_curl_18-2.4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_curl_18 pg_curl_18-2.4.4-1PGDG.rhel9.x86_64.rpm pgdg 2.4.4 45.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_curl_18-2.4.4-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.5.0-2PGSTY.el9.aarch64.rpm pigsty 2.5.0 137.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_curl_18-2.5.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.5 45.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_curl_18-2.4.5-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 45.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_curl_18-2.4.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 45.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_curl_18-2.4.5-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 44.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_curl_18-2.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 44.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_curl_18-2.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 2.4.4 44.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_curl_18-2.4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_curl_18 pg_curl_18-2.4.4-1PGDG.rhel9.aarch64.rpm pgdg 2.4.4 44.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_curl_18-2.4.4-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.5.0-2PGSTY.el10.x86_64.rpm pigsty 2.5.0 142.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_curl_18-2.5.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.5 47.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_curl_18-2.4.5-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_curl_18-2.4.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_curl_18-2.4.5-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_curl_18-2.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_curl_18-2.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 2.4.4 46.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_curl_18-2.4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_curl_18 pg_curl_18-2.4.4-1PGDG.rhel10.x86_64.rpm pgdg 2.4.4 46.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_curl_18-2.4.4-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.5.0-2PGSTY.el10.aarch64.rpm pigsty 2.5.0 140.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_curl_18-2.5.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_curl_18-2.4.5-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 46.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_curl_18-2.4.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 46.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_curl_18-2.4.5-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 45.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_curl_18-2.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 45.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_curl_18-2.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 2.4.4 45.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_curl_18-2.4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_curl_18 pg_curl_18-2.4.4-1PGDG.rhel10.aarch64.rpm pgdg 2.4.4 45.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_curl_18-2.4.4-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 122.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 119.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 123.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 121.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 138.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 135.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 131.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 130.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 133.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-curl postgresql-18-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 132.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-18-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_curl_17 pg_curl_17-2.5.0-2PGSTY.el8.x86_64.rpm pigsty 2.5.0 136.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_curl_17-2.5.0-2PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 45.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_curl_17-2.4.5-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 44.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_curl_17-2.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_curl_17 pg_curl_17-2.4.4-1PGDG.rhel8.x86_64.rpm pgdg 2.4.4 43.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_curl_17-2.4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_curl_17 pg_curl_17-2.4.3-1PGDG.rhel8.x86_64.rpm pgdg 2.4.3 43.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_curl_17-2.4.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_curl_17 pg_curl_17-2.5.0-2PGSTY.el8.aarch64.rpm pigsty 2.5.0 133.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_curl_17-2.5.0-2PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_curl_17-2.4.5-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_curl_17-2.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_curl_17 pg_curl_17-2.4.4-1PGDG.rhel8.aarch64.rpm pgdg 2.4.4 42.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_curl_17-2.4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_curl_17 pg_curl_17-2.4.3-1PGDG.rhel8.aarch64.rpm pgdg 2.4.3 41.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_curl_17-2.4.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.5.0-2PGSTY.el9.x86_64.rpm pigsty 2.5.0 139.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_curl_17-2.5.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.5-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.5-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 46.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 46.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 2.4.4 45.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.4-1PGDG.rhel9.x86_64.rpm pgdg 2.4.4 45.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_curl_17 pg_curl_17-2.4.3-1PGDG.rhel9.x86_64.rpm pgdg 2.4.3 45.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_curl_17-2.4.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.5.0-2PGSTY.el9.aarch64.rpm pigsty 2.5.0 137.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_curl_17-2.5.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.5 45.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.5-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 45.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 45.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.5-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 44.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 44.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 2.4.4 44.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.4-1PGDG.rhel9.aarch64.rpm pgdg 2.4.4 43.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_curl_17 pg_curl_17-2.4.3-1PGDG.rhel9.aarch64.rpm pgdg 2.4.3 44.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_curl_17-2.4.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.5.0-2PGSTY.el10.x86_64.rpm pigsty 2.5.0 142.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_curl_17-2.5.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.5-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.5-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 2.4.4 46.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.4-1PGDG.rhel10.x86_64.rpm pgdg 2.4.4 46.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_curl_17 pg_curl_17-2.4.3-2PGDG.rhel10.x86_64.rpm pgdg 2.4.3 46.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_curl_17-2.4.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.5.0-2PGSTY.el10.aarch64.rpm pigsty 2.5.0 140.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_curl_17-2.5.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.5-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 46.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.5-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 46.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 45.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 2.4.4 45.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.4-1PGDG.rhel10.aarch64.rpm pgdg 2.4.4 45.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pg_curl_17 pg_curl_17-2.4.3-2PGDG.rhel10.aarch64.rpm pgdg 2.4.3 45.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_curl_17-2.4.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 122.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 120.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 123.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 120.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 141.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 139.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 131.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 130.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 133.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-curl postgresql-17-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 132.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-17-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_curl_16 pg_curl_16-2.5.0-2PGSTY.el8.x86_64.rpm pigsty 2.5.0 136.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_curl_16-2.5.0-2PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 45.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_curl_16-2.4.5-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 44.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_curl_16-2.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_curl_16 pg_curl_16-2.4.4-1PGDG.rhel8.x86_64.rpm pgdg 2.4.4 43.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_curl_16-2.4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_curl_16 pg_curl_16-2.4.3-1PGDG.rhel8.x86_64.rpm pgdg 2.4.3 43.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_curl_16-2.4.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_curl_16 pg_curl_16-2.5.0-2PGSTY.el8.aarch64.rpm pigsty 2.5.0 133.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_curl_16-2.5.0-2PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_curl_16-2.4.5-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_curl_16-2.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_curl_16 pg_curl_16-2.4.4-1PGDG.rhel8.aarch64.rpm pgdg 2.4.4 42.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_curl_16-2.4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_curl_16 pg_curl_16-2.4.3-1PGDG.rhel8.aarch64.rpm pgdg 2.4.3 41.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_curl_16-2.4.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.5.0-2PGSTY.el9.x86_64.rpm pigsty 2.5.0 139.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_curl_16-2.5.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.5-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 47.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.5-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 46.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 46.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 2.4.4 45.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.4-1PGDG.rhel9.x86_64.rpm pgdg 2.4.4 45.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_curl_16 pg_curl_16-2.4.3-1PGDG.rhel9.x86_64.rpm pgdg 2.4.3 45.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_curl_16-2.4.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.5.0-2PGSTY.el9.aarch64.rpm pigsty 2.5.0 137.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_curl_16-2.5.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.5 45.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.5-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 45.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 45.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.5-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 44.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 44.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 2.4.4 44.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.4-1PGDG.rhel9.aarch64.rpm pgdg 2.4.4 44.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_curl_16 pg_curl_16-2.4.3-1PGDG.rhel9.aarch64.rpm pgdg 2.4.3 44.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_curl_16-2.4.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.5.0-2PGSTY.el10.x86_64.rpm pigsty 2.5.0 142.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_curl_16-2.5.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.5-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.5-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 2.4.4 46.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.4-1PGDG.rhel10.x86_64.rpm pgdg 2.4.4 46.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_curl_16 pg_curl_16-2.4.3-2PGDG.rhel10.x86_64.rpm pgdg 2.4.3 46.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_curl_16-2.4.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.5.0-2PGSTY.el10.aarch64.rpm pigsty 2.5.0 140.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_curl_16-2.5.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.5-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.5-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 46.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 45.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 2.4.4 45.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.4-1PGDG.rhel10.aarch64.rpm pgdg 2.4.4 45.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_curl_16 pg_curl_16-2.4.3-2PGDG.rhel10.aarch64.rpm pgdg 2.4.3 45.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_curl_16-2.4.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 122.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 120.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 123.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 120.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 141.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 139.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 131.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 130.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 133.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-curl postgresql-16-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 132.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-16-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_curl_15 pg_curl_15-2.5.0-2PGSTY.el8.x86_64.rpm pigsty 2.5.0 136.0KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_curl_15-2.5.0-2PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 45.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_curl_15-2.4.5-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.5 44.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_curl_15-2.4.5-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_curl_15 pg_curl_15-2.4.4-1PGDG.rhel8.x86_64.rpm pgdg 2.4.4 43.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_curl_15-2.4.4-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_curl_15 pg_curl_15-2.4.3-1PGDG.rhel8.x86_64.rpm pgdg 2.4.3 43.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_curl_15-2.4.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_curl_15 pg_curl_15-2.5.0-2PGSTY.el8.aarch64.rpm pigsty 2.5.0 133.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_curl_15-2.5.0-2PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_curl_15-2.4.5-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.5 43.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_curl_15-2.4.5-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_curl_15 pg_curl_15-2.4.4-1PGDG.rhel8.aarch64.rpm pgdg 2.4.4 42.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_curl_15-2.4.4-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_curl_15 pg_curl_15-2.4.3-1PGDG.rhel8.aarch64.rpm pgdg 2.4.3 41.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_curl_15-2.4.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.5.0-2PGSTY.el9.x86_64.rpm pigsty 2.5.0 139.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_curl_15-2.5.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel9.9.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.5-4PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 47.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.5-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.5-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.5 46.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.5-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.5 46.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.5-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.4-3PGDG.rhel9.8.x86_64.rpm pgdg 2.4.4 45.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.4-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.4-1PGDG.rhel9.x86_64.rpm pgdg 2.4.4 45.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.4-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_curl_15 pg_curl_15-2.4.3-1PGDG.rhel9.x86_64.rpm pgdg 2.4.3 45.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_curl_15-2.4.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.5.0-2PGSTY.el9.aarch64.rpm pigsty 2.5.0 138.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_curl_15-2.5.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel9.9.aarch64.rpm pgdg 2.4.5 45.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.5-4PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 45.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.5-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 45.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.5-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.5 44.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.5-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.5 44.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.5-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.4-3PGDG.rhel9.8.aarch64.rpm pgdg 2.4.4 44.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.4-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.4-1PGDG.rhel9.aarch64.rpm pgdg 2.4.4 44.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.4-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_curl_15 pg_curl_15-2.4.3-1PGDG.rhel9.aarch64.rpm pgdg 2.4.3 44.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_curl_15-2.4.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.5.0-2PGSTY.el10.x86_64.rpm pigsty 2.5.0 142.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_curl_15-2.5.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel10.3.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.5-4PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.5-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.5-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.5-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.5 47.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.5-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.4-3PGDG.rhel10.2.x86_64.rpm pgdg 2.4.4 46.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.4-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.4-1PGDG.rhel10.x86_64.rpm pgdg 2.4.4 46.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.4-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_curl_15 pg_curl_15-2.4.3-2PGDG.rhel10.x86_64.rpm pgdg 2.4.3 46.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_curl_15-2.4.3-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.5.0-2PGSTY.el10.aarch64.rpm pigsty 2.5.0 141.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_curl_15-2.5.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel10.3.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.5-4PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.5-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-4PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 46.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.5-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.5 45.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.5-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.5-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.5 45.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.5-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.4-3PGDG.rhel10.2.aarch64.rpm pgdg 2.4.4 45.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.4-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.4-1PGDG.rhel10.aarch64.rpm pgdg 2.4.4 45.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.4-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_curl_15 pg_curl_15-2.4.3-2PGDG.rhel10.aarch64.rpm pgdg 2.4.3 45.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_curl_15-2.4.3-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb pigsty 2.5.0 122.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb pigsty 2.5.0 119.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb pigsty 2.5.0 123.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb pigsty 2.5.0 120.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb pigsty 2.5.0 141.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb pigsty 2.5.0 139.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~noble_amd64.deb pigsty 2.5.0 131.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~noble_arm64.deb pigsty 2.5.0 131.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb pigsty 2.5.0 134.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-curl postgresql-15-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb pigsty 2.5.0 132.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-curl/postgresql-15-pg-curl_2.5.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_curl` using `pig build`:

```bash
pig build pkg pg_curl         # build RPM / DEB packages
```


## Install

You can install `pg_curl` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_curl
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_curl -v 19  # PG 19
pig ext install -y pg_curl -v 18  # PG 18
pig ext install -y pg_curl -v 17  # PG 17
pig ext install -y pg_curl -v 16  # PG 16
pig ext install -y pg_curl -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_curl_19       # PG 19
dnf install -y pg_curl_18       # PG 18
dnf install -y pg_curl_17       # PG 17
dnf install -y pg_curl_16       # PG 16
dnf install -y pg_curl_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-curl   # PG 19
apt install -y postgresql-18-pg-curl   # PG 18
apt install -y postgresql-17-pg-curl   # PG 17
apt install -y postgresql-16-pg-curl   # PG 16
apt install -y postgresql-15-pg-curl   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_curl";
```

## Usage

Sources:

- [Official source](https://api.pgxn.org/src/pg_curl/pg_curl-2.5.0/README.md)
- [Official source](https://api.pgxn.org/src/pg_curl/pg_curl-2.5.0/pg_curl.control)
- [Official source](https://api.pgxn.org/src/pg_curl/pg_curl-2.5.0/pg_curl--2.5.sql)
- [Official source](https://api.pgxn.org/src/pg_curl/pg_curl-2.5.0/pg_curl--2.4--2.5.sql)
- [Official source](https://api.pgxn.org/dist/pg_curl/2.5.0/META.json)

`pg_curl` exposes libcurl transfers as SQL functions. Upstream release 2.5.0 uses SQL extension version 2.5. Requests run in the database backend with the server's network and filesystem access; installing the extension requires an administrator. Ordinary calls need no preload.

### A Request in One Transaction

```sql
CREATE EXTENSION pg_curl;
BEGIN;
SELECT curl_easy_reset();
SELECT curl_easy_setopt_url('https://www.postgresql.org/');
SELECT curl_easy_perform();
SELECT convert_from(curl_easy_getinfo_data_in(), 'UTF8');
COMMIT;
```

`curl_easy_reset` clears the handle, `curl_easy_setopt_url` chooses the destination, and `curl_easy_perform` performs the transfer. `curl_easy_getinfo_data_in` returns response bytes and `curl_easy_getinfo_header_in` returns headers. `pg_curl.transaction` defaults to true: handles are released at transaction end, so keep a multi-statement request in one transaction. Network/file side effects are not rolled back with SQL.

### Access and Whitelists

A superuser grants allowed prefixes to an existing application role:

```sql
ALTER ROLE app_user SET pg_curl.whitelist = 'https://api.example.com/';
```

Reconnect to apply a role default. With an unset `pg_curl.whitelist`, superusers are unrestricted and other roles are denied. A configured whitelist also restricts superusers. Only matching HTTP, HTTPS and file URLs are allowed while it applies; FTP, SMTP and other protocols are denied. HTTP paths match at segment boundaries, not arbitrary string prefixes.

Local-file options are checked too. File paths are resolved and must already exist, including an output cookie-jar file. Redirect targets are checked; restricted redirect following requires libcurl 7.80.0 or later. Explicit proxy and DNS-over-HTTPS options are denied while restricted, although the server's proxy environment can still apply. Limit allowed hosts and paths deliberately; stored credentials and server-local files remain sensitive.

### Other Operations and Upgrade

`curl_postfield_append`, `curl_easy_setopt_postfields` and `curl_header_append` construct form or JSON requests. `curl_mime_data` and `curl_mime_file` construct MIME parts; 2.5 adds a `head text[]` overload for multiple headers. Header array elements cannot be NULL or contain carriage returns/newlines. The MIME data overload accepts text or binary data.

Check `pg_extension.extversion` before upgrading. This distribution includes the 2.4-to-2.5 update script; it does not supply a 2.4.1-to-2.5 edge, so do not assume an existing installation reporting 2.4.1 can use an automatic update. For an installation actually at SQL 2.4, after installing matching files:

```sql
ALTER EXTENSION pg_curl UPDATE TO '2.5';
```

Use the new whitelist rules before granting execution to application roles. Review libcurl's supported protocols and use the matching library on all database hosts.
