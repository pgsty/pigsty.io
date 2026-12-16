---
title: "Package List"
icon: fas fa-list
description: Available packages in the Infra repository
weight: 5441
---

On December 16, 2026, both the China and global APT and YUM indexes listed `pig` at `1.14.0-1PGSTY` for x86_64 and ARM64. Use the [installer](https://pig.pgsty.com/install/#script-installation) to get the standalone [PIG 1.14.1](https://pig.pgsty.com/release/pig-1.14.1/) release. For an existing RPM or DEB installation, run `sudo pig update -v 1.14.1` and verify with `pig version`.

The [December 12 upgrades](/docs/repo/infra/log/#2026-12-12) are in the local APT and YUM repositories for amd64 and arm64. All 12 upgrades await CDN publication. The Version column shows public versions and the Comment column lists local versions.

The December 11 update is available in the public China and global APT and YUM repositories for x86_64 and ARM64. It includes 18 new packages. [December 11 changes](/docs/repo/infra/log/#2026-12-11)

## December 11 additions

| Name                                                                                              | Version    | License                                                                                                                                        | Comment                                                      |
| :------------------------------------------------------------------------------------------------ | :--------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------- |
| [`bifrost-http`](https://github.com/maximhq/bifrost/releases/tag/transports/v2.9.1)               | `2.9.1`    | [Apache-2.0](https://github.com/maximhq/bifrost/blob/0b3f2a6bef7a6fe52f31fd7a7bde524d96a9492e/LICENSE)                                         | LLM API gateway |
| [`cli-proxy-api`](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.20)              | `8.1.20`   | [MIT](https://github.com/router-for-me/CLIProxyAPI/blob/v8.1.20/LICENSE)                                                                       | API proxy for AI coding tools (static build without plugins). Local version `8.1.23` awaits publication |
| [`doggo`](https://github.com/mr-karan/doggo/releases/tag/v1.4.2)                                  | `1.4.2`    | [GPL-3.0-only](https://github.com/mr-karan/doggo/blob/v1.4.2/LICENSE)                                                                          | DNS client                                                   |
| [`gh`](https://github.com/cli/cli/releases/tag/v2.107.0)                                          | `2.107.0`  | [MIT](https://github.com/cli/cli/blob/v2.107.0/LICENSE)                                                                                        | GitHub CLI                                                   |
| [`grafana-gcx`](https://github.com/grafana/gcx/releases/tag/v1.10.0)                              | `1.10.0`   | [Apache-2.0](https://github.com/grafana/gcx/blob/v1.10.0/LICENSE)                                                                              | Grafana CLI (conflicts with `gcx` on Debian)                 |
| [`herdr`](https://github.com/herdrdev/herdr/releases/tag/v0.9.5)                                  | `0.9.5`    | [Apache-2.0](https://github.com/herdrdev/herdr/blob/v0.9.5/LICENSE)                                                                            | Terminal multiplexer                                         |
| [`magpie-cli`](https://github.com/yetone/magpie-releases/releases/tag/v0.1.5560)                  | `0.1.5560` | [MIT](https://github.com/yetone/magpie/blob/f515e78efb658a4d071c44f4d70742da10283633/LICENSE)                                                  | Model provider management with the `magpie` command          |
| [`mcp-grafana`](https://github.com/grafana/mcp-grafana/releases/tag/v2.7.0)                       | `2.7.0`    | [Apache-2.0](https://github.com/grafana/mcp-grafana/blob/v2.7.0/LICENSE)                                                                       | MCP server for Grafana                                       |
| [`nexttrace`](https://github.com/nxtrace/nexttrace-debs/releases/tag/v1.7.7)                      | `1.7.7`    | [GPL-3.0-only](https://github.com/nxtrace/NTrace-core/blob/c720017216b961111e36c366dde7bfb1a906c939/LICENSE)                                   | Traceroute tool                                              |
| [`obi`](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v1.0.1) | `1.0.1`    | [Apache-2.0](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/v1.0.1/LICENSE)                                         | OpenTelemetry eBPF instrumentation (requires kernel BTF)     |
| [`packslip`](https://github.com/jdx/packslip/releases/tag/v1.12.0)                                | `1.12.0`   | [MIT](https://github.com/jdx/packslip/blob/v1.12.0/LICENSE)                                                                                    | Client for installing and verifying signed packages          |
| [`pgfathom`](https://github.com/lvcas-dotcom/pgfathom/releases/tag/v0.2.0)                        | `0.2.0`    | [Apache-2.0](https://github.com/lvcas-dotcom/pgfathom/blob/v0.2.0/LICENSE)                                                                     | Finds undeclared PostgreSQL foreign keys                     |
| [`pgvector-filterbench`](https://github.com/lame13/pgvector-filterbench/releases/tag/v0.1.2)      | `0.1.2`    | [Apache-2.0](https://github.com/lame13/pgvector-filterbench/blob/v0.1.2/LICENSE)                                                               | Benchmarks pgvector HNSW recall with filters                 |
| [`sccache`](https://github.com/mozilla/sccache/releases/tag/v0.21.0)                              | `0.21.0`   | [Apache-2.0](https://github.com/mozilla/sccache/blob/v0.21.0/LICENSE)                                                                          | Compiler cache for Rust, C and C++                           |
| [`squawk`](https://github.com/sbdchd/squawk/releases/tag/v2.75.0)                                 | `2.75.0`   | [MIT](https://github.com/sbdchd/squawk/blob/v2.75.0/LICENSE-MIT) OR [Apache-2.0](https://github.com/sbdchd/squawk/blob/v2.75.0/LICENSE-APACHE) | SQL linter for PostgreSQL migrations                         |
| [`sub2api`](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.28)                             | `0.2.28`   | [LGPL-3.0-or-later](https://github.com/Wei-Shaw/sub2api/blob/v0.2.28/LICENSE)                                                                  | Multi-user LLM gateway (PostgreSQL 15+ and Redis 7+)         |
| [`syft`](https://github.com/anchore/syft/releases/tag/v1.57.2)                                    | `1.57.2`   | [Apache-2.0](https://github.com/anchore/syft/blob/v1.57.2/LICENSE)                                                                             | SBOM generator                                               |
| [`waggle`](https://github.com/danielloader/waggle/releases/tag/v0.22.1)                           | `0.22.1`   | [GPL-3.0-only](https://github.com/danielloader/waggle/blob/v0.22.1/LICENSE)                                                                    | SQLite-backed viewer for OTLP telemetry                      |
{.wide .expand}

## Grafana Stack

| Name                                                                              | Version  | License                                                                                | Comment                                  |
| :-------------------------------------------------------------------------------- | :------- | :------------------------------------------------------------------------------------- | :--------------------------------------- |
| [`grafana`](https://github.com/grafana/grafana/)                                  | `13.4.0` | [AGPLv3](https://github.com/grafana/grafana/blob/main/LICENSE)                         | Observability and visualization platform |
| [`loki`](https://github.com/grafana/loki)                                         | `3.7.11`  | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | Log aggregation system |
| [`promtail`](https://github.com/grafana/loki/releases/tag/v3.6.11)                | `3.6.11` | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | Loki log collection agent (EOL)          |
| [`logcli`](https://github.com/grafana/loki/releases/tag/v3.7.11)                   | `3.7.11`  | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | Loki query CLI |
| [`loki-canary`](https://github.com/grafana/loki/releases/tag/v3.7.11)              | `3.7.11`  | [AGPLv3](https://github.com/grafana/loki/blob/main/LICENSE)                            | Loki write-path health probe |
| [`grafana-infinity-ds`](https://github.com/grafana/grafana-infinity-datasource/)  | `4.1.9`  | [Apache-2.0](https://github.com/grafana/grafana-infinity-datasource/blob/main/LICENSE) | JSON/CSV/XML datasource support |
| [`grafana-plugins`](https://github.com/pgsty/infra-pkg/tree/main/grafana-plugins) | `13.3.2` | [Apache-2.0](https://github.com/pgsty/infra-pkg/blob/main/LICENSE)                     | Extra panel plugins by Pigsty (noarch) |
{.wide .expand}

## Victoria Stack

| Name                                                                                                    | Version   | License                                                                                          | Comment                                                                             |
|:--------------------------------------------------------------------------------------------------------|:----------|:-------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
| [`victoria-metrics`](https://github.com/VictoriaMetrics/VictoriaMetrics)                                | `1.158.0` | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaMetrics/blob/master/LICENSE)             | High-performance TSDB, Prometheus alternative                                       |
| [`victoria-logs`](https://github.com/VictoriaMetrics/VictoriaLogs)                                      | `1.56.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaLogs/blob/v1.55.0/LICENSE)               | High-performance log storage and query engine |
| [`victoria-traces`](https://github.com/VictoriaMetrics/VictoriaTraces)                                  | `0.13.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaTraces/blob/master/LICENSE)              | Distributed tracing backend                                                         |
| [`victoria-metrics-cluster`](https://github.com/VictoriaMetrics/VictoriaMetrics)                        | `1.158.0` | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaMetrics/blob/master/LICENSE)             | VictoriaMetrics distributed cluster                                                 |
| [`vmutils`](https://github.com/VictoriaMetrics/VictoriaMetrics)                                         | `1.158.0` | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaMetrics/blob/master/LICENSE)             | VictoriaMetrics CLI utilities                                                       |
| [`vlogscli`](https://github.com/VictoriaMetrics/VictoriaLogs)                                           | `1.56.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaLogs/blob/v1.55.0/LICENSE)               | VictoriaLogs interactive query client |
| [`vlagent`](https://github.com/VictoriaMetrics/VictoriaLogs)                                            | `1.56.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/VictoriaLogs/blob/v1.55.0/LICENSE)               | VictoriaLogs log collection agent |
| [`grafana-victorialogs-ds`](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/)       | `0.36.0`  | [Apache-2.0](https://github.com/VictoriaMetrics/victorialogs-datasource/blob/main/LICENSE)       | VictoriaLogs Grafana datasource. Local version `0.36.1` awaits publication |
| [`grafana-victoriametrics-ds`](https://github.com/VictoriaMetrics/victoriametrics-datasource/releases/) | `1.0.3`   | [AGPL-3.0-only](https://github.com/VictoriaMetrics/victoriametrics-datasource/blob/main/LICENSE) | VictoriaMetrics Grafana datasource            |
{.wide .expand}

> [!NOTE] Note on Victoria Grafana Datasource Plugins
> Pigsty splits the Victoria datasource extensions into architecture-specific sub-packages.
> If you install these plugins in your own Grafana instance, set this parameter in `/etc/grafana/grafana.ini`.
> It permits unsigned plugins.
>
> ```ini
> allow_loading_unsigned_plugins = victoriametrics-logs-datasource,victoriametrics-metrics-datasource
> ```

## Prometheus Stack

| Name                                                                   | Version  | License                                                                           | Comment                                   |
| :--------------------------------------------------------------------- | :------- | :-------------------------------------------------------------------------------- | :---------------------------------------- |
| [`prometheus`](https://github.com/prometheus/prometheus)               | `3.17.0` | [Apache-2.0](https://github.com/prometheus/prometheus/blob/main/LICENSE)          | Cloud-native monitoring & TSDB |
| [`pushgateway`](https://github.com/prometheus/pushgateway)             | `1.11.4` | [Apache-2.0](https://github.com/prometheus/pushgateway/blob/master/LICENSE)       | Metrics push gateway for short-lived jobs |
| [`alertmanager`](https://github.com/prometheus/alertmanager)           | `0.35.1` | [Apache-2.0](https://github.com/prometheus/alertmanager/blob/main/LICENSE)        | Alert management & notification dispatch |
| [`blackbox-exporter`](https://github.com/prometheus/blackbox_exporter) | `0.30.0` | [Apache-2.0](https://github.com/prometheus/blackbox_exporter/blob/master/LICENSE) | Blackbox probing, endpoint availability |
{.wide .expand}

## Metric Exporters

| Name                                                                      | Version  | License                                                                               | Comment                                                               |
|:--------------------------------------------------------------------------|:---------|:--------------------------------------------------------------------------------------|:----------------------------------------------------------------------|
| [`pg-exporter`](https://github.com/pgsty/pg_exporter)                     | `1.7.2`  | [Apache-2.0](https://github.com/pgsty/pg_exporter/blob/master/LICENSE)                | Advanced Postgres metrics exporter. Local version `1.8.0` awaits publication |
| [`pgbackrest-exporter`](https://github.com/woblerr/pgbackrest_exporter)   | `0.25.0` | [MIT](https://github.com/woblerr/pgbackrest_exporter/blob/master/LICENSE)             | Reproducible vendored source build for both architectures             |
| [`node-exporter`](https://github.com/prometheus/node_exporter)            | `1.13.1` | [Apache-2.0](https://github.com/prometheus/node_exporter/blob/master/LICENSE)         | Expose Linux node metrics       |
| [`keepalived-exporter`](https://github.com/mehdy/keepalived-exporter)     | `1.7.1`  | [GPL-3.0](https://github.com/mehdy/keepalived-exporter/blob/master/LICENSE)           | Expose keepalived/VIP metrics                                         |
| [`nginx-exporter`](https://github.com/nginxinc/nginx-prometheus-exporter) | `1.5.4`  | [Apache-2.0](https://github.com/nginxinc/nginx-prometheus-exporter/blob/main/LICENSE) | Expose nginx metrics |
| [`zfs-exporter`](https://github.com/waitingsong/zfs_exporter/releases/)   | `3.8.1`  | [MIT](https://github.com/waitingsong/zfs_exporter/blob/main/LICENSE)                  | Expose zfs metrics                                                    |
| [`mysqld-exporter`](https://github.com/prometheus/mysqld_exporter)        | `0.21.0` | [Apache-2.0](https://github.com/prometheus/mysqld_exporter/blob/main/LICENSE)         | Expose mysql metrics                                                  |
| [`redis-exporter`](https://github.com/oliver006/redis_exporter)           | `1.99.0` | [MIT](https://github.com/oliver006/redis_exporter/blob/master/LICENSE)                | Expose redis metrics                                                  |
| [`kafka-exporter`](https://github.com/danielqsj/kafka_exporter)           | `1.12.0` | [Apache-2.0](https://github.com/danielqsj/kafka_exporter/blob/master/LICENSE)         | Expose kafka metrics |
| [`jmx-exporter`](https://github.com/prometheus/jmx_exporter)              | `1.7.0`  | [Apache-2.0](https://github.com/prometheus/jmx_exporter/blob/main/LICENSE)            | Expose JVM metrics (noarch)                                           |
| [`mongodb-exporter`](https://github.com/percona/mongodb_exporter)         | `0.55.0` | [Apache-2.0](https://github.com/percona/mongodb_exporter/blob/main/LICENSE)           | Expose mongodb metrics                                                |
| [`mtail`](https://github.com/jaqx0r/mtail)                                | `3.5.0` | [Apache-2.0](https://github.com/jaqx0r/mtail/blob/main/LICENSE)                       | Parse logs and generate metrics |
| [`vector`](https://github.com/vectordotdev/vector/releases)               | `0.63.0` | [MPL-2.0](https://github.com/vectordotdev/vector/blob/master/LICENSE)                 | Versatile log collector |
{.wide .expand}

## Object Storage

| Name                                                    | Version              | License                                                                                 | Comment                                                                                         |
|:--------------------------------------------------------|:---------------------|:----------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------|
| [`silo`](https://github.com/pgsty/silo)                 | `20261207070000.0.0` | [AGPLv3](https://github.com/pgsty/silo/blob/main/LICENSE)                               | Open-source S3-compatible object storage maintained by Pigsty                                   |
| [`silo-console`](https://github.com/pgsty/silo-console) | `2.8.2` | [AGPLv3](https://github.com/pgsty/silo-console/blob/v2.8.2/LICENSE)                     | Standalone S3 administration console; official native packages                                  |
| [`kes`](https://github.com/pgsty/kes)                   | `20261207070000.0.0` | [AGPL-3.0-only](https://github.com/pgsty/kes/blob/RELEASE.2026-12-07T07-00-00Z/LICENSE) | SILO key management service                                                                     |
| [`mcli`](https://github.com/pgsty/mc)                   | `20261207070000.0.0` | [AGPLv3](https://github.com/pgsty/mc/blob/main/LICENSE)                                 | S3 command-line client                                                                          |
| [`rustfs`](https://github.com/rustfs/rustfs)            | `1.0.7`              | [Apache-2.0](https://github.com/rustfs/rustfs/blob/main/LICENSE)                        | Optional repository package; not the MINIO module backend |
| [`garage`](https://git.deuxfleurs.fr/Deuxfleurs/garage) | `2.6.0`              | [AGPL-3.0](https://git.deuxfleurs.fr/Deuxfleurs/garage/src/branch/main/LICENSE)         | Lightweight S3                                                                                  |
| [`seaweedfs`](https://github.com/seaweedfs/seaweedfs)   | `4.57`               | [Apache-2.0](https://github.com/seaweedfs/seaweedfs/blob/master/LICENSE)                | S3 for small files |
| [`rclone`](https://github.com/rclone/rclone/)           | `1.76.1`             | [MIT](https://github.com/rclone/rclone/blob/master/COPYING)                             | S3 command line tool                                                                            |
| [`restic`](https://github.com/restic/restic)            | `0.20.0`             | [BSD-2](https://github.com/restic/restic/blob/master/LICENSE)                           | Backup tool                                               |
| [`juicefs`](https://github.com/juicedata/juicefs)       | `1.4.2`              | [Apache-2.0](https://github.com/juicedata/juicefs/blob/main/LICENSE)                    | Filesystem over S3                                                                              |
{.wide .expand}

> [!NOTE] SILO has replaced MinIO
> [`silo`](https://github.com/pgsty/silo) and [`mcli`](https://github.com/pgsty/mc) are the Pigsty-maintained server and client. Since 2026-08-06, the package, binary, and systemd service use the `silo` name. The S3/Admin APIs, `/minio/*` routes, `MINIO_*` variables, and on-disk format remain compatible.

## Kubernetes

| Name                                                                      | Version  | License                                                         | Comment                                                                           |
| :------------------------------------------------------------------------ | :------- | :-------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| [`k3s`](https://github.com/k3s-io/k3s)                                    | `1.37.3` | [Apache-2.0](https://github.com/k3s-io/k3s/blob/master/LICENSE) | Lightweight Kubernetes; upstream `v1.37.3+k3s1`; package revision 1PGSTY |
| [`k3s-images`](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1) | `1.37.3` | Multiple                                                        | Exact-match, architecture-specific offline system images; package revision 1PGSTY |
{.wide .expand}

## Databases

PostgreSQL related tools, DBMS, and other utilities

| Name                                                        | Version  | License                                                                            | Comment                                 |
|-------------------------------------------------------------|----------|------------------------------------------------------------------------------------|-----------------------------------------|
| [`etcd`](https://github.com/etcd-io/etcd)                   | `3.7.4`  | [Apache-2.0](https://github.com/etcd-io/etcd/blob/main/LICENSE)                    | Fault-tolerant distributed coordination |
| [`kafka`](https://github.com/apache/kafka)                  | `4.4.0`  | [Apache-2.0](https://github.com/apache/kafka/blob/trunk/LICENSE)                   | Message queue                           |
| [`duckdb`](https://github.com/duckdb/duckdb)                | `2.0.1`  | [MIT](https://github.com/duckdb/duckdb/blob/main/LICENSE)                          | Embedded OLAP |
| [`ferretdb`](https://github.com/FerretDB/FerretDB)          | `2.7.0`  | [Apache-2.0](https://github.com/FerretDB/FerretDB/blob/main/LICENSE)               | MongoDB over PG                         |
| [`tigerbeetle`](https://github.com/tigerbeetle/tigerbeetle) | `0.18.1` | [Apache-2.0](https://github.com/tigerbeetle/tigerbeetle/blob/main/LICENSE)         | Financial OLTP |
| [`ivorysql`](https://github.com/IvorySQL/IvorySQL)          | `6.0` | [Apache-2.0](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/LICENSE) | PostgreSQL 19.0 with Oracle compatibility. DEB `ivorysql-6`, RPM `ivorysql6` |
{.wide .expand}

## Utilities

Pig package manager, PostgreSQL tools, and other database related utilities

| Name                                                                                    | Version         | License                                                                                 | Comment                                                                                                                                                             |
|:----------------------------------------------------------------------------------------|:----------------|:----------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`pig`](https://github.com/pgsty/pig)                                                   | `1.14.0`        | [Apache-2.0](https://github.com/pgsty/pig/blob/main/LICENSE)                            | PostgreSQL package manager |
| [`sow`](https://github.com/pgsty/sow)                                                   | `0.9.1`         | [Apache-2.0](https://github.com/pgsty/sow/blob/main/LICENSE)                            | Software repository build and publication tool. Local version `0.10.0` awaits publication |
| [`barn`](https://github.com/pgsty/barn)                                                 | `1.6.0`         | [Apache-2.0](https://github.com/pgsty/barn/blob/v1.6.0/LICENSE)                         | VM manager (stable) |
| [`openbao`](https://github.com/openbao/openbao)                                         | `2.7.3`         | [MPL-2.0](https://github.com/openbao/openbao/blob/main/LICENSE)                         | Open-source secrets and encryption management                                                                                 |
| [`opentofu`](https://github.com/opentofu/opentofu)                                      | `1.13.11`       | [MPL-2.0](https://github.com/opentofu/opentofu/blob/main/LICENSE)                       | Open-source infrastructure-as-code tool |
| [`vip-manager`](https://github.com/cybertec-postgresql/vip-manager)                     | `5.1.0`         | [BSD-2](https://github.com/cybertec-postgresql/vip-manager/blob/master/LICENSE)         | Bind L2 VIP to PG primary                                                                                                                                           |
| [`pg-hardstorage`](https://github.com/cybertec-postgresql/pg_hardstorage)               | `1.7.2`         | [Apache-2.0](https://github.com/cybertec-postgresql/pg_hardstorage/blob/main/LICENSE)   | PostgreSQL backup with continuous WAL streaming                                                                                                                     |
| [`pgext`](https://github.com/pgsty/pgext)                                               | `1.10.0`         | [Apache-2.0](https://github.com/pgsty/pgext/blob/v1.9.2/LICENSE)                        | PostgreSQL extension catalog CLI and web app; native packages |
| [`pgschema`](https://github.com/pgplex/pgschema)                                        | `2.0.1`        | [Apache-2.0](https://github.com/pgplex/pgschema/blob/main/LICENSE)                      | Terraform-style declarative Postgres schema migration CLI                                                                                                           |
| [`pgstream`](https://github.com/xataio/pgstream)                                        | `1.6.0`         | [Apache-2.0](https://github.com/xataio/pgstream/blob/main/LICENSE)                      | PostgreSQL replication with DDL; pinned source build. Local version `1.7.0` awaits publication |
| [`pgbot`](https://github.com/pgrundev/pgbot)                                            | `0.11.1`        | [Apache-2.0](https://github.com/pgrundev/pgbot/blob/v0.11.1/LICENSE)                    | PostgreSQL diagnostics and JSON/MCP (beta)                                                                                    |
| [`pgterm`](https://github.com/pgrundev/pgterm)                                          | `0.4.0`         | [Apache-2.0](https://github.com/pgrundev/pgterm/blob/v0.4.0/LICENSE)                    | PostgreSQL terminal workspace with pgbot (beta)                                                                                                                     |
| [`pggo`](https://github.com/pgrundev/pggo)                                              | `0.1.1`         | [MIT](https://github.com/pgrundev/pggo/blob/v0.1.1/LICENSE)                             | JSON SQL CLI for scripts and agents                                                                                                                                 |
| [`pgsync`](https://github.com/pgrundev/pgsync)                                          | `0.1.1`         | [Apache-2.0](https://github.com/pgrundev/pgsync/blob/v0.1.1/LICENSE)                    | PostgreSQL snapshots and CDC (beta)                                                                                                                                 |
| [`pg-timetable`](https://github.com/cybertec-postgresql/pg_timetable)                   | `7.1.0`         | [PostgreSQL](https://github.com/cybertec-postgresql/pg_timetable/blob/master/LICENSE)   | Advanced scheduling for PostgreSQL                                                                                                                                  |
| [`timescaledb-tools`](https://github.com/timescale/timescaledb-tune)                    | `0.19.1-3PGSTY` | [Apache-2.0](https://github.com/timescale/timescaledb-tune/blob/main/LICENSE)           | tune 0.19.1 + parallel-copy 0.14.1                                                                                                                                  |
| [`timescaledb-event-streamer`](https://github.com/noctarius/timescaledb-event-streamer) | `0.20.0`        | [Apache-2.0](https://github.com/noctarius/timescaledb-event-streamer/blob/main/LICENSE) | CDC on timescaledb hypertable                                                                                                                                       |
| [`tigerfs`](https://github.com/timescale/tigerfs)                                       | `0.7.0`         | [MIT](https://github.com/timescale/tigerfs/blob/main/LICENSE)                           | Mount PostgreSQL as a filesystem                                                                                                                                    |
| [`dblab`](https://github.com/danvergara/dblab)                                          | `0.55.3`        | [MIT](https://github.com/danvergara/dblab/blob/main/LICENSE)                            | Multi-database CLI tool |
| [`rainfrog`](https://github.com/achristmascarl/rainfrog)                                | `0.4.7`         | [MIT](https://github.com/achristmascarl/rainfrog/blob/main/LICENSE)                     | Terminal Postgres database management tool                                                                                                                          |
| [`sql-studio`](https://github.com/frectonz/sql-studio)                                  | `0.1.54`        | [MIT](https://github.com/frectonz/sql-studio/blob/main/LICENSE)                         | Terminal SQL database explorer                                                                                                |
| [`sqlcmd`](https://github.com/microsoft/go-sqlcmd)                                      | `1.11.0`        | [MIT](https://github.com/microsoft/go-sqlcmd/blob/main/LICENSE)                         | MS SQL Server CLI client                                                                                                      |
| [`asciinema`](https://github.com/asciinema/asciinema)                                   | `3.2.1`         | [GPL-3.0](https://github.com/asciinema/asciinema/blob/main/LICENSE)                     | Terminal session recorder and player                                                                                                                                |
| [`pev2`](https://github.com/dalibo/pev2)                                                | `1.25.0`        | [PostgreSQL](https://github.com/dalibo/pev2/blob/master/LICENSE.md)                     | PostgreSQL explain visualizer 2                                                                                                                                     |
| [`sealos`](https://github.com/labring/sealos/releases/tag/v5.0.1)                       | `5.0.1`         | [Apache-2.0](https://github.com/labring/sealos/blob/v5.0.1/LICENSE)                     | Permanently locked; no further updates; local 2PGSTY rebuild; locally indexed; historical 5.1.1 removed; APT/DNF default to the locked version |
| [`v2ray`](https://github.com/v2fly/v2ray-core)                                          | `5.53.0`        | [MIT](https://github.com/v2fly/v2ray-core/blob/master/LICENSE)                          | Build proxies to bypass network restrictions                                                                                                                        |
| [`xray`](https://github.com/XTLS/Xray-core)                                             | `26.11.9`       | [MPL-2.0](https://github.com/XTLS/Xray-core/blob/main/LICENSE)                          | Next-generation proxy core with advanced routing and transports                                                                                                     |
| [`gost`](https://github.com/ginuerzh/gost)                                              | `2.12.0`        | [MIT](https://github.com/ginuerzh/gost/blob/master/LICENSE)                             | General-purpose tunneling and proxy tool written in Go                                                                                                              |
| [`sabiql`](https://github.com/riii111/sabiql)                                           | `3.3.0`         | [MIT](https://github.com/riii111/sabiql/blob/main/LICENSE)                              | Modern SQL client for PostgreSQL and MySQL |
| [`postgrest`](https://github.com/PostgREST/postgrest)                                   | `16.8.0`          | [MIT](https://github.com/PostgREST/postgrest/blob/main/LICENSE)                         | PostgreSQL RESTful API server (PostgreSQL 14+) |
| [`npgsqlrest`](https://github.com/NpgsqlRest/NpgsqlRest)                                | `4.2.0`         | [MIT](https://github.com/NpgsqlRest/NpgsqlRest/blob/v4.2.0/LICENSE)                     | .NET PostgreSQL REST API generator |
| [`caddy`](https://github.com/caddyserver/caddy)                                         | `2.11.9`        | [Apache-2.0](https://github.com/caddyserver/caddy/blob/master/LICENSE)                  | Web server with automatic HTTPS                                                                                                                                     |
| [`lego`](https://github.com/go-acme/lego/releases/tag/v5.9.0) | `5.10.0` | [MIT](https://github.com/go-acme/lego/blob/v5.9.0/LICENSE) | ACME client for obtaining and renewing TLS certificates. Local version `5.10.2` awaits publication |
| [`wg`](https://git.zx2c4.com/wireguard-tools/tag/?h=v1.0.20260223) | `1.0.20260223-1PGSTY` | [GPL-2.0-only](https://git.zx2c4.com/wireguard-tools/tree/COPYING?h=v1.0.20260223) | WireGuard userspace tools. Conflicts with `wireguard-tools`. Both architectures are indexed in the signed local APT and YUM repositories. |
| [`hugo`](https://github.com/gohugoio/hugo)                                              | `0.172.0`       | [Apache-2.0](https://github.com/gohugoio/hugo/blob/master/LICENSE)                      | Fast static site generator. Local version `0.172.1` awaits publication |
| [`cloudflared`](https://github.com/cloudflare/cloudflared)                              | `2026.12.0`     | [Apache-2.0](https://github.com/cloudflare/cloudflared/blob/master/LICENSE)             | Cloudflare tunnel client |
| [`headscale`](https://github.com/juanfont/headscale)                                    | `0.29.8`        | [BSD-3](https://github.com/juanfont/headscale/blob/main/LICENSE)                        | Self-hosted Tailscale control server                                                                                                                                |
| [`tailcat`](https://github.com/tailscale/tailcat)                                       | `0.8.0`         | [BSD-3](https://github.com/tailscale/tailcat/blob/main/LICENSE)                         | Netcat-like tool over Tailscale's data plane without its control plane                                                                                              |
| [`stalwart`](https://github.com/stalwartlabs/stalwart)                                  | `1.2.1`         | [AGPLv3](https://github.com/stalwartlabs/stalwart/blob/main/LICENSE)                    | Mail and collaboration server; 0.16.x upgrades require database migration; 1.2.3 is built. Admission is on hold pending redistribution authorization for its SELv2 Enterprise components |
| [`maddy`](https://github.com/foxcpp/maddy)                                              | `0.9.8`         | [GPL-3.0](https://github.com/foxcpp/maddy/blob/master/LICENSE)                          | Lightweight mail server                                                                                                       |
{.wide .expand}

## AI

AI agents, MCP toolboxes, coding IDEs, Python/Go/Node tools...

| Name                                                       | Version         | License                                                                    | Comment                                                                                                                                                                                          |
|:-----------------------------------------------------------|:----------------|:---------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`claude-code`](https://github.com/anthropics/claude-code) | `2.1.345`       | [Proprietary](https://www.anthropic.com/legal/terms)                       | Official Anthropic packages; upstream bytes retained in dist; repository RPM copies carry PGSTY signatures; legacy `claude` needs a package-name migration. Local version `2.1.346` awaits publication |
| [`opencode`](https://github.com/anomalyco/opencode)        | `1.19.6-1PGSTY` | [MIT](https://github.com/anomalyco/opencode/blob/main/LICENSE)             | Terminal AI coding assistant. Local version `2.5.1` awaits publication |
| [`codex`](https://github.com/openai/codex)                 | `0.177.1`       | [Apache-2.0](https://github.com/openai/codex/blob/main/LICENSE)            | OpenAI coding agent CLI. Local version `0.177.3` awaits publication |
| [`pi-coding-agent`](https://github.com/earendil-works/pi)  | `1.9.1`         | [MIT](https://github.com/earendil-works/pi/blob/v1.8.0/LICENSE)            | Extensible terminal coding agent. Local version `1.10.0` awaits publication |
| [`crush`](https://github.com/charmbracelet/crush)          | `1.0.0`       | [FSL-1.1-MIT](https://github.com/charmbracelet/crush/blob/main/LICENSE.md) | Charm's terminal AI coding agent |
| [`agentsview`](https://github.com/kenn-io/agentsview)      | `0.51.0`        | [MIT](https://github.com/kenn-io/agentsview/blob/main/LICENSE)             | Browse and replay AI coding agent trajectories in terminal |
| [`t3code`](https://github.com/pingdotgg/t3code)            | `0.1.15`        | [MIT](https://github.com/pingdotgg/t3code/blob/v0.1.15/LICENSE)            | T3 Code desktop. Both RPMs and the official amd64 DEB require glibc 2.34+. The official arm64 DEB, KDE capture and arm64 Cursor sandbox require 2.39+ |
| [`orca-ide`](https://github.com/stablyai/orca)             | `1.4.305` | [MIT](https://github.com/stablyai/orca/blob/v1.4.301/LICENSE)              | Orca desktop; official DEB/RPM for both architectures. Local version `1.4.307` awaits publication |
| [`code`](https://code.visualstudio.com/)                   | `1.150.0`       | [Microsoft](https://code.visualstudio.com/license)                         | Visual Studio Code editor |
| [`code-server`](https://github.com/coder/code-server)      | `4.150.0` | [MIT](https://github.com/coder/code-server/blob/main/LICENSE)              | VS Code in the browser |
| [`mcp-toolbox`](https://github.com/googleapis/mcp-toolbox) | `1.20.0`        | [Apache-2.0](https://github.com/googleapis/mcp-toolbox/blob/main/LICENSE)  | Google database MCP server |
| [`uv`](https://github.com/astral-sh/uv)                    | `0.13.14`       | [MIT](https://github.com/astral-sh/uv/blob/main/LICENSE-MIT)               | Next-gen Python package manager |
| [`golang`](https://golang.org/)                            | `1.27.5`        | [BSD-3](https://github.com/golang/go/blob/master/LICENSE)                  | Go compiler                                                                                                                                                                                      |
| [`nodejs`](https://nodejs.org/)                            | `26.15.0`       | [MIT/Mixed](https://github.com/nodejs/node/blob/main/LICENSE)              | Node.js 26 LTS server-side JavaScript runtime |
{.wide .expand}

## Build toolchains

| Name              | Version  | Notes                                                         |
|-------------------|----------|---------------------------------------------------------------|
| `rust-toolchain` | `1.100.1` | Current Rust toolchain; private prefix |
| `cargo-pgrx-0191` | `0.19.1` | Retained exact version slot                                   |
| `cargo-pgrx-0192` | `0.19.2` | New exact version slot, built natively on EL8                 |
| `cargo-pgrx-0193` | `0.19.3` | New exact version slot; 0191/0192 retained; native EL8 builds |
| `cargo-pgrx-0194` | `0.19.4` | Rust >= 1.96.0; PostgreSQL 13–19 |
| `cargo-pgrx-0195` | `0.19.5` | Rust >= 1.96.0, PG13–19 |
| `cargo-pgrx-0200` | `0.20.0` | Rust >= 1.99.1; PG15–19 |
| `cargo-pgrx-0201` | `0.20.1` | Rust >= 1.99.1, PG15–19 |
{.wide .expand}
