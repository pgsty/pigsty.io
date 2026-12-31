# demo/vault

> Four-node VAULT example with one INFRA host, three OpenBao Raft members, and local HAProxy on all four hosts

---

LLMS index: [llms.txt](/llms.txt)

---

The `demo/vault` inventory deploys INFRA, NODE, and VAULT on four hosts. HAProxy listens on the loopback interface of each host and routes applications to the active OpenBao member.


--------

## Overview

- Config Name: `demo/vault`
- Node Count: 4
- `infra` at `10.10.10.10` provides monitoring and alerting.
- `vault`: three members on `10.10.10.11` to `10.10.10.13`, tolerating one member failure
- Local endpoint `https://127.0.0.1:18200` on these four hosts only
- Module Status: VAULT GA

Run these commands on the admin node of a fresh installation. `-s` preserves the example addresses and `-g` generates random passwords.

```bash
./bootstrap
./configure -s -g -c demo/vault
```

Edit `pigsty.yml`. Check the host addresses and `admin_ip`. If you change any member addresses, update `servers` for the `openbao` service in `haproxy_services`. Replace any [remaining example credentials](/docs/setup/security/).

```bash
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,all' --list-hosts --list-tasks
./deploy.yml -i pigsty.yml -l 'localhost,all'
./vault.yml -i pigsty.yml -l vault --list-hosts
./vault.yml -i pigsty.yml -l vault
```

`deploy.yml` provisions INFRA and NODE. Run `vault.yml` separately to deploy OpenBao.

With `repo_enabled: false`, all nodes install directly from upstream repositories listed in `node_repo_modules: node,infra,pgsql`. The inventory defines no PostgreSQL cluster. For offline use, include `openbao` in your [local repository](/docs/setup/offline/).

Check the local endpoint on each of the four hosts. Expect HTTP `200` with `initialized: true`, `sealed: false`, and `standby: false`.

```bash
export BAO_ADDR=https://127.0.0.1:18200 BAO_CACERT=/etc/pki/ca.crt
curl -fsS --cacert "$BAO_CACERT" "$BAO_ADDR/v1/sys/health"
```


--------

## Content

Source: [`pigsty/conf/demo/vault.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/vault.yml)

```yaml
---
#==============================================================#
# File      :   vault.yml
# Desc      :   pigsty: 4 node vault demo (openbao 3-member raft + local HAProxy)
# Ctime     :   2026-11-25
# Mtime     :   2026-12-14
# Docs      :   https://pigsty.io/docs/vault
# License   :   Apache-2.0 @ https://pigsty.io/docs/about/license/
# Copyright :   2018-2026  Ruohang Feng / Vonng (rh@vonng.com)
#==============================================================#

# Prepare the nodes first, then deploy OpenBao explicitly.
# ./deploy.yml -i pigsty.yml -l 'localhost,all'
# ./vault.yml -i pigsty.yml -l vault
#==============================================================#
# Each of the four nodes routes 127.0.0.1:18200 to the active OpenBao member.
# After changing membership, update servers below and refresh all four proxies.
# ./node.yml -i pigsty.yml -l all -t haproxy_config
#==============================================================#
# Use the local proxy on any node.
# export BAO_ADDR=https://127.0.0.1:18200 BAO_CACERT=/etc/pki/ca.crt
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

        node_cluster: vault
        # Optional L2 VIP for clients without a local HAProxy.
        #vip_enabled: true
        #vip_vrid: 129
        #vip_address: 10.10.10.8

    # For a single-member lab, use this group and replace the servers list with just 10.10.10.10.
    #vault: { hosts: { 10.10.10.10: { vault_seq: 1 } } }

  vars:
    version: v4.7.0                   # pigsty version string
    admin_ip: 10.10.10.10             # admin node ip address
    region: default                   # upstream mirror region: default|china|europe

    repo_enabled: false               # install directly from upstream repositories
    node_repo_modules: node,infra,pgsql

    infra_portal:                     # infra services exposed via portal
      home : { domain: i.pigsty }     # default domain name

    # Pass client TLS through and check each member over HTTPS. Standbys return 429.
    haproxy_services:
      - name: openbao
        ip: 127.0.0.1
        port: 18200
        options:
          - option httpchk
          - http-check send meth GET uri /v1/sys/health ver HTTP/1.1 hdr Host vault.pigsty
          - http-check expect status 200
        default: >-
          inter 1s fastinter 500ms downinter 1s rise 1 fall 2 init-state fully-down
          on-marked-down shutdown-sessions check check-ssl check-sni vault.pigsty
          verify required verifyhost vault.pigsty ca-file /etc/pki/ca.crt
        servers:
          - { name: vault-1, ip: 10.10.10.11, port: 8200 }
          - { name: vault-2, ip: 10.10.10.12, port: 8200 }
          - { name: vault-3, ip: 10.10.10.13, port: 8200 }

    #node_etc_hosts: ["10.10.10.8 vault.pigsty"] # only for clients using the optional VIP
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

- The global [`haproxy_services`](/docs/node/param/#haproxy_services) list defines the `openbao` service. HAProxy passes the client TLS connection through to port `8200` on a member. Its separate HTTPS health check verifies `vault.pigsty` against the Pigsty CA.
- Only the active member returns `200` on `/v1/sys/health`. Standbys return `429` and receive no traffic through the proxy. Clients may need to reconnect during elections.
- After adding, removing, or renumbering members, update `servers`, run `./node.yml -i pigsty.yml -l all -t haproxy_config` on the admin node, and recheck every local endpoint.
- Clients without a local proxy can use an optional [Layer 2 VIP](/docs/vault/config/#three-nodes). The inventory comments out `vip_enabled`, `vip_vrid`, `vip_address`, and `node_etc_hosts`. Check the addresses, interface, and VRID before enabling them.
- For a single-member lab, use the commented `vault` group and reduce `servers` to a single backend at `10.10.10.10:8200`.
- Set [`vault_audit_retention`](/docs/vault/param/#vault_audit_retention) when audit logs must be kept longer.
- After deployment, the unseal key, root token, and initial snapshot are in `files/pki/vault/` on the admin node. Back them up at once.
- Addresses and passwords in the template are demo values. Change them to match your topology and security requirements.

See the [VAULT module](/docs/vault/) for more.
