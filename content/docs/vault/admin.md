---
title: Administration
weight: 4984
description: VAULT administration procedures for creation, status checks, scaling, rebuilding, configuration, certificates, backup, recovery, upgrades, and removal.
icon: fa-solid fa-building-columns
module: [VAULT]
categories: [Task]
---

Common VAULT administration procedures:

- [Create a Cluster](#create-a-cluster): initialize VAULT.
- [Check Status](#check-status): inspect cluster, member, and Raft state.
- [Administrator Credentials](#administrator-credentials): use the root token safely.
- [Add Members](#add-members): add members or scale from one to three nodes.
- [Remove Members](#remove-members): retire existing members.
- [Rebuild a Member](#rebuild-a-member): recover from damaged data or replace hardware.
- [Update Configuration](#update-configuration): refresh configuration and certificates.
- [VIP Endpoint](#vip-endpoint): handle a failed member that holds the VIP, or retire it.
- [Backups](#backups): create snapshots manually and keep off-site copies.
- [Restore a Snapshot](#restore-a-snapshot): roll back data or rebuild after total data loss.
- [Upgrade OpenBao](#upgrade-openbao): update the software package.
- [Destroy a Cluster](#destroy-a-cluster): remove and recreate VAULT.

See the [VAULT FAQ](/docs/vault/faq) for other questions.


------

## Create a Cluster

Define the `vault` group in the [inventory](/docs/setup/config), and resolve its service domain with `node_etc_hosts`. See [Configuration](/docs/vault/config) for details:

```yaml
vault:
  hosts:
    10.10.10.11: { vault_seq: 1 }
    10.10.10.12: { vault_seq: 2 }
    10.10.10.13: { vault_seq: 3 }
  vars: { vault_cluster: vault, node_cluster: vault, vip_enabled: true, vip_vrid: 129, vip_address: 10.10.10.8 }
```

Provision the nodes through NODE, including the VIP, then run [`vault.yml`](/docs/vault/playbook#vaultyml):

```bash
./node.yml  -l vault               # Provision nodes and configure the L2 VIP
./node.yml  -t node_hosts          # Write vault.pigsty into /etc/hosts on all nodes
./vault.yml -l vault               # Create the cluster; bin/vault-add is also available
```

The playbook creates the seal key, initialization material, backup token, and initial snapshot in `files/pki/vault/` on the admin node. **Immediately back up the entire `files/pki/` directory to a secure location**.





------

## Check Status

`/etc/profile.d/bao.sh` points `BAO_ADDR` at `https://127.0.0.1:8200`. For `BAO_CACERT` it selects `/etc/pki/ca.crt` if readable, falling back to `/etc/openbao/tls/ca.crt`.
On a member with the NODE CA installed, a login session such as `dba` or `root` can run the token-free status check.

```bash
bao status                         # No token needed: initialization, seal, HA role, and Raft indexes
```

A healthy standby member produces output similar to:

```text
Key                      Value
---                      -----
Seal Type                static
Recovery Seal Type       shamir
Initialized              true
Sealed                   false
Total Recovery Shares    5
Threshold                3
Version                  2.7.3
Storage Type             raft
Cluster Name             vault
HA Enabled               true
HA Mode                  standby
Active Node Address      https://10.10.10.13:8200
Raft Committed Index     1150
Raft Applied Index       1150
```

If the global CA is unavailable, only root and the `openbao` group can read the fallback TLS directory. Use `sudo -i` to run the check as root in that case.

Raft membership and Autopilot health checks require an administrator token; see [Administrator Credentials](#administrator-credentials):

```bash
bao operator raft list-peers                 # node_id, address, role, and voter status
bao operator raft autopilot state            # Cluster health, fault tolerance, and member health
```

Health endpoints require no token and can be accessed by service domain from any managed node:

```bash
curl -s --cacert /etc/pki/ca.crt 'https://vault.pigsty:8200/v1/sys/health?standbyok=true'   # 200 once the answering member is unsealed
curl -s --cacert /etc/pki/ca.crt https://vault.pigsty:8200/v1/sys/leader                    # Current active member address
```

Without `standbyok=true`, only the active member returns `200`: a standby returns `429` and a sealed member `503`. Through the VIP the answering member may be a standby, so probes should pass this parameter.

Grafana's **Vault Overview** shows members, roles, seal status, Raft replication lag, and snapshot times. See [Monitoring](/docs/vault/monitor).





------

## Administrator Credentials

The root token and recovery keys generated during initialization are stored in `files/pki/vault/init.json` on the admin node:

```bash
jq -r .root_token ~/pigsty/files/pki/vault/init.json   # Read the root token on the admin node
```

On a member, enter the root token interactively into an environment variable to keep it out of command arguments and shell history:

```bash
sudo -i
read -rs BAO_TOKEN && export BAO_TOKEN      # Paste the root token and press Enter; input is hidden
bao operator raft list-peers
```

The root token has full privileges; use it briefly for administrative tasks only. Give applications policies and AppRoles with the minimum required privileges; see [Usage](/docs/vault/usage#issue-application-credentials).

In auto-unseal mode, the five recovery shares (threshold three) **cannot unseal the service**. They authorize quorum operations such as `bao operator generate-root`, for example to replace a lost root token.





------

## Add Members

### Recommended: Helper Script

```bash
# First add the new member to the inventory's vault group with a unique vault_seq, then run:
bin/vault-add 10.10.10.14
```

The script runs `./vault.yml -l 10.10.10.14`: it issues certificates, distributes the seal key, joins the existing cluster through Raft `retry_join`, unseals automatically, and registers monitoring.
The new member does not have the lowest `vault_seq`, so it never initializes the cluster.

Then refresh existing members' configuration and certificates (and keepalived unicast peers if VIP is enabled):

```bash
./vault.yml -l 'vault,!10.10.10.14' -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh                # If vip_enabled
```

If configuration or certificates change, `vault_launch` restarts existing members one at a time to apply the updates.


### Scale from One to Three Nodes

When scaling to three production members, the service domain changes from pointing to one member to pointing to a VIP. Existing certificates must include the VIP:

1. Add two members and configure `node_cluster`, `vip_enabled`, `vip_vrid`, and `vip_address` on the `vault` group.
2. Provision nodes and the VIP with `./node.yml -l vault`. Already managed nodes need only `./node.yml -l vault -t node_vip`.
3. Add members: `bin/vault-add 10.10.10.12 10.10.10.13`.
4. Refresh the original member's certificate and configuration. Certificate changes trigger its restart:

   ```bash
   ./vault.yml -l 10.10.10.11 -t vault_config,vault_launch
   ```

5. Point `vault.pigsty` at the VIP in `node_etc_hosts`, then run `./node.yml -t node_hosts` to update all nodes.
6. Verify that `bao operator raft list-peers` shows three voters and `/v1/sys/health?standbyok=true` returns `200` through the VIP (without that parameter, a standby holding the VIP returns `429`).

Check whether a certificate includes the VIP with `openssl x509 -in /etc/openbao/tls/server.crt -noout -ext subjectAltName` as root on the member.
If it does not, delete the corresponding `files/pki/vault/vault-<seq>.crt` on the admin node and repeat step 4.





------

## Remove Members

### Recommended: Helper Script

```bash
bin/vault-rm 10.10.10.13          # Remove 10.10.10.13 from the cluster
```

The script runs `./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false -e vault_rm_member_only=true` (aborting if the selected IPs cover the entire cluster, including the sole member of a single-node cluster). On a surviving member it stages the admin token in tmpfs (`/run/.pigsty-bao-token`) and runs a two-phase leave—first a read-only preflight validates every target's instance name and Raft address against `list-peers` (aborting with nothing removed on a wrong `vault_seq`), then present targets run `bao operator raft remove-peer vault-3` one at a time with retries to survive leader elections—before deregistering monitoring, stopping services, and deleting local data and configuration.

**Keep the member in the inventory's `vault` group during execution**. The playbook needs the inventory to locate a surviving member for peer removal. If removal fails, for example due to an invalid administrator token, it aborts after a few retries without deleting data.

After success, remove the member from the inventory and refresh the survivors' configuration (and keepalived unicast peers if VIP is enabled; see [Leave the VIP group for good](#vip-endpoint)):

```bash
vi pigsty.yml                     # Remove 10.10.10.13 from vault
./vault.yml -l vault -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh                # If vip_enabled
```

> [!WARNING] Check fault tolerance
> Removing a member from a three-node cluster leaves two members with **no fault tolerance**. Add a replacement promptly.
> In production, it is safer to add the replacement first, temporarily forming four members, then retire the old member.

> [!WARNING] With a VIP enabled
> `vault-rm` removes only VAULT and leaves the node's VIP alone. If the member being removed holds the VIP, the endpoint goes down at once: [hand the VIP over](#vip-endpoint) first.
> After retiring a member for good, also take its node [out of the VIP group](#vip-endpoint). That is a NODE operation.

> [!TIP] Step down before removing the active member
> Removing the active member directly leaves the cluster without one until Raft times out and elects a successor, about 10 seconds in our tests.
> Run `bao operator step-down` on it first (administrator token required) so it hands over cleanly. The interruption then drops below one second.


### Manual Steps

To preserve local data and snapshots on the removed member:

```bash
./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false -e vault_rm_data=false   # Remove peer and stop service; retain data
```





------

## Rebuild a Member

For damaged data or hardware replacement at the same address, remove the member, then add it again. **Keep it in the inventory throughout**:

```bash
bin/vault-rm  10.10.10.13          # Remove from Raft, stop service, clean local data
bin/vault-add 10.10.10.13          # Rejoin with the same vault_seq
```

If that member holds the VIP, [hand the VIP over](#vip-endpoint) first, or the endpoint is down during the rebuild.

This applies only to multi-member clusters. Running `bin/vault-rm <ip>` against the sole member aborts because the wrapper passes `-e vault_rm_member_only=true` to guard against accidental whole-cluster destruction; use [Restore a Snapshot](#restore-a-snapshot) instead (or bare `bin/vault-rm` / `./vault-rm.yml -l vault -e vault_safeguard=false` if you genuinely intend to destroy the single-node cluster).

The rebuilt member synchronizes all data from the active member. Even if it has the lowest `vault_seq`, the playbook does not initialize again because the other members are already initialized.

If the host is completely unavailable and cannot run `vault-rm.yml`, remove it manually from a survivor using an administrator token, then add its replacement:

```bash
bao operator raft remove-peer vault-3      # Run as root on a survivor with BAO_TOKEN set
```





------

## Update Configuration

The playbook generates VAULT configuration. Edit the inventory and rerun it instead of manually changing `/etc/openbao/openbao.hcl`.

```bash
./vault.yml -l vault -t vault_conf,vault_launch     # Refresh config; restart changed members sequentially
```

`vault_launch` first starts selected stopped services, then restarts previously running members whose certificates, seal key, configuration, or systemd unit changed. Newly started members already loaded the latest configuration and skip a second restart to avoid cold-start and initialization races. With a leader present, it waits for each member to rejoin before proceeding; without one, startup continues to allow quorum recovery. Check cluster health before updating. If an earlier run stopped after writing configuration, manually restart members that have not loaded it, one at a time. The VIP endpoint is unavailable for the few seconds the member holding the VIP restarts.

**Renew certificates**: server certificates default to 20 years. To reissue them, for example after changing the VIP or domain, delete the corresponding certificates on the admin node and run:

```bash
rm -f files/pki/vault/vault-*.crt                   # Remove old certificates; retain private keys
./vault.yml -l vault -t vault_cert,vault_launch     # Reissue, distribute, and restart sequentially
```

**Enable or change the VIP**: the VIP address is part of member certificate SANs. After changing `vip_address`, run `./node.yml -l vault -t node_vip`, then reissue certificates as above.





------

## VIP Endpoint

With a VIP enabled, `vault.pigsty` points to the VIP and the member holding it answers directly. NODE's keepalived manages the VIP and VAULT takes no part in it: the VIP moves on node or keepalived failure, but it does **not follow OpenBao process health**.

When the OpenBao process crashes, systemd restarts it and it unseals automatically, so that case usually needs no action. Two cases need manual steps.

**Hand the VIP over**: when OpenBao stays unavailable on the member holding the VIP (`VaultVipDown`), or before removing or rebuilding that member, stop its keepalived. The VIP moves to another member within seconds:

```bash
ip -4 addr | grep -w 10.10.10.8                                         # Run on a member: does it hold the VIP?
ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=stopped'    # Hand the VIP over
ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=started'    # Rejoin the VIP group once the member is healthy
```

**Leave the VIP group for good**: `vault-rm` removes only VAULT and does not touch the node. After a member is retired, its node is still in the VIP group and has to leave through NODE. Stop and disable its keepalived **before** deleting it from the inventory, then edit the inventory and refresh the VRRP peers on the remaining members:

```bash
ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=stopped enabled=no'
vi pigsty.yml                          # Remove 10.10.10.13 from the vault group
./node.yml -l vault -t vip_refresh     # Refresh keepalived on the remaining members
```

If the node is being decommissioned altogether, run `bin/node-rm 10.10.10.13` before deleting it from the inventory instead; it stops keepalived as well.





------

## Backups

**Daily snapshots**: each member runs `vault-backup` at 03:00, staggered by `vault_seq`, retrieving a Raft snapshot from the **active** member into `/data/vault/backup/` and retaining the latest seven.
Thus every member of a three-node cluster holds complete snapshot copies.

The backup token can only read `sys/storage/raft/snapshot`. The script uses `flock` on `${BACKUP_DIR}/.backup.lock` to serialize concurrent local jobs, such as scheduled and manual backups. Successful jobs write completion time and size into node_exporter's textfile directory. No successful snapshot for 26 hours triggers [`VaultBackupStale`](/docs/vault/monitor#alert-rules).

```bash
vault-backup                       # Run as root; the last output line is the snapshot path
vault-backup 14                    # Take a snapshot and retain the latest 14
journalctl -t vault-backup         # Inspect scheduled backup logs
```

**Initial and final snapshots**: immediately after initialization, the playbook takes a snapshot and retrieves it to `files/pki/vault/backup/` on the admin node. It also retrieves a final snapshot before [destroying the cluster](#destroy-a-cluster). Operators may copy other snapshots there; these files are not cleaned automatically.

If initial deployment stops before retrieval, a rerun detects the missing admin-node snapshot, takes one, and retrieves it.

**Off-site copies**: scheduled snapshots stay on members; operators are responsible for off-site replication. Snapshots are encrypted by OpenBao's barrier key and cannot be opened without `unseal.key`, so they may be copied to other storage. Store `files/pki/vault/` **separately from snapshots**.
For example, retrieve a member's latest snapshot from the admin node:

```bash
(umask 077; ssh 10.10.10.11 "sudo bash -c 'cat \$(ls -t /data/vault/backup/*.snap | head -1)'" \
  > files/pki/vault/backup/vault-$(date +%Y%m%d).snap)
```

> [!CAUTION] Avoid circular dependencies
> If object storage uses KES encryption and its keys reside in VAULT, do not keep VAULT's only snapshots there: recovery would depend on the service being recovered.





------

## Restore a Snapshot

Recovery requires **a snapshot**, **its matching `files/pki/vault/unseal.key`**, and **the original `files/pki/vault/init.json`**. The original root token and recovery keys become valid again after restoration.

> [!WARNING] Manual procedure
> Snapshot recovery is destructive: keys, tokens, and leases created after the snapshot are lost. Rehearse in an isolated environment and take a fresh snapshot of the current state before proceeding.

### Roll Back a Working Cluster

To roll a healthy cluster back to a snapshot, for example after accidental key deletion, run as root on the **active** member:

```bash
read -rs BAO_TOKEN && export BAO_TOKEN                          # Enter the root token
vault-backup                                                    # Snapshot the current state first
bao operator raft snapshot restore /data/vault/backup/vault-<timestamp>.snap
```

Raft replicates the restored state to the other members. Check `bao status` and application keys afterward.

### Rebuild After Total Data Loss

If all members lose their data, `vault.yml` refuses to initialize: all members report uninitialized, but `init.json` on the admin node identifies a previously initialized cluster.
Bootstrap a temporary empty cluster, then overwrite it with the snapshot:

1. Prepare the snapshot and verify that `files/pki/vault/unseal.key` on the admin node is the key used when it was created.
2. Archive the original initialization material; otherwise the playbook refuses initialization:

   ```bash
   mkdir -p files/pki/vault/orig
   mv files/pki/vault/init.json files/pki/vault/orig/
   ```

3. Bootstrap the temporary cluster, generating a new `init.json`. Its old `backup.token` is invalid, so the playbook reissues it and backs up the old file as `backup.token.*~`:

   ```bash
   ./vault.yml -l vault
   ```

4. Copy the snapshot prepared in step 1 to the temporary cluster's active member (`HA Mode: active` in `bao status`), for example `/tmp/restore.snap`. Note that bootstrapping the temporary cluster also retrieved its own initial snapshot to `files/pki/vault/backup/`: the newest file there is **not** the one to restore. Restore it with the **temporary cluster's** root token. With the same `unseal.key`, a snapshot from another cluster restores directly. **Do not add `-force`**: it skips the consistency check between the snapshot and the unseal key. If the restore is refused, the snapshot does not match the current `unseal.key`, so put the right key back:

   ```bash
   sudo -i
   read -rs BAO_TOKEN && export BAO_TOKEN    # Enter the root token from the new init.json
   bao operator raft snapshot restore /tmp/restore.snap
   ```

5. **Restart every member, one at a time**. A cross-cluster restore does not refresh the Raft TLS key held in memory by running members. Without this restart the cluster looks healthy for now, but any member that restarts later, or any new member that joins, is cut off from Raft (its log keeps reporting `tls: unrecognized name`), and restarting only that member does not fix it. This is what OpenBao 2.7.3 does, with or without `-force`:

   ```bash
   ansible vault -b -f 1 -m systemd -a 'name=openbao state=restarted'   # -f 1: one member at a time
   ```

   Expect one short leader election during the restarts. If a member stays sealed afterwards, or keeps reporting `decryption failed: cipher: message authentication failed`, verify that its `unseal.key` matches the admin node, then restart that member once more.

6. After restoration, the original root token works again and temporary cluster credentials are invalid. Restore the original `init.json`, then run token provisioning and backup tasks. The playbook detects the invalid backup token and reissues/distributes it:

   ```bash
   mv -f files/pki/vault/orig/init.json files/pki/vault/
   ./vault.yml -l vault -t vault_provision,vault_backup
   ```

7. Use the original root token to check `bao operator raft list-peers` and application keys, and confirm that `bao operator raft autopilot state` reports `Healthy true` and `Failure Tolerance 1` (a member cut off from Raft shows up here). Run `vault-backup` manually on every member to verify backups work again.

Snapshots also preserve audit device configuration. After unsealing, OpenBao writes to `/var/log/openbao/audit.log`. An unwritable path causes post-unseal initialization to fail; check directory permissions. **Do not disable auditing to bypass this problem**.

If VAULT holds other components' keys, restore in dependency order: VAULT → KES → Silo → pgBackRest → PostgreSQL.





------

## Upgrade OpenBao

The Pigsty Infra repository provides `openbao`. Upgrades are manual; refresh the local repository and take a snapshot first:

1. Run `vault-backup` on a member and copy the snapshot to a secure location.
2. Upgrade **standby** members one at a time: update the package, run `systemctl restart openbao`, wait for `bao status` to show unsealed and Autopilot to report the member healthy, then proceed.
3. Upgrade the **active** member last. Its restart triggers a new active election.

The VIP endpoint is briefly unavailable while the member holding the VIP restarts. [Hand the VIP over](#vip-endpoint) first if that matters.

```bash
ansible 10.10.10.12 -b -m package -a 'name=openbao state=latest'   # Upgrade one member's package
ansible 10.10.10.12 -b -m systemd -a 'name=openbao state=restarted'
```

Before a major upgrade, read the [OpenBao release notes](https://openbao.org/docs/release-notes/) and upgrade guide.





------

## Destroy a Cluster

Use [`vault-rm.yml`](/docs/vault/playbook#vault-rmyml) or `bin/vault-rm` to destroy the whole cluster.

> [!CAUTION] Destructive operation
> Destroying VAULT destroys **all its keys**. Databases, objects, and all their backups encrypted with those keys become permanently unreadable.
> Confirm that no consumers still use VAULT and that the admin node's `files/pki/vault/` is intact. Local snapshots are deleted with member data; the playbook retrieves a final snapshot first.

```bash
bin/vault-rm                                        # Prompt for cluster name 'vault', then destroy the whole cluster after a countdown
./vault-rm.yml -l vault -e vault_safeguard=false    # Equivalent command (without interactive cluster-name prompt)
```

Whole-cluster removal lists `tde/*` and `kes/*` consumers, pauses five seconds, takes a **final snapshot** on a member, and retrieves it to the admin node's `files/pki/vault/backup/` (`0600`) before deregistering monitoring, stopping services, and deleting data. Before the snapshot it verifies on every member (including in `--check` mode) that `files/pki/vault/unseal.key` on the admin node and `/etc/openbao/unseal.key` on the member are regular 32-byte files with matching SHA-256 checksums: the final snapshot cannot be opened without that key, so any mismatch aborts as well. It does not run `raft remove-peer` or delete the admin node's `files/pki/vault/` or members' audit logs.

If the final snapshot fails, removal aborts before deleting anything. A broken or never-initialized cluster cannot produce a snapshot, so explicitly skip this step if necessary:

```bash
./vault-rm.yml -l vault -e vault_safeguard=false --skip-tags vault_snapshot   # Remove without a final snapshot
```

**Create a new empty cluster**: after removal, archive the old initialization material before creating a fresh **empty** cluster instead of restoring a snapshot; otherwise `vault.yml` refuses initialization:

```bash
mkdir -p files/pki/vault/archive-$(date +%Y%m%d)
mv files/pki/vault/init.json files/pki/vault/archive-$(date +%Y%m%d)/
./vault.yml -l vault
```

The old `backup.token` is invalid in the new cluster. The playbook reissues it and backs up the old file as `backup.token.*~`.

You may retain and reuse `unseal.key`. Old snapshots still require that key, so do not delete it.
