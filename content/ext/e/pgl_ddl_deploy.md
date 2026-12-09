---
title: "pgl_ddl_deploy"
linkTitle: "pgl_ddl_deploy"
description: "automated ddl deployment using pglogical"
weight: 9520
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/enova/pgl_ddl_deploy">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">enova/pgl_ddl_deploy</div>
    <div class="ext-card__desc">https://github.com/enova/pgl_ddl_deploy</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgl_ddl_deploy`**](/ext/e/pgl_ddl_deploy) | `2.2.1` | <a class="ext-badge ext-badge--cate etl" href="/ext/cate/etl">ETL</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9520  | [**`pgl_ddl_deploy`**](/ext/e/pgl_ddl_deploy) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `pgl_ddl_deploy` |
{.ext-table .wide .expand}

| **Related** | [`pglogical`](/ext/e/pglogical) [`pglogical`](/ext/e/pglogical) [`logical_ddl`](/ext/e/logical_ddl) [`spock`](/ext/e/spock) [`pgactive`](/ext/e/pgactive) [`mimeo`](/ext/e/mimeo) [`pgoutput`](/ext/e/pgoutput) [`lolor`](/ext/e/lolor) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.2.1` | {{< pgvers "19,18,17,16,15" >}} | `pgl_ddl_deploy` | `pglogical` |
| [**RPM**](/ext/rpm#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.2.1` | {{< pgvers "19,18,17,16,15" >}} | `pgl_ddl_deploy_$v` | `pglogical_$v` |
| [**DEB**](/ext/deb#etl) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.2.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgl-ddl-deploy` | `postgresql-$v-pglogical` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 2 | AVAIL PGDG 2.2.1 3 | AVAIL PGDG 2.2.1 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 2 | AVAIL PGDG 2.2.1 3 | AVAIL PGDG 2.2.1 3 |
| el9.x86_64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 5 | AVAIL PGDG 2.2.1 6 | AVAIL PGDG 2.2.1 5 |
| el9.aarch64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 5 | AVAIL PGDG 2.2.1 6 | AVAIL PGDG 2.2.1 6 |
| el10.x86_64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 5 | AVAIL PGDG 2.2.1 5 | AVAIL PGDG 2.2.1 5 |
| el10.aarch64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 5 | AVAIL PGDG 2.2.1 5 | AVAIL PGDG 2.2.1 5 |
| d12.x86_64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| d12.aarch64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| d13.x86_64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| d13.aarch64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| u22.x86_64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| u22.aarch64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| u24.x86_64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| u24.aarch64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 | AVAIL PGDG 2.2.1 1 |
| u26.x86_64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 |
| u26.aarch64 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 | AVAIL PIGSTY 2.2.1 1 |
@ el9.x86_64 19 pgl_ddl_deploy_19 pgl_ddl_deploy_19-2.2.1-1PGSTY.el9.x86_64.rpm pigsty 2.2.1 62.2KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgl_ddl_deploy_19-2.2.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgl_ddl_deploy_19 pgl_ddl_deploy_19-2.2.1-1PGSTY.el9.aarch64.rpm pigsty 2.2.1 62.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgl_ddl_deploy_19-2.2.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgl_ddl_deploy_19 pgl_ddl_deploy_19-2.2.1-1PGSTY.el10.x86_64.rpm pigsty 2.2.1 62.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgl_ddl_deploy_19-2.2.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgl_ddl_deploy_19 pgl_ddl_deploy_19-2.2.1-1PGSTY.el10.aarch64.rpm pigsty 2.2.1 62.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgl_ddl_deploy_19-2.2.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_amd64.deb pigsty 2.2.1 49.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_arm64.deb pigsty 2.2.1 50.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_amd64.deb pigsty 2.2.1 49.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_arm64.deb pigsty 2.2.1 50.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_amd64.deb pigsty 2.2.1 52.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_arm64.deb pigsty 2.2.1 52.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~noble_amd64.deb pigsty 2.2.1 51.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~noble_arm64.deb pigsty 2.2.1 52.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb pigsty 2.2.1 51.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgl-ddl-deploy postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb pigsty 2.2.1 51.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-19-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgl_ddl_deploy_18 pgl_ddl_deploy_18-2.2.1-1PGSTY.el8.x86_64.rpm pigsty 2.2.1 63.3KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pgl_ddl_deploy_18-2.2.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgl_ddl_deploy_18 pgl_ddl_deploy_18-2.2.1-1PGSTY.el8.aarch64.rpm pigsty 2.2.1 63.5KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pgl_ddl_deploy_18-2.2.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgl_ddl_deploy_18 pgl_ddl_deploy_18-2.2.1-1PGSTY.el9.x86_64.rpm pigsty 2.2.1 62.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pgl_ddl_deploy_18-2.2.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgl_ddl_deploy_18 pgl_ddl_deploy_18-2.2.1-1PGSTY.el9.aarch64.rpm pigsty 2.2.1 62.1KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pgl_ddl_deploy_18-2.2.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgl_ddl_deploy_18 pgl_ddl_deploy_18-2.2.1-1PGSTY.el10.x86_64.rpm pigsty 2.2.1 62.1KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pgl_ddl_deploy_18-2.2.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgl_ddl_deploy_18 pgl_ddl_deploy_18-2.2.1-1PGSTY.el10.aarch64.rpm pigsty 2.2.1 62.4KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pgl_ddl_deploy_18-2.2.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_amd64.deb pigsty 2.2.1 49.9KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_arm64.deb pigsty 2.2.1 50.2KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_amd64.deb pigsty 2.2.1 49.9KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_arm64.deb pigsty 2.2.1 50.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_amd64.deb pigsty 2.2.1 52.3KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_arm64.deb pigsty 2.2.1 52.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~noble_amd64.deb pigsty 2.2.1 51.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~noble_arm64.deb pigsty 2.2.1 52.1KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb pigsty 2.2.1 51.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgl-ddl-deploy postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb pigsty 2.2.1 51.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-18-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel8.10.x86_64.rpm pgdg 2.2.1 40.5KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-2PGDG.rhel8.x86_64.rpm pgdg 2.2.1 39.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-x86_64/pgl_ddl_deploy_17-2.2.1-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel8.10.aarch64.rpm pgdg 2.2.1 40.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-2PGDG.rhel8.aarch64.rpm pgdg 2.2.1 39.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-8-aarch64/pgl_ddl_deploy_17-2.2.1-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.9.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.8.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.7.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgl_ddl_deploy_17-2.2.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-2PGDG.rhel9.x86_64.rpm pgdg 2.2.1 38.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/pgl_ddl_deploy_17-2.2.1-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.9.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.8.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.7.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgl_ddl_deploy_17-2.2.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-2PGDG.rhel9.aarch64.rpm pgdg 2.2.1 38.2KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-aarch64/pgl_ddl_deploy_17-2.2.1-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.3.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.2.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.1.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgl_ddl_deploy_17-2.2.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-3PGDG.rhel10.x86_64.rpm pgdg 2.2.1 38.4KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-x86_64/pgl_ddl_deploy_17-2.2.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.3.aarch64.rpm pgdg 2.2.1 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.2.aarch64.rpm pgdg 2.2.1 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.1.aarch64.rpm pgdg 2.2.1 39.0KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgl_ddl_deploy_17-2.2.1-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgl_ddl_deploy_17-2.2.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgl_ddl_deploy_17 pgl_ddl_deploy_17-2.2.1-3PGDG.rhel10.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-10-aarch64/pgl_ddl_deploy_17-2.2.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg120+1_amd64.deb pgdg 2.2.1 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg120+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg120+1_arm64.deb pgdg 2.2.1 39.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg120+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg130+2_amd64.deb pgdg 2.2.1 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg130+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg130+2_arm64.deb pgdg 2.2.1 39.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg130+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_amd64.deb pgdg 2.2.1 40.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_arm64.deb pgdg 2.2.1 40.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_amd64.deb pgdg 2.2.1 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_arm64.deb pgdg 2.2.1 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb pigsty 2.2.1 51.5KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgl-ddl-deploy postgresql-17-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb pigsty 2.2.1 51.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-17-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel8.10.x86_64.rpm pgdg 2.2.1 40.5KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-1PGDG.rhel8.x86_64.rpm pgdg 2.2.1 39.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgl_ddl_deploy_16-2.2.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.0-1PGDG.rhel8.x86_64.rpm pgdg 2.2.0 39.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgl_ddl_deploy_16-2.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel8.10.aarch64.rpm pgdg 2.2.1 40.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-1PGDG.rhel8.aarch64.rpm pgdg 2.2.1 39.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgl_ddl_deploy_16-2.2.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.0-1PGDG.rhel8.aarch64.rpm pgdg 2.2.0 39.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-aarch64/pgl_ddl_deploy_16-2.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.9.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.8.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.7.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgl_ddl_deploy_16-2.2.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-1PGDG.rhel9.x86_64.rpm pgdg 2.2.1 38.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgl_ddl_deploy_16-2.2.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.0-1PGDG.rhel9.x86_64.rpm pgdg 2.2.0 37.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-x86_64/pgl_ddl_deploy_16-2.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.9.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.8.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.7.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgl_ddl_deploy_16-2.2.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-1PGDG.rhel9.aarch64.rpm pgdg 2.2.1 38.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgl_ddl_deploy_16-2.2.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.0-1PGDG.rhel9.aarch64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-9-aarch64/pgl_ddl_deploy_16-2.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.3.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.2.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.1.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgl_ddl_deploy_16-2.2.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-3PGDG.rhel10.x86_64.rpm pgdg 2.2.1 38.4KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-x86_64/pgl_ddl_deploy_16-2.2.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.3.aarch64.rpm pgdg 2.2.1 39.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.2.aarch64.rpm pgdg 2.2.1 39.0KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.1.aarch64.rpm pgdg 2.2.1 39.1KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgl_ddl_deploy_16-2.2.1-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgl_ddl_deploy_16-2.2.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgl_ddl_deploy_16 pgl_ddl_deploy_16-2.2.1-3PGDG.rhel10.aarch64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-10-aarch64/pgl_ddl_deploy_16-2.2.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg120+1_amd64.deb pgdg 2.2.1 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg120+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg120+1_arm64.deb pgdg 2.2.1 39.8KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg120+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg130+2_amd64.deb pgdg 2.2.1 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg130+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg130+2_arm64.deb pgdg 2.2.1 39.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg130+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_amd64.deb pgdg 2.2.1 40.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_arm64.deb pgdg 2.2.1 40.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_amd64.deb pgdg 2.2.1 38.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_arm64.deb pgdg 2.2.1 38.9KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb pigsty 2.2.1 51.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgl-ddl-deploy postgresql-16-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb pigsty 2.2.1 51.8KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-16-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel8.10.x86_64.rpm pgdg 2.2.1 40.4KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-1PGDG.rhel8.x86_64.rpm pgdg 2.2.1 39.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgl_ddl_deploy_15-2.2.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.0-1PGDG.rhel8.x86_64.rpm pgdg 2.2.0 39.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-x86_64/pgl_ddl_deploy_15-2.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel8.10.aarch64.rpm pgdg 2.2.1 40.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-1PGDG.rhel8.aarch64.rpm pgdg 2.2.1 39.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgl_ddl_deploy_15-2.2.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.0-1PGDG.rhel8.aarch64.rpm pgdg 2.2.0 39.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-8-aarch64/pgl_ddl_deploy_15-2.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.9.x86_64.rpm pgdg 2.2.1 38.7KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.8.x86_64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.7.x86_64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-5PGDG.rhel9.8.x86_64.rpm pgdg 2.2.1 38.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgl_ddl_deploy_15-2.2.1-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.0-1PGDG.rhel9.x86_64.rpm pgdg 2.2.0 37.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-x86_64/pgl_ddl_deploy_15-2.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.9.aarch64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.8.aarch64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.7.aarch64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-5PGDG.rhel9.8.aarch64.rpm pgdg 2.2.1 38.2KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgl_ddl_deploy_15-2.2.1-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-1PGDG.rhel9.aarch64.rpm pgdg 2.2.1 38.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgl_ddl_deploy_15-2.2.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.0-1PGDG.rhel9.aarch64.rpm pgdg 2.2.0 37.5KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-9-aarch64/pgl_ddl_deploy_15-2.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.3.x86_64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.2.x86_64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.1.x86_64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-5PGDG.rhel10.2.x86_64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgl_ddl_deploy_15-2.2.1-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-3PGDG.rhel10.x86_64.rpm pgdg 2.2.1 38.3KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-x86_64/pgl_ddl_deploy_15-2.2.1-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.3.aarch64.rpm pgdg 2.2.1 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.2.aarch64.rpm pgdg 2.2.1 38.9KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.1.aarch64.rpm pgdg 2.2.1 39.0KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgl_ddl_deploy_15-2.2.1-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-5PGDG.rhel10.2.aarch64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgl_ddl_deploy_15-2.2.1-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgl_ddl_deploy_15 pgl_ddl_deploy_15-2.2.1-3PGDG.rhel10.aarch64.rpm pgdg 2.2.1 38.6KiB https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-10-aarch64/pgl_ddl_deploy_15-2.2.1-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg120+1_amd64.deb pgdg 2.2.1 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg120+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg120+1_arm64.deb pgdg 2.2.1 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg120+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg130+2_amd64.deb pgdg 2.2.1 39.0KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg130+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg130+2_arm64.deb pgdg 2.2.1 39.4KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg130+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_amd64.deb pgdg 2.2.1 39.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_arm64.deb pgdg 2.2.1 39.5KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_amd64.deb pgdg 2.2.1 38.3KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_arm64.deb pgdg 2.2.1 38.6KiB https://apt.postgresql.org/pub/repos/apt/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb pigsty 2.2.1 51.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgl-ddl-deploy postgresql-15-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb pigsty 2.2.1 51.4KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pgl-ddl-deploy/postgresql-15-pgl-ddl-deploy_2.2.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pgl_ddl_deploy` using `pig build`:

```bash
pig build pkg pgl_ddl_deploy         # build RPM / DEB packages
```


## Install

You can install `pgl_ddl_deploy` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) repository is added and enabled:

