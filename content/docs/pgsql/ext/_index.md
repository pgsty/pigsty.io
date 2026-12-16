---
title: Extensions
weight: 2100
description: Use PostgreSQL extensions with Pigsty
icon: fas fa-puzzle-piece
module: [PGSQL]
categories: [Reference]
---

Pigsty provides [**{{< param pgext_count >}} packaged extensions**](/ext/list) that are ready to use.
The extensions cover 16 major categories, including time-series, geospatial, vector, full-text search, analytics, and feature enhancements. PostgreSQL contrib supplies 73 extensions. The rest come from 466 independent package families. A single package can contain multiple extensions.

PGEXT 1.11.2 lists 629 extensions for PG18 and 563 for PG19. Check your [OS and architecture](/ext/os/) and the [package matrix](https://pgext.cloud/matrix) for your PostgreSQL major before installing.

The standalone [PIG 1.14.1](https://pig.pgsty.com/release/pig-1.14.1/) release bundles the same 637 packaged entries. It adds `pg_pinecone` 0.15.0 for PG17–19, with `vector` as a dependency. Back up any local catalog edits before running `pig ext reload` to refresh a cached copy. Run `pig ext avail` to see the packages available on this platform.

To use extensions in Pigsty, complete four steps: [**Download**](/docs/pgsql/ext/download), [**Install**](/docs/pgsql/ext/install), [**Config/Load**](/docs/pgsql/ext/config), and [**Create**](/docs/pgsql/ext/create).

```yaml
pg-meta:
  hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
  vars:
    pg_cluster: pg-meta
    pg_databases:
      - name: meta
        extensions: [ postgis, timescaledb, vector ]   # Create: Create extensions in database
    pg_libs: 'timescaledb, pg_stat_statements, auto_explain' # Config: Preload extension libraries
    pg_extensions: [ postgis, timescaledb, pgvector ]  # Install: Install extension packages
```

![Pigsty PostgreSQL extension ecosystem](/img/pigsty/ecosystem.png)
