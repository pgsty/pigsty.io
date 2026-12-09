---
title: "plisql"
linkTitle: "plisql"
description: "PL/iSQL procedural language"
weight: 9180
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/IvorySQL/IvorySQL/tree/2269591ea327cbf99e7db6f518ec6ecf67cdadee/src/pl/plisql">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pl/plisql</div>
    <div class="ext-card__desc">https://github.com/IvorySQL/IvorySQL/tree/2269591ea327cbf99e7db6f518ec6ecf67cdadee/src/pl/plisql</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/ivorysql-6.0.tar.gz ivorysql-5.6.tar.gz ivorysql-4.6.tar.gz ivorysql-3.4.tar.gz ivorysql-2.3.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">ivorysql-6.0.tar.gz ivorysql-5.6.tar.gz ivorysql-4.6.tar.gz ivorysql-3.4.tar.gz ivorysql-2.3.tar.gz</div>
    <div class="ext-card__desc">ivorysql-6.0.tar.gz ivorysql-5.6.tar.gz ivorysql-4.6.tar.gz ivorysql-3.4.tar.gz ivorysql-2.3.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`ivorysql`**](/ext/e/ivorysql_ora) | `1.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9140  | [**`ivorysql_ora`**](/ext/e/ivorysql_ora) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `sys` |
| 9150  | [**`ora_btree_gin`**](/ext/e/ora_btree_gin) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | `sys` |
| 9160  | [**`ora_btree_gist`**](/ext/e/ora_btree_gist) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | `sys` |
| 9170  | [**`pg_get_functiondef`**](/ext/e/pg_get_functiondef) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | - |
| 9180  | [**`plisql`**](/ext/e/plisql) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
| 9190  | [**`gb18030_2022`**](/ext/e/gb18030_2022) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **Related** | [`plpgsql`](/ext/e/plpgsql) [`plpgsql_wrap`](/ext/e/plpgsql_wrap) [`plx`](/ext/e/plx) [`orafce`](/ext/e/orafce) [`db2fce`](/ext/e/db2fce) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0` | {{< pgvers "19,18,17,16,15" >}} | `ivorysql` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `6.0` | {{< pgvers "19,18,17,16,15" >}} | `ivorysql-$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `6.0` | {{< pgvers "19,18,17,16,15" >}} | `ivorysql-$v` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| el9.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| el10.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| el10.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| d12.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| d12.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| d13.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| d13.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| u22.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| u22.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| u24.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| u24.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| u26.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
| u26.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | AVAIL PIGSTY 3.4 1 | AVAIL PIGSTY 2.3 1 |
@ el8.x86_64 19 ivorysql-19 ivorysql-19-6.0-1PGSTY.el8.x86_64.rpm pigsty 6.0 25.6MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/ivorysql-19-6.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 19 ivorysql-19 ivorysql-19-6.0-1PGSTY.el8.aarch64.rpm pigsty 6.0 25.0MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/ivorysql-19-6.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el9.x86_64.rpm pigsty 6.0 24.4MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ivorysql-19-6.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el9.aarch64.rpm pigsty 6.0 24.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ivorysql-19-6.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el10.x86_64.rpm pigsty 6.0 24.5MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ivorysql-19-6.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el10.aarch64.rpm pigsty 6.0 24.2MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ivorysql-19-6.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~bookworm_amd64.deb pigsty 6.0 24.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~bookworm_arm64.deb pigsty 6.0 23.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~trixie_amd64.deb pigsty 6.0 22.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~trixie_arm64.deb pigsty 6.0 21.4MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~jammy_amd64.deb pigsty 6.0 26.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~jammy_arm64.deb pigsty 6.0 26.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~noble_amd64.deb pigsty 6.0 24.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~noble_arm64.deb pigsty 6.0 24.1MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~resolute_amd64.deb pigsty 6.0 23.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~resolute_arm64.deb pigsty 6.0 23.6MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 ivorysql-18 ivorysql-18-5.6-1PGSTY.el8.x86_64.rpm pigsty 5.6 24.1MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/ivorysql-18-5.6-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 ivorysql-18 ivorysql-18-5.6-1PGSTY.el8.aarch64.rpm pigsty 5.6 23.6MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/ivorysql-18-5.6-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el9.x86_64.rpm pigsty 5.6 23.0MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ivorysql-18-5.6-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el9.aarch64.rpm pigsty 5.6 22.7MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ivorysql-18-5.6-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el10.x86_64.rpm pigsty 5.6 23.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ivorysql-18-5.6-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el10.aarch64.rpm pigsty 5.6 22.8MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ivorysql-18-5.6-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~bookworm_amd64.deb pigsty 5.6 22.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~bookworm_arm64.deb pigsty 5.6 22.1MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~trixie_amd64.deb pigsty 5.6 20.7MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~trixie_arm64.deb pigsty 5.6 20.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~jammy_amd64.deb pigsty 5.6 24.8MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~jammy_arm64.deb pigsty 5.6 24.5MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~noble_amd64.deb pigsty 5.6 22.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~noble_arm64.deb pigsty 5.6 22.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~resolute_amd64.deb pigsty 5.6 22.5MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~resolute_arm64.deb pigsty 5.6 22.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~resolute_arm64.deb
@ el9.x86_64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el9.x86_64.rpm pigsty 4.6 21.7MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ivorysql-17-4.6-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el9.aarch64.rpm pigsty 4.6 21.3MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ivorysql-17-4.6-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el10.x86_64.rpm pigsty 4.6 21.7MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ivorysql-17-4.6-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el10.aarch64.rpm pigsty 4.6 21.4MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ivorysql-17-4.6-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~bookworm_amd64.deb pigsty 4.6 21.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~bookworm_arm64.deb pigsty 4.6 20.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~trixie_amd64.deb pigsty 4.6 19.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~trixie_arm64.deb pigsty 4.6 19.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~jammy_amd64.deb pigsty 4.6 23.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~jammy_arm64.deb pigsty 4.6 23.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~noble_amd64.deb pigsty 4.6 21.6MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~noble_arm64.deb pigsty 4.6 21.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~resolute_amd64.deb pigsty 4.6 21.2MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~resolute_arm64.deb pigsty 4.6 20.8MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~resolute_arm64.deb
@ el9.x86_64 16 ivorysql-16 ivorysql-16-3.4-1PGSTY.el9.x86_64.rpm pigsty 3.4 20.9MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ivorysql-16-3.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 ivorysql-16 ivorysql-16-3.4-1PGSTY.el9.aarch64.rpm pigsty 3.4 20.5MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ivorysql-16-3.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 ivorysql-16 ivorysql-16-3.4-1PGSTY.el10.x86_64.rpm pigsty 3.4 20.9MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ivorysql-16-3.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 ivorysql-16 ivorysql-16-3.4-1PGSTY.el10.aarch64.rpm pigsty 3.4 20.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ivorysql-16-3.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~bookworm_amd64.deb pigsty 3.4 20.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~bookworm_arm64.deb pigsty 3.4 19.9MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~trixie_amd64.deb pigsty 3.4 18.7MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~trixie_arm64.deb pigsty 3.4 18.1MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~jammy_amd64.deb pigsty 3.4 22.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~jammy_arm64.deb pigsty 3.4 22.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~noble_amd64.deb pigsty 3.4 20.7MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~noble_arm64.deb pigsty 3.4 20.5MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~resolute_amd64.deb pigsty 3.4 20.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 ivorysql-16 ivorysql-16_3.4-1PGSTY~resolute_arm64.deb pigsty 3.4 20.0MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-16/ivorysql-16_3.4-1PGSTY~resolute_arm64.deb
@ el9.x86_64 15 ivorysql-15 ivorysql-15-2.3-1PGSTY.el9.x86_64.rpm pigsty 2.3 19.1MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/ivorysql-15-2.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 ivorysql-15 ivorysql-15-2.3-1PGSTY.el9.aarch64.rpm pigsty 2.3 18.8MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/ivorysql-15-2.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 ivorysql-15 ivorysql-15-2.3-1PGSTY.el10.x86_64.rpm pigsty 2.3 19.1MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/ivorysql-15-2.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 ivorysql-15 ivorysql-15-2.3-1PGSTY.el10.aarch64.rpm pigsty 2.3 18.8MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/ivorysql-15-2.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~bookworm_amd64.deb pigsty 2.3 18.8MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~bookworm_arm64.deb pigsty 2.3 18.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~trixie_amd64.deb pigsty 2.3 17.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~trixie_arm64.deb pigsty 2.3 16.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~jammy_amd64.deb pigsty 2.3 20.6MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~jammy_arm64.deb pigsty 2.3 20.3MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~noble_amd64.deb pigsty 2.3 19.0MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~noble_arm64.deb pigsty 2.3 18.8MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~resolute_amd64.deb pigsty 2.3 18.6MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 ivorysql-15 ivorysql-15_2.3-1PGSTY~resolute_arm64.deb pigsty 2.3 18.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/i/ivorysql-15/ivorysql-15_2.3-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `ivorysql` using `pig build`:

```bash
pig build pkg ivorysql         # build RPM / DEB packages
```


## Install

You can install `ivorysql` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install ivorysql
```

