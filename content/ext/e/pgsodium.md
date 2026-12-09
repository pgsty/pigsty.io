---
title: "pgsodium"
linkTitle: "pgsodium"
description: "Postgres extension for libsodium functions"
weight: 7020
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/michelp/pgsodium">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">michelp/pgsodium</div>
    <div class="ext-card__desc">https://github.com/michelp/pgsodium</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pgsodium-3.1.11.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pgsodium-3.1.11.tar.gz</div>
    <div class="ext-card__desc">pgsodium-3.1.11.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgsodium`**](/ext/e/pgsodium) | `3.1.11` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7020  | [**`pgsodium`**](/ext/e/pgsodium) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pgsodium` |
{.ext-table .wide .expand}

| **Related** | [`pgcrypto`](/ext/e/pgcrypto) [`shacrypt`](/ext/e/shacrypt) [`cryptint`](/ext/e/cryptint) [`pguecc`](/ext/e/pguecc) [`pgcryptokey`](/ext/e/pgcryptokey) [`pgsmcrypto`](/ext/e/pgsmcrypto) [`column_encrypt`](/ext/e/column_encrypt) [`supabase_vault`](/ext/e/supabase_vault) [`pg_tde`](/ext/e/pg_tde) [`pg_enigma`](/ext/e/pg_enigma) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.1.11` | {{< pgvers "19,18,17,16,15" >}} | `pgsodium` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `3.1.11` | {{< pgvers "19,18,17,16,15" >}} | `pgsodium_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `3.1.11` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgsodium` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 3.1.11 5 | AVAIL PGDG 3.1.11 5 | AVAIL PGDG 3.1.11 6 | AVAIL PGDG 3.1.11 15 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 3.1.11 5 | AVAIL PGDG 3.1.11 5 | AVAIL PGDG 3.1.11 6 | AVAIL PGDG 3.1.11 14 |
| el9.x86_64 | AVAIL PGDG 3.1.11 3 | AVAIL PGDG 3.1.11 10 | AVAIL PGDG 3.1.11 10 | AVAIL PGDG 3.1.11 11 | AVAIL PGDG 3.1.11 19 |
| el9.aarch64 | AVAIL PGDG 3.1.11 3 | AVAIL PGDG 3.1.11 10 | AVAIL PGDG 3.1.11 10 | AVAIL PGDG 3.1.11 11 | AVAIL PGDG 3.1.11 19 |
| el10.x86_64 | AVAIL PGDG 3.1.11 3 | AVAIL PGDG 3.1.11 13 | AVAIL PGDG 3.1.11 13 | AVAIL PGDG 3.1.11 13 | AVAIL PGDG 3.1.11 13 |
| el10.aarch64 | AVAIL PGDG 3.1.11 3 | AVAIL PGDG 3.1.11 12 | AVAIL PGDG 3.1.11 12 | AVAIL PGDG 3.1.11 12 | AVAIL PGDG 3.1.11 12 |
| d12.x86_64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| d12.aarch64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| d13.x86_64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| d13.aarch64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| u22.x86_64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| u22.aarch64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| u24.x86_64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| u24.aarch64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| u26.x86_64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
| u26.aarch64 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 | AVAIL PIGSTY 3.1.11 1 |
@ el9.x86_64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel9.9.x86_64.rpm pgdg 3.1.11 80.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgsodium_19-3.1.11-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 80.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgsodium_19-3.1.11-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 80.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgsodium_19-3.1.11-9PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel9.9.aarch64.rpm pgdg 3.1.11 77.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgsodium_19-3.1.11-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 77.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgsodium_19-3.1.11-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 77.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgsodium_19-3.1.11-9PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel10.3.x86_64.rpm pgdg 3.1.11 80.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgsodium_19-3.1.11-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 80.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgsodium_19-3.1.11-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 80.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgsodium_19-3.1.11-9PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel10.3.aarch64.rpm pgdg 3.1.11 77.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgsodium_19-3.1.11-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 77.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgsodium_19-3.1.11-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgsodium_19 pgsodium_19-3.1.11-9PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 77.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgsodium_19-3.1.11-9PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb pigsty 3.1.11 308.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb pigsty 3.1.11 267.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb pigsty 3.1.11 313.0KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb pigsty 3.1.11 273.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb pigsty 3.1.11 334.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb pigsty 3.1.11 300.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~noble_amd64.deb pigsty 3.1.11 326.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~noble_arm64.deb pigsty 3.1.11 290.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb pigsty 3.1.11 330.1KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgsodium postgresql-19-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb pigsty 3.1.11 290.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-19-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsodium_18-3.1.11-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsodium_18-3.1.11-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsodium_18-3.1.11-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-4PGDG.rhel8.x86_64.rpm pgdg 3.1.9 71.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgsodium_18-3.1.9-4PGDG.rhel8.x86_64.rpm
@ el8.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-1PIGSTY.el8.x86_64.rpm pigsty 3.1.9 60.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsodium_18-3.1.9-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 76.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsodium_18-3.1.11-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 76.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsodium_18-3.1.11-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsodium_18-3.1.11-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-4PGDG.rhel8.aarch64.rpm pgdg 3.1.9 67.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgsodium_18-3.1.9-4PGDG.rhel8.aarch64.rpm
@ el8.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-1PIGSTY.el8.aarch64.rpm pigsty 3.1.9 57.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsodium_18-3.1.9-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel9.9.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.11-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.11-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.11-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.11-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.11-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.11-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.11-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-6PGDG.rhel9.8.x86_64.rpm pgdg 3.1.9 70.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.9-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-4PGDG.rhel9.x86_64.rpm pgdg 3.1.9 70.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgsodium_18-3.1.9-4PGDG.rhel9.x86_64.rpm
@ el9.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-1PIGSTY.el9.x86_64.rpm pigsty 3.1.9 56.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsodium_18-3.1.9-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel9.9.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.11-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 75.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.11-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.11-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.11-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.11-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 75.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.11-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 75.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.11-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-6PGDG.rhel9.8.aarch64.rpm pgdg 3.1.9 67.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.9-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-4PGDG.rhel9.aarch64.rpm pgdg 3.1.9 67.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgsodium_18-3.1.9-4PGDG.rhel9.aarch64.rpm
@ el9.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-1PIGSTY.el9.aarch64.rpm pigsty 3.1.9 54.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsodium_18-3.1.9-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel10.3.x86_64.rpm pgdg 3.1.11 79.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 79.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 79.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 78.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-3PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-2PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-6PGDG.rhel10.2.x86_64.rpm pgdg 3.1.9 70.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.9-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-4PGDG.rhel10.x86_64.rpm pgdg 3.1.9 70.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgsodium_18-3.1.9-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 18 pgsodium_18 pgsodium_18-3.1.9-1PIGSTY.el10.x86_64.rpm pigsty 3.1.9 56.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsodium_18-3.1.9-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel10.3.aarch64.rpm pgdg 3.1.11 76.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 76.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-9PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 76.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-8PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 75.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-7PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 75.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 74.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 74.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-6PGDG.rhel10.2.aarch64.rpm pgdg 3.1.9 67.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.9-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-4PGDG.rhel10.aarch64.rpm pgdg 3.1.9 68.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgsodium_18-3.1.9-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 18 pgsodium_18 pgsodium_18-3.1.9-1PIGSTY.el10.aarch64.rpm pigsty 3.1.9 54.1KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsodium_18-3.1.9-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb pigsty 3.1.11 336.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb pigsty 3.1.11 297.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb pigsty 3.1.11 340.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb pigsty 3.1.11 301.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb pigsty 3.1.11 362.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb pigsty 3.1.11 330.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~noble_amd64.deb pigsty 3.1.11 357.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~noble_arm64.deb pigsty 3.1.11 320.9KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb pigsty 3.1.11 361.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgsodium postgresql-18-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb pigsty 3.1.11 321.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-18-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsodium_17-3.1.11-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsodium_17-3.1.11-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsodium_17-3.1.11-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-3PGDG.rhel8.x86_64.rpm pgdg 3.1.9 71.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgsodium_17-3.1.9-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-1PIGSTY.el8.x86_64.rpm pigsty 3.1.9 60.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsodium_17-3.1.9-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 76.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsodium_17-3.1.11-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 76.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsodium_17-3.1.11-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsodium_17-3.1.11-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-3PGDG.rhel8.aarch64.rpm pgdg 3.1.9 67.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgsodium_17-3.1.9-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-1PIGSTY.el8.aarch64.rpm pigsty 3.1.9 57.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsodium_17-3.1.9-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel9.9.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.11-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.11-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.11-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.11-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 79.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.11-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.11-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.11-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-6PGDG.rhel9.8.x86_64.rpm pgdg 3.1.9 70.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.9-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-3PGDG.rhel9.x86_64.rpm pgdg 3.1.9 71.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgsodium_17-3.1.9-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-1PIGSTY.el9.x86_64.rpm pigsty 3.1.9 56.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsodium_17-3.1.9-1PIGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel9.9.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.11-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.11-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.11-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.11-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.11-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 75.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.11-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 75.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.11-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-6PGDG.rhel9.8.aarch64.rpm pgdg 3.1.9 67.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.9-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-3PGDG.rhel9.aarch64.rpm pgdg 3.1.9 68.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgsodium_17-3.1.9-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-1PIGSTY.el9.aarch64.rpm pigsty 3.1.9 54.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsodium_17-3.1.9-1PIGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel10.3.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 79.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 78.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-3PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-2PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-6PGDG.rhel10.2.x86_64.rpm pgdg 3.1.9 70.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.9-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-4PGDG.rhel10.x86_64.rpm pgdg 3.1.9 70.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgsodium_17-3.1.9-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pgsodium_17 pgsodium_17-3.1.9-1PIGSTY.el10.x86_64.rpm pigsty 3.1.9 56.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsodium_17-3.1.9-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel10.3.aarch64.rpm pgdg 3.1.11 76.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 76.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-9PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 76.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-8PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 75.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-7PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 75.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 74.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 74.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-6PGDG.rhel10.2.aarch64.rpm pgdg 3.1.9 67.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.9-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-4PGDG.rhel10.aarch64.rpm pgdg 3.1.9 68.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgsodium_17-3.1.9-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pgsodium_17 pgsodium_17-3.1.9-1PIGSTY.el10.aarch64.rpm pigsty 3.1.9 54.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsodium_17-3.1.9-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb pigsty 3.1.11 334.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb pigsty 3.1.11 296.0KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb pigsty 3.1.11 340.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb pigsty 3.1.11 301.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb pigsty 3.1.11 373.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb pigsty 3.1.11 340.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~noble_amd64.deb pigsty 3.1.11 357.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~noble_arm64.deb pigsty 3.1.11 320.8KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb pigsty 3.1.11 360.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgsodium postgresql-17-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb pigsty 3.1.11 321.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-17-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsodium_16-3.1.11-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsodium_16-3.1.11-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 80.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsodium_16-3.1.11-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-1PIGSTY.el8.x86_64.rpm pigsty 3.1.9 60.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsodium_16-3.1.9-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-1PGDG.rhel8.x86_64.rpm pgdg 3.1.9 71.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsodium_16-3.1.9-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgsodium_16 pgsodium_16-3.1.8-1PGDG.rhel8.x86_64.rpm pgdg 3.1.8 69.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgsodium_16-3.1.8-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 76.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsodium_16-3.1.11-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 76.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsodium_16-3.1.11-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 75.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsodium_16-3.1.11-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-1PIGSTY.el8.aarch64.rpm pigsty 3.1.9 57.7KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsodium_16-3.1.9-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-1PGDG.rhel8.aarch64.rpm pgdg 3.1.9 67.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsodium_16-3.1.9-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgsodium_16 pgsodium_16-3.1.8-1PGDG.rhel8.aarch64.rpm pgdg 3.1.8 65.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgsodium_16-3.1.8-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel9.9.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.11-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.11-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 79.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.11-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.11-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.11-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.11-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.11-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-6PGDG.rhel9.8.x86_64.rpm pgdg 3.1.9 70.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.9-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-1PIGSTY.el9.x86_64.rpm pigsty 3.1.9 56.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsodium_16-3.1.9-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-1PGDG.rhel9.x86_64.rpm pgdg 3.1.9 71.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.9-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgsodium_16 pgsodium_16-3.1.8-1PGDG.rhel9.x86_64.rpm pgdg 3.1.8 69.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgsodium_16-3.1.8-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel9.9.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.11-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.11-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.11-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.11-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 75.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.11-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 75.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.11-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 75.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.11-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-6PGDG.rhel9.8.aarch64.rpm pgdg 3.1.9 67.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.9-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-1PIGSTY.el9.aarch64.rpm pigsty 3.1.9 54.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsodium_16-3.1.9-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-1PGDG.rhel9.aarch64.rpm pgdg 3.1.9 68.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.9-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgsodium_16 pgsodium_16-3.1.8-1PGDG.rhel9.aarch64.rpm pgdg 3.1.8 66.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgsodium_16-3.1.8-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel10.3.x86_64.rpm pgdg 3.1.11 79.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 79.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 79.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 79.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 78.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 78.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-3PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-2PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-6PGDG.rhel10.2.x86_64.rpm pgdg 3.1.9 70.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.9-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-4PGDG.rhel10.x86_64.rpm pgdg 3.1.9 70.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgsodium_16-3.1.9-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pgsodium_16 pgsodium_16-3.1.9-1PIGSTY.el10.x86_64.rpm pigsty 3.1.9 56.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsodium_16-3.1.9-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel10.3.aarch64.rpm pgdg 3.1.11 76.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 76.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-9PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 76.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-8PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 76.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 75.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-7PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 75.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 74.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 74.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-6PGDG.rhel10.2.aarch64.rpm pgdg 3.1.9 67.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.9-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-4PGDG.rhel10.aarch64.rpm pgdg 3.1.9 68.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgsodium_16-3.1.9-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pgsodium_16 pgsodium_16-3.1.9-1PIGSTY.el10.aarch64.rpm pigsty 3.1.9 54.6KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsodium_16-3.1.9-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb pigsty 3.1.11 331.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb pigsty 3.1.11 290.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb pigsty 3.1.11 336.4KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb pigsty 3.1.11 296.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb pigsty 3.1.11 368.9KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb pigsty 3.1.11 336.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~noble_amd64.deb pigsty 3.1.11 352.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~noble_arm64.deb pigsty 3.1.11 315.3KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb pigsty 3.1.11 356.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgsodium postgresql-16-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb pigsty 3.1.11 316.9KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-16-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 79.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.11-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 78.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.11-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel8.10.x86_64.rpm pgdg 3.1.11 78.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.11-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-1PIGSTY.el8.x86_64.rpm pigsty 3.1.9 58.9KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgsodium_15-3.1.9-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-1PGDG.rhel8.x86_64.rpm pgdg 3.1.9 69.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.9-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.8-1PGDG.rhel8.x86_64.rpm pgdg 3.1.8 67.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.7-1.rhel8.x86_64.rpm pgdg 3.1.7 67.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.7-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.6-1.rhel8.x86_64.rpm pgdg 3.1.6 66.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.6-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.5-1.rhel8.x86_64.rpm pgdg 3.1.5 66.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.5-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.4-1.rhel8.x86_64.rpm pgdg 3.1.4 66.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.4-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.1-1.rhel8.x86_64.rpm pgdg 3.1.1 65.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.1-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.1.0-1.rhel8.x86_64.rpm pgdg 3.1.0 64.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.1.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.0.6-1.rhel8.x86_64.rpm pgdg 3.0.6 57.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.0.6-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.0.5-1.rhel8.x86_64.rpm pgdg 3.0.5 56.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.0.5-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pgsodium_15 pgsodium_15-3.0.4-2.rhel8.x86_64.rpm pgdg 3.0.4 53.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgsodium_15-3.0.4-2.rhel8.x86_64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 74.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.11-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 74.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.11-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel8.10.aarch64.rpm pgdg 3.1.11 74.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.11-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-1PIGSTY.el8.aarch64.rpm pigsty 3.1.9 56.0KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgsodium_15-3.1.9-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-1PGDG.rhel8.aarch64.rpm pgdg 3.1.9 66.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.9-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.8-1PGDG.rhel8.aarch64.rpm pgdg 3.1.8 64.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.7-1.rhel8.aarch64.rpm pgdg 3.1.7 63.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.7-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.6-1.rhel8.aarch64.rpm pgdg 3.1.6 63.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.6-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.5-1.rhel8.aarch64.rpm pgdg 3.1.5 63.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.5-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.4-1.rhel8.aarch64.rpm pgdg 3.1.4 62.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.4-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.1-1.rhel8.aarch64.rpm pgdg 3.1.1 61.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.1-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.1.0-1.rhel8.aarch64.rpm pgdg 3.1.0 61.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.1.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.0.6-1.rhel8.aarch64.rpm pgdg 3.0.6 55.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.0.6-1.rhel8.aarch64.rpm
@ el8.aarch64 15 pgsodium_15 pgsodium_15-3.0.5-1.rhel8.aarch64.rpm pgdg 3.0.5 55.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgsodium_15-3.0.5-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel9.9.x86_64.rpm pgdg 3.1.11 77.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.11-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 77.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.11-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 77.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.11-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 77.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.11-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 77.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.11-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel9.8.x86_64.rpm pgdg 3.1.11 77.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.11-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel9.7.x86_64.rpm pgdg 3.1.11 76.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.11-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-6PGDG.rhel9.8.x86_64.rpm pgdg 3.1.9 68.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.9-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-1PIGSTY.el9.x86_64.rpm pigsty 3.1.9 55.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgsodium_15-3.1.9-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-1PGDG.rhel9.x86_64.rpm pgdg 3.1.9 69.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.9-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.8-1PGDG.rhel9.x86_64.rpm pgdg 3.1.8 67.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.7-1.rhel9.x86_64.rpm pgdg 3.1.7 67.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.7-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.6-1.rhel9.x86_64.rpm pgdg 3.1.6 66.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.6-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.5-1.rhel9.x86_64.rpm pgdg 3.1.5 66.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.5-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.4-1.rhel9.x86_64.rpm pgdg 3.1.4 66.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.4-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.1-1.rhel9.x86_64.rpm pgdg 3.1.1 65.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.1-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.1.0-1.rhel9.x86_64.rpm pgdg 3.1.0 64.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.1.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.0.6-1.rhel9.x86_64.rpm pgdg 3.0.6 57.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.0.6-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pgsodium_15 pgsodium_15-3.0.5-1.rhel9.x86_64.rpm pgdg 3.0.5 57.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgsodium_15-3.0.5-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel9.9.aarch64.rpm pgdg 3.1.11 74.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.11-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 74.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.11-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 74.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.11-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 73.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.11-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 73.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.11-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel9.8.aarch64.rpm pgdg 3.1.11 73.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.11-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel9.7.aarch64.rpm pgdg 3.1.11 73.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.11-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-6PGDG.rhel9.8.aarch64.rpm pgdg 3.1.9 66.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.9-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-1PIGSTY.el9.aarch64.rpm pigsty 3.1.9 52.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgsodium_15-3.1.9-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-1PGDG.rhel9.aarch64.rpm pgdg 3.1.9 66.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.9-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.8-1PGDG.rhel9.aarch64.rpm pgdg 3.1.8 64.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.7-1.rhel9.aarch64.rpm pgdg 3.1.7 64.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.7-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.6-1.rhel9.aarch64.rpm pgdg 3.1.6 63.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.6-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.5-1.rhel9.aarch64.rpm pgdg 3.1.5 63.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.5-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.4-1.rhel9.aarch64.rpm pgdg 3.1.4 63.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.4-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.1-1.rhel9.aarch64.rpm pgdg 3.1.1 62.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.1-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.1.0-1.rhel9.aarch64.rpm pgdg 3.1.0 61.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.1.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.0.6-1.rhel9.aarch64.rpm pgdg 3.0.6 56.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.0.6-1.rhel9.aarch64.rpm
@ el9.aarch64 15 pgsodium_15 pgsodium_15-3.0.5-1.rhel9.aarch64.rpm pgdg 3.0.5 56.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgsodium_15-3.0.5-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel10.3.x86_64.rpm pgdg 3.1.11 77.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 77.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 77.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 77.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel10.1.x86_64.rpm pgdg 3.1.11 77.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-3PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 75.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-2PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 75.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.11-1PGDG.rhel10.2.x86_64.rpm pgdg 3.1.11 75.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-6PGDG.rhel10.2.x86_64.rpm pgdg 3.1.9 68.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.9-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-4PGDG.rhel10.x86_64.rpm pgdg 3.1.9 69.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgsodium_15-3.1.9-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pgsodium_15 pgsodium_15-3.1.9-1PIGSTY.el10.x86_64.rpm pigsty 3.1.9 55.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgsodium_15-3.1.9-1PIGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel10.3.aarch64.rpm pgdg 3.1.11 74.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 74.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-9PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 74.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 74.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-8PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 74.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 73.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-7PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 73.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-1PGDG.rhel10.2.aarch64.rpm pgdg 3.1.11 72.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.11-1PGDG.rhel10.1.aarch64.rpm pgdg 3.1.11 72.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-6PGDG.rhel10.2.aarch64.rpm pgdg 3.1.9 66.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.9-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-4PGDG.rhel10.aarch64.rpm pgdg 3.1.9 66.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgsodium_15-3.1.9-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pgsodium_15 pgsodium_15-3.1.9-1PIGSTY.el10.aarch64.rpm pigsty 3.1.9 52.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgsodium_15-3.1.9-1PIGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb pigsty 3.1.11 325.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb pigsty 3.1.11 284.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb pigsty 3.1.11 329.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb pigsty 3.1.11 292.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb pigsty 3.1.11 362.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb pigsty 3.1.11 330.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~noble_amd64.deb pigsty 3.1.11 345.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~noble_arm64.deb pigsty 3.1.11 308.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb pigsty 3.1.11 349.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgsodium postgresql-15-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb pigsty 3.1.11 309.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgsodium/postgresql-15-pgsodium_3.1.11-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgsodium` using `pig build`:

