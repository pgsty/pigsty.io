---
title: "pljs"
linkTitle: "pljs"
description: "PL/JS trusted procedural language"
weight: 3011
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/plv8/pljs">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">plv8/pljs</div>
    <div class="ext-card__desc">https://github.com/plv8/pljs</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pljs-1.0.7.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pljs-1.0.7.tar.gz</div>
    <div class="ext-card__desc">pljs-1.0.7.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pljs`**](/ext/e/pljs) | `1.0.7` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3011  | [**`pljs`**](/ext/e/pljs) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **Related** | [`plv8`](/ext/e/plv8) [`pllua`](/ext/e/pllua) [`pgwasm`](/ext/e/pgwasm) [`pg_tle`](/ext/e/pg_tle) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.7` | {{< pgvers "19,18,17,16,15" >}} | `pljs` | - |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.7` | {{< pgvers "19,18,17,16,15" >}} | `pljs_$v` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.7` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pljs` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 |
| el9.x86_64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| el9.aarch64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| el10.x86_64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| el10.aarch64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| d12.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| d12.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| d13.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| d13.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u22.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u22.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u24.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u24.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u26.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u26.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
@ el9.x86_64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.5KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pljs_19-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 408.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pljs_19-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pljs_19-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pljs_19-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pljs_19-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pljs_19-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 550.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pljs_19-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 439.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pljs_19-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pljs_19-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 518.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pljs_19-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pljs_19-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 408.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pljs_19-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 495.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~bookworm_amd64.deb pigsty 1.0.6 494.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 457.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 457.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~bookworm_arm64.deb pigsty 1.0.6 456.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~trixie_amd64.deb pigsty 1.0.6 514.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 463.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~trixie_arm64.deb pigsty 1.0.6 461.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 477.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 476.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~jammy_amd64.deb pigsty 1.0.6 509.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 440.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 440.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~jammy_arm64.deb pigsty 1.0.6 496.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 478.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 478.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~noble_amd64.deb pigsty 1.0.6 506.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 443.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~noble_arm64.deb pigsty 1.0.6 495.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 500.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~resolute_amd64.deb pigsty 1.0.6 527.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 446.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 446.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~resolute_arm64.deb pigsty 1.0.6 499.6KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 413.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pljs_18-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pljs_18 pljs_18-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 525.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pljs_18-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 413.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pljs_18-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 379.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pljs_18-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pljs_18 pljs_18-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.6KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pljs_18-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 379.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pljs_18-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pljs_18-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 408.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pljs_18-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pljs_18-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.7KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pljs_18-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pljs_18-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pljs_18-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 550.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pljs_18-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 439.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pljs_18-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pljs_18-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 518.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pljs_18-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pljs_18-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 408.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pljs_18-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 496.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 409.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 456.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 456.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 374.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 428.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 463.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 381.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.5KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 476.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 476.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 407.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 434.7KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 440.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 439.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 373.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 424.5KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 478.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 478.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 432.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 442.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 375.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 422.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 499.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 445.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 445.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 381.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 429.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 413.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pljs_17-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pljs_17 pljs_17-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 524.6KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pljs_17-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 413.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pljs_17-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 379.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pljs_17-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pljs_17 pljs_17-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pljs_17-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 379.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pljs_17-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pljs_17-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 408.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pljs_17-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pljs_17-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pljs_17-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pljs_17-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pljs_17-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 549.8KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pljs_17-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 438.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pljs_17-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pljs_17-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 518.0KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pljs_17-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pljs_17-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 408.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pljs_17-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 495.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 408.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 457.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 456.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 373.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 427.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 382.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.7KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 500.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 500.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 423.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 450.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 463.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 463.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 389.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 440.0KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 478.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 478.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 431.6KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 442.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 375.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 422.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 499.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 445.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 445.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 381.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 429.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 413.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pljs_16-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pljs_16 pljs_16-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 524.7KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pljs_16-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 413.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pljs_16-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 379.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pljs_16-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pljs_16 pljs_16-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pljs_16-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 379.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pljs_16-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pljs_16-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 407.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pljs_16-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pljs_16-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.3KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pljs_16-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pljs_16-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pljs_16-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 549.5KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pljs_16-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 438.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pljs_16-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pljs_16-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 517.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pljs_16-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pljs_16-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 407.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pljs_16-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 495.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 408.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 456.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 456.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 374.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 514.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 514.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 427.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 382.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 498.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 498.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 421.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 449.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 461.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 461.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 388.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 439.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 477.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 477.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 431.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 442.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 375.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 422.5KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 499.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 445.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 445.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 381.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 429.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 414.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pljs_15-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pljs_15 pljs_15-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 525.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pljs_15-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 414.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pljs_15-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 380.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pljs_15-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pljs_15 pljs_15-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.9KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pljs_15-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 380.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pljs_15-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 520.6KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pljs_15-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 410.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pljs_15-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 409.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pljs_15-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 505.6KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pljs_15-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 396.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pljs_15-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 396.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pljs_15-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 551.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pljs_15-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 441.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pljs_15-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 440.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pljs_15-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 519.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pljs_15-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 410.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pljs_15-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 409.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pljs_15-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 496.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 496.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 408.6KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 457.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 457.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 374.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 428.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 382.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 499.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 499.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 421.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 449.6KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 462.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 463.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 388.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 439.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 479.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 479.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 432.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 444.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 444.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 377.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 423.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 500.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 500.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 446.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 446.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 382.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 430.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pljs` using `pig build`:

```bash
pig build pkg pljs         # build RPM / DEB packages
```


## Install

