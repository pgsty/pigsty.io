---
title: Parameters
weight: 475
description: Pigsty v4.7 parameters, upgrade changes, and module reference
icon: fa-solid fa-sliders
categories: [Reference]
---

Pigsty v4.7 defines **406 public parameters** in `files/cmdb.sql` across 12 modules, including deployment and protected removal settings. See [Modules](/docs/ref/module/) for support levels.

## Upgrading from v4.6

Comparing [`files/cmdb.sql`](https://github.com/pgsty/pigsty/blob/main/files/cmdb.sql) across the two versions gives 12 new names and five removed names. The total rises from **399** to **406**. Review old names and explicit overrides in your inventory.

| Module | New parameters | Defaults and migration |
|:-----|:------|:-----------------|
| INFRA | [`acme_sign`](/docs/infra/param/#acme_sign), [`acme_curve`](/docs/infra/param/#acme_curve), [`acme_options`](/docs/infra/param/#acme_options) | Issuance is off by default. The key curve defaults to `ec384`. Pigsty falls back to `certbot_sign` if `acme_sign` is absent. Migrate `certbot_email` and `certbot_options` to lego syntax. |
| INFRA | [`dns_upstreams`](/docs/infra/param/#dns_upstreams), [`grafana_anon_enabled`](/docs/infra/param/#grafana_anon_enabled) | An empty list lets dnsmasq use `/etc/resolv.conf`. Grafana allows anonymous viewing by default. The `ha/safe` template disables it. |
| PGSQL | [`pg_sans`](/docs/pgsql/param/#pg_sans), [`pg_ssl_groups`](/docs/pgsql/param/#pg_ssl_groups) | No additional certificate SANs by default. On PG18+, TLS key exchange groups default to `auto` and can be set globally or per cluster. |
| PGSQL | [`pg_secret_key`](/docs/pgsql/param/#pg_secret_key), [`pg_getkey_script`](/docs/pgsql/param/#pg_getkey_script) | Supabase Vault and pgsodium share these settings. `pgsodium_key` remains a fallback. Rename `pgsodium_getkey_script` and preserve your existing key. |
| PGSQL | [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal) | Off by default. Percona TDE and Mimus can decrypt WAL before archiving and encrypt it again during restore. Protect the backup repository separately. |
| DOCKER | [`docker_firewall_backend`](/docs/docker/param/#docker_firewall_backend) | Defaults to `auto`, selecting a firewall backend for the platform. |
| VAULT | [`vault_audit_retention`](/docs/vault/param/#vault_audit_retention) | OpenBao retains seven rotated audit logs by default. |
{.wide .expand}

Several existing parameters have changed.

- [`pg_role`](/docs/pgsql/param/#pg_role) no longer defaults to `replica`. You can assign a shared role to a group and override it on the primary. Each physical cluster needs exactly one `primary`.
- [`pg_parameters`](/docs/pgsql/param/#pg_parameters) now supports global, cluster, and instance scope. [`pg_default_roles`](/docs/pgsql/param/#pg_default_roles) sets `pg_stat_statements.track: none` for `dbuser_monitor`.
- [`node_admin_ssh_exchange`](/docs/node/param/#node_admin_ssh_exchange) defaults to `false`. Nodes no longer exchange administrator SSH public keys by default.
- [`kafka_rm_data`](/docs/kafka/param/#kafka_rm_data) defaults to `null`. Removing the entire cluster deletes data by default. Removing one member preserves its data by default.
- [`claude_package`](/docs/vibe/param/#claude_package) defaults to `claude-code`, replacing `claude`.

--------

## Module Parameter Navigation

| Module | Groups | Parameters | Description |
|:----------------------------------:|:------:|:-------:|:-------------------------------------|
| [**`PGSQL`**](/docs/pgsql/param) | 10 | 128 | PostgreSQL HA, backups, and PITR |
| [**`INFRA`**](/docs/infra/param) | 10 | 75 | Repositories and Victoria observability |
| [**`NODE`**](/docs/node/param) | 11 | 73 | Node initialization, tuning, and operations baseline |
| [**`ETCD`**](/docs/etcd/param) | 2 | 13 | ETCD clusters and removal safeguards |
| [**`VAULT`**](/docs/vault/param) | 2 | 9 | OpenBao secrets clusters and removal safeguards |
| [**`MINIO`**](/docs/minio/param) | 2 | 22 | Silo deployment, monitoring, and removal |
| [**`REDIS`**](/docs/redis/param) | 2 | 22 | Redis/Valkey deployment and removal |
| [**`DOCKER`**](/docs/docker/param) | 1 | 9 | Docker engine settings |
| [**`JUICE`**](/docs/juice/param) | 1 | 2 | JuiceFS instances and cache |
| [**`VIBE`**](/docs/vibe/param) | 6 | 18 | Code/Jupyter/Node.js/Claude/Codex |
| [**`KAFKA`**](/docs/kafka/param) | 2 | 19 | Kafka deployment, including kafka_jmx_exporter_enabled, and removal safeguards |
| [**`MYSQL`**](/docs/mysql/param) | 6 | 16 | Native MySQL 8.4 deployment, backups, monitoring, and removal |
| **Total** | **55** | **406** | Default records in files/cmdb.sql |
{.wide .expand}

> The CMDB registers 54 parameter groups. The navigation table lists 55 because it shows `INFRA_ID` and `INFRA_PACKAGE` separately. NODE also defines platform-derived `node_tuned_profile_dir` in `defaults/main.yml`, so its [**parameter page**](/docs/node/param) lists 74 entries. Native [**MYSQL 8.4**](/docs/mysql/param/#quick-reference) exposes 16 parameters, including `mysql_data`, `mysql_backup_dir`, `mysql_backup_retention`, and 3 removal safeguards. Fixed ports, versions, and timers are not public parameters.

--------

## Parameter Group Quick View

| Module | Major Groups |
|:-----------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  [**`PGSQL`**](/docs/pgsql/param)  | [`PG_ID`](/docs/pgsql/param/#pg_id), [`PG_BUSINESS`](/docs/pgsql/param/#pg_business), [`PG_INSTALL`](/docs/pgsql/param/#pg_install), [`PG_BOOTSTRAP`](/docs/pgsql/param/#pg_bootstrap), [`PG_PROVISION`](/docs/pgsql/param/#pg_provision), [`PG_BACKUP`](/docs/pgsql/param/#pg_backup), [`PG_PITR`](/docs/pgsql/param/#pg_pitr-group), [`PG_ACCESS`](/docs/pgsql/param/#pg_access), [`PG_MONITOR`](/docs/pgsql/param/#pg_monitor), [`PG_REMOVE`](/docs/pgsql/param/#pg_remove)                                |
|  [**`INFRA`**](/docs/infra/param)   | [`META`](/docs/infra/param/#meta), [`CA`](/docs/infra/param/#ca), [`INFRA_ID`](/docs/infra/param/#infra_id), [`REPO`](/docs/infra/param/#repo), [`INFRA_PACKAGE`](/docs/infra/param/#infra_package), [`NGINX`](/docs/infra/param/#nginx), [`DNS`](/docs/infra/param/#dns), [`VICTORIA`](/docs/infra/param/#victoria), [`PROMETHEUS`](/docs/infra/param/#prometheus), [`GRAFANA`](/docs/infra/param/#grafana) |
|   [**`NODE`**](/docs/node/param)    | [`NODE_ID`](/docs/node/param/#node_id), [`NODE_DNS`](/docs/node/param/#node_dns), [`NODE_PACKAGE`](/docs/node/param/#node_package), [`NODE_TUNE`](/docs/node/param/#node_tune), [`NODE_SEC`](/docs/node/param/#node_sec), [`NODE_ADMIN`](/docs/node/param/#node_admin), [`NODE_TIME`](/docs/node/param/#node_time), [`NODE_VIP`](/docs/node/param/#node_vip)<br>[`HAPROXY`](/docs/node/param/#haproxy), [`NODE_EXPORTER`](/docs/node/param/#node_exporter), [`VECTOR`](/docs/node/param/#vector) |
|   [**`ETCD`**](/docs/etcd/param)    | [`ETCD`](/docs/etcd/param/#etcd), [`ETCD_REMOVE`](/docs/etcd/param/#etcd_remove) |
|  [**`VAULT`**](/docs/vault/param)  | [`VAULT`](/docs/vault/param/#vault), [`VAULT_REMOVE`](/docs/vault/param/#vault_remove)                                                                                                                                                                                                                                                                                                                                                                                                   |
|  [**`MINIO`**](/docs/minio/param)   | [`MINIO`](/docs/minio/param/#minio), [`MINIO_REMOVE`](/docs/minio/param/#minio_remove) |
|  [**`REDIS`**](/docs/redis/param)   | [`REDIS`](/docs/redis/param/#parameter-overview), [`REDIS_REMOVE`](/docs/redis/param/#redis_remove) |
| [**`DOCKER`**](/docs/docker/param)  | [`DOCKER`](/docs/docker/param) |
|  [**`JUICE`**](/docs/juice/param)   | [`JUICE`](/docs/juice/param) |
| [**`VIBE`**](/docs/vibe/param) | [`VIBE`](/docs/vibe/param): general settings, Code-Server, JupyterLab, Node.js, Claude Code, and Codex CLI |
|  [**`KAFKA`**](/docs/kafka/param)   | [`KAFKA`](/docs/kafka/param/#parameter-overview), [`KAFKA_REMOVE`](/docs/kafka/param/#transient-protected-operational-variables) |
| [**`MYSQL`**](/docs/mysql/param) | [`MYSQL`](/docs/mysql/param/#quick-reference): identity, directories, credentials, application objects, backups, monitoring, and protected removal |
{.wide .expand}

--------

## Recommendations

- Read in this order for first deployment: [`NODE`](/docs/node/param), [`INFRA`](/docs/infra/param), [`PGSQL`](/docs/pgsql/param)
- In production, always review: `*_safeguard`, password credentials, ports, and network exposure
- Validate changes on one cluster first. Then apply them globally in batches.