```bash
pig build pkg pgsodium         # build RPM / DEB packages
```


## Install

You can install `pgsodium` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgsodium
```

```bash {tab="pig" value="pig"}
pig ext install -y pgsodium -v 19  # PG 19
pig ext install -y pgsodium -v 18  # PG 18
pig ext install -y pgsodium -v 17  # PG 17
pig ext install -y pgsodium -v 16  # PG 16
pig ext install -y pgsodium -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgsodium_19       # PG 19
dnf install -y pgsodium_18       # PG 18
dnf install -y pgsodium_17       # PG 17
dnf install -y pgsodium_16       # PG 16
dnf install -y pgsodium_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgsodium   # PG 19
apt install -y postgresql-18-pgsodium   # PG 18
apt install -y postgresql-17-pgsodium   # PG 17
apt install -y postgresql-16-pgsodium   # PG 16
apt install -y postgresql-15-pgsodium   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pgsodium'
```


**Create Extension**:

```sql
CREATE EXTENSION "pgsodium";
```




## Usage

> [pgsodium: libsodium-based cryptographic functions for PostgreSQL](https://github.com/michelp/pgsodium)

`pgsodium` is an encryption library extension for PostgreSQL using the [libsodium](https://download.libsodium.org/doc/) library. It provides a direct SQL interface to libsodium, server-managed key derivation, and Transparent Column Encryption (TCE).

```sql
CREATE EXTENSION pgsodium;
```

### Generating Random Data

```sql
SELECT pgsodium.randombytes_random();
SELECT pgsodium.randombytes_buf(16);         -- 16 random bytes
SELECT pgsodium.randombytes_uniform(100);    -- random int 0-99
```

### Secret Key Encryption (Authenticated)

```sql
SELECT * FROM pgsodium.crypto_secretbox_keygen();
SELECT pgsodium.crypto_secretbox('message', nonce, key);
SELECT pgsodium.crypto_secretbox_open(ciphertext, nonce, key);
```

### Public Key Encryption

```sql
SELECT * FROM pgsodium.crypto_box_new_keypair();
SELECT pgsodium.crypto_box('message', nonce, public_key, secret_key);
SELECT pgsodium.crypto_box_open(ciphertext, nonce, public_key, secret_key);
```

### Public Key Signatures

```sql
SELECT * FROM pgsodium.crypto_sign_new_keypair();
SELECT pgsodium.crypto_sign('message', secret_key);
SELECT pgsodium.crypto_sign_open(signed_message, public_key);
```

### Password Hashing

```sql
SELECT pgsodium.crypto_pwhash_str('my_password');
SELECT pgsodium.crypto_pwhash_str_verify(hash, 'my_password');
```

### Hashing

```sql
SELECT pgsodium.crypto_generichash('data');
SELECT pgsodium.crypto_shorthash('data', key);
```

### Server Key Management

pgsodium can load an external root key into memory that is never accessible to SQL. Sub-keys are derived by key id:

```sql
SELECT * FROM pgsodium.create_key();
-- Returns a UUID key id for use with TCE or encryption functions
```

### Transparent Column Encryption (TCE)

```sql
CREATE TABLE private.users (
    id bigserial PRIMARY KEY,
    secret text
);

SECURITY LABEL FOR pgsodium ON COLUMN private.users.secret
  IS 'ENCRYPT WITH KEY ID dfc44293-fa78-4a1a-9ef9-7e600e63e101';
```

Encrypted data is stored on disk and automatically decrypted via a generated view.

### Security Roles

- `pgsodium_keyiduser` -- less privileged, can only access keys by UUID
- `pgsodium_keymaker` -- more privileged, can work with raw keys
