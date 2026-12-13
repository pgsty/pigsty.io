---
title: pgedge
weight: 460
description: pgEdge kernel template for distributed multi-master PostgreSQL in edge scenarios
icon: fa-solid fa-network-wired
categories: [Reference]
---

The `pgedge` template (`conf/fork/pgedge.yml`, selected with `-c pgedge` or `-c fork/pgedge`) replaces native PostgreSQL with pgEdge, which provides distributed and multi-master replication for edge deployments.

For the full guide, see: **[pgEdge kernel guide](/docs/pgsql/kernel/pgedge/)**. For kernel differences and version references, see the [PGSQL kernel overview](/docs/pgsql/kernel/).


--------

## Overview

- Config name: `pgedge` (explicit path: `fork/pgedge`)
- Node count: Single node
- Description: pgEdge (PG18) distributed kernel template
- Supported OS: `el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`; PG18 packages are available for both RPM and DEB platforms.
- Supported arch: `x86_64`, `aarch64`
- Related templates: [`meta`](/docs/conf/meta/), [`pgsql`](/docs/conf/pgsql/)

Enable with:

```bash
./configure -c pgedge [-i <primary_ip>]
```


--------

## Template Content

Source: [`pigsty/conf/fork/pgedge.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgedge.yml)

{{< include file="yaml/fork/pgedge.yml" code=true lang="yaml" >}}

--------

## Notes

The `pgedge` template enables `pg_mode: pgedge` in `pg-meta`. It pre-installs pgEdge core extensions for logical replication and edge distribution.

**Key features**:

- `pgedge` supports PG15–19 and defaults to PG18. EL8 supports up to PG18. Use `./configure -c pgedge -v 19` to select PG19.
- The `pgedge-$v` kernel package includes `spock`, `snowflake`, and `lolor`. The template creates these extensions in the `meta` database by default.
- Preloads [`spock`](/ext/e/spock/) and [`lolor`](/ext/e/lolor/) for multi-master setup readiness
- Keeps Pigsty standard backup, monitoring, and operations workflow

**Typical use cases**:

- Multi-region edge deployment with nearby writes
- Multi-master logical replication with conflict handling
- Single-node validation before distributed rollout

**Caveats**:

- Use the current template to validate the kernel on one node. For production multi-master deployment, explicitly plan the topology and replication strategy.
- Default is `pg_version: 18`; keep consistent with target cluster versions
- Evaluate latency and conflict policy before cross-region replication
