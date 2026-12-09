---
title: "timestamp9"
linkTitle: "timestamp9"
description: "timestamp nanosecond resolution"
weight: 3900
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/optiver/timestamp9">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">optiver/timestamp9</div>
    <div class="ext-card__desc">https://github.com/optiver/timestamp9</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/timestamp9-timestamp9-1.4.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">timestamp9-timestamp9-1.4.0.tar.gz</div>
    <div class="ext-card__desc">timestamp9-timestamp9-1.4.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`timestamp9`**](/ext/e/timestamp9) | `1.4.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3900  | [**`timestamp9`**](/ext/e/timestamp9) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pgcalendar`](/ext/e/pgcalendar) [`pg_rrule`](/ext/e/pg_rrule) [`pg_duration`](/ext/e/pg_duration) [`pg_bikram_sambat`](/ext/e/pg_bikram_sambat) [`pg_when`](/ext/e/pg_when) [`cron_utils`](/ext/e/cron_utils) [`pg_cron`](/ext/e/pg_cron) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.0` | {{< pgvers "19,18,17,16,15" >}} | `timestamp9` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.0` | {{< pgvers "19,18,17,16,15" >}} | `timestamp9_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.4.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-timestamp9` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 2 | AVAIL PGDG 1.4.0 3 |
| el9.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 6 |
| el9.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 6 |
| el10.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 | AVAIL PGDG 1.4.0 5 |
| el10.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 4 | AVAIL PGDG 1.4.0 4 | AVAIL PGDG 1.4.0 4 | AVAIL PGDG 1.4.0 4 |
| d12.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| d12.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| d13.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| d13.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u22.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u22.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u24.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u24.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u26.x86_64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
| u26.aarch64 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 | AVAIL PGDG 1.4.0 3 |
@ el9.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/timestamp9_19-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/timestamp9_19-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/timestamp9_19-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/timestamp9_19-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/timestamp9_19-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/timestamp9_19-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/timestamp9_19-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/timestamp9_19-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/timestamp9_19-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.3.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/timestamp9_19-1.4.0-7PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/timestamp9_19-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 timestamp9_19 timestamp9_19-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/timestamp9_19-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-timestamp9 postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-19-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/timestamp9_18-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel8.x86_64.rpm pgdg 1.4.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/timestamp9_18-1.4.0-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/timestamp9_18-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel8.aarch64.rpm pgdg 1.4.0 17.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/timestamp9_18-1.4.0-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel9.x86_64.rpm pgdg 1.4.0 17.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/timestamp9_18-1.4.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel9.aarch64.rpm pgdg 1.4.0 17.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/timestamp9_18-1.4.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/timestamp9_18-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 timestamp9_18 timestamp9_18-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/timestamp9_18-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-timestamp9 postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-18-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/timestamp9_17-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel8.x86_64.rpm pgdg 1.4.0 17.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/timestamp9_17-1.4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/timestamp9_17-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel8.aarch64.rpm pgdg 1.4.0 17.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/timestamp9_17-1.4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel9.x86_64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/timestamp9_17-1.4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-2PGDG.rhel9.aarch64.rpm pgdg 1.4.0 17.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/timestamp9_17-1.4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 timestamp9_17 timestamp9_17-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/timestamp9_17-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 timestamp9_17 timestamp9_17-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/timestamp9_17-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-timestamp9 postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-17-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/timestamp9_16-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel8.x86_64.rpm pgdg 1.4.0 17.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/timestamp9_16-1.4.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/timestamp9_16-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel8.aarch64.rpm pgdg 1.4.0 17.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/timestamp9_16-1.4.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel9.x86_64.rpm pgdg 1.4.0 17.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/timestamp9_16-1.4.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-2PGDG.rhel9.aarch64.rpm pgdg 1.4.0 17.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/timestamp9_16-1.4.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 timestamp9_16 timestamp9_16-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/timestamp9_16-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 timestamp9_16 timestamp9_16-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/timestamp9_16-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-timestamp9 postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-16-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 18.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/timestamp9_15-1.4.0-7PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel8.x86_64.rpm pgdg 1.3.0 17.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/timestamp9_15-1.3.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel8.x86_64.rpm pgdg 1.1.0 16.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/timestamp9_15-1.1.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/timestamp9_15-1.4.0-7PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel8.aarch64.rpm pgdg 1.3.0 17.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/timestamp9_15-1.3.0-1.rhel8.aarch64.rpm
@ el8.aarch64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel8.aarch64.rpm pgdg 1.1.0 16.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/timestamp9_15-1.1.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.9.x86_64.rpm pgdg 1.4.0 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-7PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-7PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 18.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-7PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 17.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.4.0-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel9.x86_64.rpm pgdg 1.3.0 17.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.3.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel9.x86_64.rpm pgdg 1.1.0 16.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/timestamp9_15-1.1.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.9.aarch64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-7PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-7PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 17.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-7PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 17.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.4.0-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.3.0-1.rhel9.aarch64.rpm pgdg 1.3.0 17.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.3.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 timestamp9_15 timestamp9_15-1.1.0-1.rhel9.aarch64.rpm pgdg 1.1.0 16.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/timestamp9_15-1.1.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.3.x86_64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-7PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-7PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-7PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 timestamp9_15 timestamp9_15-1.4.0-3PGDG.rhel10.x86_64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/timestamp9_15-1.4.0-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 18.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-7PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-7PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 18.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-7PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-4PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 17.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 timestamp9_15 timestamp9_15-1.4.0-3PGDG.rhel10.aarch64.rpm pgdg 1.4.0 18.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/timestamp9_15-1.4.0-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg12+1_amd64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg12+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg13+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg13+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg13+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb pgdg 1.4.0 9.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb pgdg 1.4.0 10.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb pgdg 1.4.0 10.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-timestamp9 postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb pgdg 1.4.0 10.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/t/timestamp9/postgresql-15-timestamp9_1.4.0-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `timestamp9` using `pig build`:

```bash
pig build pkg timestamp9         # build RPM / DEB packages
```


## Install

You can install `timestamp9` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install timestamp9
```

```bash {tab="pig" value="pig"}
pig ext install -y timestamp9 -v 19  # PG 19
pig ext install -y timestamp9 -v 18  # PG 18
pig ext install -y timestamp9 -v 17  # PG 17
pig ext install -y timestamp9 -v 16  # PG 16
pig ext install -y timestamp9 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y timestamp9_19       # PG 19
dnf install -y timestamp9_18       # PG 18
dnf install -y timestamp9_17       # PG 17
dnf install -y timestamp9_16       # PG 16
dnf install -y timestamp9_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-timestamp9   # PG 19
apt install -y postgresql-18-timestamp9   # PG 18
apt install -y postgresql-17-timestamp9   # PG 17
apt install -y postgresql-16-timestamp9   # PG 16
apt install -y postgresql-15-timestamp9   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "timestamp9";
```




## Usage

> [timestamp9: nanosecond precision timestamp type for PostgreSQL](https://github.com/optiver/timestamp9)

The `timestamp9` extension provides a nanosecond-precision timestamp type stored as a 64-bit integer (nanoseconds since UNIX epoch).

```sql
CREATE EXTENSION timestamp9;
```

### Data Type

The `timestamp9` type supports timestamps from 1970-01-01 to 2262-04-12 with nanosecond precision.

### Input Formats

```sql
-- Standard PostgreSQL format
SELECT '2019-09-19 08:30:05'::timestamp9;

-- Full nanosecond precision with timezone
SELECT '2019-09-19 08:30:05.123456789 +0200'::timestamp9;

-- Cast from bigint (nanoseconds since epoch)
SELECT 1568878205123456789::bigint::timestamp9;
```

### Type Conversions

- Cast to/from `timestamp` and `timestamptz`
- Cast to/from `date`

Nanosecond precision is preserved throughout conversions.

### Operators

```sql
-- Comparison
SELECT '2019-09-19'::timestamp9 > '2019-09-18'::timestamp9;  -- true

-- Arithmetic with intervals
SELECT '2019-09-19 23:00:00.123456789'::timestamp9 + interval '1 day';

-- Subtraction
SELECT '2019-09-20'::timestamp9 - '2019-09-19'::timestamp9;
```

### Functions

```sql
SELECT greatest('2019-09-19'::timestamp9, '2019-09-20'::timestamp9);
```

### Index Support

Btree and hash indexes are supported.