```bash
pig repo add pgdg -u          # Add PGDG repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pgl_ddl_deploy
```

```bash {tab="pig" value="pig"}
pig ext install -y pgl_ddl_deploy -v 19  # PG 19
pig ext install -y pgl_ddl_deploy -v 18  # PG 18
pig ext install -y pgl_ddl_deploy -v 17  # PG 17
pig ext install -y pgl_ddl_deploy -v 16  # PG 16
pig ext install -y pgl_ddl_deploy -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgl_ddl_deploy_19       # PG 19
dnf install -y pgl_ddl_deploy_18       # PG 18
dnf install -y pgl_ddl_deploy_17       # PG 17
dnf install -y pgl_ddl_deploy_16       # PG 16
dnf install -y pgl_ddl_deploy_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgl-ddl-deploy   # PG 19
apt install -y postgresql-18-pgl-ddl-deploy   # PG 18
apt install -y postgresql-17-pgl-ddl-deploy   # PG 17
apt install -y postgresql-16-pgl-ddl-deploy   # PG 16
apt install -y postgresql-15-pgl-ddl-deploy   # PG 15
```


**Create Extension**:

```sql
CREATE EXTENSION "pgl_ddl_deploy" CASCADE;  -- requires: pglogical
```




## Usage

> [pgl_ddl_deploy: automated ddl deployment using pglogical](https://github.com/enova/pgl_ddl_deploy)

Transparent DDL replication for PostgreSQL 9.5+ supporting both pglogical and native logical replication. Automatically propagates DDL changes (CREATE TABLE, ALTER TABLE, etc.) to subscribers.

### Enabling

```sql
CREATE EXTENSION pgl_ddl_deploy;
```

### Configuration

Insert configuration into the `pgl_ddl_deploy.set_configs` table:

```sql
-- Replicate DDL for all user schemas and auto-add new tables
INSERT INTO pgl_ddl_deploy.set_configs (set_name, include_schema_regex, driver)
VALUES ('default', '.*', 'native'::pgl_ddl_deploy.driver);

-- Or with pglogical driver
INSERT INTO pgl_ddl_deploy.set_configs (set_name, include_schema_regex, driver)
VALUES ('default', '.*', 'pglogical'::pgl_ddl_deploy.driver);

-- Maintain only specific tables already in replication (ALTER TABLE only)
INSERT INTO pgl_ddl_deploy.set_configs (set_name, include_only_repset_tables, driver)
VALUES ('my_tables', TRUE, 'native'::pgl_ddl_deploy.driver);
```

### Deploy Event Triggers

After configuring, deploy the event triggers:

```sql
SELECT pgl_ddl_deploy.deploy(set_config_id) FROM pgl_ddl_deploy.set_configs;
```

### Key Configuration Options

- `driver`: `native` or `pglogical`
- `set_name`: publication name or pglogical replication set name
- `include_schema_regex`: regex to match schemas for DDL replication
- `include_only_repset_tables`: if true, only ALTER TABLE for tables already in replication
- `lock_safe_deployment`: if true, DDL executes in a low lock_timeout loop on subscriber
- `allow_multi_statements`: if true, multi-statement DDL can be propagated
- `queue_subscriber_failures`: if true, failed DDL on subscriber is queued for retry
- `ddl_only_replication`: replicate schema only without auto-adding tables to data replication

### Monitoring

```sql
-- View unhandled DDL events
SELECT * FROM pgl_ddl_deploy.unhandled;

-- View failed subscriber DDL
SELECT * FROM pgl_ddl_deploy.subscriber_logs WHERE NOT succeeded;

-- Retry failed DDL on subscriber
SELECT pgl_ddl_deploy.retry_all_subscriber_logs();
```

### Checking Resolved Schemas

```sql
SELECT pgl_ddl_deploy.resolved_regex_include_schemas(set_config_id)
FROM pgl_ddl_deploy.set_configs;
```
