---
title: "pgagent"
linkTitle: "pgagent"
description: "A PostgreSQL job scheduler"
weight: 5880
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html</div>
    <div class="ext-card__desc">https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgagent`**](/ext/e/pgagent) | `4.2.3` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5880  | [**`pgagent`**](/ext/e/pgagent) | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pgagent` |
{.ext-table .wide .expand}

| **Related** | [`pg_cron`](/ext/e/pg_cron) [`pg_task`](/ext/e/pg_task) [`pg_dbms_job`](/ext/e/pg_dbms_job) [`pg_dispatch`](/ext/e/pg_dispatch) [`pg_later`](/ext/e/pg_later) [`pg_jobmon`](/ext/e/pg_jobmon) [`pg_background`](/ext/e/pg_background) [`pg_durable`](/ext/e/pg_durable) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Deprecated upstream; the archived project will receive no further updates.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgagent` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgagent_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `4.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgagent` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 | AVAIL PGDG 4.2.3 4 |
| el9.x86_64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 |
| el9.aarch64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 | AVAIL PGDG 4.2.3 6 |
| el10.x86_64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 |
| el10.aarch64 | AVAIL PGDG 4.2.3 3 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 | AVAIL PGDG 4.2.3 5 |
| d12.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| d12.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| d13.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| d13.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u22.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u22.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u24.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u24.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u26.x86_64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
| u26.aarch64 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 | AVAIL PGDG 4.2.3 2 |
@ el9.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 123.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgagent_19-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgagent_19-4.2.3-14PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 124.0KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-x86_64/pgagent_19-4.2.3-14PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgagent_19-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 120.2KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgagent_19-4.2.3-14PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 120.1KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-9-aarch64/pgagent_19-4.2.3-14PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.3KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgagent_19-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgagent_19-4.2.3-14PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.9KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-x86_64/pgagent_19-4.2.3-14PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgagent_19-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgagent_19-4.2.3-14PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgagent_19 pgagent_19-4.2.3-14PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.7KiB https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-10-aarch64/pgagent_19-4.2.3-14PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 19 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 19 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 19 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 19 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 19 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 19 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 19 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 19 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgagent_18-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgagent_18-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-x86_64/pgagent_18-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgagent_18-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgagent_18-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-8-aarch64/pgagent_18-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 123.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 121.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-x86_64/pgagent_18-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 117.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-9-aarch64/pgagent_18-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-x86_64/pgagent_18-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgagent_18 pgagent_18-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-10-aarch64/pgagent_18-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 18 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 18 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 18 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 18 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 18 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 18 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 18 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 18 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel8.x86_64.rpm pgdg 4.2.2 133.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgagent_17-4.2.2-5PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel8.aarch64.rpm pgdg 4.2.2 128.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgagent_17-4.2.2-5PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 124.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 121.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel9.x86_64.rpm pgdg 4.2.2 120.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgagent_17-4.2.2-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pgagent_17 pgagent_17-4.2.2-5PGDG.rhel9.aarch64.rpm pgdg 4.2.2 116.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgagent_17-4.2.2-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgagent_17-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgagent_17 pgagent_17-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgagent_17-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 17 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 17 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 17 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 17 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 17 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 17 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 17 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 17 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 138.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgagent_16 pgagent_16-4.2.2-3.rhel8.x86_64.rpm pgdg 4.2.2 133.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgagent_16-4.2.2-3.rhel8.x86_64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgagent_16 pgagent_16-4.2.2-3.rhel8.aarch64.rpm pgdg 4.2.2 127.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgagent_16-4.2.2-3.rhel8.aarch64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 124.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 122.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgagent_16 pgagent_16-4.2.2-3.rhel9.x86_64.rpm pgdg 4.2.2 120.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgagent_16-4.2.2-3.rhel9.x86_64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgagent_16 pgagent_16-4.2.2-3.rhel9.aarch64.rpm pgdg 4.2.2 116.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgagent_16-4.2.2-3.rhel9.aarch64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.2KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgagent_16-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgagent_16 pgagent_16-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgagent_16-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 16 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 16 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 16 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 16 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 16 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 16 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 16 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 16 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 138.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.3-14PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel8.10.x86_64.rpm pgdg 4.2.3 137.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.3-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel8.x86_64.rpm pgdg 4.2.3 135.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgagent_15 pgagent_15-4.2.2-1.rhel8.x86_64.rpm pgdg 4.2.2 133.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgagent_15-4.2.2-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.3-14PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel8.10.aarch64.rpm pgdg 4.2.3 131.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.3-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel8.aarch64.rpm pgdg 4.2.3 129.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgagent_15 pgagent_15-4.2.2-1.rhel8.aarch64.rpm pgdg 4.2.2 127.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgagent_15-4.2.2-1.rhel8.aarch64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel9.9.x86_64.rpm pgdg 4.2.3 123.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-14PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 123.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.7.x86_64.rpm pgdg 4.2.3 123.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel9.8.x86_64.rpm pgdg 4.2.3 122.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel9.x86_64.rpm pgdg 4.2.3 122.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pgagent_15 pgagent_15-4.2.2-1.rhel9.x86_64.rpm pgdg 4.2.2 119.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgagent_15-4.2.2-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel9.9.aarch64.rpm pgdg 4.2.3 120.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-14PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 119.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel9.7.aarch64.rpm pgdg 4.2.3 119.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel9.8.aarch64.rpm pgdg 4.2.3 118.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel9.aarch64.rpm pgdg 4.2.3 118.1KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgagent_15 pgagent_15-4.2.2-1.rhel9.aarch64.rpm pgdg 4.2.2 114.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgagent_15-4.2.2-1.rhel9.aarch64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel10.3.x86_64.rpm pgdg 4.2.3 127.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-14PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 128.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.1.x86_64.rpm pgdg 4.2.3 128.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel10.2.x86_64.rpm pgdg 4.2.3 127.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel10.x86_64.rpm pgdg 4.2.3 126.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgagent_15-4.2.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-14PGDG.rhel10.3.aarch64.rpm pgdg 4.2.3 117.8KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-14PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-13PGDG.rhel10.1.aarch64.rpm pgdg 4.2.3 118.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-9PGDG.rhel10.2.aarch64.rpm pgdg 4.2.3 117.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgagent_15 pgagent_15-4.2.3-1PGDG.rhel10.aarch64.rpm pgdg 4.2.3 116.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgagent_15-4.2.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 pgagent pgagent_4.2.3-6.pgdg12+1_amd64.deb pgdg 4.2.3 95.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_amd64.deb
@ d12.x86_64 15 pgagent pgagent_4.2.3-5.pgdg12+1_amd64.deb pgdg 4.2.3 95.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_amd64.deb
@ d12.aarch64 15 pgagent pgagent_4.2.3-6.pgdg12+1_arm64.deb pgdg 4.2.3 86.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg12+1_arm64.deb
@ d12.aarch64 15 pgagent pgagent_4.2.3-5.pgdg12+1_arm64.deb pgdg 4.2.3 85.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg12+1_arm64.deb
@ d13.x86_64 15 pgagent pgagent_4.2.3-6.pgdg13+1_amd64.deb pgdg 4.2.3 102.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_amd64.deb
@ d13.x86_64 15 pgagent pgagent_4.2.3-5.pgdg13+1_amd64.deb pgdg 4.2.3 102.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_amd64.deb
@ d13.aarch64 15 pgagent pgagent_4.2.3-6.pgdg13+1_arm64.deb pgdg 4.2.3 90.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg13+1_arm64.deb
@ d13.aarch64 15 pgagent pgagent_4.2.3-5.pgdg13+1_arm64.deb pgdg 4.2.3 90.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg13+1_arm64.deb
@ u22.x86_64 15 pgagent pgagent_4.2.3-6.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 pgagent pgagent_4.2.3-5.pgdg22.04+1_amd64.deb pgdg 4.2.3 87.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 pgagent pgagent_4.2.3-6.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 pgagent pgagent_4.2.3-5.pgdg22.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 pgagent pgagent_4.2.3-6.pgdg24.04+1_amd64.deb pgdg 4.2.3 88.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 pgagent pgagent_4.2.3-5.pgdg24.04+1_amd64.deb pgdg 4.2.3 87.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 pgagent pgagent_4.2.3-6.pgdg24.04+1_arm64.deb pgdg 4.2.3 79.1KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 pgagent pgagent_4.2.3-5.pgdg24.04+1_arm64.deb pgdg 4.2.3 78.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 pgagent pgagent_4.2.3-6.pgdg26.04+1_amd64.deb pgdg 4.2.3 91.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 pgagent pgagent_4.2.3-5.pgdg26.04+1_amd64.deb pgdg 4.2.3 92.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 pgagent pgagent_4.2.3-6.pgdg26.04+1_arm64.deb pgdg 4.2.3 78.2KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-6.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 pgagent pgagent_4.2.3-5.pgdg26.04+1_arm64.deb pgdg 4.2.3 79.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgagent/pgagent_4.2.3-5.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## Install

You can install `pgagent` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgagent
```

