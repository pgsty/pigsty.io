---
title: Cloudberry
weight: 2113
description: Install Cloudberry packages, manage hosts, and monitor an existing coordinator with Pigsty.
icon: fas fa-leaf
module: [PGSQL]
categories: [Concept]
---

[Cloudberry](https://cloudberry.apache.org/) is an open-source MPP data warehouse kernel derived from the Greenplum ecosystem.
It supports large-scale parallel analytics workloads.


--------

## Overview

Pigsty v4.7 ships Cloudberry packages. On supported platforms, `node_id` maps the `gpsql` binary directory to `/usr/cloudberry`.

- Kernel package: `cloudberry`
- Mode identifier: `pg_mode: gpsql`
- Role flag: `gp_role: master | segment`
- Apache Cloudberry 2.2.0-incubating, based on PostgreSQL 14.10, build `13d3c58eaa0`.
- Package revisions are `2.2.0-1PGSTY.el10` on EL10 and `2.2.0-1PGSTY~trixie` on Debian 13. [Server versions](/docs/pgsql/kernel/#cloudberry) · [Cloudberry 2.2.0-incubating manual](https://doc.pg.center/cloudberry/v2.2/)
- Default binary directory: `/usr/cloudberry`

Pigsty delivers packages and manages hosts. Validate monitoring queries against the target version.
For MPP cluster initialization, scale-out, rebalance, and other upstream operations, you should use the official Cloudberry tools.

> The current Pigsty repository provides `cloudberry`, `cloudberry-backup`, and `cloudberry-pxf` packages for both DEB and RPM platforms.


--------

## Installation

Enroll the target hosts in [NODE](/docs/node/) and check that the enabled repositories provide `cloudberry` for the target architecture. Use a separate group to limit package installation.

```yaml
# Merge into all.children
cb-nodes:
  hosts:
    10.10.10.10: { nodename: cb-mdw-1 }
    10.10.10.11: { nodename: cb-sdw-1 }
    10.10.10.12: { nodename: cb-sdw-2 }
  vars:
    node_cluster: cb
    node_packages: [ cloudberry ]
```

```bash
./node.yml -i pigsty.yml -l cb-nodes -t node_pkg_extra --list-hosts
./node.yml -i pigsty.yml -l cb-nodes -t node_pkg_extra
```

`node_pkg_extra` installs or updates the packages in `node_packages`. This example installs only the main package. On existing clusters, review the version and upgrade plan first and keep the original deployment and initialization procedures.

--------

## Configuration

Set [`gp_role`](/docs/pgsql/param/#gp_role) to `master` for a coordinator or `segment` for a data node. Pigsty v4.7 has no dedicated Cloudberry deployment template. Setting `pg_mode: gpsql` and assigning roles does not initialize an MPP cluster.

For an existing cluster, configure a [remote exporter](/docs/pgsql/monitor/#monitor-rds) on an INFRA host for the coordinator. This example assumes the coordinator listens on `10.10.10.10:5432` and port `20001` is free on the INFRA host.

```yaml
# Merge into all.children.infra.vars, keeping existing exporters
pg_exporters:
  20001: { pg_cluster: cb-mdw, pg_seq: 1, pg_host: 10.10.10.10, pg_port: 5432 }
```

Check the monitoring account, connection parameters, and collector SQL against the target version. Run `./pgsql-monitor.yml -i pigsty.yml -l infra -e clsname=cb-mdw` to deploy the exporter and register monitoring targets. Direct segment monitoring also requires utility mode and appropriate permissions.

--------

## Client Access

Cloudberry uses the PostgreSQL wire protocol for application and BI access.
Most PostgreSQL-compatible clients, drivers, and BI tools can connect without special configuration.

Use these access guidelines:

- Applications and analytics queries should connect to the master / coordinator, not directly to segment nodes.
- Segment nodes are better treated as data/compute shards and monitoring targets.
- For a single endpoint, point DNS or [`haproxy_services`](/docs/node/param/#haproxy_services) at the coordinator. The default PGSQL services rely on Patroni health checks and cannot be used unchanged.


--------

## Extensions and Ecosystem

Cloudberry differs from native PostgreSQL with added extensions.
For extension packages in Pigsty, consider these two categories:

- Pure SQL objects or components with weak ABI coupling are usually easier to adapt.
- Extensions that depend on PGXS or the kernel C ABI often need separate validation. They may also need recompilation with the Cloudberry version and toolchain.

If your workload requires `postgis`, vector extensions, FDWs, auditing, or custom C extensions, first validate them on the target Cloudberry version.
Do not copy a native PostgreSQL extension list without this check.


--------

## Notes

- Pigsty provides packages and host management. Use Cloudberry tools for initialization, expansion, and rebalancing.
- The open-source `pgsql.yml` playbook does not provision MPP topology. Setting `pg_cluster` still requires valid `pg_role` and `pg_seq` values. [`pg_instances`](/docs/pgsql/param/#pg_instances) is reserved. It cannot deploy multiple segments on one host. The legacy `pg_preflight_skip` flag does not bypass identity checks.
- Cloudberry is an MPP distributed kernel. Native PostgreSQL operating assumptions may not apply to every Patroni / PgBouncer / PgBackRest node role.
- If you need horizontal PostgreSQL scaling rather than a full MPP warehouse, [Citus](/docs/pgsql/kernel/citus/) is usually the better first choice.


--------

## Related Docs

- [PGSQL kernel overview](/docs/pgsql/kernel/)
- [PGSQL kernel mode configuration](/docs/pgsql/config/kernel/)
- [Greenplum / GPSQL docs](/docs/pgsql/kernel/greenplum/)
