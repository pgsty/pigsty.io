---
title: "pgs3"
linkTitle: "pgs3"
description: "S3-compatible object storage endpoint implemented inside PostgreSQL"
weight: 9430
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgsty/pgs3">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">pgsty/pgs3</div>
    <div class="ext-card__desc">https://github.com/pgsty/pgs3</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgs3-0.1.2.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgs3-0.1.2.tar.gz</div>
    <div class="ext-card__desc">pgs3-0.1.2.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgs3`**](/ext/e/pgs3) | `0.1.2` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9430  | [**`pgs3`**](/ext/e/pgs3) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pgs3` |
{.ext-table .wide .expand}

| **Related** | [`aws_s3`](/ext/e/aws_s3) [`pg_lake`](/ext/e/pg_lake) [`pg_parquet`](/ext/e/pg_parquet) [`pg_ducklake`](/ext/e/pg_ducklake) [`omni_aws`](/ext/e/omni_aws) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Alpha. Start the endpoint via preload or pgs3.start(). Terminate TLS externally. Small-object and large Fork performance targets remain unmet.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.2` | {{< pgvers "19,18,17" >}} | `pgs3` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.2` | {{< pgvers "19,18,17" >}} | `pgs3_$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.1.2` | {{< pgvers "19,18,17" >}} | `postgresql-$v-pgs3` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.1 1 | AVAIL PIGSTY 0.1.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.1.1 1 | AVAIL PIGSTY 0.1.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | AVAIL PIGSTY 0.1.2 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pgs3_19 pgs3_19-0.1.2-1PGSTY.el9.x86_64.rpm pigsty 0.1.2 692.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgs3_19-0.1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgs3_19 pgs3_19-0.1.2-1PGSTY.el9.aarch64.rpm pigsty 0.1.2 667.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgs3_19-0.1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgs3_19 pgs3_19-0.1.2-1PGSTY.el10.x86_64.rpm pigsty 0.1.2 693.2KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgs3_19-0.1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgs3_19 pgs3_19-0.1.2-1PGSTY.el10.aarch64.rpm pigsty 0.1.2 668.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgs3_19-0.1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~bookworm_amd64.deb pigsty 0.1.2 609.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~bookworm_arm64.deb pigsty 0.1.2 545.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~trixie_amd64.deb pigsty 0.1.2 609.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~trixie_arm64.deb pigsty 0.1.2 545.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~jammy_amd64.deb pigsty 0.1.2 658.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~jammy_arm64.deb pigsty 0.1.2 629.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~noble_amd64.deb pigsty 0.1.2 652.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~noble_arm64.deb pigsty 0.1.2 624.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~resolute_amd64.deb pigsty 0.1.2 652.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgs3 postgresql-19-pgs3_0.1.2-1PGSTY~resolute_arm64.deb pigsty 0.1.2 623.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgs3/postgresql-19-pgs3_0.1.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgs3_18 pgs3_18-0.1.1-1PGSTY.el8.x86_64.rpm pigsty 0.1.1 919.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgs3_18-0.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgs3_18 pgs3_18-0.1.1-1PGSTY.el8.aarch64.rpm pigsty 0.1.1 740.1KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgs3_18-0.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgs3_18 pgs3_18-0.1.2-1PGSTY.el9.x86_64.rpm pigsty 0.1.2 689.3KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgs3_18-0.1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgs3_18 pgs3_18-0.1.2-1PGSTY.el9.aarch64.rpm pigsty 0.1.2 665.0KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgs3_18-0.1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgs3_18 pgs3_18-0.1.2-1PGSTY.el10.x86_64.rpm pigsty 0.1.2 689.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgs3_18-0.1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgs3_18 pgs3_18-0.1.2-1PGSTY.el10.aarch64.rpm pigsty 0.1.2 664.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgs3_18-0.1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~bookworm_amd64.deb pigsty 0.1.2 608.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~bookworm_arm64.deb pigsty 0.1.2 543.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~trixie_amd64.deb pigsty 0.1.2 608.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~trixie_arm64.deb pigsty 0.1.2 543.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~jammy_amd64.deb pigsty 0.1.2 656.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~jammy_arm64.deb pigsty 0.1.2 627.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~noble_amd64.deb pigsty 0.1.2 650.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~noble_arm64.deb pigsty 0.1.2 623.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~resolute_amd64.deb pigsty 0.1.2 649.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgs3 postgresql-18-pgs3_0.1.2-1PGSTY~resolute_arm64.deb pigsty 0.1.2 621.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgs3/postgresql-18-pgs3_0.1.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgs3_17 pgs3_17-0.1.1-1PGSTY.el8.x86_64.rpm pigsty 0.1.1 919.1KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgs3_17-0.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgs3_17 pgs3_17-0.1.1-1PGSTY.el8.aarch64.rpm pigsty 0.1.1 740.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgs3_17-0.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgs3_17 pgs3_17-0.1.2-1PGSTY.el9.x86_64.rpm pigsty 0.1.2 686.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgs3_17-0.1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgs3_17 pgs3_17-0.1.2-1PGSTY.el9.aarch64.rpm pigsty 0.1.2 660.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgs3_17-0.1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgs3_17 pgs3_17-0.1.2-1PGSTY.el10.x86_64.rpm pigsty 0.1.2 686.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgs3_17-0.1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgs3_17 pgs3_17-0.1.2-1PGSTY.el10.aarch64.rpm pigsty 0.1.2 661.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgs3_17-0.1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~bookworm_amd64.deb pigsty 0.1.2 605.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~bookworm_arm64.deb pigsty 0.1.2 542.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~trixie_amd64.deb pigsty 0.1.2 606.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~trixie_arm64.deb pigsty 0.1.2 541.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~jammy_amd64.deb pigsty 0.1.2 653.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~jammy_arm64.deb pigsty 0.1.2 625.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~noble_amd64.deb pigsty 0.1.2 647.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~noble_arm64.deb pigsty 0.1.2 620.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~resolute_amd64.deb pigsty 0.1.2 646.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgs3 postgresql-17-pgs3_0.1.2-1PGSTY~resolute_arm64.deb pigsty 0.1.2 618.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgs3/postgresql-17-pgs3_0.1.2-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgs3` using `pig build`:

```bash
pig build pkg pgs3         # build RPM / DEB packages
```


## Install

You can install `pgs3` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgs3
```

