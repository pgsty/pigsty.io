---
title: "pg_smtp_client"
linkTitle: "pg_smtp_client"
description: "PostgreSQL extension to send email using SMTP"
weight: 4180
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/brianpursley/pg_smtp_client">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">brianpursley/pg_smtp_client</div>
    <div class="ext-card__desc">https://github.com/brianpursley/pg_smtp_client</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_smtp_client-0.2.1.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_smtp_client-0.2.1.tar.gz</div>
    <div class="ext-card__desc">pg_smtp_client-0.2.1.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_smtp_client`**](/ext/e/pg_smtp_client) | `0.2.1` | <a class="ext-badge ext-badge--cate util" href="/ext/cate/util">UTIL</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4180  | [**`pg_smtp_client`**](/ext/e/pg_smtp_client) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `smtp_client` |
{.ext-table .wide .expand}

| **Related** | [`pg_html5_email_address`](/ext/e/pg_html5_email_address) [`emailaddr`](/ext/e/emailaddr) [`pg_utl_smtp`](/ext/e/pg_utl_smtp) [`omni_email`](/ext/e/omni_email) [`uri`](/ext/e/uri) [`ip4r`](/ext/e/ip4r) [`url_encode`](/ext/e/url_encode) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Upstream GitHub repository is archived.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_smtp_client` | - |
| [**RPM**](/ext/rpm#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.1` | {{< pgvers "19,18,17,16,15" >}} | `pg_smtp_client_$v` | - |
| [**DEB**](/ext/deb#util) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-smtp-client` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| el9.aarch64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| el10.x86_64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| el10.aarch64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| d12.x86_64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 | AVAIL PIGSTY 0.2.1 1 |
@ el9.x86_64 19 pg_smtp_client_19 pg_smtp_client_19-0.2.1-4PGSTY.el9.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_smtp_client_19-0.2.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_smtp_client_19 pg_smtp_client_19-0.2.1-4PGSTY.el9.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_smtp_client_19-0.2.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_smtp_client_19 pg_smtp_client_19-0.2.1-4PGSTY.el10.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_smtp_client_19-0.2.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_smtp_client_19 pg_smtp_client_19-0.2.1-4PGSTY.el10.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_smtp_client_19-0.2.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb pigsty 0.2.1 931.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb pigsty 0.2.1 817.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb pigsty 0.2.1 931.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb pigsty 0.2.1 818.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb pigsty 0.2.1 1.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb pigsty 0.2.1 968.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb pigsty 0.2.1 1.0MiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb pigsty 0.2.1 957.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb pigsty 0.2.1 1019.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-smtp-client postgresql-19-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb pigsty 0.2.1 954.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-19-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_smtp_client_18 pg_smtp_client_18-0.2.1-3PIGSTY.el8.x86_64.rpm pigsty 0.2.1 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_smtp_client_18-0.2.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_smtp_client_18 pg_smtp_client_18-0.2.1-3PIGSTY.el8.aarch64.rpm pigsty 0.2.1 1.1MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_smtp_client_18-0.2.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_smtp_client_18 pg_smtp_client_18-0.2.1-4PGSTY.el9.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_smtp_client_18-0.2.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_smtp_client_18 pg_smtp_client_18-0.2.1-4PGSTY.el9.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_smtp_client_18-0.2.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_smtp_client_18 pg_smtp_client_18-0.2.1-4PGSTY.el10.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_smtp_client_18-0.2.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_smtp_client_18 pg_smtp_client_18-0.2.1-4PGSTY.el10.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_smtp_client_18-0.2.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb pigsty 0.2.1 928.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb pigsty 0.2.1 816.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb pigsty 0.2.1 929.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb pigsty 0.2.1 816.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb pigsty 0.2.1 1.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb pigsty 0.2.1 966.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb pigsty 0.2.1 1023.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb pigsty 0.2.1 954.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb pigsty 0.2.1 1015.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-smtp-client postgresql-18-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb pigsty 0.2.1 951.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-18-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_smtp_client_17 pg_smtp_client_17-0.2.1-3PIGSTY.el8.x86_64.rpm pigsty 0.2.1 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_smtp_client_17-0.2.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_smtp_client_17 pg_smtp_client_17-0.2.1-3PIGSTY.el8.aarch64.rpm pigsty 0.2.1 1.1MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_smtp_client_17-0.2.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_smtp_client_17 pg_smtp_client_17-0.2.1-4PGSTY.el9.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_smtp_client_17-0.2.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_smtp_client_17 pg_smtp_client_17-0.2.1-4PGSTY.el9.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_smtp_client_17-0.2.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_smtp_client_17 pg_smtp_client_17-0.2.1-4PGSTY.el10.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_smtp_client_17-0.2.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_smtp_client_17 pg_smtp_client_17-0.2.1-4PGSTY.el10.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_smtp_client_17-0.2.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb pigsty 0.2.1 926.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb pigsty 0.2.1 813.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb pigsty 0.2.1 926.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb pigsty 0.2.1 814.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb pigsty 0.2.1 1.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb pigsty 0.2.1 962.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb pigsty 0.2.1 1021.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb pigsty 0.2.1 951.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb pigsty 0.2.1 1013.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-smtp-client postgresql-17-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb pigsty 0.2.1 949.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-17-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_smtp_client_16 pg_smtp_client_16-0.2.1-3PIGSTY.el8.x86_64.rpm pigsty 0.2.1 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_smtp_client_16-0.2.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_smtp_client_16 pg_smtp_client_16-0.2.1-3PIGSTY.el8.aarch64.rpm pigsty 0.2.1 1.1MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_smtp_client_16-0.2.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_smtp_client_16 pg_smtp_client_16-0.2.1-4PGSTY.el9.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_smtp_client_16-0.2.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_smtp_client_16 pg_smtp_client_16-0.2.1-4PGSTY.el9.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_smtp_client_16-0.2.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_smtp_client_16 pg_smtp_client_16-0.2.1-4PGSTY.el10.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_smtp_client_16-0.2.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_smtp_client_16 pg_smtp_client_16-0.2.1-4PGSTY.el10.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_smtp_client_16-0.2.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb pigsty 0.2.1 925.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb pigsty 0.2.1 812.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb pigsty 0.2.1 925.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb pigsty 0.2.1 813.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb pigsty 0.2.1 1.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb pigsty 0.2.1 961.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb pigsty 0.2.1 1019.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb pigsty 0.2.1 950.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb pigsty 0.2.1 1012.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-smtp-client postgresql-16-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb pigsty 0.2.1 948.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-16-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_smtp_client_15 pg_smtp_client_15-0.2.1-3PIGSTY.el8.x86_64.rpm pigsty 0.2.1 1.2MiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_smtp_client_15-0.2.1-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_smtp_client_15 pg_smtp_client_15-0.2.1-3PIGSTY.el8.aarch64.rpm pigsty 0.2.1 1.1MiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_smtp_client_15-0.2.1-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_smtp_client_15 pg_smtp_client_15-0.2.1-4PGSTY.el9.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_smtp_client_15-0.2.1-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_smtp_client_15 pg_smtp_client_15-0.2.1-4PGSTY.el9.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_smtp_client_15-0.2.1-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_smtp_client_15 pg_smtp_client_15-0.2.1-4PGSTY.el10.x86_64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_smtp_client_15-0.2.1-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_smtp_client_15 pg_smtp_client_15-0.2.1-4PGSTY.el10.aarch64.rpm pigsty 0.2.1 1.3MiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_smtp_client_15-0.2.1-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb pigsty 0.2.1 922.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb pigsty 0.2.1 810.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb pigsty 0.2.1 922.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb pigsty 0.2.1 811.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb pigsty 0.2.1 1.0MiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb pigsty 0.2.1 960.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb pigsty 0.2.1 1016.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb pigsty 0.2.1 946.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb pigsty 0.2.1 1008.7KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-smtp-client postgresql-15-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb pigsty 0.2.1 945.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-smtp-client/postgresql-15-pg-smtp-client_0.2.1-4PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_smtp_client` using `pig build`:

```bash
pig build pkg pg_smtp_client         # build RPM / DEB packages
```


## Install

You can install `pg_smtp_client` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_smtp_client
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_smtp_client -v 19  # PG 19
pig ext install -y pg_smtp_client -v 18  # PG 18
pig ext install -y pg_smtp_client -v 17  # PG 17
pig ext install -y pg_smtp_client -v 16  # PG 16
pig ext install -y pg_smtp_client -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_smtp_client_19       # PG 19
dnf install -y pg_smtp_client_18       # PG 18
dnf install -y pg_smtp_client_17       # PG 17
dnf install -y pg_smtp_client_16       # PG 16
dnf install -y pg_smtp_client_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-smtp-client   # PG 19
apt install -y postgresql-18-pg-smtp-client   # PG 18
apt install -y postgresql-17-pg-smtp-client   # PG 17
apt install -y postgresql-16-pg-smtp-client   # PG 16
apt install -y postgresql-15-pg-smtp-client   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_smtp_client";
```




## Usage

### Enabling the extension

Connect to postgres and run the following command.

```sql
CREATE EXTENSION IF NOT EXISTS pg_smtp_client CASCADE;
```

Use the `smtp_client.send_email()` function to send an email.

### Function Parameters

| Parameter     | Type    | Description                                           | System Configuration (Optional) |
|---------------|---------|-------------------------------------------------------|---------------------------------|
| subject       | text    | The subject of the email                              |                                 |
| body          | text    | The body of the email                                 |                                 |
| html          | boolean | Whether the body is HTML (true) or plain text (false) |                                 |
| from_address  | text    | The from email address                                | `smtp_client.from_address`      |
| recipients    | text[]  | The email addresses of the recipients                 |                                 |
| ccs           | text[]  | The email addresses to CCs                            |                                 |
| bccs          | text[]  | The email addresses to BCCs                           |                                 |
| smtp_server   | text    | The SMTP server to use                                | `smtp_client.server`            |
| smtp_port     | integer | The port of the SMTP server                           | `smtp_client.port`              |
| smtp_tls      | boolean | Whether to use TLS                                    | `smtp_client.tls`               |
| smtp_username | text    | The username for the SMTP server                      | `smtp_client.username`          |
| smtp_password | text    | The password for the SMTP server                      | `smtp_client.password`          |
{.wide .expand}

### Default Configuration

You can configure the following system-wide default values for some of the parameters (as indiciated in the table above) like this:

```sql
ALTER SYSTEM SET smtp_client.server TO 'smtp.example.com';
ALTER SYSTEM SET smtp_client.port TO 587;
ALTER SYSTEM SET smtp_client.tls TO true;
ALTER SYSTEM SET smtp_client.username TO 'MySmtpUsername';
ALTER SYSTEM SET smtp_client.password TO 'MySmtpPassword';
ALTER SYSTEM SET smtp_client.from_address TO 'from@example.com';
SELECT pg_reload_conf();
```

### Usage Examples

Send an email:
```sql
SELECT smtp_client.send_email('test subject', 'test body', false, 'from@example.com', array['to@example.com'], null, null, 'smtp.example.com', 587, true, 'username', 'password');
```

Send an email using configured default values:
```sql
SELECT smtp_client.send_email('test subject', 'test body', false, null, array['to@example.com']);
```

Or, using named arguments:
```sql
SELECT smtp_client.send_email('test subject', 'test body', recipients => array['to@example.com']);
```
