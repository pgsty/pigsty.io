---
title: Manage PostgreSQL encryption keys with OpenBao
linkTitle: Transparent Data Encryption
weight: 85
description: Configure pg_tde on a single Mimus or Percona node, verify table and WAL encryption separately, and keep the keys and backups needed for recovery.
icon: fa-solid fa-lock
module: [PGSQL]
categories: [Task]
---

On a new single-node cluster, [OpenBao](/docs/vault/) can hold the database and WAL keys for `pg_tde`.
Choose one of these templates. Both place PostgreSQL, OpenBao, and the local backup repository on the same host.

| Template | Target database `tde_database` | Login `tde_user` |
|:---|:---|:---|
| [`fork/mimus`](/docs/conf/mimus/) | `mimus` | `dbuser_mimus` |
| [`fork/pgtde`](/docs/conf/pgtde/) | `meta` | `dbuser_meta` |

**Decide what needs encryption before accepting writes.** Step 1 encrypts the backup repository. Ordinary tables still use `heap`.
Step 3 changes the default for new persistent tables created by the selected login in its target database. Step 4 enables WAL encryption.
If the first application write must be protected, keep application traffic off until you complete step 4 and verify the backup.

## 1. Deploy PostgreSQL

Run the commands in the Pigsty directory on the admin node. For Percona, replace `fork/mimus` with `fork/pgtde`. Review the generated inventory, host addresses, DNS names, and [credentials](/docs/setup/security/) before deploying.

```bash
./bootstrap
./configure -c fork/mimus -g
```

```bash
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
sudo -u postgres pgbackrest --stanza=pg-meta info
```

Keep `localhost` in the limit for the CA play. Verify that the initial full backup is available and save `files/pki/pgbackrest/pg-meta/cipher` separately.
This file contains the local pgBackRest repository passphrase. Restore the original before moving to a different admin node.