```bash {tab="pig" value="pig"}
pig ext install -y ivorysql -v 19  # PG 19
pig ext install -y ivorysql -v 18  # PG 18
pig ext install -y ivorysql -v 17  # PG 17
pig ext install -y ivorysql -v 16  # PG 16
pig ext install -y ivorysql -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y ivorysql-19       # PG 19
dnf install -y ivorysql-18       # PG 18
dnf install -y ivorysql-17       # PG 17
dnf install -y ivorysql-16       # PG 16
dnf install -y ivorysql-15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y ivorysql-19   # PG 19
apt install -y ivorysql-18   # PG 18
apt install -y ivorysql-17   # PG 17
apt install -y ivorysql-16   # PG 16
apt install -y ivorysql-15   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "plisql";
```

## Usage

Sources:

- [IvorySQL 6.0](https://github.com/IvorySQL/IvorySQL/releases/tag/IvorySQL_6.0)
- [plisql.control](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/src/pl/plisql/src/plisql.control)
- [plisql--1.0.sql](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/src/pl/plisql/src/plisql--1.0.sql)
- [plisql_simple.sql](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/src/pl/plisql/src/sql/plisql_simple.sql)
- [initdb.c](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/src/bin/initdb/initdb.c)

PL/iSQL is the IvorySQL procedural language for Oracle-style blocks, functions, procedures and packages. It supports exception handling, parameter modes and nested subprograms.

IvorySQL 6.0 is based on PostgreSQL 19.0 and ships `plisql` at SQL version `1.0`. The PG18 package uses IvorySQL 5.6.

IvorySQL initializes `plisql` in the template database. An anonymous block can select the language explicitly.

```sql
DO LANGUAGE plisql $$
BEGIN
    RAISE NOTICE 'PL/iSQL is ready';
END
$$;
```

Oracle-style function and package declarations use the Oracle parser. In an IvorySQL session select it with `SET ivorysql.compatible_mode = oracle`.
