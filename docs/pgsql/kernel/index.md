# PG Kernels

> Compare PostgreSQL kernel features, manuals, and server versions on EL10 and Debian 13.

---

LLMS index: [llms.txt](/llms.txt)

---

Alongside native PostgreSQL, Pigsty v4.7 offers **13 kernels and solutions**. These comprise 10 forks plus Supabase, Citus, and DocumentDB. The table also lists externally managed clusters, custom offerings, and pilots. Check the [kernel mode](/docs/pgsql/config/kernel/) and [supported majors](/docs/concept/iac/configure/) before choosing a template.

| Kernel | Features | Versions · [SQL results](#versions) |
|:---|:---|:---|
| [**PostgreSQL**](#about-postgres) | Native kernel and extensions | [19.0](#postgres-19), [18.7](#postgres-18), [17.12](#postgres-17), [16.16](#postgres-16), [15.20](#postgres-15) |
| [**Supabase**](#about-supabase) | Backend as a service | Self-hosted v0.8.6 · [PG18 by default](#postgres-18) |
| [**Citus**](#about-citus) | Sharding and multi-tenancy | Extension 15.0.0, 14.4.1, 13.6.0 · [PostgreSQL](#postgres-19) |
| [**Mimus**](#about-mimus) | Multiple protocols and transparent encryption | [19.0.2](/docs/pgsql/kernel/mimus/) · [19.0.1 test results](#mimus) |
| [**Babelfish**](#about-babelfish) | SQL Server compatibility | [7.0.0-alpha1](#babelfish-19), [6.2.0](#babelfish), [5.7.0](#babelfish-17) |
| [**IvorySQL**](#about-ivorysql) | Oracle syntax and PL/SQL | [6.0](#ivorysql), [5.6](#ivorysql-18), [4.6](#ivorysql-17), [3.4](#ivorysql-16), [2.3](#ivorysql-15) |
| [**OpenHalo**](#about-openhalo) | MySQL protocol and dialect | [19.0.0](#openhalo), [1.0 (PG14)](#openhalo-14) |
| [**Percona**](#about-percona) | Table and WAL encryption | [19.0.1](#percona), [18.7.1](#percona-18) |
| [**DocumentDB**](#about-documentdb) | MongoDB protocol and BSON | Extension 1.2 · [PG18 by default](#postgres-18) |
| [**OrioleDB**](#about-orioledb) | UNDO and index-organized tables | 1.10.3 · [PG18](#orioledb), [PG17](#orioledb-17), [PG16](#orioledb-16) |
| [**PolarDB**](#about-polardb) | Shared storage | [17.12.1.0](#polardb) |
| [**Cloudberry**](#about-cloudberry) | MPP warehouse | [2.2.0-incubating](#cloudberry) |
| [**AgensGraph**](#about-agensgraph) | Property graphs and Cypher | [2.18.6.1](#agensgraph), [2.17.0](#agensgraph-17) |
| [**pgEdge**](#about-pgedge) | Spock multi-master replication | 5.0.15 · [PG19](#pgedge), [PG18](#pgedge-18), [PG17](#pgedge-17), [PG16](#pgedge-16), [PG15](#pgedge-15) |
| [**Greenplum**](#about-greenplum) | MPP warehouse monitoring | 6 (EL7), 7 (EL8) |
| [**PolarDB for Oracle**](#about-polardb-o) | Oracle compatibility | PG14 · custom deployment |
| [**Neon**](#about-neon) | Elastic compute and branching | Pigsty pilot |
| [**PostgresML**](#about-pgml) | SQL model training and inference | pgml 2.10.0 · [PostgreSQL 17](#postgres-17) |
{#catalog .full-width .kernel-matrix}

![PostgreSQL kernels in the Pigsty PGSQL Instances dashboard](/img/pigsty/pg-forks.webp)
{caption="The Kernel column identifies the distribution. Ver shows the PostgreSQL version reported by the instance."}

## Server versions {#versions}

The following `SELECT version();` results were collected on Rocky Linux 10.3 and Debian 13.8 on December 11, 2026. They cover 25 kernel packages across ten forks, plus native PostgreSQL 15–19. Each row gives the package revision and the complete server response for one architecture.

| Kernel / architecture | EL10 | Debian 13 |
|:---|:---|:---|
| <a id="mimus" href="#about-mimus">mimus-19</a> <small>x86_64</small> | <small>`19.0.1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-mimus">mimus-19</a> <small>ARM64</small> | <small>`19.0.1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="babelfish-19" href="#about-babelfish">babelfish-19</a> <small>x86_64</small> | <small>`7.0.0~alpha1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`7.0.0~alpha1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-babelfish">babelfish-19</a> <small>ARM64</small> | <small>`7.0.0~alpha1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`7.0.0~alpha1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="babelfish" href="#about-babelfish">babelfish-18</a> <small>x86_64</small> | <small>`6.2.0-3PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.2.0-3PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-babelfish">babelfish-18</a> <small>ARM64</small> | <small>`6.2.0-3PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.2.0-3PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="babelfish-17" href="#about-babelfish">babelfish-17</a> <small>x86_64</small> | <small>`5.7.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.7.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-babelfish">babelfish-17</a> <small>ARM64</small> | <small>`5.7.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.7.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql" href="#about-ivorysql">ivorysql-19</a> <small>x86_64</small> | <small>`6.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-19</a> <small>ARM64</small> | <small>`6.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-18" href="#about-ivorysql">ivorysql-18</a> <small>x86_64</small> | <small>`5.6-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.6-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-18</a> <small>ARM64</small> | <small>`5.6-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.6-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-17" href="#about-ivorysql">ivorysql-17</a> <small>x86_64</small> | <small>`4.6-1PGSTY.el10`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`4.6-1PGSTY~trixie`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-17</a> <small>ARM64</small> | <small>`4.6-1PGSTY.el10`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`4.6-1PGSTY~trixie`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-16" href="#about-ivorysql">ivorysql-16</a> <small>x86_64</small> | <small>`3.4-1PGSTY.el10`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`3.4-1PGSTY~trixie`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-16</a> <small>ARM64</small> | <small>`3.4-1PGSTY.el10`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`3.4-1PGSTY~trixie`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-15" href="#about-ivorysql">ivorysql-15</a> <small>x86_64</small> | <small>`2.3-1PGSTY.el10`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`2.3-1PGSTY~trixie`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-15</a> <small>ARM64</small> | <small>`2.3-1PGSTY.el10`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`2.3-1PGSTY~trixie`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="openhalo" href="#about-openhalo">openhalodb-19</a> <small>x86_64</small> | <small>`19.0.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-openhalo">openhalodb-19</a> <small>ARM64</small> | <small>`19.0.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="openhalo-14" href="#about-openhalo">openhalodb-14</a> <small>x86_64</small> | <small>`1.0-2PIGSTY.el10`</small><pre><code>openHalo 14.18 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`1.0-2PIGSTY~trixie`</small><pre><code>openHalo 14.18 on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-openhalo">openhalodb-14</a> <small>ARM64</small> | <small>`1.0-2PIGSTY.el10`</small><pre><code>openHalo 14.18 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`1.0-2PIGSTY~trixie`</small><pre><code>openHalo 14.18 on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="percona" href="#about-percona">pgtde-19</a> <small>x86_64</small> | <small>`19.0-4PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-4PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-percona">pgtde-19</a> <small>ARM64</small> | <small>`19.0-4PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-4PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="percona-18" href="#about-percona">pgtde-18</a> <small>x86_64</small> | <small>`18.7-4PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`18.7-4PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-percona">pgtde-18</a> <small>ARM64</small> | <small>`18.7-4PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`18.7-4PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="orioledb" href="#about-orioledb">orioledb-18</a> <small>x86_64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-orioledb">orioledb-18</a> <small>ARM64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="orioledb-17" href="#about-orioledb">orioledb-17</a> <small>x86_64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-orioledb">orioledb-17</a> <small>ARM64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="orioledb-16" href="#about-orioledb">orioledb-16</a> <small>x86_64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-orioledb">orioledb-16</a> <small>ARM64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="polardb" href="#about-polardb">polardb-17</a> <small>x86_64</small> | <small>`17.12.1.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on x86_64-linux-gnu, build 479fdbb0</code></pre> | <small>`17.12.1.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on x86_64-linux-gnu, build 479fdbb0</code></pre> |
| <a href="#about-polardb">polardb-17</a> <small>ARM64</small> | <small>`17.12.1.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on aarch64-linux-gnu, build 479fdbb0</code></pre> | <small>`17.12.1.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on aarch64-linux-gnu, build 479fdbb0</code></pre> |
| <a id="cloudberry" href="#about-cloudberry">cloudberry</a> <small>x86_64</small> | <small>`2.2.0-1PGSTY.el10`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit compiled on Nov  3 2026 00:00:00</code></pre> | <small>`2.2.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit compiled on Nov  3 2026 04:00:00</code></pre> |
| <a href="#about-cloudberry">cloudberry</a> <small>ARM64</small> | <small>`2.2.0-1PGSTY.el10`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit compiled on Nov  3 2026 00:00:00</code></pre> | <small>`2.2.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit compiled on Nov  3 2026 04:00:00</code></pre> |
| <a id="agensgraph" href="#about-agensgraph">agensgraph-18</a> <small>x86_64</small> | <small>`2.18.6.1-1PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.18.6.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-agensgraph">agensgraph-18</a> <small>ARM64</small> | <small>`2.18.6.1-1PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.18.6.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="agensgraph-17" href="#about-agensgraph">agensgraph-17</a> <small>x86_64</small> | <small>`2.17.0-1PIGSTY.el10`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.17.0-1PIGSTY~trixie`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-agensgraph">agensgraph-17</a> <small>ARM64</small> | <small>`2.17.0-1PIGSTY.el10`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.17.0-1PIGSTY~trixie`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge" href="#about-pgedge">pgedge-19</a> <small>x86_64</small> | <small>`19.0-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-19</a> <small>ARM64</small> | <small>`19.0-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-18" href="#about-pgedge">pgedge-18</a> <small>x86_64</small> | <small>`18.7-2PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`18.7-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-18</a> <small>ARM64</small> | <small>`18.7-2PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`18.7-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-17" href="#about-pgedge">pgedge-17</a> <small>x86_64</small> | <small>`17.12-3PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`17.12-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-17</a> <small>ARM64</small> | <small>`17.12-3PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`17.12-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-16" href="#about-pgedge">pgedge-16</a> <small>x86_64</small> | <small>`16.16-2PGSTY.el10`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`16.16-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-16</a> <small>ARM64</small> | <small>`16.16-2PGSTY.el10`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`16.16-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-15" href="#about-pgedge">pgedge-15</a> <small>x86_64</small> | <small>`15.20-2PGSTY.el10`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`15.20-2PGSTY~trixie`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-15</a> <small>ARM64</small> | <small>`15.20-2PGSTY.el10`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`15.20-2PGSTY~trixie`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-19" href="#about-postgres">PostgreSQL 19</a> <small>x86_64</small> | <small>`postgresql19-server 19.0-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 19.0 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-19 19.0-2.pgdg13+1`</small><pre><code>PostgreSQL 19.0 (Debian 19.0-2.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 19</a> <small>ARM64</small> | <small>`postgresql19-server 19.0-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 19.0 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-19 19.0-2.pgdg13+1`</small><pre><code>PostgreSQL 19.0 (Debian 19.0-2.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-18" href="#about-postgres">PostgreSQL 18</a> <small>x86_64</small> | <small>`postgresql18-server 18.7-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 18.7 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-18 18.7-1.pgdg13+5`</small><pre><code>PostgreSQL 18.7 (Debian 18.7-1.pgdg13+5) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 18</a> <small>ARM64</small> | <small>`postgresql18-server 18.7-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 18.7 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-18 18.7-1.pgdg13+5`</small><pre><code>PostgreSQL 18.7 (Debian 18.7-1.pgdg13+5) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-17" href="#about-postgres">PostgreSQL 17</a> <small>x86_64</small> | <small>`postgresql17-server 17.12-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 17.12 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-17 17.12-1.pgdg13+1`</small><pre><code>PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 17</a> <small>ARM64</small> | <small>`postgresql17-server 17.12-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 17.12 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-17 17.12-1.pgdg13+1`</small><pre><code>PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-16" href="#about-postgres">PostgreSQL 16</a> <small>x86_64</small> | <small>`postgresql16-server 16.16-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 16.16 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-16 16.16-1.pgdg13+1`</small><pre><code>PostgreSQL 16.16 (Debian 16.16-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 16</a> <small>ARM64</small> | <small>`postgresql16-server 16.16-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 16.16 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-16 16.16-1.pgdg13+1`</small><pre><code>PostgreSQL 16.16 (Debian 16.16-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-15" href="#about-postgres">PostgreSQL 15</a> <small>x86_64</small> | <small>`postgresql15-server 15.20-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 15.20 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-15 15.20-1.pgdg13+1`</small><pre><code>PostgreSQL 15.20 (Debian 15.20-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 15</a> <small>ARM64</small> | <small>`postgresql15-server 15.20-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 15.20 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-15 15.20-1.pgdg13+1`</small><pre><code>PostgreSQL 15.20 (Debian 15.20-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
{.full-width .matrix .kernel-versions}

## Kernels and manuals {#kernels}

Versioned manuals are also available from the [PostgreSQL documentation center](https://doc.pg.center/).

### PostgreSQL {#about-postgres}

Pigsty defaults to PostgreSQL 18.7. EL10 and Debian 13 offer PG15–19. The catalog lists 638 packaged extensions. The set available for a given server depends on the OS, architecture, and PostgreSQL major. [Deployment guide](/docs/pgsql/kernel/postgres/) · [PostgreSQL manual](https://pg.center/docs/)

### Supabase {#about-supabase}

Supabase adds authentication, a data API, realtime subscriptions, and object storage to PostgreSQL. The self-hosted template uses `self-hosted/v0.8.6` with PG18 by default and also supports PG15–17. PostgreSQL can be backed up and failed over independently of the application services. SQL `version()` reports the host PostgreSQL version. [Pigsty configuration](/docs/pgsql/kernel/supabase/) · [Self-hosting guide](/docs/app/supabase/)

### Citus {#about-citus}

Citus distributes tables across PostgreSQL workers by a distribution key. Co-locating a tenant’s data allows joins to run on one worker. PG17–19 use Citus 15.0.0, PG16 uses 14.4.1, and PG15 uses 13.6.0. Query `pg_extension` to find the installed Citus version. [Deployment guide](/docs/pgsql/kernel/citus/) · [Citus 15.0.0 manual](https://doc.pg.center/citus/v15/)

### Mimus {#about-mimus}

Mimus exposes several client protocols on one PG19 instance. The Pigsty template combines `pg_mysql` and `pg_tde` so a MySQL client can create an encrypted table and a PostgreSQL client can read the same data. [Deployment guide](/docs/pgsql/kernel/mimus/) · [Configuration template](/docs/conf/mimus/) · [Mimus manual](https://mimus.pgsty.com/docs/)

### Babelfish {#about-babelfish}

Babelfish accepts TDS connections and parses T-SQL. Applications can use SQL Server drivers on port 1433 or connect to the same instance over the PostgreSQL protocol. The `fork/mssql` template supports PG17 and PG18. The repository also carries the 7.0.0-alpha1 preview for PG19. [Deployment guide](/docs/pgsql/kernel/babelfish/) · [Babelfish 6.1.0 manual](https://doc.pg.center/babelfish/v6/)

### IvorySQL {#about-ivorysql}

IvorySQL provides an Oracle parser, compatibility functions, and the PL/iSQL procedural language. The Pigsty template serves PostgreSQL syntax on 5432 and Oracle syntax on 1521, both over the PostgreSQL wire protocol. The `fork/ivory` template supports PG18 and PG19. [Deployment guide](/docs/pgsql/kernel/ivorysql/) · [IvorySQL 6.0 manual](https://doc.pg.center/ivorysql/v6.0/)

### OpenHalo {#about-openhalo}

OpenHalo accepts MySQL connections and parses MySQL syntax. The current template uses PG19 and preloads `aux_mysql` 2.0. The older `openhalodb-14` package is version 1.0 and the server identifies itself as `openHalo 14.18`. [Deployment guide](/docs/pgsql/kernel/openhalo/) · [OpenHalo 19.0.0 manual](https://doc.pg.center/openhalo/v19.0/)

### Percona Server for PostgreSQL {#about-percona}

Percona’s kernel patches let `pg_tde` transparently encrypt tables and WAL. Applications read and write through ordinary SQL. The PG19 template uses Percona Server 19.0.1 and `pg_tde` 2.3. [Deployment guide](/docs/pgsql/kernel/percona/) · [pg_tde 2.3.0 manual](https://doc.pg.center/pg_tde/v2.3/)

### DocumentDB {#about-documentdb}

DocumentDB provides BSON document storage on PostgreSQL. FerretDB translates requests from MongoDB drivers. PostgreSQL handles transactions and persistence. The `fork/mongo` template supports PG16–19 and defaults to PG18. SQL `version()` reports the host PostgreSQL version. [Deployment guide](/docs/pgsql/kernel/documentdb/) · [DocumentDB 1.3.0 manual](https://doc.pg.center/documentdb/v1.3/)

### OrioleDB {#about-orioledb}

OrioleDB uses index-organized tables and stores older row versions in an UNDO log for update-intensive OLTP workloads. It also supports S3 storage. All three packages for PG16, PG17, and PG18 include OrioleDB 1.10.3. [Deployment guide](/docs/pgsql/kernel/orioledb/) · [OrioleDB 1.10.3 manual](https://doc.pg.center/orioledb/v1.10/)

### PolarDB for PostgreSQL {#about-polardb}

PolarDB lets multiple compute nodes access shared storage and uses standard PostgreSQL drivers. The `fork/polar` template selects PG17 and includes WAL archiving and backups for local storage. The tested package reports build `479fdbb0`. [Deployment guide](/docs/pgsql/kernel/polardb/) · [PolarDB 17.12.1.0 manual](https://doc.pg.center/polardb/v17/)

### Apache Cloudberry {#about-cloudberry}

Cloudberry follows the Greenplum MPP architecture. A coordinator schedules queries and segments scan and aggregate data in parallel. Pigsty provides packages and node management. Upstream tools initialize and expand the cluster. The version above was queried on the coordinator in utility mode. [Management guide](/docs/pgsql/kernel/cloudberry/) · [Cloudberry 2.2.0-incubating manual](https://doc.pg.center/cloudberry/v2.2/)

### AgensGraph {#about-agensgraph}

AgensGraph adds vertices, edges, and property graphs to PostgreSQL. A query can traverse related accounts in openCypher and join the results to a business table in SQL. Applications can use PostgreSQL drivers and connection pools. [Deployment guide](/docs/pgsql/kernel/agensgraph/) · [AgensGraph 2.18.6.1 manual](https://doc.pg.center/agensgraph/v2.18/)

### pgEdge {#about-pgedge}

pgEdge bundles Spock logical replication for writes at multiple sites. A multi-master deployment needs a replication scope and a conflict policy. The 5.0.15 in `version()` identifies Spock. The `fork/pgedge` template defaults to PG18 and supports PG15–19, up to PG18 on EL8. [Deployment guide](/docs/pgsql/kernel/pgedge/) · [Spock 5.0.15 manual](https://doc.pg.center/pgedge/v5.0/)

### Greenplum {#about-greenplum}

Greenplum runs analytical queries in parallel across segments. Historical packages cover Greenplum 6 on EL7 and Greenplum 7 on EL8. Pigsty can monitor the hosts of an existing cluster. Database metrics require version-specific configuration. [Manage Greenplum hosts](/docs/pgsql/kernel/greenplum/)

### PolarDB for Oracle {#about-polardb-o}

Alibaba Cloud’s PolarDB for Oracle adds Oracle compatibility to PolarDB. Pigsty’s custom deployment guide covers a PG14-based version and its extensions. [PolarDB for Oracle deployment](/docs/pgsql/kernel/polardb-o/)

### Neon {#about-neon}

Neon separates compute and storage, supports database branches, and can scale idle compute to zero. Pigsty documents self-hosted Neon as a pilot for elastic compute and test branches. [Neon pilot](/docs/pgsql/kernel/neon/)

### PostgresML {#about-pgml}

PostgresML uses the `pgml` extension for model training, inference, and vector generation through SQL. Pigsty’s historical deployment guide covers CPU and CUDA installations for PG15–17. Upstream maintenance has ended. [Deployment guide](/docs/pgsql/kernel/pgml/) · [Extension versions and packages](/ext/e/pgml/)

## Query an instance {#extensions}

Citus, DocumentDB, and PostgresML run as extensions. Query the server version and the versions installed in the current database separately.

```sql
SELECT version();
SELECT extname, extversion FROM pg_extension ORDER BY extname;
```

The following queries show how many extensions are available to install and the default version supplied by each package.

```sql
SELECT count(*) FROM pg_available_extensions;
SELECT name, default_version, installed_version
FROM pg_available_extensions ORDER BY name;
```

---

Section pages:

- [PostgreSQL](/docs/pgsql/kernel/postgres/): Vanilla PostgreSQL with access to Pigsty’s catalog of 638 packaged extensions
- [Supabase](/docs/pgsql/kernel/supabase/): How to self-host Supabase with Pigsty, deploy an open-source Firebase alternative with a complete backend stack in one click.
- [Citus](/docs/pgsql/kernel/citus/): Deploy high-availability Citus clusters with Pigsty. Scale PostgreSQL across shards and accelerate OLTP/OLAP queries.
- [Babelfish](/docs/pgsql/kernel/babelfish/): Use Babelfish (PG17/18) in Pigsty to provide SQL Server protocol/T-SQL compatibility.
- [IvorySQL](/docs/pgsql/kernel/ivorysql/): Use HighGo's open-source IvorySQL kernel to achieve Oracle syntax/PLSQL compatibility based on PostgreSQL clusters.
- [PolarDB PG](/docs/pgsql/kernel/polardb/): Using Alibaba Cloud's open-source PolarDB for PostgreSQL kernel to provide domestic innovation qualification support, with Oracle RAC-like user experience.
- [PolarDB Oracle](/docs/pgsql/kernel/polardb-o/): Using Alibaba Cloud's commercial PolarDB for Oracle kernel (closed source, PG14, only available in special enterprise edition customization)
- [Percona](/docs/pgsql/kernel/percona/): Percona Postgres distribution with TDE transparent encryption support
- [PostgresML](/docs/pgsql/kernel/pgml/): How to deploy PostgresML with Pigsty: ML, training, inference, Embedding, RAG inside DB.
- [openHalo](/docs/pgsql/kernel/openhalo/): MySQL wire-protocol compatibility on PostgreSQL 19
- [Greenplum](/docs/pgsql/kernel/greenplum/): Historical Greenplum packages and monitoring existing MPP warehouses in Pigsty v4.7.
- [OrioleDB](/docs/pgsql/kernel/orioledb/): Next-generation OLTP engine for PostgreSQL
- [Cloudberry](/docs/pgsql/kernel/cloudberry/): Install Cloudberry packages, manage hosts, and monitor an existing coordinator with Pigsty.
- [Neon](/docs/pgsql/kernel/neon/): Use Neon's open-source Serverless PostgreSQL kernel to build flexible, scale-to-zero, forkable PG services.
- [AgensGraph](/docs/pgsql/kernel/agensgraph/): Use the AgensGraph (PG18) graph database kernel in Pigsty to get property graph and Cypher/SQL hybrid query capabilities within the PostgreSQL ecosystem.
- [pgEdge](/docs/pgsql/kernel/pgedge/): Use the pgEdge kernel in Pigsty to build distributed PostgreSQL for edge scenarios on top of Spock multi-master logical replication.
- [DocumentDB](/docs/pgsql/kernel/documentdb/): DocumentDB and FerretDB provide MongoDB wire-protocol compatibility
- [Mimus](/docs/pgsql/kernel/mimus/): Deploy Mimus 19 in Pigsty, identify the running PostgreSQL kernel, and enable MySQL access and transparent data encryption.
