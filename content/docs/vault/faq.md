---
title: FAQ
weight: 4988
description: Frequently asked questions about Pigsty's VAULT module.
icon: fa-solid fa-circle-question
module: [VAULT]
categories: [Reference]
---


--------

## What Does VAULT Do?

VAULT supplies KMS (key management) and secrets storage for a Pigsty deployment, covering three main uses:

- **Transparent data encryption**: store PGSQL `pg_tde` master keys so leaked database disks and backups cannot be decrypted without VAULT keys.
- **Object storage encryption**: store keys for MINIO (Silo) KES server-side encryption.
- **Application secrets**: use KV, Transit, and AppRole to store/access passwords and API keys or call encryption services.

On `fork/mimus` and `fork/pgtde`, deploy OpenBao on the same single node, then run [`pgsql-tde.yml`](/docs/pgsql/admin/tde/). A three-member VAULT cluster and KES require manual integration. To grant applications access after deployment, see [Usage](/docs/vault/usage).




--------

## Why OpenBao Instead of HashiCorp Vault?

HashiCorp changed Vault's license to BSL in 2023. Later versions are no longer open-source software and are not packaged for distribution by Pigsty.
OpenBao is a community fork from before that license change, hosted by the Linux Foundation under MPL-2.0. Its API is largely compatible; Vault libraries, tools, and most documentation remain useful references.

VAULT names the secrets-vault capability rather than a specific engine, following the same convention as the MINIO module using Silo.




--------

## How Many Members Should a Cluster Have?

One member suffices for development, tests, and demos. Use three for production and provide HA access through a local HAProxy or a Layer 2 VIP. See [Configuration](/docs/vault/config).

Raft requires a majority. If half or more of the members are unavailable, the cluster cannot serve requests. Three members tolerate one failure.
Two members tolerate no failures and offer lower availability than one. The playbook warns about this topology; use it only temporarily during scaling.




--------

## What Happens When VAULT Is Unavailable?

The impact depends on how consumers use keys:

- Running consumers that have cached keys in memory can usually continue.
- Operations that must retrieve keys fail, such as restarting PostgreSQL encrypted with `pg_tde` or KES fetching a new data key.
- Application secret reads and encryption/decryption requests fail.

In production, VAULT should be at least as available as the databases that depend on it. `VaultDown`, `VaultVipDown`, and `VaultNoLeader` are CRIT alerts.




--------

## Is Auto-Unseal Secure?

VAULT uses OpenBao static seal: a 32-byte key in `files/pki/vault/unseal.key` on the admin node is distributed to `/etc/openbao/unseal.key` on each member. Members unseal automatically after restart without manual key-share entry.

| Scenario | Protection |
|:---|:---|
| Leaked database disks, database backups, or object-storage disks | **Yes**: decryption requires VAULT keys; this is the purpose of separating keys from data |
| Leaked VAULT snapshot | **Yes**: it cannot be opened without `unseal.key` |
| Compromised VAULT member | No: the auto-unseal key resides there; without an HSM this applies to any automatic unseal scheme |
| Compromised admin node | No: Pigsty already keeps the CA private key and passwords on the admin node |
| Root or superuser access to a running database | No: transparent encryption protects data at rest |
{.full-width}

This balances operations and security: database restarts do not wait for manual unsealing. For stricter requirements, switch to manual unsealing or an external KMS seal after deployment; that is outside the current module's automation.




--------

## Which Files Must Be Backed Up?

Back up the admin node's entire `files/pki/` directory and copy VAULT snapshots off-site:

- `files/pki/vault/unseal.key`: **without it, all snapshots are unreadable**.
- `files/pki/vault/init.json`: root token and recovery keys for administrative access after restoration.
- `files/pki/ca/`: Pigsty CA, which signs VAULT server certificates.
- A recent Raft snapshot from members' `/data/vault/backup/` or the admin node's `files/pki/vault/backup/`.

