# Port List

> Default ports used by Pigsty components, with related parameters and status.

---

LLMS index: [llms.txt](/llms.txt)

---

This page lists the default ports for Pigsty module components. Adjust them as needed. Use this list to configure specific firewall rules.

|             Module             |             Component              |   Port  | Parameter                                                                    | Status   |
|:------------------------------:|:----------------------------------:|:-------:|:-----------------------------------------------------------------------------|----------|
|   [**`NODE`**](/docs/node/)     |       **`node_exporter`**          | `9100`  | [**`node_exporter_port`**](/docs/node/param/#node_exporter_port)              | Enabled  |
|   [**`NODE`**](/docs/node/)     |          **`haproxy`**             | `9101`  | [**`haproxy_exporter_port`**](/docs/node/param/#haproxy_exporter_port)        | Enabled  |
|   [**`NODE`**](/docs/node/)     |           **`vector`**             | `9598`  | [**`vector_port`**](/docs/node/param/#vector_port)                            | Enabled  |
|   [**`NODE`**](/docs/node/)     |    **`keepalived_exporter`**       | `9650`  | [**`vip_exporter_port`**](/docs/node/param/#vip_exporter_port)                | Optional |
|   [**`NODE`**](/docs/node/)     |          **`chronyd`**             |  `123`  | -                                                                            | Enabled  |
| [**`DOCKER`**](/docs/docker/)   |           **`docker`**             | `9323`  | [**`docker_exporter_port`**](/docs/docker/param/#docker_exporter_port)        | Optional |
|  [**`INFRA`**](/docs/infra/)    |           **`nginx`**              |  `80`   | [**`nginx_port`**](/docs/infra/param/#nginx_port)                             | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |           **`nginx`**              |  `443`  | [**`nginx_ssl_port`**](/docs/infra/param/#nginx_ssl_port)                     | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |      **`nginx_exporter`**          | `9113`  | [**`nginx_exporter_port`**](/docs/infra/param/#nginx_exporter_port)           | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |          **`grafana`**             | `3000`  | [**`grafana_port`**](/docs/infra/param/#grafana_port)                         | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |      **`victoriaMetrics`**         | `8428`  | [**`vmetrics_port`**](/docs/infra/param/#vmetrics_port)                       | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |        **`victoriaLogs`**          | `9428`  | [**`vlogs_port`**](/docs/infra/param/#vlogs_port)                             | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |       **`victoriaTraces`**         | `10428` | [**`vtraces_port`**](/docs/infra/param/#vtraces_port)                         | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |          **`vmalert`**             | `8880`  | [**`vmalert_port`**](/docs/infra/param/#vmalert_port)                         | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |        **`alertmanager`**          | `9059`  | [**`alertmanager_port`**](/docs/infra/param/#alertmanager_port)               | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |     **`blackbox_exporter`**        | `9115`  | [**`blackbox_port`**](/docs/infra/param/#blackbox_port)                       | Enabled  |
|  [**`INFRA`**](/docs/infra/)    |          **`dnsmasq`**             |  `53`   | [**`dns_port`**](/docs/infra/param/#dns_port)                                 | Enabled  |
|   [**`ETCD`**](/docs/etcd/)     |            **`etcd`**              | `2379`  | [**`etcd_port`**](/docs/etcd/param/#etcd_port)                                | Enabled  |
|   [**`ETCD`**](/docs/etcd/)     |            **`etcd`**              | `2380`  | [**`etcd_peer_port`**](/docs/etcd/param/#etcd_peer_port)                      | Enabled  |
| [**`VAULT`**](/docs/vault/) | **`openbao` API** | `8200` | [`vault_port`](/docs/vault/param/#vault_port) OpenBao serves HTTPS directly. A VIP is optional. | Optional |
| [**`NODE`**](/docs/node/) | **Local OpenBao proxy** | `18200` | [`demo/vault`](/docs/conf/vault/) uses [`haproxy_services`](/docs/node/param/#haproxy_services) on `127.0.0.1` to reach the active member. | Demo only |
| [**`VAULT`**](/docs/vault/) | **`openbao` Raft** | `8201` | `vault_port + 1`: internal Raft peer mTLS | Optional |
|  [**`MINIO`**](/docs/minio/)    |          **Silo S3 API**           | `9000`  | [**`minio_port`**](/docs/minio/param/#minio_port)                             | Optional |
|  [**`MINIO`**](/docs/minio/)    |        **Silo admin port**         | `9001`  | [**`minio_admin_port`**](/docs/minio/param/#minio_admin_port)                 | Optional |
|  [**`REDIS`**](/docs/redis/)    |       **Redis / Valkey**           | `6379`  | [**`redis_instances`**](/docs/redis/param/#redis_instances)                   | Optional |
|  [**`REDIS`**](/docs/redis/)    |       **`redis_exporter`**         | `9121`  | [**`redis_exporter_port`**](/docs/redis/param/#redis_exporter_port)           | Optional |
|   [**`VIBE`**](/docs/vibe/)     |         **`code-server`**          | `8443`  | [**`code_port`**](/docs/vibe/param/#code_port)                                | Optional |
|   [**`VIBE`**](/docs/vibe/)     |          **`jupyterlab`**          | `8888`  | [**`jupyter_port`**](/docs/vibe/param/#jupyter_port)                          | Optional |
| [**`JUICE`**](/docs/juice/) | **`juicefs` metrics** | `9567` | [**`juice_instances`**](/docs/juice/param/#juice_instances), port field | Optional |
|  [**`KAFKA`**](/docs/kafka/)    |            **`broker`**            | `9092`  | [**`kafka_port`**](/docs/kafka/param/#kafka_port)                             | Optional |
|  [**`KAFKA`**](/docs/kafka/)    |       **`KRaft controller`**       | `9093`  | [**`kafka_controller_port`**](/docs/kafka/param/#kafka_controller_port)       | Optional |
|  [**`KAFKA`**](/docs/kafka/)    |        **`kafka_exporter`**        | `9308`  | [**`kafka_exporter_port`**](/docs/kafka/param/#kafka_exporter_port)           | Optional |
|  [**`KAFKA`**](/docs/kafka/)    |         **`JMX exporter`**         | `9404`  | [**`kafka_jmx_exporter_port`**](/docs/kafka/param/#kafka_jmx_exporter_port)   | Optional |
| [**`MYSQL`**](/docs/mysql/) |          **`mysqld`**            | `3306`  | Fixed value (the current pilot exposes no port parameter)                    | 🧪 PILOT |
| [**`MYSQL`**](/docs/mysql/) |     **`MySQL X Protocol`**       | `33060` | Fixed value; loopback-only on a single node, member-facing in a 3-node topology | 🧪 PILOT |
| [**`MYSQL`**](/docs/mysql/) |    **`Group Replication`**       | `33061` | Fixed value; three-node InnoDB Cluster only                                  | 🧪 PILOT |
| [**`MYSQL`**](/docs/mysql/) |     **`MySQL Router RW`**        | `6446`  | Fixed value; three-node InnoDB Cluster only                                  | 🧪 PILOT |
| [**`MYSQL`**](/docs/mysql/) |     **`MySQL Router RO`**        | `6447`  | Fixed value; three-node InnoDB Cluster only                                  | 🧪 PILOT |
| [**`MYSQL`**](/docs/mysql/) |     **`mysqld_exporter`**        | `9104`  | Fixed value; controlled by `mysql_exporter_enabled`                          | 🧪 PILOT |
|  [**`PGSQL`**](/docs/pgsql/)    |          **`postgres`**            | `5432`  | [**`pg_port`**](/docs/pgsql/param/#pg_port)                                   | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |         **`pgbouncer`**            | `6432`  | [**`pgbouncer_port`**](/docs/pgsql/param/#pgbouncer_port)                     | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |          **`patroni`**             | `8008`  | [**`patroni_port`**](/docs/pgsql/param/#patroni_port)                         | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |        **`pg_exporter`**           | `9630`  | [**`pg_exporter_port`**](/docs/pgsql/param/#pg_exporter_port)                 | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |     **`pgbouncer_exporter`**       | `9631`  | [**`pgbouncer_exporter_port`**](/docs/pgsql/param/#pgbouncer_exporter_port)   | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |    **`pgbackrest_exporter`**       | `9854`  | [**`pgbackrest_exporter_port`**](/docs/pgsql/param/#pgbackrest_exporter_port) | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |  **`{{ pg_cluster }}-primary`**    | `5433`  | [**`pg_default_services`**](/docs/pgsql/param/#pg_default_services)           | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |  **`{{ pg_cluster }}-replica`**    | `5434`  | [**`pg_default_services`**](/docs/pgsql/param/#pg_default_services)           | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |  **`{{ pg_cluster }}-default`**    | `5436`  | [**`pg_default_services`**](/docs/pgsql/param/#pg_default_services)           | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    |  **`{{ pg_cluster }}-offline`**    | `5438`  | [**`pg_default_services`**](/docs/pgsql/param/#pg_default_services)           | Enabled  |
|  [**`PGSQL`**](/docs/pgsql/)    | **`{{ pg_cluster }}-<service>`**   | `543x`  | [**`pg_services`**](/docs/pgsql/param/#pg_services)                           | Optional |
{.full-width .wide .expand}

Kafka port `9404` is enabled only when [`kafka_jmx_exporter_enabled`](/docs/kafka/param/#kafka_jmx_exporter_enabled) is `true`. The protocol exporter on `9308` is independent of this toggle.

The native MySQL pilot reuses port `3306` for MySQL Shell AdminAPI. A local systemd timer runs XtraBackup, which has no listening port. The role explicitly disables the MySQL Router REST management interface. The table lists only network endpoints currently managed by the role.


## Public Port Recommendations

When [**`node_firewall_mode`**](/docs/node/param/#node_firewall_mode) is `zone`, expose only the required ports through [**`node_firewall_public_port`**](/docs/node/param/#node_firewall_public_port):

- Minimal management surface: `22, 80, 443` (recommended)
- If public direct DB access is required: additionally expose `5432`

Do not expose internal components directly to the Internet: `etcd` (`2379/2380`), OpenBao/Vault (`8200/8201`), `patroni` (`8008`), exporters (`9xxx`), object storage S3/admin ports (`9000/9001`), `redis` (`6379`), `ferretdb` (`27017/27018`), Kafka (`9092/9093`), and MySQL Group Replication (`33061`).

```yaml
node_firewall_mode: zone
node_firewall_public_port: [22, 80, 443]
# node_firewall_public_port: [22, 80, 443, 5432]  # only if public DB access is required
```
