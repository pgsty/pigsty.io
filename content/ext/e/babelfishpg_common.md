---
title: "babelfishpg_common"
linkTitle: "babelfishpg_common"
description: "SQL Server Transact SQL Datatype Support"
weight: 9300
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://babelfishpg.org/">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">https://babelfishpg.org/</div>
    <div class="ext-card__desc">https://babelfishpg.org/</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/babelfish-19-19.0-7.0.0~alpha1.tar.gz babelfish-18-18.6-6.2.0.tar.gz babelfish-17-17.11-5.7.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">babelfish-19-19.0-7.0.0~alpha1.tar.gz babelfish-18-18.6-6.2.0.tar.gz babelfish-17-17.11-5.7.0.tar.gz</div>
    <div class="ext-card__desc">babelfish-19-19.0-7.0.0~alpha1.tar.gz babelfish-18-18.6-6.2.0.tar.gz babelfish-17-17.11-5.7.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`babelfish`**](/ext/e/babelfishpg_common) | `7.0.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9300  | [**`babelfishpg_common`**](/ext/e/babelfishpg_common) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 9310  | [**`babelfishpg_tsql`**](/ext/e/babelfishpg_tsql) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 9320  | [**`babelfishpg_tds`**](/ext/e/babelfishpg_tds) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
| 9330  | [**`babelfishpg_money`**](/ext/e/babelfishpg_money) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | - |
{.ext-table .wide .expand}

| **Related** | [`tds_fdw`](/ext/e/tds_fdw) [`db2fce`](/ext/e/db2fce) [`orafce`](/ext/e/orafce) [`pg_statement_rollback`](/ext/e/pg_statement_rollback) [`pgtt`](/ext/e/pgtt) [`session_variable`](/ext/e/session_variable) [`ivorysql_ora`](/ext/e/ivorysql_ora) [`mysql_fdw`](/ext/e/mysql_fdw) [`db_migrator`](/ext/e/db_migrator) [`db2_fdw`](/ext/e/db2_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Depended By** | [`babelfishpg_tsql`](/ext/e/babelfishpg_tsql) |
{.ext-table .ext-table--rel}


> PG19 development port (7.0.0-alpha1).


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `7.0.0` | {{< pgvers "19,18,17" >}} | `babelfish` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `7.0.0` | {{< pgvers "19,18,17" >}} | `babelfish-$v` | `antlr4-runtime413` |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `7.0.0` | {{< pgvers "19,18,17" >}} | `babelfish-$v` | `libantlr4-runtime413` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el9.x86_64.rpm pigsty 7.0.0 28.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/babelfish-19-7.0.0~alpha1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el9.aarch64.rpm pigsty 7.0.0 28.3MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/babelfish-19-7.0.0~alpha1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el10.x86_64.rpm pigsty 7.0.0 28.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/babelfish-19-7.0.0~alpha1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el10.aarch64.rpm pigsty 7.0.0 28.4MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/babelfish-19-7.0.0~alpha1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_amd64.deb pigsty 7.0.0 25.8MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_arm64.deb pigsty 7.0.0 27.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~trixie_amd64.deb pigsty 7.0.0 25.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~trixie_arm64.deb pigsty 7.0.0 25.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~jammy_amd64.deb pigsty 7.0.0 31.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~jammy_arm64.deb pigsty 7.0.0 30.7MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~noble_amd64.deb pigsty 7.0.0 28.2MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~noble_arm64.deb pigsty 7.0.0 28.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~resolute_amd64.deb pigsty 7.0.0 28.1MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~resolute_arm64.deb pigsty 7.0.0 27.6MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 babelfish-18 babelfish-18-6.2.0-2PGSTY.el8.x86_64.rpm pigsty 6.2.0 28.5MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/babelfish-18-6.2.0-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 babelfish-18 babelfish-18-6.2.0-2PGSTY.el8.aarch64.rpm pigsty 6.2.0 27.8MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/babelfish-18-6.2.0-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el9.x86_64.rpm pigsty 6.2.0 27.5MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/babelfish-18-6.2.0-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el9.aarch64.rpm pigsty 6.2.0 27.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/babelfish-18-6.2.0-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el10.x86_64.rpm pigsty 6.2.0 27.5MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/babelfish-18-6.2.0-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el10.aarch64.rpm pigsty 6.2.0 27.2MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/babelfish-18-6.2.0-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~bookworm_amd64.deb pigsty 6.2.0 27.4MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~bookworm_arm64.deb pigsty 6.2.0 26.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~trixie_amd64.deb pigsty 6.2.0 24.8MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~trixie_amd64.deb
@ d13.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~trixie_arm64.deb pigsty 6.2.0 24.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~trixie_arm64.deb
@ u22.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~jammy_amd64.deb pigsty 6.2.0 29.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~jammy_amd64.deb
@ u22.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~jammy_arm64.deb pigsty 6.2.0 29.5MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~jammy_arm64.deb
@ u24.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~noble_amd64.deb pigsty 6.2.0 26.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~noble_amd64.deb
@ u24.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~noble_arm64.deb pigsty 6.2.0 27.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~noble_arm64.deb
@ u26.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~resolute_amd64.deb pigsty 6.2.0 26.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~resolute_amd64.deb
@ u26.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~resolute_arm64.deb pigsty 6.2.0 26.4MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~resolute_arm64.deb
@ el8.x86_64 17 babelfish-17 babelfish-17-5.7.0-1PGSTY.el8.x86_64.rpm pigsty 5.7.0 27.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/babelfish-17-5.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 babelfish-17 babelfish-17-5.7.0-1PGSTY.el8.aarch64.rpm pigsty 5.7.0 27.1MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/babelfish-17-5.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el9.x86_64.rpm pigsty 5.7.0 26.8MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/babelfish-17-5.7.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el9.aarch64.rpm pigsty 5.7.0 26.4MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/babelfish-17-5.7.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el10.x86_64.rpm pigsty 5.7.0 26.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/babelfish-17-5.7.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el10.aarch64.rpm pigsty 5.7.0 26.5MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/babelfish-17-5.7.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~bookworm_amd64.deb pigsty 5.7.0 26.6MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~bookworm_arm64.deb pigsty 5.7.0 25.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~trixie_amd64.deb pigsty 5.7.0 24.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~trixie_arm64.deb pigsty 5.7.0 23.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~jammy_amd64.deb pigsty 5.7.0 29.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~jammy_arm64.deb pigsty 5.7.0 28.8MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~noble_amd64.deb pigsty 5.7.0 26.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~noble_arm64.deb pigsty 5.7.0 26.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~resolute_amd64.deb pigsty 5.7.0 26.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~resolute_arm64.deb pigsty 5.7.0 25.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `babelfish` using `pig build`:

```bash
pig build pkg babelfish         # build RPM / DEB packages
```


## Install

You can install `babelfish` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install babelfish
```

