# Extensions

> Use PostgreSQL extensions with Pigsty

---

LLMS index: [llms.txt](/llms.txt)

---

Pigsty’s [**packaged extension catalog**](/ext/list/) covers 638 extensions in 16 categories, including time series, geospatial data, vectors, full-text search and analytics. PostgreSQL contrib supplies 73 extensions. The rest come from 467 independent package families. A single package can contain multiple extensions.

[PGEXT 1.12.0](https://github.com/pgsty/pgext/releases/tag/v1.12.0) lists 630 extensions for PG 18 and 565 for PG 19. Check your [OS and architecture](/ext/os/) and the [package matrix](https://pgext.cloud/matrix) for your PostgreSQL major. Run `pig ext avail` to see which packages are available on this platform.

[PIG 1.15.0](https://pig.pgsty.com/release/pig-1.15.0/) bundles 638 catalog entries, including the new [`kyber` 0.3.0](https://doc.pgext.cloud/e/kyber/). Back up any local catalog edits before running `pig ext reload` to refresh a cached copy.

`pig install` uses the PostgreSQL major you specify or detects an existing installation. On a fresh host it defaults to PG 19. EL 8 and Babelfish cap automatic selection at PG 18. For a PG 18 cluster, [select the major explicitly](https://pig.pgsty.com/ext/#select-a-postgresql-installation) with `pig install pgvector -v 18`.

To use extensions in Pigsty, complete four steps: [**Download**](/docs/pgsql/ext/download/), [**Install**](/docs/pgsql/ext/install/), [**Config/Load**](/docs/pgsql/ext/config/), and [**Create**](/docs/pgsql/ext/create/).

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

---

Section pages:

- [Quick Start](/docs/pgsql/ext/start/): Four-step process overview for using extensions
- [Introduction](/docs/pgsql/ext/intro/): Core concepts of PostgreSQL extensions and the Pigsty extension ecosystem
- [Packages](/docs/pgsql/ext/pkg/): Extension package aliases and category naming conventions
- [Download](/docs/pgsql/ext/download/): Download extension packages to the local software repository
- [Install](/docs/pgsql/ext/install/): Install extension packages on cluster nodes
- [Config](/docs/pgsql/ext/config/): Preload extension libraries and configure extension parameters
- [Create](/docs/pgsql/ext/create/): Create and enable extensions in databases
- [Update](/docs/pgsql/ext/update/): Upgrade PostgreSQL extension versions
- [Remove](/docs/pgsql/ext/remove/): Uninstall PostgreSQL extensions
- [Default Extensions](/docs/pgsql/ext/extension/): PostgreSQL extensions installed by default in Pigsty
- [Repository](/docs/pgsql/ext/repo/): Pigsty extension software repository configuration
