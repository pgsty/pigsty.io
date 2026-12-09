---
title: "pg_wait_sampling"
linkTitle: "pg_wait_sampling"
description: "sampling based statistics of wait events"
weight: 6290
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/postgrespro/pg_wait_sampling">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">postgrespro/pg_wait_sampling</div>
    <div class="ext-card__desc">https://github.com/postgrespro/pg_wait_sampling</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_wait_sampling-1.1.11.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_wait_sampling-1.1.11.tar.gz</div>
    <div class="ext-card__desc">pg_wait_sampling-1.1.11.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_wait_sampling`**](/ext/e/pg_wait_sampling) | `1.1.11` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6290  | [**`pg_wait_sampling`**](/ext/e/pg_wait_sampling) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | - |
{.ext-table .wide .expand}

| **Related** | [`pg_profile`](/ext/e/pg_profile) [`pgsentinel`](/ext/e/pgsentinel) [`pg_stat_monitor`](/ext/e/pg_stat_monitor) [`pg_datasentinel`](/ext/e/pg_datasentinel) [`powa`](/ext/e/powa) [`pgrowlocks`](/ext/e/pgrowlocks) [`pg_visibility`](/ext/e/pg_visibility) [`pg_show_plans`](/ext/e/pg_show_plans) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pg_stat_plans`](/ext/e/pg_stat_plans) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG 1.1.11 covers EL8-10 and current D/U; local build capability retained; preload required.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.1.11` | {{< pgvers "19,18,17,16,15" >}} | `pg_wait_sampling` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.1.11` | {{< pgvers "19,18,17,16,15" >}} | `pg_wait_sampling_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.1.11` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-wait-sampling` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.1.11 5 | AVAIL PGDG 1.1.11 8 | AVAIL PGDG 1.1.11 9 | AVAIL PGDG 1.1.11 9 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.1.11 5 | AVAIL PGDG 1.1.11 8 | AVAIL PGDG 1.1.11 9 | AVAIL PGDG 1.1.11 9 |
| el9.x86_64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 8 | AVAIL PGDG 1.1.11 11 | AVAIL PGDG 1.1.11 12 | AVAIL PGDG 1.1.11 12 |
| el9.aarch64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 8 | AVAIL PGDG 1.1.11 11 | AVAIL PGDG 1.1.11 12 | AVAIL PGDG 1.1.11 12 |
| el10.x86_64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 8 | AVAIL PGDG 1.1.11 9 | AVAIL PGDG 1.1.11 9 | AVAIL PGDG 1.1.11 9 |
| el10.aarch64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 8 | AVAIL PGDG 1.1.11 9 | AVAIL PGDG 1.1.11 9 | AVAIL PGDG 1.1.11 9 |
| d12.x86_64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| d12.aarch64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| d13.x86_64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| d13.aarch64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| u22.x86_64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| u22.aarch64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| u24.x86_64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| u24.aarch64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| u26.x86_64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
| u26.aarch64 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 | AVAIL PGDG 1.1.11 3 |
@ el9.x86_64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel9.9.x86_64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_wait_sampling_19-1.1.11-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_wait_sampling_19-1.1.11-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pg_wait_sampling_19-1.1.11-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel9.9.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_wait_sampling_19-1.1.11-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_wait_sampling_19-1.1.11-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pg_wait_sampling_19-1.1.11-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel10.3.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_wait_sampling_19-1.1.11-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_wait_sampling_19-1.1.11-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pg_wait_sampling_19-1.1.11-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel10.3.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_wait_sampling_19-1.1.11-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_wait_sampling_19-1.1.11-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_wait_sampling_19 pg_wait_sampling_19-1.1.11-5PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pg_wait_sampling_19-1.1.11-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb pgdg 1.1.11 38.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb pgdg 1.1.11 38.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb pgdg 1.1.11 38.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb pgdg 1.1.11 38.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb pgdg 1.1.11 40.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb pgdg 1.1.11 40.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb pgdg 1.1.11 40.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb pgdg 1.1.11 39.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb pgdg 1.1.11 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb pgdg 1.1.11 38.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb pgdg 1.1.11 38.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-wait-sampling postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-19-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 26.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_wait_sampling_18-1.1.11-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_wait_sampling_18-1.1.11-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PIGSTY.el8.x86_64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_wait_sampling_18-1.1.11-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PGDG8.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_wait_sampling_18-1.1.11-1PGDG8.x86_64.rpm
@ el8.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-1PGDG.rhel8.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pg_wait_sampling_18-1.1.9-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_wait_sampling_18-1.1.11-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_wait_sampling_18-1.1.11-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PIGSTY.el8.aarch64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_wait_sampling_18-1.1.11-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PGDG8.aarch64.rpm pgdg 1.1.11 25.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_wait_sampling_18-1.1.11-1PGDG8.aarch64.rpm
@ el8.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-1PGDG.rhel8.aarch64.rpm pgdg 1.1.9 24.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pg_wait_sampling_18-1.1.9-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel9.9.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_wait_sampling_18-1.1.11-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_wait_sampling_18-1.1.11-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_wait_sampling_18-1.1.11-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_wait_sampling_18-1.1.11-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_wait_sampling_18-1.1.11-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PIGSTY.el9.x86_64.rpm pigsty 1.1.11 24.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_wait_sampling_18-1.1.11-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-3PGDG.rhel9.8.x86_64.rpm pgdg 1.1.9 24.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_wait_sampling_18-1.1.9-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-1PGDG.rhel9.x86_64.rpm pgdg 1.1.9 24.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pg_wait_sampling_18-1.1.9-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel9.9.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_wait_sampling_18-1.1.11-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_wait_sampling_18-1.1.11-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_wait_sampling_18-1.1.11-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_wait_sampling_18-1.1.11-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_wait_sampling_18-1.1.11-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PIGSTY.el9.aarch64.rpm pigsty 1.1.11 25.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_wait_sampling_18-1.1.11-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-3PGDG.rhel9.8.aarch64.rpm pgdg 1.1.9 24.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_wait_sampling_18-1.1.9-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-1PGDG.rhel9.aarch64.rpm pgdg 1.1.9 23.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pg_wait_sampling_18-1.1.9-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel10.3.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_wait_sampling_18-1.1.11-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_wait_sampling_18-1.1.11-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_wait_sampling_18-1.1.11-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_wait_sampling_18-1.1.11-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_wait_sampling_18-1.1.11-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PIGSTY.el10.x86_64.rpm pigsty 1.1.11 25.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_wait_sampling_18-1.1.11-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-3PGDG.rhel10.2.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_wait_sampling_18-1.1.9-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-1PGDG.rhel10.x86_64.rpm pgdg 1.1.9 24.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pg_wait_sampling_18-1.1.9-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel10.3.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_wait_sampling_18-1.1.11-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_wait_sampling_18-1.1.11-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-5PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_wait_sampling_18-1.1.11-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_wait_sampling_18-1.1.11-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-4PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_wait_sampling_18-1.1.11-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.11-1PIGSTY.el10.aarch64.rpm pigsty 1.1.11 25.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_wait_sampling_18-1.1.11-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-3PGDG.rhel10.2.aarch64.rpm pgdg 1.1.9 24.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_wait_sampling_18-1.1.9-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_wait_sampling_18 pg_wait_sampling_18-1.1.9-1PGDG.rhel10.aarch64.rpm pgdg 1.1.9 24.7KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pg_wait_sampling_18-1.1.9-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb pgdg 1.1.11 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb pgdg 1.1.11 39.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb pgdg 1.1.11 39.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb pgdg 1.1.11 39.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb pgdg 1.1.11 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb pgdg 1.1.11 37.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-wait-sampling postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb pgdg 1.1.11 37.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-18-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 26.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_wait_sampling_17-1.1.11-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_wait_sampling_17-1.1.11-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PIGSTY.el8.x86_64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_wait_sampling_17-1.1.11-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PGDG8.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_wait_sampling_17-1.1.11-1PGDG8.x86_64.rpm
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-1PGDG.rhel8.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_wait_sampling_17-1.1.9-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.8-1PGDG.rhel8.x86_64.rpm pgdg 1.1.8 24.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_wait_sampling_17-1.1.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.1.7 24.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_wait_sampling_17-1.1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.6-1PGDG.rhel8.x86_64.rpm pgdg 1.1.6 24.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pg_wait_sampling_17-1.1.6-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_wait_sampling_17-1.1.11-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_wait_sampling_17-1.1.11-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PIGSTY.el8.aarch64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_wait_sampling_17-1.1.11-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PGDG8.aarch64.rpm pgdg 1.1.11 25.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_wait_sampling_17-1.1.11-1PGDG8.aarch64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-1PGDG.rhel8.aarch64.rpm pgdg 1.1.9 24.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_wait_sampling_17-1.1.9-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.8-1PGDG.rhel8.aarch64.rpm pgdg 1.1.8 23.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_wait_sampling_17-1.1.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.1.7 23.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_wait_sampling_17-1.1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.6-1PGDG.rhel8.aarch64.rpm pgdg 1.1.6 24.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pg_wait_sampling_17-1.1.6-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel9.9.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.11-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.11-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.11-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.11-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.11-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PIGSTY.el9.x86_64.rpm pigsty 1.1.11 24.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_wait_sampling_17-1.1.11-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-3PGDG.rhel9.8.x86_64.rpm pgdg 1.1.9 24.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.9-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-1PGDG.rhel9.x86_64.rpm pgdg 1.1.9 23.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.9-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.8-1PGDG.rhel9.x86_64.rpm pgdg 1.1.8 23.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.1.7 23.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.6-1PGDG.rhel9.x86_64.rpm pgdg 1.1.6 24.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pg_wait_sampling_17-1.1.6-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel9.9.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.11-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.11-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.11-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.11-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.11-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PIGSTY.el9.aarch64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_wait_sampling_17-1.1.11-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-3PGDG.rhel9.8.aarch64.rpm pgdg 1.1.9 24.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.9-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-1PGDG.rhel9.aarch64.rpm pgdg 1.1.9 23.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.9-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.8-1PGDG.rhel9.aarch64.rpm pgdg 1.1.8 23.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.1.7 23.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.6-1PGDG.rhel9.aarch64.rpm pgdg 1.1.6 24.1KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pg_wait_sampling_17-1.1.6-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel10.3.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.11-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.11-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.11-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.11-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.11-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PIGSTY.el10.x86_64.rpm pigsty 1.1.11 25.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_wait_sampling_17-1.1.11-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-3PGDG.rhel10.2.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.9-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-1PGDG.rhel10.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.9-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.8-1PGDG.rhel10.x86_64.rpm pgdg 1.1.8 24.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pg_wait_sampling_17-1.1.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel10.3.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.11-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.11-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-5PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.11-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.11-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-4PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.11-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.11-1PIGSTY.el10.aarch64.rpm pigsty 1.1.11 25.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_wait_sampling_17-1.1.11-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-3PGDG.rhel10.2.aarch64.rpm pgdg 1.1.9 24.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.9-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.9-1PGDG.rhel10.aarch64.rpm pgdg 1.1.9 24.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.9-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pg_wait_sampling_17 pg_wait_sampling_17-1.1.8-1PGDG.rhel10.aarch64.rpm pgdg 1.1.8 24.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pg_wait_sampling_17-1.1.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb pgdg 1.1.11 44.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb pgdg 1.1.11 44.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb pgdg 1.1.11 44.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb pgdg 1.1.11 43.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb pgdg 1.1.11 43.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb pgdg 1.1.11 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb pgdg 1.1.11 38.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-wait-sampling postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-17-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 26.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.11-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.11-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PIGSTY.el8.x86_64.rpm pigsty 1.1.11 25.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_wait_sampling_16-1.1.11-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PGDG8.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.11-1PGDG8.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-1PGDG.rhel8.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.9-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.8-1PGDG.rhel8.x86_64.rpm pgdg 1.1.8 24.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.1.7 24.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.6-1PGDG.rhel8.x86_64.rpm pgdg 1.1.6 24.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.5-1PGDG.rhel8.x86_64.rpm pgdg 1.1.5 22.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pg_wait_sampling_16-1.1.5-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.11-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.11-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PIGSTY.el8.aarch64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_wait_sampling_16-1.1.11-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PGDG8.aarch64.rpm pgdg 1.1.11 25.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.11-1PGDG8.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-1PGDG.rhel8.aarch64.rpm pgdg 1.1.9 24.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.9-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.8-1PGDG.rhel8.aarch64.rpm pgdg 1.1.8 23.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.1.7 23.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.6-1PGDG.rhel8.aarch64.rpm pgdg 1.1.6 24.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.6-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.5-1PGDG.rhel8.aarch64.rpm pgdg 1.1.5 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pg_wait_sampling_16-1.1.5-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel9.9.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.11-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.11-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.11-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.11-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.11-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PIGSTY.el9.x86_64.rpm pigsty 1.1.11 24.9KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_wait_sampling_16-1.1.11-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-3PGDG.rhel9.8.x86_64.rpm pgdg 1.1.9 24.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.9-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-1PGDG.rhel9.x86_64.rpm pgdg 1.1.9 24.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.9-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.8-1PGDG.rhel9.x86_64.rpm pgdg 1.1.8 23.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.1.7 23.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.6-1PGDG.rhel9.x86_64.rpm pgdg 1.1.6 24.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.5-1PGDG.rhel9.x86_64.rpm pgdg 1.1.5 22.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pg_wait_sampling_16-1.1.5-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel9.9.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.11-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.11-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.11-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.11-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.11-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PIGSTY.el9.aarch64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_wait_sampling_16-1.1.11-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-3PGDG.rhel9.8.aarch64.rpm pgdg 1.1.9 24.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.9-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-1PGDG.rhel9.aarch64.rpm pgdg 1.1.9 23.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.9-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.8-1PGDG.rhel9.aarch64.rpm pgdg 1.1.8 23.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.1.7 23.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.6-1PGDG.rhel9.aarch64.rpm pgdg 1.1.6 24.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.6-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.5-1PGDG.rhel9.aarch64.rpm pgdg 1.1.5 21.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pg_wait_sampling_16-1.1.5-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel10.3.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.11-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.11-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.11-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.11-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.11-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PIGSTY.el10.x86_64.rpm pigsty 1.1.11 25.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_wait_sampling_16-1.1.11-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-3PGDG.rhel10.2.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.9-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-1PGDG.rhel10.x86_64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.9-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.8-1PGDG.rhel10.x86_64.rpm pgdg 1.1.8 24.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pg_wait_sampling_16-1.1.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel10.3.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.11-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.11-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-5PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.11-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.11-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-4PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.11-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.11-1PIGSTY.el10.aarch64.rpm pigsty 1.1.11 25.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_wait_sampling_16-1.1.11-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-3PGDG.rhel10.2.aarch64.rpm pgdg 1.1.9 24.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.9-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.9-1PGDG.rhel10.aarch64.rpm pgdg 1.1.9 24.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.9-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pg_wait_sampling_16 pg_wait_sampling_16-1.1.8-1PGDG.rhel10.aarch64.rpm pgdg 1.1.8 24.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pg_wait_sampling_16-1.1.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb pgdg 1.1.11 44.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb pgdg 1.1.11 44.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb pgdg 1.1.11 43.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb pgdg 1.1.11 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb pgdg 1.1.11 43.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb pgdg 1.1.11 43.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb pgdg 1.1.11 38.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb pgdg 1.1.11 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb pgdg 1.1.11 38.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-wait-sampling postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-16-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 26.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.11-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel8.10.x86_64.rpm pgdg 1.1.11 26.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.11-4PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PIGSTY.el8.x86_64.rpm pigsty 1.1.11 25.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_wait_sampling_15-1.1.11-1PIGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PGDG8.x86_64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.11-1PGDG8.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-1PGDG.rhel8.x86_64.rpm pgdg 1.1.9 24.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.9-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.8-1PGDG.rhel8.x86_64.rpm pgdg 1.1.8 24.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.8-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.7-1PGDG.rhel8.x86_64.rpm pgdg 1.1.7 24.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.7-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.6-1PGDG.rhel8.x86_64.rpm pgdg 1.1.6 24.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.6-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.4-1.rhel8.x86_64.rpm pgdg 1.1.4 47.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pg_wait_sampling_15-1.1.4-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 26.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.11-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel8.10.aarch64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.11-4PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PIGSTY.el8.aarch64.rpm pigsty 1.1.11 25.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_wait_sampling_15-1.1.11-1PIGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PGDG8.aarch64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.11-1PGDG8.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-1PGDG.rhel8.aarch64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.9-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.8-1PGDG.rhel8.aarch64.rpm pgdg 1.1.8 24.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.8-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.7-1PGDG.rhel8.aarch64.rpm pgdg 1.1.7 24.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.7-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.6-1PGDG.rhel8.aarch64.rpm pgdg 1.1.6 24.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.6-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.4-1.rhel8.aarch64.rpm pgdg 1.1.4 46.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pg_wait_sampling_15-1.1.4-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel9.9.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.11-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.11-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.11-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel9.8.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.11-4PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel9.7.x86_64.rpm pgdg 1.1.11 25.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.11-4PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PIGSTY.el9.x86_64.rpm pigsty 1.1.11 25.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_wait_sampling_15-1.1.11-1PIGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-3PGDG.rhel9.8.x86_64.rpm pgdg 1.1.9 24.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.9-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-1PGDG.rhel9.x86_64.rpm pgdg 1.1.9 24.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.9-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.8-1PGDG.rhel9.x86_64.rpm pgdg 1.1.8 24.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.8-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.7-1PGDG.rhel9.x86_64.rpm pgdg 1.1.7 24.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.7-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.6-1PGDG.rhel9.x86_64.rpm pgdg 1.1.6 24.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.6-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.4-1.rhel9.x86_64.rpm pgdg 1.1.4 48.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pg_wait_sampling_15-1.1.4-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel9.9.aarch64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.11-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.11-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.11-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel9.8.aarch64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.11-4PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel9.7.aarch64.rpm pgdg 1.1.11 25.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.11-4PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PIGSTY.el9.aarch64.rpm pigsty 1.1.11 25.5KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_wait_sampling_15-1.1.11-1PIGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-3PGDG.rhel9.8.aarch64.rpm pgdg 1.1.9 24.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.9-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-1PGDG.rhel9.aarch64.rpm pgdg 1.1.9 24.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.9-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.8-1PGDG.rhel9.aarch64.rpm pgdg 1.1.8 24.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.8-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.7-1PGDG.rhel9.aarch64.rpm pgdg 1.1.7 24.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.7-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.6-1PGDG.rhel9.aarch64.rpm pgdg 1.1.6 24.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.6-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.4-1.rhel9.aarch64.rpm pgdg 1.1.4 47.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pg_wait_sampling_15-1.1.4-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel10.3.x86_64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.11-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.11-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.11-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel10.2.x86_64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.11-4PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel10.1.x86_64.rpm pgdg 1.1.11 25.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.11-4PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PIGSTY.el10.x86_64.rpm pigsty 1.1.11 25.3KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_wait_sampling_15-1.1.11-1PIGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-3PGDG.rhel10.2.x86_64.rpm pgdg 1.1.9 24.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.9-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-1PGDG.rhel10.x86_64.rpm pgdg 1.1.9 24.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.9-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.8-1PGDG.rhel10.x86_64.rpm pgdg 1.1.8 24.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pg_wait_sampling_15-1.1.8-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel10.3.aarch64.rpm pgdg 1.1.11 26.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.11-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 26.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.11-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-5PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 26.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.11-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel10.2.aarch64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.11-4PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-4PGDG.rhel10.1.aarch64.rpm pgdg 1.1.11 25.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.11-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.11-1PIGSTY.el10.aarch64.rpm pigsty 1.1.11 25.8KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_wait_sampling_15-1.1.11-1PIGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-3PGDG.rhel10.2.aarch64.rpm pgdg 1.1.9 25.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.9-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.9-1PGDG.rhel10.aarch64.rpm pgdg 1.1.9 25.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.9-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pg_wait_sampling_15 pg_wait_sampling_15-1.1.8-1PGDG.rhel10.aarch64.rpm pgdg 1.1.8 24.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pg_wait_sampling_15-1.1.8-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb pgdg 1.1.11 39.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb pgdg 1.1.11 44.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb pgdg 1.1.11 44.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb pgdg 1.1.11 44.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb pgdg 1.1.11 43.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb pgdg 1.1.11 43.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb pgdg 1.1.11 43.7KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb pgdg 1.1.11 39.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb pgdg 1.1.11 39.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb pgdg 1.1.11 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb pgdg 1.1.11 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb pgdg 1.1.11 38.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb pgdg 1.1.11 38.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-wait-sampling postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb pgdg 1.1.11 38.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pg-wait-sampling/postgresql-15-pg-wait-sampling_1.1.11-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM packages for `pg_wait_sampling` using `pig build`:

```bash
pig build pkg pg_wait_sampling         # build RPM packages
```


## Install

You can install `pg_wait_sampling` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_wait_sampling
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_wait_sampling -v 19  # PG 19
pig ext install -y pg_wait_sampling -v 18  # PG 18
pig ext install -y pg_wait_sampling -v 17  # PG 17
pig ext install -y pg_wait_sampling -v 16  # PG 16
pig ext install -y pg_wait_sampling -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_wait_sampling_19       # PG 19
dnf install -y pg_wait_sampling_18       # PG 18
dnf install -y pg_wait_sampling_17       # PG 17
dnf install -y pg_wait_sampling_16       # PG 16
dnf install -y pg_wait_sampling_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-wait-sampling   # PG 19
apt install -y postgresql-18-pg-wait-sampling   # PG 18
apt install -y postgresql-17-pg-wait-sampling   # PG 17
apt install -y postgresql-16-pg-wait-sampling   # PG 16
apt install -y postgresql-15-pg-wait-sampling   # PG 15
```