```bash {tab="pig" value="pig"}
pig ext install -y pgagent -v 19  # PG 19
pig ext install -y pgagent -v 18  # PG 18
pig ext install -y pgagent -v 17  # PG 17
pig ext install -y pgagent -v 16  # PG 16
pig ext install -y pgagent -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgagent_19       # PG 19
dnf install -y pgagent_18       # PG 18
dnf install -y pgagent_17       # PG 17
dnf install -y pgagent_16       # PG 16
dnf install -y pgagent_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y pgagent   # PG 19
apt install -y pgagent   # PG 18
apt install -y pgagent   # PG 17
apt install -y pgagent   # PG 16
apt install -y pgagent   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgagent";
```




## Usage

> [pgagent: A PostgreSQL job scheduler](https://www.pgadmin.org/docs/pgadmin4/development/pgagent.html)

pgAgent is a job scheduling agent for PostgreSQL, capable of running multi-step batch/shell scripts and SQL tasks on complex schedules. It runs as a daemon and stores job definitions in the database.

### Core Concepts

- **Job**: A named schedulable unit containing one or more steps and schedules
- **Step**: An individual action (SQL script or OS batch/shell command) within a job
- **Schedule**: Defines when a job runs, with cron-like flexibility

### Job Management via SQL

pgAgent stores its configuration in the `pgagent` schema. Jobs can be managed through pgAdmin or directly via SQL.

```sql
-- View all jobs
SELECT jobid, jobname, jobenabled, jobdesc
FROM pgagent.pga_job;

-- View job steps
SELECT jstid, jstjobid, jstname, jstenabled, jstkind, jstcode
FROM pgagent.pga_jobstep;

-- View job schedules
SELECT jscid, jscjobid, jscname, jscenabled,
       jscstart, jscend, jscminutes, jschours,
       jscweekdays, jscmonthdays, jscmonths
FROM pgagent.pga_schedule;

-- View job execution log
SELECT * FROM pgagent.pga_joblog
WHERE jlgjobid = 1 ORDER BY jlgstart DESC;

-- View step execution log
SELECT * FROM pgagent.pga_jobsteplog
WHERE jsljlgid IN (SELECT jlgid FROM pgagent.pga_joblog WHERE jlgjobid = 1)
ORDER BY jslstart DESC;
```

### Step Types

| Kind | Description |
|------|-------------|
| `s` | SQL script executed against a database |
| `b` | Batch/shell command executed on the OS |

### Schedule Fields

| Field | Description |
|-------|-------------|
| `jscstart` / `jscend` | Valid date range for the schedule |
| `jscminutes` | Boolean array[60]: which minutes to run |
| `jschours` | Boolean array[24]: which hours to run |
| `jscweekdays` | Boolean array[7]: which days of week |
| `jscmonthdays` | Boolean array[32]: which days of month |
| `jscmonths` | Boolean array[12]: which months |

### Security

The pgAgent daemon connects to the database using a stored connection string. Only database superusers or users granted appropriate privileges on the `pgagent` schema tables should manage jobs.
