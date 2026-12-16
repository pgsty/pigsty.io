---
title: "pg_pinecone"
linkTitle: "pg_pinecone"
description: "Pinecone-compatible vector, full-text and remote search engines inside PostgreSQL"
weight: 1995
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pinecone-io/pg_pinecone">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pinecone-io/pg_pinecone</div>
    <div class="ext-card__desc">https://github.com/pinecone-io/pg_pinecone</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_pinecone-0.15.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_pinecone-0.15.0.tar.gz</div>
    <div class="ext-card__desc">pg_pinecone-0.15.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_pinecone`**](/ext/e/pg_pinecone) | `0.15.0` | <a class="ext-badge ext-badge--cate rag" href="/ext/cate/rag">RAG</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1995  | [**`pg_pinecone`**](/ext/e/pg_pinecone) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pinecone` |
{.ext-table .wide .expand}

| **Related** | [`vector`](/ext/e/vector) [`vector`](/ext/e/vector) [`vchord`](/ext/e/vchord) [`vectorscale`](/ext/e/vectorscale) [`pg_vectorsearch`](/ext/e/pg_vectorsearch) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Remote worker needs preload.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.15.0` | {{< pgvers "19,18,17" >}} | `pg_pinecone` | `vector` |
| [**RPM**](/ext/rpm#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.15.0` | {{< pgvers "19,18,17" >}} | `pg_pinecone_$v` | `pgvector_$v` |
| [**DEB**](/ext/deb#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.15.0` | {{< pgvers "19,18,17" >}} | `postgresql-$v-pg-pinecone` | `postgresql-$v-pgvector` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | AVAIL PIGSTY 0.15.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el9.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_pinecone_19-0.15.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el9.aarch64.rpm pigsty 0.15.0 5.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_pinecone_19-0.15.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el10.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_pinecone_19-0.15.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_pinecone_19 pg_pinecone_19-0.15.0-1PGSTY.el10.aarch64.rpm pigsty 0.15.0 5.4MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_pinecone_19-0.15.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb pigsty 0.15.0 4.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-pinecone postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-19-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el9.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_pinecone_18-0.15.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el9.aarch64.rpm pigsty 0.15.0 5.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_pinecone_18-0.15.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el10.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_pinecone_18-0.15.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_pinecone_18 pg_pinecone_18-0.15.0-1PGSTY.el10.aarch64.rpm pigsty 0.15.0 5.4MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_pinecone_18-0.15.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb pigsty 0.15.0 4.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-pinecone postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb
@ el9.x86_64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el9.x86_64.rpm pigsty 0.15.0 5.8MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_pinecone_17-0.15.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el9.aarch64.rpm pigsty 0.15.0 5.6MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_pinecone_17-0.15.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el10.x86_64.rpm pigsty 0.15.0 5.7MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_pinecone_17-0.15.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_pinecone_17 pg_pinecone_17-0.15.0-1PGSTY.el10.aarch64.rpm pigsty 0.15.0 5.3MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_pinecone_17-0.15.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb pigsty 0.15.0 4.0MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb pigsty 0.15.0 3.5MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb pigsty 0.15.0 4.4MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb pigsty 0.15.0 4.3MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-pinecone postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb pigsty 0.15.0 3.9MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-pinecone/postgresql-17-pg-pinecone_0.15.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_pinecone` using `pig build`:

```bash
pig build pkg pg_pinecone         # build RPM / DEB packages
```


## Install

You can install `pg_pinecone` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_pinecone
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_pinecone -v 19  # PG 19
pig ext install -y pg_pinecone -v 18  # PG 18
pig ext install -y pg_pinecone -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_pinecone_19       # PG 19
dnf install -y pg_pinecone_18       # PG 18
dnf install -y pg_pinecone_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-pinecone   # PG 19
apt install -y postgresql-18-pg-pinecone   # PG 18
apt install -y postgresql-17-pg-pinecone   # PG 17
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_pinecone" CASCADE;  -- requires: vector
```

## Usage

Sources:

- [PGSTY PG18 DEB for Debian 12](https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-pinecone/postgresql-18-pg-pinecone_0.15.0-1PGSTY~bookworm_amd64.deb)
- [PGSTY PG18 RPM for EL9](https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_pinecone_18-0.15.0-1PGSTY.el9.x86_64.rpm)
- [README](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/README.md)
- [Control file](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/pg_pinecone/pg_pinecone.control)
- [Cargo manifest](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/pg_pinecone/Cargo.toml)
- [Changelog](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/CHANGELOG.md)
- [SQL reference](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/docs/reference.md)
- [Upgrade runbook](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/docs/runbook.md)
- [Hosted embedding tutorial](https://github.com/pinecone-io/pg_pinecone/blob/v0.15.0/docs/tutorial-gemini-document-search.md)

`pg_pinecone` 0.15.0 supports vector, full-text and hybrid search. The default `native` engine builds and searches indexes inside PostgreSQL without an API key. You can also use the local `pgvector` engine or sync an index to Pinecone with the `remote` engine. Install as a superuser and enable `vector` first to register the vector operator classes.

### Create a Native Index

```sql
CREATE EXTENSION vector;
CREATE EXTENSION pg_pinecone;
CREATE TABLE items (id bigint PRIMARY KEY, embedding vector(3));
INSERT INTO items VALUES (1, '[1,2,3]'), (2, '[4,5,6]');
SELECT pinecone.create_index('items', 'embedding');
SELECT id FROM items ORDER BY embedding <=> '[1,2,4]' LIMIT 2;
```

`pinecone.create_index` uses cosine distance by default, with `<=>` for ordering. For tenant filtering, set `filter_column` when creating the index and use equality on that column in the query. Check the plan with `EXPLAIN`. The planner may choose a sequential scan for a small table.

### Installation and Upgrade

Upstream 0.15.0 targets PostgreSQL 17 and 18 with cargo-pgrx 0.19.2. The PGSTY RPM and DEB recipes share the same patches for pgrx 0.20.1 and PostgreSQL 19.

PGSTY supplies packages for PostgreSQL 17–19 on EL9/10, Debian 12/13 and Ubuntu 22.04/24.04/26.04 on x86_64 and ARM64. For PostgreSQL 18, install `pg_pinecone_18` on EL or `postgresql-18-pg-pinecone` on Debian and Ubuntu, along with pgvector for the same major.

For an in-place upgrade from 0.10.0 or later, install the new files, restart PostgreSQL to load the new library, then run `ALTER EXTENSION pg_pinecone UPDATE` in each database. Check `pinecone.worker_version()` for matching compiled and installed versions. Run `REINDEX` separately for native inner-product indexes created before 0.11.0. The older `pinegres` extension has no in-place upgrade path.

### Preload and Security

The native and `pgvector` engines work without preload. To run the remote worker, add `pg_pinecone` to `shared_preload_libraries` alongside any existing libraries and restart PostgreSQL. Remote mode sends vectors and metadata to Pinecone. Protect `pinecone.api_key` and review which data may leave the database. The extension is not relocatable.

### Hosted Document Embedding in 0.12

Track a text column with an `embed` model option. Pinecone then embeds the column server-side on writes and queries; no pgvector column or local `pinecone.embed` call is needed. This sends the configured text to Pinecone and requires the remote worker and a stored API key configured through `pinecone.set_api_key`. The local engine refuses `mode => 'embed'` because PostgreSQL full-text search cannot run the hosted model. `gemini-embedding-2` requires a Builder or higher Pinecone plan and is unavailable through the standalone `pinecone.embed` API.

```sql
CREATE TABLE docs (id bigint PRIMARY KEY, body text);
INSERT INTO docs VALUES (1, 'PostgreSQL stores relational data.');
SELECT pinecone.track_docs(
    'docs',
    text_columns => '{"body": {"embed": {"model": "gemini-embedding-2"}}}'
);
SELECT pinecone.flush_docs('docs');
SELECT pinecone.search_docs('docs', 'query text', mode => 'embed');
```

`pinecone.flush_docs` waits for delivery, but remote indexing is eventually consistent, so an immediate search may not see the new rows. Only one text column per index may use `embed`, and it cannot be combined with a supplied vector column.

### Health and Endpoint Security in 0.13

```sql
SELECT * FROM pinecone.doctor(remote => false);
```

`pinecone.doctor()` returns one row per check with `check_name`, `status`, `detail` and `hint`. It checks library/catalog versions, preload, dependencies, credential selection without exposing keys, worker/outbox state and failed partitions. Its default remote check performs an authenticated Pinecone request; `remote => false` avoids that request.

Control-plane and data-plane URLs must use HTTPS, except loopback HTTP. Redirects are no longer followed. A key saved with a non-loopback HTTP URL stops working immediately after the new library is loaded, before SQL upgrade; remote calls fail and the outbox parks. Reconfigure it with `pinecone.set_api_key` using the HTTPS endpoint, then retry the affected table with `pinecone.outbox_retry`.

### Changes in 0.15.0

Handle errors by their specific SQLSTATE. Many cases that previously returned `XX000` now distinguish invalid arguments, missing objects and other conditions, with corrective advice in `HINT`. Use `\df+ pinecone.*` to see function descriptions and examples. Large native index builds can train on a sample to stay within the memory budget. Set `client_min_messages = debug1` to see timings for each build phase.
