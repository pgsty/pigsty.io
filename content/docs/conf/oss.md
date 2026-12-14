---
title: build/oss
weight: 1050
description: Pigsty open-source edition offline package build environment configuration
icon: fa-solid fa-hammer
categories: [Reference]
---

The `build/oss` template configures a build environment for offline packages of the Pigsty open-source edition. Use it to build offline installation packages for multiple operating systems in batches.

This configuration is intended for developers and contributors only.


--------

## Overview

- Config Name: `build/oss`
- Node Count: Seven nodes (el9, el10, d12, d13, u22, u24, u26)
- Description: Pigsty open-source edition offline package build environment
- OS Distro: `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`

`bin/release` excludes `conf/build/`. From the root of a Git checkout, copy the template to a separate file, update the hosts and mirrors as described below, then pass `-i build-oss.yml` to the playbook. If using the standard source archive, save this page’s YAML as `build-oss.yml` and skip the copy command.

```bash
cp -i conf/build/oss.yml build-oss.yml
```

> The IP addresses, `ansible_host` aliases, and `m0.vonng.com` package mirror belong to the maintainer’s build environment. To use the inventory elsewhere, update the host addresses and SSH aliases. Replace the mirror URLs in `repo_upstream` with reachable repositories, or omit the entire override to use the platform defaults.


--------

## Content

Source: [`pigsty/conf/build/oss.yml`](https://github.com/pgsty/pigsty/blob/main/conf/build/oss.yml)

{{< include file="yaml/build/oss.yml" code=true lang="yaml" >}}


--------

## Explanation

The `build/oss` template is the build configuration for Pigsty open-source edition offline packages.

**Build Contents**:
- PostgreSQL 18 and all categorized extension packages
- Infrastructure packages (VictoriaMetrics, Grafana, Nginx, etc.)
- Node packages (monitoring agents, tools, etc.)
- Extra modules

The `vm_cpu`, `vm_mem`, and `vm_image` values are descriptive inventory metadata. The Vagrant and Terraform templates do not consume them. Configure actual VM resources in the corresponding provider specification; `vagrant/spec/oss.rb` currently assigns 2 vCPUs and 2048 MiB RAM per node.

**Supported Operating Systems**:
- EL9 (Rocky/Alma/RHEL 9)
- EL10 (Rocky 10 / RHEL 10)
- Debian 12 (Bookworm)
- Debian 13 (Trixie)
- Ubuntu 22.04 (Jammy)
- Ubuntu 24.04 (Noble)
- Ubuntu 26.04 (Resolute)

Prepare the local repository on each build node, then create and fetch the offline packages.

```bash
bin/validate build-oss.yml
./infra.yml -i build-oss.yml -l infra -t repo --list-hosts
./infra.yml -i build-oss.yml -l infra -t repo
./cache.yml -i build-oss.yml -l infra
```

A node with `repo_complete` reuses its repository. After changing the package list, [rebuild the repository](/docs/infra/admin/repo/) first. `cache_src` copies a matching source archive only if it exists on the admin node. To include the source, stage the archive and check the repository for older copies before packaging. Verify the contents of the finished bundle.

**Use Cases**:
- Pigsty developers building new versions
- Contributors testing new extensions
- Enterprise users customizing offline packages
