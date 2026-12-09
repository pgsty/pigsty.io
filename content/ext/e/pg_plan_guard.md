---
title: "pg_plan_guard"
linkTitle: "pg_plan_guard"
description: "Detect drift from captured PostgreSQL query plan baselines"
weight: 6100
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Manuelreyesbravo/pg_plan_guard">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">Manuelreyesbravo/pg_plan_guard</div>
    <div class="ext-card__desc">https://github.com/Manuelreyesbravo/pg_plan_guard</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_plan_guard-1.2.0.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_plan_guard-1.2.0.tar.gz</div>
    <div class="ext-card__desc">pg_plan_guard-1.2.0.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_plan_guard`**](/ext/e/pg_plan_guard) | `1.2.0` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang plpgsql" href="/ext/language#plpgsql">PLpgSQL</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6100  | [**`pg_plan_guard`**](/ext/e/pg_plan_guard) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `plan_guard` |
{.ext-table .wide .expand}

| **Related** | [`pg_hint_plan`](/ext/e/pg_hint_plan) [`plan_filter`](/ext/e/plan_filter) [`pg_qualstats`](/ext/e/pg_qualstats) [`auto_explain`](/ext/e/auto_explain) [`pg_show_plans`](/ext/e/pg_show_plans) [`pg_overexplain`](/ext/e/pg_overexplain) [`pg_plan_advice`](/ext/e/pg_plan_advice) [`pg_stash_advice`](/ext/e/pg_stash_advice) [`pg_living_assertions`](/ext/e/pg_living_assertions) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Plan capture uses the PG19 pg_plan_advice library.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "19" >}} | `pg_plan_guard` | - |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "19" >}} | `pg_plan_guard_$v` | `postgresql$v-contrib` |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2.0` | {{< pgvers "19" >}} | `postgresql-$v-pg-plan-guard` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 1.2.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm pigsty 1.2.0 33.8KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm pigsty 1.2.0 33.8KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_plan_guard_19-1.2.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm pigsty 1.2.0 33.9KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_plan_guard_19 pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm pigsty 1.2.0 33.9KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_plan_guard_19-1.2.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb pigsty 1.2.0 28.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb pigsty 1.2.0 24.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb pigsty 1.2.0 24.2KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-plan-guard postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb pigsty 1.2.0 24.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-plan-guard/postgresql-19-pg-plan-guard_1.2.0-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_plan_guard` using `pig build`:

```bash
pig build pkg pg_plan_guard         # build RPM / DEB packages
```


## Install

You can install `pg_plan_guard` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_plan_guard
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_plan_guard -v 19  # PG 19
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_plan_guard_19       # PG 19
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-plan-guard   # PG 19
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_plan_guard";
```

## Usage

Sources:

- [CHANGELOG 1.2.0](https://github.com/Manuelreyesbravo/pg_plan_guard/blob/v1.2.0/CHANGELOG.md)
- [pg_plan_guard--1.1.12--1.2.0.sql](https://github.com/Manuelreyesbravo/pg_plan_guard/blob/v1.2.0/pg_plan_guard--1.1.12--1.2.0.sql)
- [README.md](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/README.md)
- [pg_plan_guard.control](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/pg_plan_guard.control)
- [CHANGELOG.md](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/CHANGELOG.md)
- [pg_plan_guard--1.1.10--1.1.11.sql](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/pg_plan_guard--1.1.10--1.1.11.sql)
- [pg_plan_guard--1.1.11--1.1.12.sql](https://api.pgxn.org/src/pg_plan_guard/pg_plan_guard-1.1.12/pg_plan_guard--1.1.11--1.1.12.sql)

`pg_plan_guard` 1.1.12 records approved PostgreSQL 19 plan-advice text and detects changes when stored queries are replanned. Plan capture loads the PostgreSQL 19 contrib library `pg_plan_advice`. For monitoring roles without superuser privileges, preload the library in `shared_preload_libraries`.

### Core Workflow

```sql
LOAD 'pg_plan_advice';
CREATE EXTENSION pg_plan_guard;

SELECT plan_guard.capture(
    'semantic_search',
    'SELECT id FROM docs ORDER BY embedding <=> ''[1,2,3]'' LIMIT 10',
    'must use the vector index'
);

SELECT * FROM plan_guard.verify();
SELECT * FROM plan_guard.status WHERE state <> 'ok';
```

### Operational Boundaries

`plan_guard.capture()` records a query, its advice, author and search path. `plan_guard.verify()` replans it, and `plan_guard.status` exposes state; `plan_guard.drift_log` records transitions and rejects modification. Planning happens read-only in a rolled-back subtransaction as the captured author, so the checking role must be allowed to assume that role. A baseline from before 1.1.7 has no author and must be captured again; otherwise it returns an error. The installer rejects a pre-created schema owned by an unrelated unprivileged role. Planning can invoke functions, so stored SQL must still be trusted and the baseline reviewed. `plan_guard.watch()` optionally uses `pg_living_assertions` 0.5.6 or later; ordinary capture/verification do not require it. `plan_guard.sync_stash()` additionally needs `pg_stash_advice` preload, restart and a configured stash. Current Apache-2.0 licensing starts at 1.1.3.

### Role Isolation in 1.1.9

Version 1.1.9 plans stored SQL inside a temporary author-owned `SECURITY DEFINER` function when role isolation is needed. A function evaluated by the planner can no longer regain the runner's identity by resetting role or session authorization. The function is created and rolled back inside the read-only planning subtransaction. The author needs database `TEMP` permission when this frame is required; the runner needs authority to act as the author. Missing privileges produce a baseline error. This fixes the role-reset escape in 1.1.7/1.1.8 without turning stored SQL into untrusted input.

### 1.1.11 Compatibility and Dependencies

Version 1.1.11 refuses `CREATE EXTENSION` on PostgreSQL 18 and earlier because `pg_plan_advice` is available only on PostgreSQL 19. The PGXN META metadata treats `pg_plan_advice` as required and `pg_living_assertions` as optional for `watch()`. `sync_stash()` resolves `pg_stash_advice` in the installation schema, and reports a failed action when that companion extension is absent. The current SQL version is 1.1.12; use the supplied upgrade path and reconnect after replacing files.

### 1.1.10 Watch Privileges

Version 1.1.10 revokes `PUBLIC` execution of `plan_guard.watch()`. Grant it explicitly only to trusted operators that may register monitoring work. This does not remove the captured-author isolation, database TEMP or role-assumption requirements of 1.1.9.

### Current Compatibility

Version 1.1.12 updates documentation and tested compatibility without changing SQL objects. Upstream records PostgreSQL 19.0 coverage. The supplied 1.1.11-to-1.1.12 SQL update advances the extension version only; keep the earlier role and dependency requirements above.

### Upgrading to 1.2.0

Upstream 1.2.0 accepts parameterized statements in `capture()` and checks their generic plan in `verify()`. Capture the parameterized form used by the application when it uses prepared statements.

```sql
ALTER EXTENSION pg_plan_guard UPDATE TO '1.2.0';
```
