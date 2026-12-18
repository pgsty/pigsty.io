# Architecture

> Pigsty's modular architecture—declarative composition, on-demand customization, flexible deployment.

---

LLMS index: [llms.txt](/llms.txt)

---

Pigsty uses a **modular architecture** and **declarative interface**. [**Combine modules**](/docs/deploy/planning/#common-patterns) to meet your requirements.

* Use one or more modules from the [**modular design**](/docs/deploy/planning/).
* Describe the environment with a [**configuration inventory**](/docs/concept/iac/inventory/) and [**parameters**](/docs/concept/iac/parameter/). Apply it with [**Ansible playbooks**](/docs/setup/playbook/).
* Run Pigsty on physical or virtual [**nodes**](/docs/concept/arch/node/) with a [**compatible OS**](/docs/ref/linux/).


----------------

## Modules

Pigsty uses a modular design with infrastructure commonly assembled from these six modules: [`PGSQL`](/docs/pgsql/), [`INFRA`](/docs/infra/), [`NODE`](/docs/node/), [`ETCD`](/docs/etcd/), [`REDIS`](/docs/redis/), and [`MINIO`](/docs/minio/).

* [`PGSQL`](/docs/pgsql/): Self-healing HA Postgres clusters powered by Patroni, Pgbouncer, HAproxy, PgBackrest, and more.
* [`INFRA`](/docs/infra/): Local software repo, Nginx, Grafana, Victoria, AlertManager, Blackbox Exporter—the complete observability stack.
* [`NODE`](/docs/node/): Tune nodes to desired state—hostname, timezone, NTP, ssh, sudo, haproxy, docker, vector, keepalived.
* [`ETCD`](/docs/etcd/): Distributed key-value store as DCS for HA Postgres clusters: consensus leader election/config management/service discovery.
* [`REDIS`](/docs/redis/): Redis / Valkey servers supporting standalone primary-replica, sentinel, and cluster modes with full monitoring.
* [`MINIO`](/docs/minio/): Silo-backed S3-compatible object storage that can serve as an optional backup destination for PG databases.

Additional extension and pilot modules include [VAULT](/docs/vault/), [DOCKER](/docs/docker/), [JUICE](/docs/juice/), [VIBE](/docs/vibe/), [KAFKA](/docs/kafka/), and [MYSQL](/docs/mysql/). See [Modules](/docs/ref/module/) for deployment status and maturity.

Combine modules through declarative configuration. For host monitoring, install [`INFRA`](/docs/infra/) on infrastructure nodes and [`NODE`](/docs/node/) on managed nodes. Install [`ETCD`](/docs/etcd/) and [`PGSQL`](/docs/pgsql/) across multiple nodes to form an HA PostgreSQL cluster automatically. You can reuse Pigsty infrastructure for custom modules; see [`REDIS`](/docs/redis/) and [`MINIO`](/docs/minio/) as examples. Compatibility modes, such as [PostgreSQL Mongo mode](/docs/conf/mongo/), combine standard PGSQL and Docker APP workflows.

Every module requires `NODE`. Install it first on managed nodes. By default, `NODE` uses the local software repository and thus has a weak dependency on `INFRA`. The [`deploy.yml`](/docs/setup/playbook/) playbook bootstraps administration/infrastructure nodes with `INFRA` to resolve this circular dependency.


[![pigsty-sandbox](/img/pigsty/sandbox.png)](/docs/deploy/sandbox/)



----------------

## Standalone Installation

The default single-node template installs [`NODE`](/docs/node/), [`INFRA`](/docs/infra/), [`ETCD`](/docs/etcd/), and [`PGSQL`](/docs/pgsql/) on the current host.
[`deploy.yml`](https://github.com/pgsty/pigsty/blob/main/deploy.yml) also provisions [`MINIO`](/docs/minio/) if the inventory defines that group.
For [`VAULT`](/docs/vault/), provision the nodes first, then run `./vault.yml -i pigsty.yml -l vault` separately.

This gives you metrics, logs, traces, dashboards, alerts, and a standalone PostgreSQL instance for the CMDB (cluster `pg-meta`, database `meta`).

This node has monitoring, visualization, and PostgreSQL with automatic PITR configuration. One node cannot provide HA. Use it for development, tests, demonstrations, and data visualization or analysis. It can also serve as an administration node for additional nodes.

[![pigsty-arch](/img/pigsty/arch.png)](/docs/infra/)



----------------

## Monitoring

Use the [standalone meta node](#standalone-installation) as an **administration node** and **monitoring center** for additional nodes and database servers.

You can use Pigsty monitoring independently. It configures VictoriaMetrics/Grafana with dashboards for [host nodes](https://demo.pigsty.io/ui/d/node-overview) and [PostgreSQL databases](https://demo.pigsty.io/ui/d/pgsql-overview). A small configuration enables production monitoring and alerts for existing hosts and databases, including those managed outside Pigsty.

[![pigsty-dashboard.jpg](/img/pigsty/dashboard.jpg)](/docs/pgsql/monitor/)



----------------

## HA PostgreSQL Clusters

Pigsty lets you operate your own production HA PostgreSQL RDS service in your chosen environment.

To create an HA cluster, describe it in configuration and run the playbook:

```yaml
pg-test:
  hosts:
    10.10.10.11: { pg_seq: 1, pg_role: primary }
    10.10.10.12: { pg_seq: 2, pg_role: replica }
    10.10.10.13: { pg_seq: 3, pg_role: replica }
  vars: { pg_cluster: pg-test }
```

```bash
$ bin/pgsql-add pg-test  # Initialize cluster 'pg-test'
```

In less than 10 minutes, the cluster has service access, monitoring, backup PITR, and HA configured.

[![pigsty-ha.png](/img/pigsty/ha.png)](/docs/concept/ha/)

Patroni, etcd, and HAProxy provide automatic recovery from hardware failure. By default, primary failover completes within 45 seconds. HAProxy uses Patroni health checks to route read/write traffic to the new primary and avoid split brain. Clients need no configuration change or application restart. Replica failures and planned switchovers cause only a brief interruption to the current query.

pgBackRest and optional [Silo](/docs/minio/) provide local and cloud PITR for software failures, human errors, and datacenter disasters. They also support cross-region replication and disaster recovery after datacenter failure.

---

Section pages:

- [Nodes](/docs/concept/arch/node/): A node is an abstraction of hardware/OS resources—physical machines, bare metal, VMs, or containers/pods.
- [Infrastructure](/docs/concept/arch/infra/): Infrastructure module architecture, components, and functionality in Pigsty.
- [PGSQL Arch](/docs/concept/arch/pgsql/): PostgreSQL module component interactions and data flow.
