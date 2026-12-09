---
title: "pg_graphql"
linkTitle: "pg_graphql"
description: "Add in-database GraphQL support"
weight: 2740
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/supabase/pg_graphql">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">supabase/pg_graphql</div>
    <div class="ext-card__desc">https://github.com/supabase/pg_graphql</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_graphql-1.6.3.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_graphql-1.6.3.tar.gz</div>
    <div class="ext-card__desc">pg_graphql-1.6.3.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_graphql`**](/ext/e/pg_graphql) | `1.6.3` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2740  | [**`pg_graphql`**](/ext/e/pg_graphql) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `graphql` |
{.ext-table .wide .expand}

| **Related** | [`omni_rest`](/ext/e/omni_rest) [`documentdb`](/ext/e/documentdb) [`pg_net`](/ext/e/pg_net) [`http`](/ext/e/http) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`pgjwt`](/ext/e/pgjwt) [`pg_session_jwt`](/ext/e/pg_session_jwt) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> 1.6.3 fixes quoted primary keys in nodeId.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.6.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_graphql` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.6.3` | {{< pgvers "19,18,17,16,15" >}} | `pg_graphql_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.6.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-graphql` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| el9.x86_64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| el9.aarch64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| el10.x86_64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| el10.aarch64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| d12.x86_64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| d12.aarch64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| d13.x86_64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| d13.aarch64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| u22.x86_64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| u22.aarch64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| u24.x86_64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| u24.aarch64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| u26.x86_64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
| u26.aarch64 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 | AVAIL PIGSTY 1.6.3 1 |
@ el9.x86_64 19 pg_graphql_19 pg_graphql_19-1.6.3-2PGSTY.el9.x86_64.rpm pigsty 1.6.3 894.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_graphql_19-1.6.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_graphql_19 pg_graphql_19-1.6.3-2PGSTY.el9.aarch64.rpm pigsty 1.6.3 853.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_graphql_19-1.6.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_graphql_19 pg_graphql_19-1.6.3-2PGSTY.el10.x86_64.rpm pigsty 1.6.3 895.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_graphql_19-1.6.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_graphql_19 pg_graphql_19-1.6.3-2PGSTY.el10.aarch64.rpm pigsty 1.6.3 854.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_graphql_19-1.6.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb pigsty 1.6.3 659.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb pigsty 1.6.3 566.5KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb pigsty 1.6.3 660.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb pigsty 1.6.3 567.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb pigsty 1.6.3 715.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb pigsty 1.6.3 662.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb pigsty 1.6.3 710.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb pigsty 1.6.3 656.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb pigsty 1.6.3 709.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-graphql postgresql-19-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb pigsty 1.6.3 655.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-19-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_graphql_18 pg_graphql_18-1.6.3-1PGSTY.el8.x86_64.rpm pigsty 1.6.3 752.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_graphql_18-1.6.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_graphql_18 pg_graphql_18-1.6.3-1PGSTY.el8.aarch64.rpm pigsty 1.6.3 644.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_graphql_18-1.6.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_graphql_18 pg_graphql_18-1.6.3-2PGSTY.el9.x86_64.rpm pigsty 1.6.3 889.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_graphql_18-1.6.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_graphql_18 pg_graphql_18-1.6.3-2PGSTY.el9.aarch64.rpm pigsty 1.6.3 847.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_graphql_18-1.6.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_graphql_18 pg_graphql_18-1.6.3-2PGSTY.el10.x86_64.rpm pigsty 1.6.3 890.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_graphql_18-1.6.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_graphql_18 pg_graphql_18-1.6.3-2PGSTY.el10.aarch64.rpm pigsty 1.6.3 847.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_graphql_18-1.6.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb pigsty 1.6.3 657.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb pigsty 1.6.3 563.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb pigsty 1.6.3 657.2KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb pigsty 1.6.3 563.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb pigsty 1.6.3 712.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb pigsty 1.6.3 660.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb pigsty 1.6.3 707.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb pigsty 1.6.3 654.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb pigsty 1.6.3 706.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-graphql postgresql-18-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb pigsty 1.6.3 653.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-18-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_graphql_17 pg_graphql_17-1.6.3-1PGSTY.el8.x86_64.rpm pigsty 1.6.3 752.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_graphql_17-1.6.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_graphql_17 pg_graphql_17-1.6.3-1PGSTY.el8.aarch64.rpm pigsty 1.6.3 644.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_graphql_17-1.6.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_graphql_17 pg_graphql_17-1.6.3-2PGSTY.el9.x86_64.rpm pigsty 1.6.3 886.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_graphql_17-1.6.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_graphql_17 pg_graphql_17-1.6.3-2PGSTY.el9.aarch64.rpm pigsty 1.6.3 843.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_graphql_17-1.6.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_graphql_17 pg_graphql_17-1.6.3-2PGSTY.el10.x86_64.rpm pigsty 1.6.3 886.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_graphql_17-1.6.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_graphql_17 pg_graphql_17-1.6.3-2PGSTY.el10.aarch64.rpm pigsty 1.6.3 843.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_graphql_17-1.6.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb pigsty 1.6.3 654.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb pigsty 1.6.3 561.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb pigsty 1.6.3 655.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb pigsty 1.6.3 561.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb pigsty 1.6.3 709.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb pigsty 1.6.3 658.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb pigsty 1.6.3 704.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb pigsty 1.6.3 651.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb pigsty 1.6.3 703.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-graphql postgresql-17-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb pigsty 1.6.3 650.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-17-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_graphql_16 pg_graphql_16-1.6.3-1PGSTY.el8.x86_64.rpm pigsty 1.6.3 752.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_graphql_16-1.6.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_graphql_16 pg_graphql_16-1.6.3-1PGSTY.el8.aarch64.rpm pigsty 1.6.3 644.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_graphql_16-1.6.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_graphql_16 pg_graphql_16-1.6.3-2PGSTY.el9.x86_64.rpm pigsty 1.6.3 883.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_graphql_16-1.6.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_graphql_16 pg_graphql_16-1.6.3-2PGSTY.el9.aarch64.rpm pigsty 1.6.3 841.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_graphql_16-1.6.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_graphql_16 pg_graphql_16-1.6.3-2PGSTY.el10.x86_64.rpm pigsty 1.6.3 883.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_graphql_16-1.6.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_graphql_16 pg_graphql_16-1.6.3-2PGSTY.el10.aarch64.rpm pigsty 1.6.3 842.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_graphql_16-1.6.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb pigsty 1.6.3 653.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb pigsty 1.6.3 560.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb pigsty 1.6.3 654.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb pigsty 1.6.3 560.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb pigsty 1.6.3 708.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb pigsty 1.6.3 656.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb pigsty 1.6.3 703.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb pigsty 1.6.3 650.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb pigsty 1.6.3 702.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-graphql postgresql-16-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb pigsty 1.6.3 649.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-16-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_graphql_15 pg_graphql_15-1.6.3-1PGSTY.el8.x86_64.rpm pigsty 1.6.3 752.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_graphql_15-1.6.3-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_graphql_15 pg_graphql_15-1.6.3-1PGSTY.el8.aarch64.rpm pigsty 1.6.3 644.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_graphql_15-1.6.3-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_graphql_15 pg_graphql_15-1.6.3-2PGSTY.el9.x86_64.rpm pigsty 1.6.3 878.7KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_graphql_15-1.6.3-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_graphql_15 pg_graphql_15-1.6.3-2PGSTY.el9.aarch64.rpm pigsty 1.6.3 830.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_graphql_15-1.6.3-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_graphql_15 pg_graphql_15-1.6.3-2PGSTY.el10.x86_64.rpm pigsty 1.6.3 878.6KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_graphql_15-1.6.3-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_graphql_15 pg_graphql_15-1.6.3-2PGSTY.el10.aarch64.rpm pigsty 1.6.3 831.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_graphql_15-1.6.3-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb pigsty 1.6.3 650.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb pigsty 1.6.3 557.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb pigsty 1.6.3 650.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb pigsty 1.6.3 558.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb pigsty 1.6.3 704.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb pigsty 1.6.3 653.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb pigsty 1.6.3 699.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb pigsty 1.6.3 647.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb pigsty 1.6.3 698.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-graphql postgresql-15-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb pigsty 1.6.3 646.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-graphql/postgresql-15-pg-graphql_1.6.3-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_graphql` using `pig build`:

```bash
pig build pkg pg_graphql         # build RPM / DEB packages
```


## Install

You can install `pg_graphql` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_graphql
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_graphql -v 19  # PG 19
pig ext install -y pg_graphql -v 18  # PG 18
pig ext install -y pg_graphql -v 17  # PG 17
pig ext install -y pg_graphql -v 16  # PG 16
pig ext install -y pg_graphql -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_graphql_19       # PG 19
dnf install -y pg_graphql_18       # PG 18
dnf install -y pg_graphql_17       # PG 17
dnf install -y pg_graphql_16       # PG 16
dnf install -y pg_graphql_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-graphql   # PG 19
apt install -y postgresql-18-pg-graphql   # PG 18
apt install -y postgresql-17-pg-graphql   # PG 17
apt install -y postgresql-16-pg-graphql   # PG 16
apt install -y postgresql-15-pg-graphql   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_graphql";
```




## Usage

Sources: [README](https://github.com/supabase/pg_graphql/blob/v1.6.1/README.md), [documentation](https://supabase.github.io/pg_graphql), [v1.6.1 release](https://github.com/supabase/pg_graphql/releases/tag/v1.6.1)

`pg_graphql` reflects a GraphQL schema from your existing SQL schema, enabling GraphQL queries directly inside PostgreSQL without additional servers or middleware.

### Schema Reflection

Tables, foreign keys, and enums are automatically mapped to GraphQL types:

```sql
CREATE TABLE account (
    id serial PRIMARY KEY,
    email varchar(255) NOT NULL,
    created_at timestamp NOT NULL
);