With `fork/pgtde`, the first deployment initializes `meta` with `cmdb.sql`. Remove [`baseline`](/docs/pgsql/config/db/#baseline) from that database entry afterward to keep subsequent provisioning runs from clearing `pigsty` and `pglog`. The next two steps use `vault.yml` and `pgsql-tde.yml`.

## 2. Deploy OpenBao on the same host

Both templates define the `vault` group and `vault.pigsty` hostname. Run `vault.yml` separately after `deploy.yml`.

```bash
./vault.yml -i pigsty.yml -l vault
curl -fsS --cacert /etc/pki/ca.crt https://vault.pigsty:8200/v1/sys/health
```

Confirm `initialized: true` and `sealed: false`. The initial OpenBao snapshot predates the TDE keys.

## 3. Enable table encryption for the selected login

[`pgsql-tde.yml`](/docs/pgsql/playbook/#pgsql-tdeyml) requires `pg-meta` and `vault` to contain the same single host. PostgreSQL must be primary and the selected login must be a non-superuser.
Use the original CA, `files/pki/vault/init.json`, and repository passphrase. Do not run this procedure on an instance using file-based keys or an unencrypted repository.

```bash
./pgsql-tde.yml -i pigsty.yml -l pg-meta --check
./pgsql-tde.yml -i pigsty.yml -l pg-meta
```

`--check` inspects the inventory, local files, database state, and existing providers. Run the entire playbook without task tags for provisioning.

1. Create a KV v2 mount at `tde/<pg_cluster>` and store separate 32-byte database and WAL keys. Existing keys are never overwritten.
2. Install a read-only token, register database and global providers, and verify both keys. The provider metadata stores paths to the token and CA files.
3. Save a Raft snapshot containing the keys, check pgBackRest and WAL archiving, then set the login defaults.

Open a new application session and recycle pooled connections. Check the following settings as the login in the target database listed above. `SET ROLE` alone does not reload login defaults.

```sql
SHOW default_table_access_method;  -- tde_heap
SHOW pg_tde.enforce_encryption;    -- on
```

Other logins, databases, temporary objects, and existing heap tables keep their current behavior. Check a specific table or index with `public.pg_tde_is_encrypted('schema.table'::regclass)`.
Plan table rewrites separately and allow for locks, disk space, and WAL volume.

## 4. Enable WAL encryption

Both templates set [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal) to `true`. The archive helper decrypts WAL before archiving, and the restore helper encrypts it again during recovery. Protect the repository separately.
After verifying the server key, uncomment `pg_tde.wal_encrypt: 'on'` under `pg_parameters` in `pigsty.yml`. Keep all other parameters intact.

**The restart interrupts service on this single node.** Schedule a maintenance window.

```bash
bin/validate pigsty.yml
./pgsql.yml -i pigsty.yml -l pg-meta -t pg_param
sudo -u postgres patronictl -c /etc/patroni/patroni.yml restart pg-meta --force
sudo -u postgres patronictl -c /etc/patroni/patroni.yml list
```

Wait for Patroni to report a healthy primary. For Percona, change `-d mimus` to `-d meta` in the checks below.

```bash
sudo -u postgres /usr/pgsql/bin/psql -X -d mimus -v ON_ERROR_STOP=1 \
  -c 'SELECT pg_is_in_recovery()' \
  -c 'SHOW pg_tde.wal_encrypt' -c 'SHOW archive_command' \
  -c 'SELECT public.pg_tde_verify_key(), public.pg_tde_verify_server_key()'
```

Confirm that `pg_is_in_recovery()` is false, WAL encryption is `on`, the archive command contains `pg_tde_archive_decrypt`, and both key checks succeed. Take a new full backup. Earlier backups and WAL keep their original encryption state.

```bash
sudo -u postgres pgbackrest --stanza=pg-meta check
sudo -u postgres pgbackrest --stanza=pg-meta --type=full --no-expire-auto backup
sudo -u postgres pgbackrest --stanza=pg-meta verify
```

## Key custody and recovery drills

| Material | What to retain and verify |
|:---|:---|
| `files/pki/pgbackrest/<pg_cluster>/cipher` | Store the repository passphrase separately off the admin node. Restore the original file with mode `0600`. |
| `files/pki/vault/backup/vault-tde-<pg_cluster>.snap` | The playbook retrieves this snapshot after key provisioning. Keep an off-site copy and take a new snapshot after every key change. |
| `files/pki/vault/unseal.key`, original CA and certificates | Store the matching seal key separately from the snapshot. Keep the privileged `init.json` offline after provisioning and restore it before reruns. |
| `/etc/pg-tde/openbao.token` | The admin copy of the read-only token is `files/pki/vault/<pg_cluster>.token`. The role requests one year and requires at least 30 days remaining. Rotate both copies in advance. Verify key access and recovery before revoking the old token. |
{.full-width}

Reruns check key identities and policies. Investigate missing keys and unexpected providers or names. **Never regenerate a missing key under its old name.** Retain every key version needed by the oldest usable backup and its WAL.

[Restore OpenBao](/docs/vault/admin/#restore-a-snapshot) first. Check TLS, token paths, the repository passphrase, and key access before starting PostgreSQL. Practice a cold recovery in isolation.
Replaying WAL from a backup taken before activation can recover encrypted tables while `pg_tde.wal_encrypt` remains `off`. Recheck the settings in step 4.
A restored Mimus instance must load the features required by the original data directory. For example, `fork/mimus` declares `mimus_required_features: tde,mysql`, so load both `pg_tde` and `pg_mysql` during recovery. For isolated drills on the same host, avoid port conflicts on both PostgreSQL and MySQL.

Test a real read from a nonempty encrypted table. Replace `app.heartbeat` below with an existing table in the target database.

```bash
sudo -u postgres /usr/pgsql/bin/psql -X -d mimus \
  -v probe_schema=app -v probe_table=heartbeat < roles/pgsql/test/tde-readiness.sql
```

Test application writes before reopening traffic. A host failure can affect the database, keys, and local backups together.
For high availability, plan a separate [three-member VAULT cluster](/docs/conf/vault/), an encrypted shared repository, and key access on every member before cloning. `pgsql-tde.yml` rejects multi-member deployments.

[Source guide](https://github.com/pgsty/pigsty/blob/main/conf/fork/tde.md) · [Read-only probe](https://github.com/pgsty/pigsty/blob/main/roles/pgsql/test/tde-readiness.sql)
