---
title: Configuration
weight: 4981
description: Choose a single-member or three-member VAULT topology and configure local proxies, a VIP, or DNS.
icon: fa-solid fa-code
module: [VAULT]
categories: [Reference]
---

Before deploying VAULT, define a group named `vault` in the [inventory](/docs/setup/config). There is no profile or mode parameter: **the mode is derived entirely from the number of members in `vault`**.

- [Single node](#single-node): no HA; suitable for development, testing, demos, and sandboxes.
- [Three nodes](#three-nodes) tolerate one member failure. Choose a local HAProxy or a Layer 2 VIP for highly available access.
- [Two nodes](#two-nodes): functional but has no fault tolerance; treat it as a single-node setup.

| Members | Quorum | Tolerated Failures | Mode | Service Endpoint |
|:----|:----|:------|:-----|:-----|
| 1 | 1 | 0 | Lab | `vault.pigsty` points to the member |
| 2 | 2 | 0 | Warning | Any member failure loses quorum |
| 3 | 2 | 1 | Production | Local HAProxy to the active member or an optional VIP |
{.full-width .wide}

VAULT uses OpenBao's built-in Raft storage. Only one **active** member handles writes at a time; the remaining **standby** members forward requests to it.


--------

## Single Node

A single-node VAULT instance needs only one line of configuration:

```yaml
vault: { hosts: { 10.10.10.10: { vault_seq: 1 } }, vars: { vault_cluster: vault } }
```

Besides the IP address, the only required parameter is [`vault_seq`](/docs/vault/param#vault_seq). It determines the instance name `vault-<seq>` and which member performs initial cluster initialization: the one with the lowest `vault_seq`.

Single-node VAULT usually shares a machine with INFRA, ETCD, and PGSQL, so **keys and data are not separated**. Obtaining its disk exposes both encrypted data and the key. This is suitable for development and demos, but should not supply transparent-encryption keys in production.



--------

## Three Nodes

Three members tolerate one failure.

### Local HAProxy

The [four-node example](/docs/conf/vault/) configures [`haproxy_services`](/docs/node/param/#haproxy_services) on one INFRA host and three VAULT members. On each host, applications can reach the active member at `https://127.0.0.1:18200` without DNS or a VIP. The NODE configuration creates the proxy. Running `vault.yml` alone deploys OpenBao and leaves the proxy unconfigured.

HAProxy sends HTTPS checks to port `8200` and verifies the CA and `vault.pigsty`. Only a member returning `200` on `/v1/sys/health` receives traffic. HAProxy passes client TLS through. Every member certificate includes `127.0.0.1`. If you change `vault_domain`, `vault_port`, or the member addresses, update the health checks and backend list, then [refresh all proxies](/docs/vault/admin/#local-proxy).

### Optional Layer 2 VIP

For clients without local proxies, enable NODE’s Layer 2 VIP on the `vault` group.

```yaml
vault:
  hosts:
    10.10.10.11: { vault_seq: 1 }   # Required identity parameter; instance name vault-1
    10.10.10.12: { vault_seq: 2 }   # Nonnegative integer, unique within the group
    10.10.10.13: { vault_seq: 3 }   # Keep immutable; the lowest seq performs initial initialization
  vars:
    vault_cluster: vault            # Cluster name for monitoring labels and instance prefixes
    node_cluster: vault             # Same node cluster name ensures consistent VRRP authentication
    vip_enabled: true               # Enable an L2 VIP for the vault node cluster
    vip_vrid: 129                   # VRRP router ID, 1-254; unique on the L2 network
    vip_address: 10.10.10.8         # VIP address; vault.pigsty should resolve here

all:
  vars:
    node_etc_hosts: [ '10.10.10.8 vault.pigsty' ]   # All nodes access vault through the VIP
```

The resulting topology is:

```text
                  vault.pigsty -> 10.10.10.8 (VIP, node_etc_hosts)
                                   |
        +--------------------------+--------------------------+
        |    keepalived VIP: the holder answers, a standby forwards to the active
   vault-1 10.10.10.11      vault-2 10.10.10.12      vault-3 10.10.10.13
   openbao :8200/:8201      openbao :8200/:8201      openbao :8200/:8201
        +------------- Raft (quorum 2, tolerates 1 failure) -----------+
```

OpenBao listens on all addresses (`0.0.0.0:8200`), so a VIP needs no extra load balancer:

- The member holding the VIP answers directly. TLS runs end to end between the client and OpenBao.
- If that member is a standby, it forwards the request to the active member and keeps the original client address, so audit logs and `token_bound_cidrs` see the real source.
- NODE's keepalived manages the VIP and moves it on node or keepalived failure. It does **not** follow OpenBao process health; see [VIP Endpoint](/docs/vault/admin#vip-endpoint).

With the VIP enabled, server certificate SANs include its address. Members must share the same [`node_cluster`](/docs/node/param#node_cluster); otherwise NODE derives different VRRP authentication values and VIP failover does not work.

> [!TIP] Pointing the domain at a single member
> A three-member cluster can run without a VIP. Resolve `vault.pigsty` to one member; a standby forwards requests to the active member.
> The cluster still tolerates one member failure, but the member named in DNS becomes a single point of failure for access.



--------

## Two Nodes

A two-member Raft cluster requires a quorum of two and tolerates no failures. Either member failing makes the whole cluster unavailable, potentially reducing availability below that of a single node.

VAULT permits two-member deployments but prints a warning. Treat this as a temporary state during scaling, not a permanent topology.

Raft supports larger clusters, but VAULT is designed and validated for one or three members.



--------

## Service Domain

Clients using a service domain connect to [`vault_domain`](/docs/vault/param#vault_domain), which defaults to `vault.pigsty`. The local proxy does not require client-side DNS.

```bash
https://vault.pigsty:8200
```

Consumers such as `pg_tde` persist the KMS endpoint in their metadata. Using a domain allows migration from one to three members, or a change of VIP, by updating `/etc/hosts` without changing every consumer's configuration.

NODE's [`node_etc_hosts`](/docs/node/param#node_etc_hosts) writes the mapping to each node's `/etc/hosts`, **without depending on** INFRA DNS. Databases can therefore locate KMS at startup even if INFRA is unavailable.

```bash
./node.yml -t node_hosts           # Refresh /etc/hosts on all nodes after changing node_etc_hosts
```

Pigsty CA signs the server certificates. Every managed node has `/etc/pki/ca.crt`, which clients can use to verify VAULT's identity.



--------

## Placement

In production, deploy VAULT on dedicated nodes or alongside control components such as ETCD and INFRA. **Do not co-locate it with PostgreSQL or Silo data nodes that use its keys**.
Transparent encryption depends on separating keys from data: a leaked data disk, database backup, or object store should not expose its key in the same place.

VAULT needs few resources. Low disk latency matters most because each Raft log commit must be persisted.



--------

## Key Material

All VAULT trust roots are stored on the admin node in `files/pki/vault/`, alongside Pigsty CA. `files/pki/` is ignored by Git by default:

| File | Contents | Notes |
|:---|:---|:---|
| `unseal.key` | 32-byte static seal key | Generated on first deployment and never overwritten; used by every member for auto-unseal |
| `init.json` | Root token and five recovery shares, threshold three | Output of `bao operator init`; the root of administrative access |
| `backup.token` | Token with read-only snapshot access | Used by `vault-backup`; valid for ten years |
| `backup/vault-*.snap` | First snapshot after deployment and final snapshot before whole-cluster data removal. Daily snapshots stay on members | Mode `0600` |
| `vault-<seq>.crt` / `.key` | Member server certificates and private keys | Signed by Pigsty CA; validity set by [`cert_validity`](/docs/infra/param#cert_validity) |
{.full-width}

> [!WARNING] Back up files/pki
> A Raft snapshot and its matching `unseal.key` can recover the encrypted store. The root token and recovery keys in `init.json` are needed to regain administrative access afterward.
> Store snapshots separately from the matching seal key off-site. Any of `init.json`, `backup.token` or `backup/vault-*.snap` on the admin node blocks an empty bootstrap. Check mounts first. If all data is lost, follow [Restore a Snapshot](/docs/vault/admin#restore-a-snapshot).

Each member holds a copy of `unseal.key`. Before distributing it, Pigsty compares checksums. If an existing member key differs from the admin node's key, the playbook stops immediately to avoid wrapping data with the wrong key. For the same reason the unseal key can not be rotated by replacing `unseal.key`: rotation is not supported by the module yet.



--------

## Filesystem Layout

VAULT creates the following files and directories on each member:

| Path | Purpose | Permissions |
|:---|:---|:---|
| `/etc/openbao/` | Configuration directory | `0750`, `root:openbao` |
| `/etc/openbao/openbao.hcl` | Main OpenBao configuration | `0640`, `root:openbao` |
| `/etc/openbao/tls/` | CA certificate, server certificate, and private key | Directory `0750`, files `0640`, `root:openbao` |
| `/etc/openbao/unseal.key` | Local copy of the static seal key | `0640`, `root:openbao` |
| `/etc/openbao/backup.token` | Local copy of the backup token | `0600`, `root:root` |
| `/data/vault/raft/` | Raft data directory (configurable) | `0700`, `openbao:openbao` |
| `/data/vault/backup/` | Seven local snapshots and the `.backup.lock` concurrency lock | `0700`, `root:root` |
| `/var/log/openbao/` | Daily rotation of `audit.log`. [`vault_audit_retention`](/docs/vault/param#vault_audit_retention) keeps seven rotated files by default | `0750`, `openbao:openbao` |
| `/etc/systemd/system/openbao.service` | systemd service definition | `0644`, `root:root` |
| `/etc/profile.d/bao.sh` | `bao` client environment variables | `0644`, `root:root` |
| `/etc/logrotate.d/openbao` | Audit log rotation | `0644`, `root:root` |
| `/usr/local/bin/vault-backup` | Snapshot script | `0755`, `root:root` |
| `/etc/cron.d/vault-backup` | Daily snapshot schedule | `0644`, `root:root` |
| `/var/lib/node_exporter/textfile/vault.prom` | Latest successful snapshot timestamp and size | `0644`, `root:root`, collected by node_exporter |
{.full-width .wide .expand}

On INFRA nodes, `/infra/targets/vault/<vault_cluster>-<vault_seq>.yml` defines the member's monitoring scrape target.
