---
title: "Extensions"
description: "Detailed information for each PostgreSQL extension"
weight: 600
icon: fas fa-puzzle-piece
outputs:
  - HTML
---

The [extension list](/ext/list/) uses seven flags (`cbsLdtr`). The fourth flag, `L` (`need_load`), indicates that the extension needs an explicit `LOAD` or preloading through `shared_preload_libraries`. The fifth, `d` (`need_ddl`), means it requires `CREATE EXTENSION`. See the [PGEXT 1.11.2 schema](https://github.com/pgsty/pgext/blob/v1.11.2/db/schema.sql) for all fields.