**Preload**:

```ini
shared_preload_libraries = 'pg_wait_sampling'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_wait_sampling";
```

## Usage

Sources:

- [Official README](https://github.com/postgrespro/pg_wait_sampling)
- [Release history](https://github.com/postgrespro/pg_wait_sampling/releases)
- [Extension control file](https://github.com/postgrespro/pg_wait_sampling/blob/master/pg_wait_sampling.control)

`pg_wait_sampling` 1.1.11 collects wait event statistics by periodically sampling what each backend is waiting on. It provides both a recent history ring buffer and a cumulative profile; this release fixes `profile_period` configuration handling and sampling-frequency rounding.

### Views

**Current wait events:**

```sql
SELECT * FROM pg_wait_sampling_current;
```

| Column | Type | Description |
|--------|------|-------------|
| `pid` | int4 | Process ID |
| `event_type` | text | Wait event type |
| `event` | text | Wait event name |
| `queryid` | int8 | Query ID |

**Wait event history** (ring buffer of recent samples):

```sql
SELECT * FROM pg_wait_sampling_history;
```

| Column | Type | Description |
|--------|------|-------------|
| `pid` | int4 | Process ID |
| `ts` | timestamptz | Sample timestamp |
| `event_type` | text | Wait event type |
| `event` | text | Wait event name |
| `queryid` | int8 | Query ID |

**Wait event profile** (cumulative counts):

```sql
SELECT * FROM pg_wait_sampling_profile;
```

| Column | Type | Description |
|--------|------|-------------|
| `pid` | int4 | Process ID |
| `event_type` | text | Wait event type |
| `event` | text | Wait event name |
| `queryid` | int8 | Query ID |
| `count` | text | Count of samples |

**Get current wait event for a specific process:**

```sql
SELECT * FROM pg_wait_sampling_get_current(12345);
```

### Reset Profile

```sql
SELECT pg_wait_sampling_reset_profile();
```

### Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `pg_wait_sampling.history_size` | 5000 | Ring buffer size |
| `pg_wait_sampling.history_period` | 10 | History sampling period (ms) |
| `pg_wait_sampling.profile_period` | 10 | Profile sampling period (ms) |
| `pg_wait_sampling.profile_pid` | `true` | Collect profile per-process |
| `pg_wait_sampling.profile_queries` | `top` | Per-query profile: `none`, `top`, `all` |
| `pg_wait_sampling.sample_cpu` | `true` | Sample on-CPU backends (event columns NULL) |
{.wide .expand}

### Example: Top Wait Events

```sql
SELECT event_type, event, count
FROM pg_wait_sampling_profile
ORDER BY count DESC
LIMIT 10;
```
