---
title: Managing PostgreSQL Component Services
linkTitle: Component Admin
weight: 70
description: Use systemctl to manage PostgreSQL cluster component services - start, stop, restart, reload, and status check.
icon: fa-solid fa-gears
module: [PGSQL]
categories: [Task]
---

## Overview

The Pigsty PGSQL module has multiple components.
Each component runs as a systemd service on nodes, except [**pgBackRest**](/docs/concept/arch/pgsql#pgbackrest).

To maintain production PostgreSQL clusters, learn how these components work and how to manage them.

| Component          | Port       | Service Name           | Description                                    |
|:-------------------|:-----------|:-----------------------|:-----------------------------------------------|
| Patroni            | **`8008`** | `patroni`              | HA manager, manages PostgreSQL lifecycle       |
| PostgreSQL         | **`5432`** | `postgres`             | Placeholder service, not used, for emergency   |
| Pgbouncer          | **`6432`** | `pgbouncer`            | Connection pooling middleware, traffic entry   |
| PgBackRest         | -          | -                      | pgBackRest has no daemon service               |
| HAProxy            | **`543x`** | `haproxy`              | Load balancer, exposes database services       |
| pg_exporter        | **`9630`** | `pg_exporter`          | PostgreSQL metrics exporter                    |
| pgbouncer_exporter | **`9631`** | `pgbouncer_exporter`   | Pgbouncer metrics exporter                     |
| pgbackrest_exporter | **`9854`** | `pgbackrest_exporter`  | pgBackRest backup metrics exporter             |
| vip-manager        | -          | `vip-manager`          | Optional, manages L2 VIP address floating      |
{.full-width .wide .expand}

> [!WARNING] Important
> **Do not manage the PostgreSQL service directly with systemctl.**
> Patroni manages PostgreSQL. Use [**`patronictl`**](/docs/pgsql/admin/patroni) commands.
> Direct PostgreSQL operations can make Patroni state inconsistent and trigger an unexpected failover.
> Use the `postgres` service only for emergencies when Patroni fails.


----------------

## Quick Reference

| Operation    | Command                         |
|:-------------|:--------------------------------|
| Start        | `systemctl start <service>`     |
| Stop         | `systemctl stop <service>`      |
| Restart      | `systemctl restart <service>`   |
| Reload       | `systemctl reload <service>`    |
| Status       | `systemctl status <service>`    |
| Logs         | `journalctl -u <service> -f`    |
| Enable       | `systemctl enable <service>`    |
| Disable      | `systemctl disable <service>`   |

Common service names: `patroni`, `pgbouncer`, `haproxy`, `pg_exporter`, `pgbouncer_exporter`, `pgbackrest_exporter`, `vip-manager`


----------------

## Patroni

[**Patroni**](https://patroni.readthedocs.io/) manages PostgreSQL high availability.
It controls startup, shutdown, failure detection, and automatic failover.
It is the core component of the PGSQL module and manages the PostgreSQL process.
Do not manage the postgres service directly with systemctl.

**Start Patroni**

```bash
systemctl start patroni     # Start Patroni (also starts PostgreSQL)
```

After startup, Patroni automatically starts PostgreSQL.
On the first startup, the instance role determines the action:
- Primary: Initialize or recover the data directory.
- Replica: Clone data from the primary and establish replication.

**Stop Patroni**

```bash
systemctl stop patroni      # Stop Patroni (also stops PostgreSQL)
```

Stopping Patroni shuts down PostgreSQL gracefully.
If the instance is the primary and automatic failover is active, this operation may trigger a failover.

**Restart Patroni**

```bash
systemctl restart patroni   # Restart Patroni (also restarts PostgreSQL)
```

A restart causes a short service interruption.
For production clusters, use `pg restart` for a rolling restart.

**Reload Patroni**

```bash
systemctl reload patroni    # Reload Patroni config
```

A reload reads the configuration file again.
It applies parameters that PostgreSQL can change without a restart.

**View Status & Logs**

```bash
systemctl status patroni    # View Patroni service status
journalctl -u patroni -f    # Real-time Patroni logs
journalctl -u patroni -n 100 --no-pager  # Last 100 lines
```

**Config file**: `/etc/patroni/patroni.yml`

> **Best Practice**: Use [**`patronictl`**](/docs/pgsql/admin/patroni) instead of systemctl to manage PostgreSQL clusters.


----------------

## Pgbouncer

[**Pgbouncer**](https://www.pgbouncer.org/) provides lightweight PostgreSQL connection pooling.
Business traffic usually goes through Pgbouncer on port 6432, rather than directly to PostgreSQL on port 5432.
This reuses connections and protects the database.

**Start Pgbouncer**

```bash
systemctl start pgbouncer
```

**Stop Pgbouncer**

```bash
systemctl stop pgbouncer
```

Note: Stopping Pgbouncer disconnects all pooled business connections.

**Restart Pgbouncer**

```bash
systemctl restart pgbouncer
```

A restart disconnects all existing connections.
To apply only configuration changes, use `reload`.

**Reload Pgbouncer**

```bash
systemctl reload pgbouncer
```

A reload reads configuration files, such as user lists and pool parameters, again.
It does not disconnect existing connections.

**View Status & Logs**

```bash
systemctl status pgbouncer
journalctl -u pgbouncer -f
```

**Config files**:
- Main config: `/etc/pgbouncer/pgbouncer.ini`
- HBA rules: `/etc/pgbouncer/pgb_hba.conf`
- User list: `/etc/pgbouncer/userlist.txt`
- User options: `/etc/pgbouncer/useropts.txt`
- Database list: `/etc/pgbouncer/database.txt`

**Admin Console**

```bash
psql -p 6432 -U postgres -d pgbouncer  # Connect to Pgbouncer admin console
```

Common admin commands:

```sql
SHOW POOLS;      -- View pool status
SHOW CLIENTS;    -- View client connections
SHOW SERVERS;    -- View backend server connections
SHOW STATS;      -- View statistics
RELOAD;          -- Reload config
PAUSE;           -- Pause all pools
RESUME;          -- Resume all pools
```


----------------

## HAProxy

[**HAProxy**](https://www.haproxy.org/) is a high-performance load balancer.
It routes traffic to the correct PostgreSQL instances.
Pigsty uses HAProxy to expose [**services**](/docs/pgsql/service/).
HAProxy routes traffic by instance role (primary or replica) and health status.

**Start HAProxy**

```bash
systemctl start haproxy
```

**Stop HAProxy**

```bash
systemctl stop haproxy
```

Note: Stopping HAProxy disconnects all load-balanced connections.

**Restart HAProxy**

```bash
systemctl restart haproxy
```

**Reload HAProxy**

```bash
systemctl reload haproxy
```

HAProxy can reload without disconnecting existing connections.
Use `reload` to apply configuration changes.

**View Status & Logs**

```bash
systemctl status haproxy
journalctl -u haproxy -f
```

**Config files**: The main configuration is `/etc/haproxy/haproxy.cfg`.
Pigsty stores generated service fragments in `/etc/haproxy/conf.d/`.

**Admin Interface**

HAProxy provides a web admin interface, default port 9101:

```text
http://<node_ip>:9101/haproxy/<nodename>/
```

The default administration username is `admin`.
Set its password with [**`haproxy_admin_password`**](/docs/node/param#haproxy_admin_password).


----------------

## pg_exporter

[**pg_exporter**](https://exp.pgsty.com/deploy/#pigsty) exports PostgreSQL performance metrics for Prometheus.

**Start pg_exporter**

```bash
systemctl start pg_exporter
```

**Stop pg_exporter**

```bash
systemctl stop pg_exporter
```

After you stop the exporter, VictoriaMetrics cannot collect PostgreSQL metrics from this instance.

**Restart pg_exporter**

```bash
systemctl restart pg_exporter
```

**View Status & Logs**

```bash
systemctl status pg_exporter
journalctl -u pg_exporter -f
```

**Config file**: `/etc/pg_exporter.yml`

**Verify Metrics**

```bash
curl -s localhost:9630/metrics | head -20
```

### Upgrade PG Exporter {#upgrade-pg-exporter}

If the cluster restricts system functions, run this check before upgrading. Use the monitoring role in the exporter's main connection database (`postgres` by default).

```sql
SELECT has_function_privilege('pg_catalog.pg_stat_get_wal_receiver()', 'EXECUTE');
```

If the result is `false`, the new standby query fails and reports `pg_up=0`. In a custom template, replace the entire `CASE … END AS lag` expression in `pg_replica_only` with `NULL::float AS lag`. This returns `NaN` for `pg_lag` and preserves the other base metrics. See [**standby lag and permissions**](https://exp.pgsty.com/collectors/#replica-lag).

1. Upgrade the `pg-exporter` package on the target nodes. For offline installs, first check that the repository carries the desired version. Keep the Pigsty-managed files and review any `.rpmnew` or `.dpkg-dist` files. Merge the updated SQL into any custom `pg_exporter_config` before deployment.
2. Run the updated Pigsty playbooks on the admin node to render the configuration and restart the services. Both `pg_exporter` and `pgbouncer_exporter` run the same executable. This example targets `pg-test`. Run the second command only if you have configured remote targets in `pg_exporters`.

   ```bash
   ./pgsql.yml -i pigsty.yml -l pg-test -t pg_exporter,pgbouncer_exporter
   ./pgsql-monitor.yml -i pigsty.yml -l infra -t pg_exporters
   ```

3. Check the running version and metrics on each target node. For pool monitoring, also check `/version` and `pgbouncer_up` on port 9631. Use the inventory ports for remote targets.

   ```bash
   curl -fsS localhost:9630/version
   curl -fsS localhost:9630/metrics | grep -E '^(pg_up |pg_lag |# TYPE pg_seq_last_value )'
   ```

4. Update the Grafana dashboards and VMAlert rules on the infra nodes. Check [**standby lag and streaming alerts**](/docs/pgsql/monitor/#streaming) and confirm that **PGSQL Table** uses `delta()` to show net sequence changes.


----------------

## pgbouncer_exporter

**pgbouncer_exporter** is Pgbouncer's Prometheus metrics exporter.

**Start/Stop/Restart**

```bash
systemctl start pgbouncer_exporter
systemctl stop pgbouncer_exporter
systemctl restart pgbouncer_exporter
```

**View Status & Logs**

```bash
systemctl status pgbouncer_exporter
journalctl -u pgbouncer_exporter -f
```

**Verify Metrics**

```bash
curl -s localhost:9631/metrics | head -20
```


----------------

## pgbackrest_exporter

**pgbackrest_exporter** exports pgBackRest backup status metrics on port `9854` by default.

**Start/Stop/Restart**

```bash
systemctl start pgbackrest_exporter
systemctl stop pgbackrest_exporter
systemctl restart pgbackrest_exporter
```

**View Status & Logs**

```bash
systemctl status pgbackrest_exporter
journalctl -u pgbackrest_exporter -f
```

**Config file**: `/etc/default/pgbackrest_exporter`

**Verify Metrics**

```bash
curl -s localhost:9854/metrics | head -20
```


----------------

## vip-manager

[**vip-manager**](https://github.com/cybertec-postgresql/vip-manager) is an optional component that moves an L2 VIP between nodes.
When [**`pg_vip_enabled`**](/docs/pgsql/param#pg_vip_enabled) is enabled, vip-manager binds the VIP to the current primary node.

**Start vip-manager**

```bash
systemctl start vip-manager
```

**Stop vip-manager**

```bash
systemctl stop vip-manager
```

After you stop vip-manager, it releases the VIP address from the current node.

**Restart vip-manager**

```bash
systemctl restart vip-manager
```

**View Status & Logs**

```bash
systemctl status vip-manager
journalctl -u vip-manager -f
```

**Config file**: `/etc/default/vip-manager.yml`

**Verify VIP Binding**

```bash
ip addr show           # Check network interfaces, verify VIP binding
pg list <cls>          # Confirm primary location
```


----------------

## Startup Order & Dependencies

Recommended PGSQL module component startup order:

```text
1. patroni              # Start Patroni first (auto-starts PostgreSQL)
2. pgbouncer            # Then start connection pool
3. haproxy              # Start load balancer
4. pg_exporter          # Start metrics exporters
5. pgbouncer_exporter
6. pgbackrest_exporter
7. vip-manager          # Finally start VIP manager (if enabled)
```

Stop the components in reverse order.
Pigsty playbooks handle these dependencies automatically.

**Batch Start All Services**

```bash
systemctl start patroni pgbouncer haproxy pg_exporter pgbouncer_exporter pgbackrest_exporter
```

**Batch Stop All Services**

```bash
systemctl stop pgbackrest_exporter pgbouncer_exporter pg_exporter haproxy pgbouncer patroni
```


----------------

## Common Troubleshooting

**Service Startup Failure**

```bash
systemctl status <service>        # View service status
journalctl -u <service> -n 50     # View recent logs
journalctl -u <service> --since "5 min ago"  # Last 5 minutes logs
```

**Patroni Won't Start**

| Symptom | Possible Cause | Solution |
|:--------|:---------------|:---------|
| Can't connect to etcd | etcd cluster unavailable | Check etcd service status |
| Data dir permission error | File ownership not postgres | `chown -R postgres:postgres /pg/data` |
| Port in use | Leftover PostgreSQL process | `pg_ctl stop -D /pg/data` or `kill` |

**Pgbouncer Won't Start**

| Symptom | Possible Cause | Solution |
|:--------|:---------------|:---------|
| Config syntax error | INI format error | Check `/etc/pgbouncer/pgbouncer.ini` |
| Port in use | Port 6432 already used | `lsof -i :6432` |
| userlist.txt permissions | Incorrect file permissions | `chmod 600 /etc/pgbouncer/userlist.txt` |
{.wide .expand}

**HAProxy Won't Start**

| Symptom | Possible Cause | Solution |
|:--------|:---------------|:---------|
| Config syntax error | Invalid main configuration or service fragment | `haproxy -Ws -f /etc/haproxy/haproxy.cfg -f /etc/haproxy/conf.d -c -q` |
| Port in use | Service port conflict | `lsof -i :5433` |


----------------

## Related Documentation

- [**Patroni Management**](/docs/pgsql/admin/patroni/): Manage PostgreSQL HA with patronictl
- [**Cluster Management**](/docs/pgsql/admin/cluster/): Create, scale, destroy clusters
- [**Service Configuration**](/docs/pgsql/service/): HAProxy service definition and config
- [**Monitoring System**](/docs/pgsql/monitor/): PostgreSQL monitoring and alerting