```bash {tab="pig" value="pig"}
pig ext install -y babelfish -v 19  # PG 19
pig ext install -y babelfish -v 18  # PG 18
pig ext install -y babelfish -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y babelfish-19       # PG 19
dnf install -y babelfish-18       # PG 18
dnf install -y babelfish-17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y babelfish-19   # PG 19
apt install -y babelfish-18   # PG 18
apt install -y babelfish-17   # PG 17
```


**Create Extension**:

```sql
CREATE EXTENSION "babelfishpg_common";
```




## Usage

> [babelfishpg_common: SQL Server Transact SQL Datatype Support](https://babelfishpg.org/)

The `babelfishpg_common` extension provides SQL Server-compatible data type support for PostgreSQL as part of the Babelfish project. It enables PostgreSQL to understand and work with Microsoft SQL Server data types.

### Enabling

```sql
CREATE EXTENSION babelfishpg_common;
```

### SQL Server Data Types

The extension adds the following SQL Server-compatible data types:

- **TINYINT** - 1-byte unsigned integer (0 to 255)
- **SMALLMONEY** - Small monetary value
- **MONEY** - Monetary value (see also `babelfishpg_money`)
- **DATETIME** - SQL Server-style datetime
- **DATETIME2** - Extended precision datetime
- **SMALLDATETIME** - Reduced precision datetime
- **DATETIMEOFFSET** - Date and time with timezone offset
- **BIT** - SQL Server-compatible boolean
- **NCHAR** / **NVARCHAR** - Unicode character types
- **UNIQUEIDENTIFIER** - SQL Server-style UUID
- **VARBINARY** - Variable-length binary data
- **IMAGE** - Legacy binary data type
- **SQL_VARIANT** - Generic data type container
- **XML** - SQL Server-compatible XML type
- **SYSNAME** - System name type (nvarchar(128))

### Key Features

- Provides implicit and explicit type casting between SQL Server and PostgreSQL types
- Supports SQL Server-style collation behavior
- Handles SQL Server-specific type coercion rules
- Works in conjunction with `babelfishpg_tsql` for full T-SQL compatibility

This extension is typically deployed as part of a full Babelfish for PostgreSQL installation and is a prerequisite for `babelfishpg_tsql`.
