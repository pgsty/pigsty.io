---
title: "pg_agent_gate"
linkTitle: "pg_agent_gate"
description: "SQL proposal, verification and execution gate with human approval for agent roles."
weight: 7470
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Manuelreyesbravo/pg_agent_gate">
    <div class="ext-card__kicker">Repository</div>
    <div class="ext-card__title">Manuelreyesbravo/pg_agent_gate</div>
    <div class="ext-card__desc">https://github.com/Manuelreyesbravo/pg_agent_gate</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.io/ext/src/pg_agent_gate-0.4.5.tar.gz">
    <div class="ext-card__kicker">Source</div>
    <div class="ext-card__title">pg_agent_gate-0.4.5.tar.gz</div>
    <div class="ext-card__desc">pg_agent_gate-0.4.5.tar.gz</div>
  </a>
</div>


---------

## Overview

| **Package** | **Version** | **Category** | **License** | **Language** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_agent_gate`**](/ext/e/pg_agent_gate) | `0.4.5` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **Extension** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **Schema** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7470  | [**`pg_agent_gate`**](/ext/e/pg_agent_gate) | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--yes">Yes</span> | <span class="ext-flag ext-flag--no">No</span> | <span class="ext-flag ext-flag--no">No</span> | `agent_gate` |
{.ext-table .wide .expand}

| **Related** | [`pg_living_assertions`](/ext/e/pg_living_assertions) [`pg_policy`](/ext/e/pg_policy) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Preload before agent statements. Requires READ COMMITTED. Trusted code and external effects remain outside the sandbox.


## Version

| Type | Repo | Version | PG Ver | Package | Deps |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.5` | {{< pgvers "19,18" >}} | `pg_agent_gate` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.5` | {{< pgvers "19,18" >}} | `pg_agent_gate_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.4.5` | {{< pgvers "19,18" >}} | `postgresql-$v-pg-agent-gate` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 0.4.5 1 | AVAIL PIGSTY 0.4.5 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_agent_gate_19 pg_agent_gate_19-0.4.5-1PGSTY.el9.x86_64.rpm pigsty 0.4.5 492.1KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_agent_gate_19-0.4.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_agent_gate_19 pg_agent_gate_19-0.4.5-1PGSTY.el9.aarch64.rpm pigsty 0.4.5 470.4KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_agent_gate_19-0.4.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_agent_gate_19 pg_agent_gate_19-0.4.5-1PGSTY.el10.x86_64.rpm pigsty 0.4.5 492.4KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_agent_gate_19-0.4.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_agent_gate_19 pg_agent_gate_19-0.4.5-1PGSTY.el10.aarch64.rpm pigsty 0.4.5 471.5KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_agent_gate_19-0.4.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~bookworm_amd64.deb pigsty 0.4.5 421.7KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~bookworm_arm64.deb pigsty 0.4.5 373.8KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~trixie_amd64.deb pigsty 0.4.5 421.8KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~trixie_arm64.deb pigsty 0.4.5 375.3KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~jammy_amd64.deb pigsty 0.4.5 428.8KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~jammy_arm64.deb pigsty 0.4.5 404.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~noble_amd64.deb pigsty 0.4.5 423.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~noble_arm64.deb pigsty 0.4.5 399.4KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~resolute_amd64.deb pigsty 0.4.5 422.3KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-agent-gate postgresql-19-pg-agent-gate_0.4.5-1PGSTY~resolute_arm64.deb pigsty 0.4.5 399.2KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-agent-gate/postgresql-19-pg-agent-gate_0.4.5-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_agent_gate_18 pg_agent_gate_18-0.4.5-1PGSTY.el8.x86_64.rpm pigsty 0.4.5 487.4KiB https://repo.pigsty.io/yum/pgsql/el8.x86_64/pg_agent_gate_18-0.4.5-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_agent_gate_18 pg_agent_gate_18-0.4.5-1PGSTY.el8.aarch64.rpm pigsty 0.4.5 442.4KiB https://repo.pigsty.io/yum/pgsql/el8.aarch64/pg_agent_gate_18-0.4.5-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_agent_gate_18 pg_agent_gate_18-0.4.5-1PGSTY.el9.x86_64.rpm pigsty 0.4.5 488.4KiB https://repo.pigsty.io/yum/pgsql/el9.x86_64/pg_agent_gate_18-0.4.5-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_agent_gate_18 pg_agent_gate_18-0.4.5-1PGSTY.el9.aarch64.rpm pigsty 0.4.5 466.9KiB https://repo.pigsty.io/yum/pgsql/el9.aarch64/pg_agent_gate_18-0.4.5-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_agent_gate_18 pg_agent_gate_18-0.4.5-1PGSTY.el10.x86_64.rpm pigsty 0.4.5 489.0KiB https://repo.pigsty.io/yum/pgsql/el10.x86_64/pg_agent_gate_18-0.4.5-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_agent_gate_18 pg_agent_gate_18-0.4.5-1PGSTY.el10.aarch64.rpm pigsty 0.4.5 467.2KiB https://repo.pigsty.io/yum/pgsql/el10.aarch64/pg_agent_gate_18-0.4.5-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~bookworm_amd64.deb pigsty 0.4.5 421.4KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~bookworm_arm64.deb pigsty 0.4.5 375.1KiB https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~trixie_amd64.deb pigsty 0.4.5 421.6KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~trixie_arm64.deb pigsty 0.4.5 375.1KiB https://repo.pigsty.io/apt/pgsql/trixie/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~jammy_amd64.deb pigsty 0.4.5 454.1KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~jammy_arm64.deb pigsty 0.4.5 430.4KiB https://repo.pigsty.io/apt/pgsql/jammy/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~noble_amd64.deb pigsty 0.4.5 448.7KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~noble_arm64.deb pigsty 0.4.5 425.2KiB https://repo.pigsty.io/apt/pgsql/noble/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~resolute_amd64.deb pigsty 0.4.5 448.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-agent-gate postgresql-18-pg-agent-gate_0.4.5-1PGSTY~resolute_arm64.deb pigsty 0.4.5 424.0KiB https://repo.pigsty.io/apt/pgsql/resolute/pool/main/p/pg-agent-gate/postgresql-18-pg-agent-gate_0.4.5-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## Build

You can build the RPM / DEB packages for `pg_agent_gate` using `pig build`:

```bash
pig build pkg pg_agent_gate         # build RPM / DEB packages
```


## Install

You can install `pg_agent_gate` directly. First, make sure the [**PGDG**](/docs/repo/pgdg) and [**PIGSTY**](/docs/repo/pgsql) repositories are added and enabled:

```bash
pig repo add pgsql -u          # Add repo and update cache
```

Install the extension using [**pig**](https://pig.pgsty.com) or `apt/yum/dnf`:

```bash {tab="Install" group="extension-install" value="install"}
pig install pg_agent_gate
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_agent_gate -v 19  # PG 19
pig ext install -y pg_agent_gate -v 18  # PG 18
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_agent_gate_19       # PG 19
dnf install -y pg_agent_gate_18       # PG 18
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-agent-gate   # PG 19
apt install -y postgresql-18-pg-agent-gate   # PG 18
```


**Preload**:

```ini
shared_preload_libraries = 'pg_agent_gate'
```


**Create Extension**:

```sql
CREATE EXTENSION "pg_agent_gate";
```

## Usage

Sources:

- [CHANGELOG 0.4.5](https://github.com/Manuelreyesbravo/pg_agent_gate/blob/v0.4.5/CHANGELOG.md)
- [pg_agent_gate--0.4.4--0.4.5.sql](https://github.com/Manuelreyesbravo/pg_agent_gate/blob/v0.4.5/sql/pg_agent_gate--0.4.4--0.4.5.sql)
- [README](https://github.com/Manuelreyesbravo/pg_agent_gate/blob/v0.4.4/README.md)
- [Control](https://github.com/Manuelreyesbravo/pg_agent_gate/blob/v0.4.4/pg_agent_gate.control)
- [CHANGELOG](https://github.com/Manuelreyesbravo/pg_agent_gate/blob/v0.4.4/CHANGELOG.md)
- [SQL upgrade](https://github.com/Manuelreyesbravo/pg_agent_gate/blob/v0.4.4/sql/pg_agent_gate--0.4.1--0.4.3.sql)

`pg_agent_gate` 0.4.4 routes registered agent roles through proposals, checks, dry runs and guarded execution on PostgreSQL 18/19, with optional human approval before commit. The library must be loaded before the first agent statement, through shared preload or a role-level session preload followed by reconnection.

### Core Workflow

```sql
CREATE EXTENSION pg_agent_gate;
```

```sql
SELECT agent_gate.whoami();
SELECT agent_gate.discover('customers');
SELECT agent_gate.propose('SELECT 1', 'Check connectivity');
```

### Operational Boundaries

Install as a superuser and register ordinary roles with narrow table privileges, row limits and a DDL allow-list. The API includes `agent_gate.whoami`, `agent_gate.discover`, `agent_gate.propose`, `agent_gate.dry_run`, `agent_gate.commit` and `agent_gate.acts`. Verbs require READ COMMITTED. Proposal-time session settings are checked again before dry-run/commit, and reads that invoke known state-changing built-ins are rejected. Re-registering a name does not inherit old proposals. `agent_gate.max_proposal_bytes` and `agent_gate.max_intent_bytes` bound input sizes. Existing duplicate committed proposals can block the upgrade and require inspection. Optional bound checks use `pg_living_assertions`. Rollback cannot undo every sequence or external effect; existing privileged code must remain trusted. The server log can contain literal SQL. Attempt records participate in the outer transaction, and the default fast durability mode can lose recent records on a crash.

### Human Approval

Set `p_requires_approval` when calling `agent_gate.register_agent` to require consent for that agent's proposals. A member of `agent_gate_approver` records consent with `agent_gate.approve`; the agent then commits its own proposal. Approval executes no SQL and does not bypass row limits, assertions or commit-time checks. The agent cannot approve itself, and `propose_and_commit` cannot bypass the approval requirement.

The fixed `agent_gate_internal` schema stores proposals, executions and approvals; agents do not access those tables directly. The execution record identifies the approver in `approved_by`.

### Write Budgets and Role Membership

Version 0.4.0 introduced a default cumulative write budget: the agent's per-statement row limit per hour. `agent_gate.set_budget` changes the allowance/window; `agent_gate.reset_budget` starts a new allowance without rewriting the record. Kept writes count actual row effects, including cascades and triggers; concurrent commits serialize the budget check.

Agent roles must have no members. Registration refuses such roles, and upgrades warn about existing memberships that an administrator must revoke. Connect each agent as its own login; a broker must not switch into the agent role.

### Function and Session Checks in 0.4.3

The 0.4.3 library judges hidden function calls when they execute, including type support functions, aggregates, defaults and constraints. It rejects SQL passed as text to known execution functions, agent-alterable functions, protected-context changes and unaccounted state changes. DDL row effects also count toward row limits. These checks deliberately reject some statements that ordinary PostgreSQL roles can execute.

Protected context includes role identity, row-security settings, search path and unregistered custom application parameters. A changed context causes refusal rather than automatic reset. Native code attached to agent-owned objects is restricted. Optional `pg_living_assertions` 0.5.5 can leak context and cause refusals; 0.5.6 fixes that issue. Keep agent-controlled schemas out of other users' search paths, since DDL can create code that later runs under their rights.

### Library and SQL Upgrades

After replacing the library, restart or reconnect all processes that preload it, then update each database:

```sql
ALTER EXTENSION pg_agent_gate UPDATE TO '0.4.4';
```

The 0.4.1 to 0.4.3 migration changes no schema objects. Older upgrade paths still add budget and approval objects; inspect existing agents' budgets after upgrading. Version 0.4.2 was not released separately. Superusers, the operating system and trusted DBA code remain outside this boundary; an authorized statement can still violate human intent.

### Version 0.4.4

Release 0.4.4 changes the recorded version without changing the 0.4.3 library behavior or SQL objects. Its release review qualifies PostgreSQL 18.7 and 19.0. The protection against later role membership changes requires `shared_preload_libraries`; role-level session preload alone does not enforce that guarantee across other sessions.

### Upgrading to 0.4.5

Upstream 0.4.5 fixes enforcement of agent privileges across sessions and accounting for write budgets. After installing the new library, restart PostgreSQL if it is in `shared_preload_libraries`, then apply the SQL update in each database. Review maintenance jobs that run functions owned by an agent role.

```sql
ALTER EXTENSION pg_agent_gate UPDATE TO '0.4.5';
```
