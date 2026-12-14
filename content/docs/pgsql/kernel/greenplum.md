---
title: Greenplum
weight: 2111
description: Historical Greenplum packages and monitoring existing MPP warehouses in Pigsty v4.7.
icon: fas fa-leaf
toc_hide: true
module: [PGSQL]
categories: [Concept]
---

Pigsty can monitor the hosts of existing Greenplum or YMatrixDB clusters. Check the connection options and collector SQL against the specific database version.

--------

## Overview

Only the professional/enterprise editions provide Greenplum / YMatrix cluster deployment.
This capability is not currently open source.

--------

## Installation

Historical repositories provided `open-source-greenplum-db-6` on EL7 and `open-source-greenplum-db-7` on EL8. EL7 is outside the [v4.7 OS support matrix](/docs/ref/linux/). Check the installed packages, OS, and architecture before enrolling hosts. Keep managing the database with its distribution’s tools.

For new open-source MPP installations, see [Cloudberry packages and node configuration](/docs/pgsql/kernel/cloudberry/).

--------

## Configuration

Older inventories described topology using `pg_mode: gpsql`, `pg_shard`, and [`gp_role`](/docs/pgsql/param/#gp_role). `master` denotes a coordinator and `segment` a data node. For the open-source v4.7 release, choose what you want to monitor.

- **Hosts** use [NODE](/docs/node/) with `node_cluster` and `nodename`. Host-only monitoring needs no `pg_cluster`.
- **Coordinators** can use [remote monitoring](/docs/pgsql/monitor/#monitor-rds) through [`pg_exporters`](/docs/pgsql/param/#pg_exporters). Check system views and monitoring permissions. Select compatible queries with `pg_exporter_config` if needed.
- **Segments** need separate exporters for each instance port. Direct connections usually require `gp_role=utility`. Verify connectivity with the appropriate authentication and TLS settings for your version.

[`pg_instances`](/docs/pgsql/param/#pg_instances) remains reserved. Neither `bin/validate` nor `pg_id` uses the legacy `pg_preflight_skip` flag to skip identity checks. Listing segments in `pg_instances` cannot supply host-level `pg_seq` and `pg_role` values.