CREATE TABLE blog (
    id serial PRIMARY KEY,
    owner_id integer NOT NULL REFERENCES account(id),
    name varchar(255) NOT NULL,
    description varchar(255)
);

CREATE TYPE blog_post_status AS ENUM ('PENDING', 'RELEASED');

CREATE TABLE blog_post (
    id uuid NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
    blog_id integer NOT NULL REFERENCES blog(id),
    title varchar(255) NOT NULL,
    body varchar(10000),
    status blog_post_status NOT NULL,
    created_at timestamp NOT NULL
);
```

This schema automatically generates GraphQL types (`Account`, `Blog`, `BlogPost`) with relationships derived from foreign keys.

### Name Inflection

Enable automatic snake_case to camelCase/PascalCase conversion:

```sql
COMMENT ON SCHEMA public IS e'@graphql({"inflect_names": true})';
```

### Querying

Execute a GraphQL query via the `graphql.resolve` function:

```sql
SELECT graphql.resolve($$
    {
      accountCollection(first: 1) {
        edges {
          node {
            id
            email
            blogCollection {
              edges {
                node {
                  name
                  blogPostCollection(filter: { status: { eq: RELEASED } }) {
                    edges {
                      node {
                        title
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }
    }
$$);
```

### Features

- Table queries appear as pageable collections on the root `Query` type
- Foreign key relationships create nested query fields automatically
- Mutations support bulk insert, update, and delete
- Filtering, ordering, and pagination are built in
- PostgreSQL Row-Level Security (RLS) policies are respected

### Version Notes

`pg_graphql` 1.6.1 fixes double `NON_NULL` wrapping in `byPk` argument types that could break GraphiQL introspection, fixes mixed introspection/data queries returning partial results incorrectly, and updates documentation around introspection opt-in notices.
