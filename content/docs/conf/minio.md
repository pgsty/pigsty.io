---
title: demo/minio
weight: 1040
description: A four-node, four-drive-per-node HA S3 object storage example, using Silo by default.
icon: fa-solid fa-box-archive
categories: [Reference]
aliases: [/docs/conf/rustfs/]
---

The `demo/minio` template deploys a four-node HA S3 object storage cluster with four drives per node, for sixteen drives in total. It retains the MINIO module's compatibility naming and explicitly sets `minio_type: silo`. Since v4.5 the role accepts only this value, and both deployment and removal roles default to `silo`. Before removal, verify this value along with the exact targets, cluster identity, and data drive paths.

For more tutorials, see the **[MINIO](/docs/minio/)** module documentation.


--------

## Overview

- Config Name: `demo/minio`
- Node Count: Four nodes
- Description: HA S3 object storage with multiple nodes and drives (Silo by default)
- OS Distro: `el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`
- Related: [`meta`](/docs/conf/meta/)

Run these commands on the admin node of a fresh installation. `-s` preserves the example addresses and `-g` generates random passwords.

```bash
./bootstrap
./configure -s -g -c demo/minio
```

Edit `pigsty.yml`. Check all four host addresses, `admin_ip`, the VIP, `vip_vrid`, the network interface, and `node_etc_hosts`. Assign an unused VIP and VRID, and [replace remaining example credentials](/docs/setup/security/). Update the HAProxy backends and console endpoints too. Verify that each host has four separate drives mounted at `/data1` through `/data4` before deploying.

```bash
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,all' --list-hosts --list-tasks
./deploy.yml -i pigsty.yml -l 'localhost,all'
```

`deploy.yml` deploys Silo after INFRA and NODE. A successful installation needs no additional `minio.yml` run. Rerunning the entire [MINIO playbook](/docs/minio/playbook/) restarts the selected members in parallel.

With `repo_enabled: false`, all four nodes install directly from the upstream repositories in `node_repo_modules: node,infra,pgsql`. The `pgsql` repository supplies dependencies for system utilities. The inventory contains no PostgreSQL cluster. For offline deployments, [prepare a local repository](/docs/infra/admin/repo/) and make sure it includes Silo.


--------

## Content

Source: [`pigsty/conf/demo/minio.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/minio.yml)

{{< include file="yaml/demo/minio.yml" code=true lang="yaml" >}}


--------

## Explanation

`demo/minio` provides a reference configuration for production object storage. It uses the Multi-Node Multi-Drive (MNMD) architecture. Its volume layout, HAProxy health checks, and clients retain MinIO-compatible interfaces.

**Key Features**:
- **Multi-Node Multi-Drive Architecture**: 4 nodes × 4 drives for a total of 16 data drives
- **L2 VIP High Availability**: Virtual IP binding via Keepalived
- **HAProxy Load Balancing**: Unified access endpoint on port 9002
- **Fine-grained Permissions**: Separate users and buckets for different applications

The playbook configures the `sss` alias for the deployment user. Check the VIP, drive count, and buckets from the admin node.

```bash
curl -fsS --cacert /etc/pki/ca.crt -o /dev/null -w '%{http_code}\n' https://sss.pigsty:9002/minio/health/live
mcli admin info sss
mcli ls sss/
```

Expect HTTP 200, 16 drives online, and three buckets named `data`, `meta`, and `pgsql`. Once DNS is configured, open the console at `https://m.pigsty`.

**Use Cases**:
- Environments requiring S3-compatible object storage
- PostgreSQL backup storage (pgBackRest remote repository)
- Data lake for big data and AI workloads
- Production environments requiring high-availability object storage

**Notes**:
- Each node requires 4 independent disks mounted at `/data1` - `/data4`
- Barn reads `vm_image` and `vm_disks`. This template requests `u24` and four 64 GiB data drives per node. Vagrant and Terraform use their own specifications. Prepare the mounts separately on existing hosts.
- We recommend at least 4 nodes for erasure coding redundancy in production.
- VIP requires proper network interface configuration (`vip_interface`)
