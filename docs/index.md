# Pigsty Docs v4.7

LLMS index: [llms.txt](/llms.txt)

---

"<strong>P</strong>ostgreSQL <strong>I</strong>n <strong>G</strong>reat <strong>STY</strong>le": <strong>P</strong>ostgres, <strong>I</strong>nfras, <strong>G</strong>raphics, <strong>S</strong>ervice, <strong>T</strong>oolbox, it's all <strong>Y</strong>ours.

—— Battery-Included, Local-First **PostgreSQL** Distribution as a Free & Open-Source **RDS** Alternative

**Free \& Open Source** **Local First** **Production Ready**

> [GitHub](https://github.com/pgsty/pigsty) | [Demo](https://demo.pigsty.io) | [Blog](/blog/) | [Discuss](https://github.com/pgsty/pigsty/discussions) | [Discord](https://discord.gg/j5pG8qfKxU) | [DeepWiki](https://deepwiki.com/pgsty/pigsty) | [Roadmap](https://github.com/users/Vonng/projects/2/views/3) | [Chinese Docs](https://pigsty.cc/docs/)

Press ⌘ + K on macOS, or Ctrl + K, to open local search and the command palette from anywhere.

## Version Scope

This manual covers the **Pigsty v4.7**. The default is PostgreSQL 18 with 18.7 as the baseline. The selected repository supplies the minor version. Native PostgreSQL supports PG15–19, up to PG18 on EL8.

`/get` defaults to the latest stable release, [v4.7.0](https://github.com/pgsty/pigsty/releases/tag/v4.7.0). The commands below pin it with `-s v4.7.0`. For a Git checkout, see [manual installation](/docs/deploy/install/#source-v47). For existing deployments, read the [upgrade notes](/docs/about/release/#v470-upgrade).

- [12 modules](/docs/ref/module/) expose [406 public parameters](/docs/ref/param/). [32 top-level playbooks](/docs/ref/playbook/) cover deployment, operations, and utilities.
- Git contains [54 independent inventory templates](/docs/conf/). The standard source archive has 53 because it excludes `build/oss`. `app/supa` is an alias for `supabase`.
- [Monitoring](/docs/concept/monitor/) includes 68 dashboards, 791 recording rules, and 81 alerting rules.

## Getting Started

Learn Pigsty in four steps: read about the project, understand the concepts, try a single-node installation, and deploy to production.


- [About](/docs/about/) — Everything about the Pigsty project itself: features, history, license, privacy policy, and community news. [Features](/docs/about/feature/) [History](/docs/about/history/) [Events](/docs/about/event/) [Community](/docs/about/community/) [License](/docs/about/license/) [Subscription](/docs/about/service/)
- [Concept](/docs/concept/) — Understand Pigsty's architecture and design philosophy: high availability, backup & recovery, security and compliance. [Architecture](/docs/concept/arch/) [Cluster Model](/docs/concept/model/) [Monitoring](/docs/concept/monitor/) [IaC](/docs/concept/iac/) [HA](/docs/concept/ha/) [PITR](/docs/concept/pitr/) [Service Access](/docs/pgsql/misc/svc/) [Security](/docs/concept/sec/)
- [Setup](/docs/setup/) — Install Pigsty on one node on your laptop or cloud server. Then access the database services and web UI. [Install](/docs/setup/install/) [Offline Install](/docs/setup/offline/) [Configuration](/docs/setup/config/) [Playbooks](/docs/setup/playbook/) [Web UI](/docs/setup/webui/) [FAQ](/docs/pgsql/faq/)
- [Deploy](/docs/deploy/) — Plan and prepare a multi-node, high-availability Pigsty deployment. Then deploy it to production. [Planning](/docs/deploy/planning/) [Preparation](/docs/deploy/prepare/) [Production](/docs/deploy/install/) [Sandbox](/docs/deploy/sandbox/) [Vagrant](/docs/deploy/vagrant/) [OpenTofu](/docs/deploy/terraform/)


## Install

[**Get Started**](/docs/setup/install/): [**Prepare**](/docs/deploy/prepare/) a node with a fresh [**Linux**](/docs/ref/linux/) installation. Run these commands as a user with passwordless `ssh` and `sudo` privileges:

```bash {title="Terminal" copy="all" label="Pigsty Quick Install"}
curl -fsSL https://repo.pigsty.io/get | bash -s v4.7.0   # download the Pigsty source
cd ~/pigsty      # enter source dir
./configure -g   # generate an inventory and random passwords for a fresh installation
./deploy.yml     # run installation
```

[**Download**](/docs/setup/install/#install), [**Configure**](/docs/setup/install/#configure), and [**Deploy**](/docs/setup/install/#deploy) Pigsty. Installation takes minutes. You can [**add more nodes**](/docs/deploy/install/) and database clusters later.

Connect to [PostgreSQL](/docs/pgsql/service/) on port `5432` or open Grafana at `/ui/` in the [Web UI](/docs/setup/webui/). The default user is `admin`. Find the password under `grafana_admin_password` in the inventory.

Alongside native PostgreSQL, Pigsty offers [**13 kernels and solutions**](/docs/pgsql/kernel/), including [**Citus**](/docs/pgsql/kernel/citus/), [**Supabase**](/docs/pgsql/kernel/supabase/), [**Mimus**](/docs/pgsql/kernel/mimus/), [**WiltonDB**](/docs/pgsql/kernel/babelfish/), [**IvorySQL**](/docs/pgsql/kernel/ivorysql/), [**OpenHalo**](/docs/pgsql/kernel/openhalo/), [**DocumentDB**](/docs/pgsql/kernel/documentdb/), [**OrioleDB**](/docs/pgsql/kernel/orioledb/), [**pgEdge**](/docs/pgsql/kernel/pgedge/), [**Percona**](/docs/pgsql/kernel/percona/), [**PolarDB**](/docs/pgsql/kernel/polardb/), [**AgensGraph**](/docs/pgsql/kernel/agensgraph/), and [**Cloudberry**](/docs/pgsql/kernel/cloudberry/).

## Modules

Pigsty consists of [**modules**](/docs/ref/module/). The `PGSQL`, `INFRA`, `NODE`, and `ETCD` modules form the PINE stack. These modules are **required** to self-host complete PostgreSQL RDS services:


- [PGSQL](/docs/pgsql/) (REQUIRED) — PostgreSQL clusters with automatic failure recovery. Includes HA, PITR, IaC, ACL, monitoring, and a large selection of extensions. [Configuration](/docs/pgsql/config/) [Administration](/docs/pgsql/admin/) [Backup & PITR](/docs/pgsql/backup/) [Services](/docs/pgsql/service/) [Kernels](/docs/pgsql/kernel/) [Parameters](/docs/pgsql/param/)
- [INFRA](/docs/infra/) (REQUIRED) — Nginx, local software repo, DNS, NTP, and the VictoriaMetrics & Grafana observability stack. [Config](/docs/infra/config/) [Admin](/docs/infra/admin/) [Playbooks](/docs/infra/playbook/) [Monitoring](/docs/infra/monitor/) [Parameters](/docs/infra/param/)
- [NODE](/docs/node/) (REQUIRED) — Configure host nodes to the required state. Includes node monitoring, log collection, VIP, and HAProxy load balancing. [Config](/docs/node/config/) [Admin](/docs/node/admin/) [Playbooks](/docs/node/playbook/) [Monitoring](/docs/node/monitor/) [Parameters](/docs/node/param/)
- [ETCD](/docs/etcd/) (REQUIRED) — Reliable distributed consensus storage (DCS), providing cluster metadata for PostgreSQL high availability. [Config](/docs/etcd/config/) [Admin](/docs/etcd/admin/) [Playbooks](/docs/etcd/playbook/) [Monitoring](/docs/etcd/monitor/) [Parameters](/docs/etcd/param/)


**Optional** modules provide additional functions for your PostgreSQL data infrastructure:


- [MINIO](/docs/minio/) (OPTIONAL) — S3-compatible object storage, an optional centralized repository for database backups.
- [REDIS](/docs/redis/) (OPTIONAL) — High-performance in-memory data structure server with standalone, cluster, and sentinel modes.
- [DOCKER](/docs/docker/) (OPTIONAL) — Container runtime for launching containerized, stateless software and application templates.
- [JUICE](/docs/juice/) (OPTIONAL) — JuiceFS distributed file system with PostgreSQL as the metadata engine, providing shared POSIX storage.
- [VIBE](/docs/vibe/) (OPTIONAL) — AI coding sandbox: Code-Server, JupyterLab, Claude Code, and Codex CLI.
- [KAFKA](/docs/kafka/) (OPTIONAL) — Apache Kafka 4.x dynamic KRaft message queue clusters with security and monitoring included.
- [MYSQL](/docs/mysql/) (OPTIONAL) — Native MySQL 8.4 LTS, standalone or as a three-node InnoDB Cluster, with TLS, backups, and monitoring.
- [VAULT](/docs/vault/) (OPTIONAL) — An OpenBao secrets management cluster with centralized KMS, auto-unseal, TLS, and snapshot backups.
- [PILOT](/docs/pilot/) (PILOT) — Pilot modules: Kubernetes, DuckDB, TigerBeetle, and more to explore.


## Reference

Comprehensive references, the extension catalog, ready-to-use templates, and companion tool manuals:


- [Reference Manual](/docs/ref/) — Detailed reference lists: operating systems, file hierarchy, ports, metrics, and product comparisons. [Linux Support](/docs/ref/linux/) [Modules](/docs/ref/module/) [File Hierarchy](/docs/ref/fhs/) [Ports](/docs/ref/port/) [Comparison](/docs/about/compare/) [Cost Reference](/docs/about/compare/cost/) [SOP](/docs/sop/)
- [Packaged Extensions](/ext/) — 638 packaged PostgreSQL extensions: metadata, documentation, downloads, and support matrices. [Extension List](/ext/list/) [OS Support](/ext/os/) [Software Repo](/docs/repo/)
- [Templates](/docs/conf/) — Ready-to-use cluster configuration templates, plus containerized software and application templates. [Config Templates](/docs/conf/) [App Templates](/docs/app/)
- [Component Manuals](https://doc.pg.center/) — Browse versioned manuals for package management, high availability, connection pooling, backup, and monitoring. [PIG CLI manual](https://pig.pgsty.com/docs/) [piglet](/docs/piglet/) [Patroni 5.0.0](https://doc.pg.center/patroni/v5.0/) [PgBouncer 1.26.2](https://doc.pg.center/pgbouncer/v1.26/) [pgBackRest 2.60.2](https://doc.pg.center/pgbackrest/v2.60/) [pg_exporter](https://exp.pgsty.com/docs/)

---

Section pages:

- [PIGSTY](/docs/_div_pigsty/)
- [Get Started](/docs/setup/): Install Pigsty on one Linux node and explore the database services and Web UI.
- [Deployment](/docs/deploy/): Multi-node, high-availability Pigsty deployment for production environments.
- [Concepts](/docs/concept/): Understand Pigsty's core concepts, architecture design, learn how high availability, backup recovery, iac, security works
- [About](/docs/about/): Learn about Pigsty features, history, licensing, privacy, community, and news.
- [Reference](/docs/_div_ref/)
- [References](/docs/ref/): Detailed reference information and lists, supported Linux distros, available modules, metrics, extensions, and more.
- [Applications](/docs/app/): Pigsty application templates and data applets: run stateless apps with Docker Compose and host state in external PostgreSQL and S3-compatible storage.
- [Configuration Templates](/docs/conf/): Batteries-included configuration templates for specific scenarios, with detailed explanations.
- [Linux Repository](/docs/repo/): The APT / DNF repository to deliver PostgreSQL Kernel, Extensions and Infra packages.
- [Operations SOP Index](/docs/sop/): Pigsty and PostgreSQL operations documentation index for new users: find the right page by common task.
- [Modules](/docs/_div_module/)
- [Module: PGSQL](/docs/pgsql/): Declare, deploy, expose, observe, back up, and manage PostgreSQL clusters with Pigsty v4.7.
- [Module: INFRA](/docs/infra/): Optional standalone infrastructure that provides NTP, DNS, observability and other foundational services for PostgreSQL.
- [Module: NODE](/docs/node/): Tune nodes into the desired state and monitor it, manage node, VIP, HAProxy, and exporters.
- [Module: ETCD](/docs/etcd/): Pigsty deploys etcd as DCS for reliable distributed config storage, supporting PostgreSQL HA.
- [Module: MINIO](/docs/minio/): Deploy Silo S3-compatible object storage with Pigsty's MINIO compatibility module and use it as a PostgreSQL backup repository.
- [Module: REDIS](/docs/redis/): Deploy Redis or Valkey through one REDIS module, with standalone replication, native cluster, and Sentinel modes.
- [Module: DOCKER](/docs/docker/): Docker daemon service that enables one-click deployment of containerized stateless software templates and additional functionality.
- [Module: JUICE](/docs/juice/): Use JuiceFS distributed filesystem with PostgreSQL metadata to provide shared POSIX storage.
- [Module: VIBE](/docs/vibe/): Deploy an AI coding sandbox with Pigsty: Code-Server, JupyterLab, Node.js, Claude Code, and Codex CLI.
- [Module: KAFKA](/docs/kafka/): Deploy, secure, and monitor Apache Kafka 4.1+ dynamic KRaft clusters with Pigsty.
- [Module: MYSQL](/docs/mysql/): Deploy native MySQL 8.4 LTS as a standalone instance or a three-node InnoDB Cluster, with TLS, daily backups, and full observability.
- [Module: VAULT](/docs/vault/): Deploy an OpenBao secrets management cluster with Pigsty for centralized KMS and secrets storage for transparent encryption, object encryption, and applications.
- [Module: PILOT](/docs/pilot/): Extra modules in pilot development.
- [Miscellaneous](/docs/_div_misc/)
- [Piglet Runtime: AI Runtime Sandbox](/docs/piglet/): Pigsty Lightweight Runtime, AI Coding sandbox, spin up your cloud coding environment with one click