Daily snapshots stay on members. Only initial and final snapshots are collected automatically on the admin node. Store recent snapshots separately from the matching `unseal.key`. See [Backups](/docs/vault/admin#backups) and [Restore a Snapshot](/docs/vault/admin#restore-a-snapshot).




--------

## Why Does bao status Return Permission Denied?

The v4.7.0 `/etc/profile.d/bao.sh` prefers a readable `/etc/pki/ca.crt`. An older shell session or a missing public CA may leave `BAO_CACERT` pointing to `/etc/openbao/tls/ca.crt`. Only root and the `openbao` group can read that directory.

```text
failed to read environment: Error loading CA File: open /etc/openbao/tls/ca.crt: permission denied
```

Check that `/etc/pki/ca.crt` is readable, run `source /etc/profile.d/bao.sh`, then retry `bao status`.




--------

## Why Does vault.yml Refuse to Initialize?

Check connectivity, Raft storage and mounts first. If no member reports an initialized cluster and any member is unreachable, the playbook stops because it cannot establish cluster state.

Even when every member reports uninitialized, any of `init.json`, `backup.token` or `backup/vault-*.snap` under `files/pki/vault/` on the admin node blocks a new bootstrap. Moving only `init.json` is insufficient. The bootstrap member may also have `/root/vault-init.json` or its `.tmp` file left by an interrupted run. [Check the copies](/docs/vault/playbook#vaultyml) before proceeding.

For confirmed data loss, follow [Rebuild After Total Data Loss](/docs/vault/admin#rebuild-after-total-data-loss). To deliberately [create an empty cluster](/docs/vault/admin#destroy-a-cluster), archive all three items and keep the original `unseal.key`.




--------

## Why Does vault-rm.yml Abort by Default?

[`vault_safeguard`](/docs/vault/param#vault_safeguard) defaults to `true`, like MYSQL's `mysql_safeguard`. Deleting VAULT deletes all its keys, making encrypted data and **all backups** permanently unreadable. The impact extends beyond any one database cluster.

After verifying the target and snapshot, explicitly override it with `./vault-rm.yml -l <exact-target> -e vault_safeguard=false`, or use `bin/vault-rm`.




--------

## Why Are Metrics Token-Free and Served over HTTPS?

OpenBao normally requires a token for `/v1/sys/metrics`. VAULT enables `unauthenticated_metrics_access` on its listener so monitoring needs no VAULT credentials.
Metrics contain counts and state, not secrets.

OpenBao provides TLS only, with metrics and business APIs sharing port `8200`. A separate plaintext port would increase exposure without benefit, so VictoriaMetrics scrapes over HTTPS using Pigsty CA.




--------

## Why Does VaultBackupStale Fire?

The alert fires when the last successful snapshot is over 26 hours old or the success timestamp is missing, and the condition persists for five minutes.

1. Check `systemctl is-active cron` (`crond` on EL) and `sudo journalctl -t vault-backup`. Minimal images can have a schedule file with no running daemon.
2. Run `sudo /usr/local/bin/vault-backup` on the member. Check leader reachability and free space. If the token is invalid, put the original `init.json` back and follow [Repair Backups](/docs/vault/admin#repair-backups).
3. If the snapshot exists, check the success timestamp in `/var/lib/node_exporter/textfile/vault.prom` and node_exporter's textfile collector. If necessary run `./node.yml -l vault -t node_exporter`. Recheck the alert after the next scrape and rule evaluation.




--------

## What Causes Frequent Leader Changes?

Raft leaders maintain their term through heartbeats. Timeouts cause elections, commonly due to network jitter, high disk latency, or host load that prevents timely scheduling, especially on oversubscribed VMs.

Inspect **Leader Elections**, **Follower Last Heartbeat**, and **Raft Commit Time** in Vault Overview, then correlate with node CPU, disk, and network metrics.
Occasional leader changes do not affect data consistency. A standby forwards requests to the new active member.




--------

## Where Are Audit Logs?

Each member writes audit events to `/var/log/openbao/audit.log`. By default, logrotate rotates this file daily and keeps seven old files. You can change the count with [`vault_audit_retention`](/docs/vault/param#vault_audit_retention). OpenBao applies HMAC to sensitive fields.

Standbys forward requests to the active member, which records them. A member that has never been active may have no `audit.log`; this does not indicate broken audit configuration.

Audit logs stay local and survive VAULT removal. For `VaultAuditFailure`, check disk space and permissions. **If logging the response fails, an HTTP 500 can follow a committed write.** Restore audit logging and check the result before retrying. See [audit failures](/docs/vault/monitor#logs).




--------

## Can I Use an Existing External Vault?

Currently no. The module manages only OpenBao clusters deployed by Pigsty, not external or managed HashiCorp Vault, OpenBao, or cloud KMS services.

Applications can access an existing Vault directly. Pigsty does not deploy or monitor external services, and `pgsql-tde.yml` requires local OpenBao.
