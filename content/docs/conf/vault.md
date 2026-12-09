---
title: demo/vault
weight: 1048
description: Four-node VAULT example with one INFRA node and a three-member OpenBao cluster behind an L2 VIP
icon: fas fa-vault
categories: [Reference]
---

The `demo/vault` template deploys only INFRA, NODE, and VAULT on four nodes.
One INFRA node is joined by a three-member OpenBao cluster, and a node L2 VIP provides the `vault.pigsty` endpoint.


--------

## Overview

- Config Name: `demo/vault`
- Node Count: 4
- `infra`: `10.10.10.10`, for monitoring, alerting, and the local software repo
- `vault`: three members on `10.10.10.11` to `10.10.10.13`, tolerating one member failure
- Endpoint: `https://vault.pigsty:8200`, resolving to the L2 VIP `10.10.10.8`
- Module Status: VAULT GA

```bash
./configure -c demo/vault
./deploy.yml
```

The `deploy.yml` playbook deploys INFRA, NODE, and VAULT in order, so a separate `vault.yml` run is unnecessary.
The local repository enables `infra,node`, excludes `pgsql-utility` from the default package list, and caches `openbao`.


--------

## Content

Source: [`pigsty/conf/demo/vault.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/vault.yml)

{{< include file="yaml/demo/vault.yml" code=true lang="yaml" >}}


--------

## Explanation

- The three members share `node_cluster: vault` and enable an L2 VIP on that node cluster. `node_etc_hosts` resolves `vault.pigsty` to the VIP.
- OpenBao listens on all addresses. The member holding the VIP answers directly, and a standby forwards requests to the active member.
- For a single-node lab, use the commented single-member `vault` group instead and point `vault.pigsty` at that member.
- Set [`vault_audit_retention`](/docs/vault/param#vault_audit_retention) when audit logs must be kept longer.
- After deployment, the unseal key, root token, and initial snapshot are in `files/pki/vault/` on the admin node. Back them up at once.
- Addresses and passwords in the template are demo values. Change them to match your topology and security requirements.

See the [VAULT module](/docs/vault/) for more.
