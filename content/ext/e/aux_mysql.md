---
title: "aux_mysql"
linkTitle: "aux_mysql"
description: "MySQL Supplementary Extension"
weight: 9420
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgsty/openhalo">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgsty/openhalo</div>
    <div class="ext-card__desc">https://github.com/pgsty/openhalo</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/openhalodb-19.0.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">openhalodb-19.0.0.tar.gz</div>
    <div class="ext-card__desc">openhalodb-19.0.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`openhalo`**](/ext/e/aux_mysql) | `2.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license gpl30orlater" href="/ext/license#gpl30orlater">GPL-3.0-or-later</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9420  | [**`aux_mysql`**](/ext/e/aux_mysql) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `mysql` |
{.ext-table .wide .expand}

| **Related** | [`mysql_fdw`](/ext/e/mysql_fdw) [`db_migrator`](/ext/e/db_migrator) [`postgres_fdw`](/ext/e/postgres_fdw) [`orafce`](/ext/e/orafce) [`db2fce`](/ext/e/db2fce) [`tds_fdw`](/ext/e/tds_fdw) [`db2_fdw`](/ext/e/db2_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires the OpenHalo kernel. OpenHalo 19 bundles aux_mysql 2.0.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19" >}} | `openhalo` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `19.0.0` | {{< pgvers "19" >}} | `openhalodb-19` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `19.0.0` | {{< pgvers "19" >}} | `openhalodb-19` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 19.0.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el9.x86_64.rpm pigsty 19.0.0 24.2MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/openhalodb-19-19.0.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el9.aarch64.rpm pigsty 19.0.0 23.8MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/openhalodb-19-19.0.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el10.x86_64.rpm pigsty 19.0.0 24.3MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/openhalodb-19-19.0.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 openhalodb-19 openhalodb-19-19.0.0-2PGSTY.el10.aarch64.rpm pigsty 19.0.0 23.9MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/openhalodb-19-19.0.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~bookworm_amd64.deb pigsty 19.0.0 24.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~bookworm_arm64.deb pigsty 19.0.0 23.3MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~trixie_amd64.deb pigsty 19.0.0 21.9MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~trixie_arm64.deb pigsty 19.0.0 21.3MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~jammy_amd64.deb pigsty 19.0.0 26.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~jammy_arm64.deb pigsty 19.0.0 25.7MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~noble_amd64.deb pigsty 19.0.0 24.2MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~noble_arm64.deb pigsty 19.0.0 23.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~resolute_amd64.deb pigsty 19.0.0 23.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 openhalodb-19 openhalodb-19_19.0.0-2PGSTY~resolute_arm64.deb pigsty 19.0.0 23.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/o/openhalodb-19/openhalodb-19_19.0.0-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `openhalo` using `pig build`:

```bash
pig build pkg openhalo         # build RPM / DEB packages
```


## Install

You can install `openhalo` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install openhalo
```

```bash {tab="pig" value="pig"}
pig ext install -y openhalo -v 19  # PG 19
```

```bash {tab="dnf" value="dnf"}
dnf install -y openhalodb-19       # PG 19
```

```bash {tab="apt" value="apt"}
apt install -y openhalodb-19   # PG 19
```


**Preload**:

```ini
shared_preload_libraries = 'aux_mysql'
```


**Create Extension**:

```sql
CREATE EXTENSION "aux_mysql";
```

## Usage

Sources:

- [19.0.0 manual](https://github.com/pgsty/openhalo/blob/v19.0.0/README.md)
- [2.0 control file](https://github.com/pgsty/openhalo/blob/v19.0.0/contrib/aux_mysql/aux_mysql.control)

`aux_mysql` 2.0 ships with OpenHalo 19.0.0 and provides MySQL wire protocol, syntax, and functions. Run `pig install openhalo-19` to install the `openhalodb-19` kernel package. This command selects PG19 even when another PostgreSQL major is active.

### Enable and connect

New OpenHalo 19 clusters load `aux_mysql` through `shared_preload_libraries` by default. The extension creates ICU collations, so use a database with an ICU-compatible encoding such as `UTF8`. As an administrator, connect over PostgreSQL to the database named by `mysql.database` (default `postgres`) and create the extension.

```sql
CREATE EXTENSION aux_mysql;
SELECT extversion FROM pg_extension WHERE extname = 'aux_mysql';
```

On OpenHalo 19 the query returns `2.0`. With `mysql.listener_on` enabled, MySQL clients can connect to `mysql.port` (default 3306). MySQL databases map to schemas in the selected PostgreSQL database. The extension installs casts in that database. Use a separate database for workloads that require stock PostgreSQL casts.
