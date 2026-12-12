# demo/vault

> Four-node VAULT example with one INFRA node and a three-member OpenBao cluster behind an L2 VIP

---

LLMS index: [llms.txt](/llms.txt)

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

```yaml
---
#==============================================================#
# File      :   vault.yml
# Desc      :   pigsty: 4 node vault demo (openbao 3-member raft + l2 vip)
# Ctime     :   2026-11-25
# Mtime     :   2026-12-08
# Docs      :   https://pigsty.io/docs/vault
# License   :   Apache-2.0 @ https://pigsty.io/docs/about/license/
# Copyright :   2018-2026  Ruohang Feng / Vonng (rh@vonng.com)
#==============================================================#

# One pass installation with:
# ./deploy.yml
#==============================================================#
# 1.  vault-1 @ 10.10.10.11:8200 \
# 2.  vault-2 @ 10.10.10.12:8200 --- vault.pigsty:8200 -> 10.10.10.8 (l2 vip)
# 3.  vault-3 @ 10.10.10.13:8200 /
#==============================================================#
# every member listens on all addresses: the one holding the vip answers,
# and a standby forwards requests to the active member.
# export BAO_ADDR=https://vault.pigsty:8200 BAO_CACERT=/etc/pki/ca.crt
# root token, recovery keys & unseal key: files/pki/vault/ on the admin node


all:
  children:

    # infra cluster for proxy, monitor, alert, etc...
    infra: { hosts: { 10.10.10.10: { infra_seq: 1 } } }

    # vault cluster with 3 members, tolerates one member failure
    vault:
      hosts:
        10.10.10.11: { vault_seq: 1 }
        10.10.10.12: { vault_seq: 2 }
        10.10.10.13: { vault_seq: 3 }
      vars:
        vault_cluster: vault

        # bind a node l2 vip (10.10.10.8) to vault cluster as the service entry
        node_cluster: vault
        vip_enabled: true
        vip_vrid: 129
        vip_address: 10.10.10.8

    # single-member lab: use this group instead, and point vault.pigsty to 10.10.10.10
    #vault: { hosts: { 10.10.10.10: { vault_seq: 1 } } }

  vars:
    version: v4.7.0                   # pigsty version string
    admin_ip: 10.10.10.10             # admin node ip address
    region: default                   # upstream mirror region: default|china|europe

    # build a local repo with openbao for the vault module (without PostgreSQL packages)
    repo_modules: infra,node
    repo_packages: "{{ repo_packages_default | reject('equalto', 'pgsql-utility') | list }}"
    repo_extra_packages: [ openbao ]

    infra_portal:                     # infra services exposed via portal
      home : { domain: i.pigsty }     # default domain name

    node_etc_hosts: ["10.10.10.8 vault.pigsty"] # domain name to access vault from all nodes (required)
    #vault_audit_retention: 7         # audit log retention in days, raise it for compliance (e.g. 90)

    #----------------------------------------------#
    # PASSWORD : https://pigsty.io/docs/setup/security/
    #----------------------------------------------#
    grafana_admin_password: pigsty
    haproxy_admin_password: pigsty
...
```


--------

## Explanation

- The three members share `node_cluster: vault` and enable an L2 VIP on that node cluster. `node_etc_hosts` resolves `vault.pigsty` to the VIP.
- OpenBao listens on all addresses. The member holding the VIP answers directly, and a standby forwards requests to the active member.
- For a single-node lab, use the commented single-member `vault` group instead and point `vault.pigsty` at that member.
- Set [`vault_audit_retention`](/docs/vault/param/#vault_audit_retention) when audit logs must be kept longer.
- After deployment, the unseal key, root token, and initial snapshot are in `files/pki/vault/` on the admin node. Back them up at once.
- Addresses and passwords in the template are demo values. Change them to match your topology and security requirements.

See the [VAULT module](/docs/vault/) for more.