```bash {tab="pig" value="pig"}
pig ext install -y pgs3 -v 19  # PG 19
pig ext install -y pgs3 -v 18  # PG 18
pig ext install -y pgs3 -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgs3_19       # PG 19
dnf install -y pgs3_18       # PG 18
dnf install -y pgs3_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgs3   # PG 19
apt install -y postgresql-18-pgs3   # PG 18
apt install -y postgresql-17-pgs3   # PG 17
```


**Preload**:

```ini
shared_preload_libraries = 'pgs3'
```


**Create Extension**:

```sql
CREATE EXTENSION "pgs3";
```

## Usage

Sources:

- [Official release v0.1.2](https://github.com/pgsty/pgs3/releases/tag/v0.1.2)
- [Official README v0.1.2](https://github.com/pgsty/pgs3/blob/v0.1.2/README.md)
- [Extension control file](https://github.com/pgsty/pgs3/blob/v0.1.2/pgs3.control)
- [Configuration reference](https://github.com/pgsty/pgs3/blob/v0.1.2/docs/guc.md)
- [Operations guide](https://github.com/pgsty/pgs3/blob/v0.1.2/docs/operations.md)
- [Known limitations](https://github.com/pgsty/pgs3/blob/v0.1.2/docs/known-limitations.md)

`pgs3` 0.1.2 turns one PostgreSQL database into a path-style S3-compatible endpoint. PostgreSQL background workers authenticate SigV4 requests and execute versioned object operations against ordinary SQL tables, so object metadata, payloads, authorization, WAL, physical backup, and recovery remain inside PostgreSQL. It targets PostgreSQL 17–19 and remains early-alpha software.

### Core Workflow

Install the extension in the database that will own the object store, create a restricted tenant role and credential, then start the worker pool:

```sql
CREATE EXTENSION pgs3;

CREATE ROLE tenant_app
  NOLOGIN NOINHERIT NOSUPERUSER NOCREATEDB NOCREATEROLE
  NOREPLICATION NOBYPASSRLS;

SELECT pgs3.create_credential(
  'tenant-access-key', 'replace-with-a-secret', 'tenant_app'::name, true
);

SELECT pgs3.start();
TABLE pgs3.worker_state;
TABLE pgs3.stats;
```

For automatic startup, preload the library and configure the target database before restarting PostgreSQL:

```conf
shared_preload_libraries = 'pgs3'
pgs3.enabled = on
pgs3.target_database = 'artifacts'
pgs3.listen_addr = '127.0.0.1'
pgs3.port = 9000
pgs3.workers = 4
```

Adding or removing `shared_preload_libraries`, or changing `pgs3.target_database`, requires a PostgreSQL restart. Other documented settings use SIGHUP semantics, but operational readiness must be checked through `pgs3.worker_state` and logs rather than only an open TCP port. A manually started pool can be stopped with `pgs3.stop()`.

### Client and Storage Behavior

Clients must use path-style addressing and an explicit endpoint:

```bash
export PGS3_ENDPOINT='https://s3.example.com'
export AWS_ACCESS_KEY_ID='<access-key>'
export AWS_SECRET_ACCESS_KEY='<secret-key>'
export AWS_DEFAULT_REGION='us-east-1'

aws --endpoint-url "$PGS3_ENDPOINT" s3api list-buckets
```

Always pass `--endpoint-url`; otherwise an AWS client can silently send a request to AWS. The supported client paths include AWS CLI, boto3, rclone, s3fs, and DuckDB `httpfs`. Bucket and object operations include range and conditional reads/writes, ListObjectsV2, permanent version history, delete markers, CopyObject, and multipart upload.

The canonical payload lives in `pgs3.blob`. Object versions, CopyObject, SQL Restore, and metadata-only Fork operations can share the same blob rather than duplicating bytes. One endpoint serves one configured database.

### Operations and Security

Credential access keys map to PostgreSQL tenant roles. Keep those roles `NOLOGIN`, `NOINHERIT`, and `NOBYPASSRLS`; do not use `pgs3.server_role` as an application identity. Row-level security is the tenant-isolation boundary, while credential-management and worker-control functions remain operator-only.

SigV4 requires reversibly stored secrets, so database backups and replicas contain credential material and must be encrypted and access-controlled. `pgs3` serves cleartext HTTP; production deployments need an external TLS proxy that preserves the signed path, host, and headers. Use physical backups: logical dump/restore is not supported for the extension-owned object state.

### Compatibility and Limitations

Upstream 0.1.2 supports PostgreSQL 17–19 with pgrx 0.20.1. It supplies the `0.1.0 -> 0.1.1 -> 0.1.2` upgrade chain and preserves existing SQL objects and data. Binaries built against PostgreSQL 17.12 or 18.7 headers require at least those minor releases.

`pgs3` is not a general-purpose production S3 replacement. Virtual-host addressing, built-in TLS, IAM or bucket-policy languages, ACLs, lifecycle rules, and cross-database routing are not implemented. Small-object GET/PUT targets and the 100,000-object Fork target are not met, and full-object GET currently materializes the response in memory. Set a deployment-specific object-size limit and review the upstream limitations before exposing an endpoint.

### Upgrade to 0.1.2

Install the matching library and generated installation/update SQL files, then restart PostgreSQL and update every database containing the extension:

```sql
ALTER EXTENSION pgs3 UPDATE;
SELECT pgs3.extension_version();
```