You can install `pljs` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pljs
```

```bash {tab="pig" value="pig"}
pig ext install -y pljs -v 19  # PG 19
pig ext install -y pljs -v 18  # PG 18
pig ext install -y pljs -v 17  # PG 17
pig ext install -y pljs -v 16  # PG 16
pig ext install -y pljs -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pljs_19       # PG 19
dnf install -y pljs_18       # PG 18
dnf install -y pljs_17       # PG 17
dnf install -y pljs_16       # PG 16
dnf install -y pljs_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pljs   # PG 19
apt install -y postgresql-18-pljs   # PG 18
apt install -y postgresql-17-pljs   # PG 17
apt install -y postgresql-16-pljs   # PG 16
apt install -y postgresql-15-pljs   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pljs";
```

## Usage

Sources:

- [README.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/README.md)
- [pljs.control](https://api.pgxn.org/src/pljs/pljs-1.0.7/pljs.control)
- [pljs.sql](https://api.pgxn.org/src/pljs/pljs-1.0.7/pljs.sql)
- [Makefile](https://api.pgxn.org/src/pljs/pljs-1.0.7/Makefile)
- [FUNCTIONS.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/docs/FUNCTIONS.md)
- [TYPES.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/docs/TYPES.md)
- [CHANGELOG.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/docs/CHANGELOG.md)
- [pljs.c](https://api.pgxn.org/src/pljs/pljs-1.0.7/src/pljs.c)

`pljs` 1.0.7 runs PostgreSQL functions in the QuickJS JavaScript engine. The upstream README describes PostgreSQL 14 and later; PostgreSQL 19 support was added in 1.0.6, and 1.0.7 extends the test matrix to 14 and 15. Review the conversion changes below before upgrading existing functions.

### Create Functions

A superuser installs the extension into `pg_catalog`. It creates a trusted procedural language; the extension itself still requires superuser installation and is not relocatable. No shared preload is required.

```sql
CREATE EXTENSION pljs;
CREATE FUNCTION js_add(a integer, b integer) RETURNS integer
LANGUAGE pljs AS $$ return a + b; $$;
SELECT js_add(1, 2);
DO $$ pljs.elog(NOTICE, "Hello, World!"); $$ LANGUAGE pljs;
SELECT pljs_version();
```

Functions use ordinary PostgreSQL privileges. `pljs_info()` returns runtime memory information, but the installation SQL revokes its PUBLIC permission; grant it only where appropriate.

### SQL Access and Resources

`pljs.execute(sql, args)` executes SQL with positional parameters and returns result rows or the affected-row count. `pljs.prepare(sql, types)` creates a reusable plan; call `plan.free()` when finished. A plan also supports `plan.cursor(args)`, with `fetch()`, `move()` and `close()` on the cursor.

```sql
CREATE FUNCTION js_lookup(value integer) RETURNS integer
LANGUAGE pljs AS $$
    var plan = pljs.prepare('SELECT $1::integer + 1 AS result', ['integer']);
    try {
        return plan.execute([value])[0].result;
    } finally {
        plan.free();
    }
$$;
SELECT js_lookup(41);
```

`pljs.subtransaction(callback)` runs a callback in a subtransaction, allowing JavaScript to catch its PostgreSQL errors. In 1.0.6 caught PostgreSQL errors expose `e.sqlstate`; rethrowing the caught object preserves that SQLSTATE. Cursor errors and errors from `pljs.return_next()` can be caught without silently tearing down the outer SPI connection.

### Additional Interfaces

`pljs.return_next(row)` emits rows from a set-returning function. Return objects must match the declared result columns. `pljs.find_function(name)` resolves another PLJS function subject to execution permission. `pljs.elog(level, message)` emits PostgreSQL messages. Trigger functions receive the trigger context and can execute SQL in 1.0.6. Window functions use `pljs.get_window_object()` for partition positions, row counts, peer comparisons, argument access and partition-local state.

### Configuration

The versioned implementation defines `pljs.execution_timeout` in seconds: default 300, range 1–65536, user-settable. `pljs.memory_limit` is a superuser setting in MB: default 512, range 64–3096; changing it updates an initialized runtime. `pljs.start_proc` names a function invoked when the user's JavaScript context is initialized, subject to execution permission. These are session/server settings; memory limits should be considered per backend, not as a cluster-wide budget.

### 1.0.6 Upgrade Boundaries

The release fixes cursor and memory safety failures, Linux crashes in `localeCompare()` and `normalize()`, composite set-returning results, trigger SQL access and variadic argument forwarding. Replace sessions still using the old library after installing the release. Verify the loaded version with `pljs_version()`; the source Makefile generates a fresh installation SQL script, so do not assume it provides an arbitrary SQL upgrade path.

Review existing JavaScript for these behavior changes:

- `bytea` arrives as `Uint8Array`, preserving arbitrary bytes. Code that treated it as UTF-8 text must convert deliberately.
- `int8` arrives as `BigInt`. Convert it explicitly before returning JSON, since ordinary JSON serialization rejects `BigInt`.
- Types without dedicated converters use their own text I/O. Enums, `money` and OID aliases can now arrive as strings; cast an OID alias to `oid` in SQL when a numeric OID is required.
- Domains follow their base conversions and enforce constraints. A domain over JSON now supplies a parsed value, and a domain over boolean supplies a boolean. Type modifiers are checked on returned composite/trigger columns.

Test affected functions and stored data conversions before replacing an older installation; fixing a converter does not repair data previously altered by it.


### Version 1.0.7

Version 1.0.7 repairs issues in the 1.0.6 release, improves big-endian handling and adds PostgreSQL 14/15 to the test matrix. Retest affected conversions, deploy matching library/SQL files and replace sessions still using the old library. The distribution generates fresh installation SQL; inspect the installed update paths rather than assuming an arbitrary ALTER EXTENSION chain exists.
