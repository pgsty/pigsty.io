---
title: fat
weight: 240
description: Single-node Feature-All-Test template with a local cache of PostgreSQL 15–18 server and extension packages.
icon: fa-solid fa-database
categories: [Reference]
---

`fat` is Pigsty's **Feature-All-Test** template. It installs the extension package groups for the selected PostgreSQL major on one node and caches server and extension packages for PostgreSQL 15, 16, 17, and 18 in a local repository.

Use this configuration for testing and development. It provides a complete software package cache and supports tests of all extensions.


--------

## Overview

The default cache covers PG15–18. Selecting `./configure -c fat -v 19` also caches PG19 and its extensions.

- Config Name: `fat`
- Node Count: Single node
- Description: Installs extension packages on one node and builds a local repository for PostgreSQL 15–18
- OS Distro: `el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`
- Related: [`meta`](/docs/conf/meta/), [`slim`](/docs/conf/slim/), [`rich`](/docs/conf/rich/)

Usage:

```bash
./configure -c fat [-i <primary_ip>]
```

`-v` selects the local PostgreSQL major. The default is PG18. Choose PG15–19, up to PG18 on EL8. `repo_packages` keeps PG15–18 in the cache. When you select PG19, `repo_extra_packages` adds its server and extension packages.

```bash
./configure -c fat -v 16   # Use PostgreSQL 16
```


--------

## Content

Source: [`pigsty/conf/fat.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fat.yml)

{{< include file="yaml/fat.yml" code=true lang="yaml" >}}


--------

## Explanation

The `fat` template provides a **full-featured test configuration**. Use it to test completeness and build offline packages.

**Key Features**:
- **All Extensions**: Installs the extension package groups for the selected PostgreSQL major
- **Multi-version Repository**: Caches server and extension packages for PostgreSQL 15–18
- **Complete Component Stack**: Includes Silo backup, Docker applications, VIP, etc.
- **Enterprise Components**: Includes Kafka, PolarDB, IvorySQL, TigerBeetle, etc.

**Repository Contents**:

| Category | Description |
|:--|:--|
| PostgreSQL 15–18 | Server and extension package groups for all four major versions |
| Extension Categories | `time`, `gis`, `rag`, `fts`, `olap`, `feat`, `lang`, `type`, `util`, `func`, `admin`, `stat`, `sec`, `fdw`, `sim`, `etl` |
| Enterprise Components | `kafka-stack`, Java Runtime, Sealos, TigerBeetle |
| Database Kernels | PolarDB 17, IvorySQL 6.0 (PG19), and IvorySQL 5.6 (PG18 with contrib) |

**Differences from rich**:
- `fat` caches PG15–18 by default and adds PG19 when selected. `rich` caches only the selected major.
- `fat` contains additional enterprise components (Kafka, PolarDB, IvorySQL, etc.)
- `fat` requires larger disk space and longer build time

**Use Cases**:
- Pigsty development testing and feature validation
- Building complete multi-version offline software packages
- Testing all extension compatibility scenarios
- Enterprise environments pre-caching all software packages

**Notes**:
- Requires large disk space (100GB+ recommended) for storing all packages
- Building local software repository requires longer time
- Some extensions unavailable on ARM64 architecture
- The default passwords are examples. Change them before production use.
