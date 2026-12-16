---
title: Extensions
weight: 2100
description: Use PostgreSQL extensions with Pigsty
icon: fas fa-puzzle-piece
module: [PGSQL]
categories: [Reference]
---

The catalog bundled with [PIG 1.14.1](https://pig.pgsty.com/release/pig-1.14.1/) contains **637** entries. Of these, **629** list PG18 support and **563** list PG19 support. The new `pg_pinecone` 0.15.0 entry requires `vector` and supports PG17–19. Use `pig ext avail` to check availability for your OS and architecture.

Browse the [extension directory](/ext/list/) by category. One package can provide several extensions.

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
