---
title: "pgml"
linkTitle: "pgml"
description: "Run AI/ML workloads with SQL interface"
weight: 1940
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgresml/postgresml">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">postgresml/postgresml</div>
    <div class="ext-card__desc">https://github.com/postgresml/postgresml</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgml-2.10.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgml-2.10.0.tar.gz</div>
    <div class="ext-card__desc">pgml-2.10.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgml`**](/ext/e/pgml) | `2.10.0` | <a class="ext-badge ext-badge--cate rag" href="/ext/cate/rag">RAG</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1940  | [**`pgml`**](/ext/e/pgml) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | `pgml` |
{.ext-table .wide .expand}

| **Related** | [`vectorize`](/ext/e/vectorize) [`pg4ml`](/ext/e/pg4ml) [`pgcontext`](/ext/e/pgcontext) [`pgmnemo`](/ext/e/pgmnemo) [`vector`](/ext/e/vector) [`pg_summarize`](/ext/e/pg_summarize) [`pg_ai_query`](/ext/e/pg_ai_query) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> pgrx=0.12.9


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.10.0` | {{< pgvers "17,16,15" >}} | `pgml` | - |
| [**RPM**](/ext/rpm#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.10.0` | {{< pgvers "17,16,15" >}} | `pgml_$v` | - |
| [**DEB**](/ext/deb#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.10.0` | {{< pgvers "17,16,15" >}} | `postgresql-$v-pgml` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el9.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el9.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el10.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| el10.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d12.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d12.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d13.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| d13.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u22.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u22.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u24.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u24.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u26.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
| u26.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 | AVAIL PIGSTY 2.10.0 1 |
@ el8.x86_64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el8.x86_64.rpm pigsty 2.10.0 5.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgml_17-2.10.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el8.aarch64.rpm pigsty 2.10.0 4.8MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgml_17-2.10.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el9.x86_64.rpm pigsty 2.10.0 5.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgml_17-2.10.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el9.aarch64.rpm pigsty 2.10.0 5.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgml_17-2.10.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el10.x86_64.rpm pigsty 2.10.0 4.9MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgml_17-2.10.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgml_17 pgml_17-2.10.0-1PIGSTY.el10.aarch64.rpm pigsty 2.10.0 4.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgml_17-2.10.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb pigsty 2.10.0 4.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~trixie_amd64.deb pigsty 2.10.0 4.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~trixie_arm64.deb pigsty 2.10.0 3.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~jammy_amd64.deb pigsty 2.10.0 5.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~jammy_arm64.deb pigsty 2.10.0 4.8MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~noble_amd64.deb pigsty 2.10.0 5.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~noble_arm64.deb pigsty 2.10.0 4.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~resolute_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgml postgresql-17-pgml_2.10.0-1PIGSTY~resolute_arm64.deb pigsty 2.10.0 4.4MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgml/postgresql-17-pgml_2.10.0-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el8.x86_64.rpm pigsty 2.10.0 5.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgml_16-2.10.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el8.aarch64.rpm pigsty 2.10.0 4.8MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgml_16-2.10.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el9.x86_64.rpm pigsty 2.10.0 5.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgml_16-2.10.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el9.aarch64.rpm pigsty 2.10.0 5.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgml_16-2.10.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el10.x86_64.rpm pigsty 2.10.0 4.9MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgml_16-2.10.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgml_16 pgml_16-2.10.0-1PIGSTY.el10.aarch64.rpm pigsty 2.10.0 4.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgml_16-2.10.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb pigsty 2.10.0 4.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~trixie_amd64.deb pigsty 2.10.0 4.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~trixie_arm64.deb pigsty 2.10.0 3.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~jammy_amd64.deb pigsty 2.10.0 5.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~jammy_arm64.deb pigsty 2.10.0 4.8MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~noble_amd64.deb pigsty 2.10.0 5.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~noble_arm64.deb pigsty 2.10.0 4.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~resolute_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgml postgresql-16-pgml_2.10.0-1PIGSTY~resolute_arm64.deb pigsty 2.10.0 4.4MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgml/postgresql-16-pgml_2.10.0-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el8.x86_64.rpm pigsty 2.10.0 5.7MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgml_15-2.10.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el8.aarch64.rpm pigsty 2.10.0 4.8MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgml_15-2.10.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el9.x86_64.rpm pigsty 2.10.0 5.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgml_15-2.10.0-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el9.aarch64.rpm pigsty 2.10.0 5.1MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgml_15-2.10.0-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el10.x86_64.rpm pigsty 2.10.0 4.9MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgml_15-2.10.0-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgml_15 pgml_15-2.10.0-1PIGSTY.el10.aarch64.rpm pigsty 2.10.0 4.6MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgml_15-2.10.0-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb pigsty 2.10.0 4.0MiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~trixie_amd64.deb pigsty 2.10.0 4.2MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~trixie_arm64.deb pigsty 2.10.0 3.6MiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~jammy_amd64.deb pigsty 2.10.0 5.1MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~jammy_arm64.deb pigsty 2.10.0 4.8MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~noble_amd64.deb pigsty 2.10.0 5.4MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~noble_arm64.deb pigsty 2.10.0 4.9MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~resolute_amd64.deb pigsty 2.10.0 4.7MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgml postgresql-15-pgml_2.10.0-1PIGSTY~resolute_arm64.deb pigsty 2.10.0 4.4MiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgml/postgresql-15-pgml_2.10.0-1PIGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgml` using `pig build`:

```bash
pig build pkg pgml         # build RPM / DEB packages
```


## Install

You can install `pgml` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgml
```

```bash {tab="pig" value="pig"}
pig ext install -y pgml -v 17  # PG 17
pig ext install -y pgml -v 16  # PG 16
pig ext install -y pgml -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgml_17       # PG 17
dnf install -y pgml_16       # PG 16
dnf install -y pgml_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-17-pgml   # PG 17
apt install -y postgresql-16-pgml   # PG 16
apt install -y postgresql-15-pgml   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pgml'
```


**Create Extension**:

```sql
CREATE EXTENSION "pgml";
```

## Usage

Sources:

- [Installation](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-cms/docs/open-source/pgml/developers/installation.md)
- [Training](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-cms/docs/open-source/pgml/api/pgml.train.md)
- [SQL functions](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-extension/src/api.rs)
- [Extension control file](https://github.com/postgresml/postgresml/blob/v2.10.0/pgml-extension/pgml.control)
- [Pigsty cluster configuration (English)](https://pigsty.io/docs/pgsql/admin/patroni/#edit-config)
- [Pigsty cluster configuration (Chinese)](https://pigsty.cc/docs/pgsql/admin/patroni/#修改配置)

### Enable the extension

Install `pgml` and its Python dependencies on every database node that can serve queries. In a Patroni cluster, use `patronictl` to append the library to `shared_preload_libraries` and set `pgml.venv` to the absolute path of the Python environment. Keep the other libraries already configured on the cluster.

```yaml
shared_preload_libraries: 'pg_stat_statements,pgml'
pgml.venv: '/data/pgml'
```

Restart PostgreSQL to load the library. Enable the extension in each database that will use it and check the loaded version.

```sql
CREATE EXTENSION pgml;
SELECT pgml.version();
```

### Train a classifier

In PostgresML 2.10.0, the bundled digits dataset supplies the training examples and their target labels. The first call to `pgml.train` creates a project and a snapshot of the training relation.

```sql
SELECT * FROM pgml.load_dataset('digits');
SELECT * FROM pgml.train(
    project_name  => 'digit_classifier',
    task          => 'classification',
    relation_name => 'pgml.digits',
    y_column_name => 'target'
);
```
