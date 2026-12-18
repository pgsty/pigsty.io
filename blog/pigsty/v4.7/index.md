# Pigsty v4.7, Groundwork for PostgreSQL 19

> When v4.6 shipped, not one extension in the catalog supported PostgreSQL 19. A month later, 563 do. How does a MySQL client write to an encrypted table? Could TLS traffic captured today be decrypted later? If one node is compromised, how far can an attacker get?

---

LLMS index: [llms.txt](/llms.txt)

---

[![Pigsty v4.7: Groundwork for PostgreSQL 19](/img/hero/pigsty/v47.webp)](/docs/about/release/#v470)

The story of Pigsty v4.7.0 starts with a comment in v4.6. That release shipped a single-node `pg19` template, and its config said: PG19 is beta, so extension packages are intentionally not installed here. The catalog that shipped with PIG 1.11.0 the same day had 625 extensions, and not one was marked as supporting PostgreSQL 19.

A month later, the same template installs the kernel from the stable `pgsql` repository and creates PostGIS and pgvector in the `meta` database. The catalog now has **637** extensions, and **563** of them install on PG19. In the month through December 13, the main Pigsty repository took in more than a hundred commits, and seven related components shipped **31** releases between them. Most of the work is not flashy. It is groundwork for PG19. This post follows that order: how extensions and kernels caught up with 19, what we tightened for security, how recovery, modules and tooling were polished, and what still stands between us and 5.0.

## It doesn’t compile on 19 {#pg19}

A PostgreSQL major version becomes usable only when more than the kernel is ready. Every major version changes internal interfaces, and many extensions that built cleanly on 18 fail as soon as they meet the 19 headers. For users the result is simple: the new kernel installs, and the extensions they rely on have no packages.

Our approach was just as simple. We fixed them one at a time and sent the patches upstream, **more than 100 PRs** to extension projects in a single month. PIG 1.12.1 then filled the last 26 missing PG19 package combinations in the catalog: `jsquery`, `pg_failover_slots`, PL/Lua and PL/Profiler on EL 9/10, and `pg_variables` on Debian and Ubuntu, for both x86_64 and ARM64. [Extension matrix](https://pgext.cloud/matrix) · [PIG 1.12.1 release notes](https://pig.pgsty.com/release/pig-1.12.1/)

![PG19 extension coverage on December 11](/img/pigsty/v47/pg19-extensions.webp)

**December 16 update.** The [PGEXT 1.11.2](https://github.com/pgsty/pgext/releases/tag/v1.11.2) online catalog lists 637 packaged extensions, 563 of them available on PG19. The catalog adds `pg_pinecone` 0.15.0. `pg_ducklake` 1.1.0 also supports PG19. The chart shows the December 11 snapshot. PIG 1.13.0 embeds 632 entries. For TimescaleDB on PG19, run `./configure -c fork/pgsql -v 19`. The `vibe` template still needs Apache AGE and supports up to PG18.

Native PostgreSQL now covers PG 15–19. EL 9/10, Debian 12/13 and Ubuntu 22.04/24.04/26.04 can all run 19, EL 8 tops out at 18, and the native PG14 repositories and package groups are retired. New clusters still default to **PG 18.7**. To try 19 first, use the `pg19` template.

```bash
./configure -c pg19 -g
./deploy.yml
```

[PG19 template](/docs/conf/pg19/) · [Kernel and version matrix](/docs/pgsql/kernel/)

## New major version, new query plans? {#extensions}

When upgrading a major version, what worries a DBA most is often not an error. It is a query that has run for three years quietly switching plans. PG19 ships two new contrib modules for this. `pg_plan_advice` uses plan advice to describe, reproduce and constrain a query’s execution plan, and `pg_stash_advice` stores advice by query ID and applies it automatically. The third-party `pg_plan_guard` covers the other side. It records a plan baseline for important queries and reports when a plan changes. When a query takes the wrong path, plan advice can pin it back. All three are now in the catalog. [pg_plan_advice](/ext/e/pg_plan_advice/) · [pg_stash_advice](/ext/e/pg_stash_advice/) · [pg_plan_guard](/ext/e/pg_plan_guard/)

The other four additions in PIG 1.13.0 each do one small job. `pg_promise_guard` searches the system catalogs for things that look present but do nothing: constraints that never took effect, invalid indexes and disabled triggers. `pgq_node` registers nodes for cascaded PgQ queues and tracks consumer progress, while `iban` and `postcode` are bank account and postal code types with built-in validation. [pg_promise_guard](/ext/e/pg_promise_guard/) · [pgq_node](/ext/e/pgq_node/)

Between PIG 1.11.0 and 1.13.0, **118** existing extensions changed versions. The online repositories have continued to receive updates. pgvector reached **1.0.0**. Citus **15.0** covers PG 17–19, and TimescaleDB moved to 2.32.3. VectorChord reached 1.5.0, and its companions `vchord_bm25` and `pg_tokenizer` both reached 1.3.0. There are also DocumentDB 1.2, ParadeDB `pg_search` 0.28.0, `pg_lake` 3.7 (package 3.7.5), `pg_duckdb` 1.2.3, `pg_mooncake` 0.3.5, PGroonga 4.1.1 and pgaudit 19.0.

Big version jumps deserve a second look before upgrading. Citus has no direct SQL upgrade script from `14.3-1` to `15.0-1`. VectorChord must go through 1.4.0 before 1.5.0. TimescaleDB 2.32.2 and later require at least PG 16.16, 17.12 or 18.7, and PG15 stays on 2.28.3. Default package groups changed too. Extensions with heavy dependencies, such as pgRouting, MobilityDB, PGroonga, Omnigres and PL/Ruby, are no longer installed with their category groups by default. Name them explicitly when you need them. [Package changes](/docs/about/release/#v470-packages) · [Package aliases](/docs/pgsql/config/alias/)

The pgext.cloud catalog grew from 2,737 extensions when v4.6 shipped to **2,956**. Of the 637 packaged extensions, 73 come from PostgreSQL contrib. Grouping the rest by lead extension gives 466 independent package families. Eight Linux releases on both x86_64 and ARM64 give 16 platform combinations. Across PG15–19, the matrix has 37,280 slots (466 × 16 × 5), including combinations that do not apply or lack a package. [pgext.cloud](https://pgext.cloud) · [PGEXT 1.11.2](https://github.com/pgsty/pgext/releases/tag/v1.11.2)

## Kernel forks, catching up one by one {#kernels}

With the extensions in place, PostgreSQL’s kernel forks moved to 19 one after another. Oracle-compatible IvorySQL reached 6.0 on PG19 and uses the kernel’s built-in `REPACK` command, and even EL 8 gets its PG19 packages. MySQL-compatible OpenHalo jumped straight from PG14 to 19, and MySQL clients connect on port 3306. Percona’s transparent encryption kernel reached 19.0.1 (`pg_tde` 2.3.0), pgEdge’s Spock 5.0.15 covers PG 15–19, and PolarDB moved to 17.12.1.0, with new clusters using 16 MiB WAL segments. Babelfish remains centered on PG18, and its PG19 build, 7.0.0-alpha1, is offered as a preview package.

We checked by hand that the packages actually work. On December 11, on Rocky Linux 10.3 and Debian 13.8 machines with x86_64 and ARM64, we ran `SELECT version();` against 25 kernel packages from 10 forks, plus native PostgreSQL 15–19. With this release, Pigsty supports **13** alternative kernels and distributions. The thirteenth is the newcomer, Mimus. [Kernel version checks](/docs/pgsql/kernel/#versions)

## Mimus, one dataset, several protocols {#mimus}

Most of the forks above each handle one kind of compatibility: IvorySQL for Oracle, OpenHalo for MySQL, Babelfish for SQL Server, DocumentDB for MongoDB. A team with a legacy system written for MySQL and reports running on SQL Server used to need a separate cluster for each, with data synced back and forth. Mimus aims to put these protocols into a single PostgreSQL. The kernel opens one hook for session protocols, and the syntax, functions and types live in extensions.

v4.7 ships **Mimus 19.0.2**, based on PostgreSQL 19.0 and installed under `/usr/mimus-19`. In the inventory you set `pg_mode: mimus`. The `mimus-extra` package group contains 17 extension packages: `pg_mysql` for the MySQL protocol, Babelfish for SQL Server compatibility, DocumentDB for MongoDB compatibility and `pg_tde` for transparent encryption, along with PostGIS, pgvector, VectorChord, Spock and pgaudit. They cover EL 9/10, Debian 12/13 and Ubuntu 22.04/24.04/26.04 on both architectures. Redis, etcd and S3 are service protocols, and Mimus plans to support them through gateways.

The single-node `fork/mimus` template shows two of these working together. The `mimus` database enables both `pg_tde` and `pg_mysql`, and the MySQL protocol listens on `127.0.0.1:3306`. Create an encrypted table and insert a few rows with a MySQL client, then query the same table from psql.

```yaml
pg_mode: mimus
pg_packages: [ mimus, pgsql-common ]   # kernel, contrib and common utilities
pg_extensions: [ mimus-extra ]         # 17 extension packages
pg_libs: 'pg_tde, pg_mysql, pg_stat_statements, auto_explain'
```

Encryption brings two operational details. `pg_tde` encrypts 8 KiB data pages at the storage layer, which makes pgBackRest’s page checksums report false errors, so Mimus and Percona TDE clusters set `checksum-page=n` automatically. If you change this setting on an existing backup chain, take a full backup first. When creating replicas, Patroni chooses `fetch` or `stream` based on the source’s WAL key history. For encrypted WAL, protect the backup repository first, then enable [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal) to decrypt WAL before archiving and re-encrypt it on restore.

PIG 1.13.0 knows this kernel too. `pig install mimus mimus-extra` installs the packages on their own. When a host has both PGDG 19 and Mimus 19, PIG picks the kernel to start and stop from the path recorded in the instance’s `postmaster.opts`.

Mimus has only just arrived in Pigsty. Whether different protocols can share capabilities such as PostGIS and vectors is still being verified item by item, and the Mimus manual tracks the progress. [Mimus kernel](/docs/pgsql/kernel/mimus/) · [fork/mimus template](/docs/conf/mimus/) · [Mimus manual](https://mimus.pgsty.com/docs/)

## Capture now, decrypt later {#pqtls}

Imagine someone recording your database’s TLS traffic as it leaves the data center. They can’t decrypt it today, but the recording never expires. Once a quantum computer can break today’s elliptic-curve key exchange, those sessions can be decrypted after the fact. This “capture now, decrypt later” risk is very real for data that must stay secret for a decade or more, such as medical records and ID numbers.

Starting with PostgreSQL 18, you can configure the key exchange groups used in the TLS handshake. v4.7 adds the `pg_ssl_groups` parameter for this. The default `auto` mode enables the hybrid post-quantum key exchange **X25519MLKEM768** on eligible native PostgreSQL and Citus clusters. Classical X25519 and post-quantum ML-KEM-768 take part in the negotiation together, and the session key stays safe as long as either one holds. Older clients that don’t support the new algorithm fall back to X25519 and connect as usual.

```yaml
pg_ssl_groups: auto   # default / auto / pqtls / nist, or a custom OpenSSL group list
```

`auto` decides based on the OS of the bootstrap node. EL 9.7+, EL 10.1+, Debian 13+ and Ubuntu 26.04+ qualify, and the resulting group list is `?X25519MLKEM768/?X25519:prime256v1:secp384r1`. Set `pg_ssl_groups` to `default` to keep PostgreSQL’s built-in groups. If a cluster mixes OpenSSL 3.0 and 3.5 members, specify groups that every member supports, such as `nist`.

The same release adds `pg_sans`, which appends DNS names and IP addresses to member certificates. Dedicated HAProxy nodes and their VIP are included automatically, so clients connecting through a load balancer’s domain name can verify the server with `sslmode=verify-full`. [pg_ssl_groups](/docs/pgsql/param/#pg_ssl_groups) · [pg_sans](/docs/pgsql/param/#pg_sans) · [ha/safe template](/docs/conf/safe/)

## After one machine falls {#ssh}

One layer down is SSH. Pigsty used to have the admin account `dba` on every node exchange public keys with all the others, and that account has passwordless sudo. Convenient for operations, but dangerous from another angle: once a single node is compromised, an attacker can log in to every other node from there, the admin node included.

v4.7 changes the default of `node_admin_ssh_exchange` from `true` to `false`. The control node still logs in to each node one way through `node_admin_pk_current` and `node_admin_pk_list`, so that path is unaffected. Keys that were already exchanged are not revoked. If your environment really needs mutual trust, set it back to `true`.

New SSH keys now use the elliptic-curve **ECDSA P-384** algorithm (`~/.ssh/id_ecdsa`) for the control node during `bootstrap`, the node admin and the database OS user. Existing RSA keys stay as they are. Mutual trust between database OS users remains on by default, but the exchange works differently. Each member now writes `authorized_keys` locally in one batch instead of delegating host by host in sequence, so the larger the cluster, the more time it saves. The Redis OS user no longer gets a key it never uses.

Several other security defaults changed as well. Public portal certificates are now issued by lego v5+ instead of Certbot, using the `ec384` curve by default, and `lego.timer` checks for renewal twice a day. Grafana anonymous access can be switched off with `grafana_anon_enabled`, and the `ha/safe` template turns it off by default. Offline package checksums moved from MD5 to SHA-256. [Admin mutual trust](/docs/node/param/#node_admin_ssh_exchange) · [Certificate issuance](/docs/infra/admin/cert/) · [Grafana anonymous access](/docs/infra/param/#grafana_anon_enabled)

## Restore to exactly 3:00 {#pitr}

At 3:02 p.m., someone runs an UPDATE without a WHERE clause on production, and you decide to restore the cluster to 3:00. There is more to confirm than it seems. Which backup do you start from, and which timeline do you replay along? Did replay really stop at 3:00? When is the primary actually writable, and how do the replicas catch up with the new timeline?

In v4.7, `pgsql-pitr.yml` brings every one of these steps into the open. It first pins the selected backup set and target timeline. After replay, it reads `/pg/tmp/recovery.log` and confirms that the recovery target was actually reached before handing the instance to Patroni. If an explicit target cannot be reached, the cluster stays in maintenance until someone looks at it. With an explicit target, recovery pauses there by default, so you can check business data before deciding to open writes.

```yaml
pg_pitr:
  time: "2026-12-11 15:00:00+08"
  action: pause        # stop at the target; continue after checking
  replica: preserve    # preserve / delta / basebackup
```

After handoff, the playbook waits for Patroni’s `/primary` to return 200, then uses SQL to confirm that PostgreSQL has left recovery and accepts writes. The extra check exists because `/primary` returns 200 the moment Patroni acquires the leader lock, possibly before the primary has finished promoting.

Replicas no longer queue up to be rebuilt one at a time. `pg_pitr.replica` offers three strategies. The default, `preserve`, keeps existing data at first. `delta` restores the same source backup in parallel while the primary recovers, and `basebackup` streams a clone from the new primary. When the target repository has a compatible backup chain, the new primary takes **one** incremental backup on the new timeline and every replica restores from it in parallel. Without a compatible chain, replicas fall back to a streaming base backup.

Replicas in day-to-day operation benefit as well. When a new cluster uses a non-local repository such as Silo or S3, the Patroni templates configure `restore_command` on replicas. If a replica was disconnected overnight and the primary has already recycled the WAL it needs, it can fetch that WAL from the backup archive instead of being rebuilt. [Point-in-time recovery](/docs/pgsql/backup/restore/) · [Backup mechanism](/docs/pgsql/backup/mechanism/)

## The secrets store graduates, Kafka settles {#modules}

The VAULT module introduced in the last release is out of beta. OpenBao now listens directly on `0.0.0.0:8200` and removes the old `vault.cfg` listener on that port. If you configure a VIP, the member holding it receives requests, and standby members forward them to the active node. The admin token now lives in tmpfs and is removed after use, so it never shows up in logs even when you run playbooks with `-vvv`. Before removing a whole secrets store, `bin/vault-rm` asks you to type the cluster name, checks every member’s 32-byte `unseal.key`, warns about downstream dependencies and then takes one final snapshot. The new `demo/vault` inventory is a four-node example with one admin node and three Raft members. All four hosts reach the active member through a local HAProxy listener on `127.0.0.1:18200`. The demo leaves the VIP disabled. [VAULT](/docs/vault/) · [VAULT example inventory](/docs/conf/vault/)

Kafka 4.4 orchestration is finalized in this release. Scale-out, joining and rolling restarts now share one gated per-node flow. Before touching a node, it checks the controller quorum and broker state against the `min.insync.replicas` value Kafka 4.4 actually enforces. One situation can never clear: a topic whose replication factor equals `min.insync.replicas`, where restarting any broker stops writes. When the playbook finds such a configuration, it exits with code 3 instead of waiting forever. A rolling restart of the whole cluster is triggered with `kafka_restart=true`.

One upstream bug is worth mentioning. In Kafka 4.4 and earlier, deleting a single SCRAM credential can make a node that rebuilds its metadata image lose every credential (KAFKA-20774). So when retiring standby slots, we now rotate their keys instead of deleting them. [Kafka playbooks](/docs/kafka/playbook/)

The [module list](/docs/ref/module/) marks Kafka as generally available, MySQL as a pilot, and JuiceFS as beta. JuiceFS works again with Ansible 2.9+ control nodes, keeps spaces and literal `$VARS` in format options intact, and limits mount checks and cleanup to a single instance. Native MySQL installation now honors `proxy_env`, so it installs cleanly on internal networks that reach the internet through a proxy. [JuiceFS](/docs/juice/admin/) · [MySQL](/docs/mysql/admin/)

## Every dashboard, one more pass {#monitor}

This release updates all 68 Grafana dashboards shipped with Pigsty. Raw log panels now show when an event happened rather than when it was ingested. I/O is calculated from each instance’s actual block size. Panels for buffer write rate (PG 16–19), checkpoints, lock waits, replication lag, the Patroni leader lock and PgBouncer state were fixed one by one. PGSQL dashboards also recognize the Mimus and Greenplum kernels. The current rule set has 776 static recording rules, 15 liveness recording rules and 81 alerts.

PG Exporter 1.8.0 reports `NaN` for `pg_lag` when it cannot confirm that a standby is streaming. If a reachable managed standby has an upstream configured and stops streaming for a minute, `PostgresReceiverDown` fires. On the sender, `PostgresReplicationBreak` compares observed counts of streaming downstreams over five minutes. The first sample alone no longer triggers an alert. Version 1.7.2 addressed a separate issue. If you run two INFRA nodes for monitoring redundancy, both scrape the same PostgreSQL at the same moment. Before, the later request could get an HTTP 503, leaving a gap in the panel. Version 1.7.2 lets concurrent scrapes share one query, and the gaps are gone. [Monitoring](/docs/concept/monitor/) · [PG Exporter manual](https://exp.pgsty.com/docs/)

## 31 releases in one month {#ecosystem}

This table covers releases of seven related components from v4.6 through December 13.

| Component | Versions | Role |
|:---|:---|:---|
| [PIG](https://pig.pgsty.com/) | 1.12.0 → 1.13.0 (4 releases) | Package manager: regular PG19 support, publisher-signed repositories, Mimus 19 |
| [PGEXT](https://pgext.cloud) | 1.7.2 → 1.11.0 (8 releases) | Extension catalog and build matrix |
| [Silo](/docs/minio/) | RELEASE.2026-12-07 (1 release) | S3-compatible object storage, the engine of the MINIO module |
| [SOW](https://sow.pgsty.com) | 0.8.0 → 0.10.0 (4 releases) | RPM/DEB repository management |
| [PG Exporter](https://exp.pgsty.com/) | 1.7.0 → 1.8.0 (4 releases) | PostgreSQL and PgBouncer metrics |
| [OINK](https://oink.pgsty.com) | 1.6.0 → 1.9.1 (5 releases) | Documentation theme, powering the versioned manuals |
| [Barn](https://barn.pgsty.com) | 1.3.0 → 1.7.0 (5 releases) | Native VM sandboxes on macOS and Linux |
{.full-width}

After the December 13 cutoff, [PIG 1.14.0](https://github.com/pgsty/pig/releases/tag/v1.14.0) shipped with 636 entries, 561 of them supporting PG19. PGEXT 1.11.1 brought PG19 coverage to 562.

On December 16, [PIG 1.14.1](https://pig.pgsty.com/release/pig-1.14.1/) added `pg_pinecone` 0.15.0, bringing the bundled catalog to 637 entries, 563 of them supporting PG19.

Most of Silo’s fixes target problems you rarely hit, but that damage data when you do. There are 99 commits between the two release tags. Say a write happens just as some drives go offline. The same object can end up with shards from two generations on different drives. If healing doesn’t first work out which generation is live, it can overwrite new data with old shards. The new release requires a metadata answer from every drive, checks shards across generations before acting, and reports verified source shards separately from pending heal writes. Other fixes cover ListObjects pagination markers, Object Lock checks when a bucket is created twice, quorum reads and rewrites of multi-pool configuration, distributed lock reconnects that honor the acquisition deadline, and complete validation of SSE-KMS policy conditions. The embedded Console moved to 2.8.2 and the Helm chart to 7.3.0. [Silo RELEASE.2026-12-07](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-12-07T07-00-00Z)

Core software in the INFRA repository was updated too: Grafana 13.4.0, VictoriaMetrics 1.158.0, VictoriaLogs 1.56.0, etcd 3.7.4, OpenBao 2.7.3 and lego 5.10.2. Pigsty adds a [Keycloak template](/docs/app/keycloak/). [Supabase](/docs/app/supabase/) moves to self-hosted 0.8.6 and fresh installations use `supabase_vault` in place of the deprecated `pgsodium`. Dify moves to 1.20.0 and JumpServer to 5.2.1. [INFRA changelog](/docs/repo/infra/log/)

## Thirty volumes of manuals {#docs}

A cluster installed more than two years ago may still be running v2.7. Today’s docs describe v4.7 parameters, and following them on an old cluster can easily go wrong. So we launched [doc.pigsty.io](https://doc.pigsty.io/), which keeps the complete manual for every version from v1.0 to v4.7: **30** volumes, in English and Chinese, with each version’s installation commands and release notes. For an older cluster, open the matching volume, for example the [v2.7 manual](https://doc.pigsty.io/v2.7/).

![From v1.0 to v4.7, 30 volumes of manuals laid out by page count](/img/pigsty/v47/doc-volumes.webp)

Manual links in the admin portal and Grafana now open the volume for the version you installed. pigsty.io and pigsty.cc keep the docs for the current release, and every past manual lives on doc.pigsty.io.

## Disconnect, switch distros, verify again {#validation}

Each of v4.6’s 14 offline archives came in under 2 GiB. This time we trimmed the default package groups and removed replaceable front ends and their exclusive dependencies from single-repository DEB caches, bringing each archive down to **1.48–1.72 GiB**. Download the source archive, your platform package and `SHA256SUMS` from [the v4.7.0 release](https://github.com/pgsty/pigsty/releases/tag/v4.7.0). Run `sha256sum --check --ignore-missing SHA256SUMS` and look for `OK` next to both archives. The recommended host baselines moved to Rocky Linux 9.9/10.3, Debian 12.15/13.8 and Ubuntu 22.04.5/24.04.5/26.04.1. [Offline installation](/docs/setup/offline/)

As usual, we ran a full acceptance round before release. On December 8, we brought up one primary on each of seven operating systems (EL 9/10, Debian 12/13, Ubuntu 22.04/24.04/26.04) and two CPU architectures. Each of the 14 primaries wrote 512 transactions, 7,168 in total. Every primary’s incremental pgBackRest backup was restored in a separate directory to a named restore point, and each restored instance contained only the test rows written before that point. The READMEs of all 32 roles and the tag comments at the top of each playbook were also checked against the actual task code. [Deployment validation](/docs/about/release/#v470-validation)

## What does PG19 still need? {#road}

![PG19 readiness on December 11](/img/pigsty/v47/road-to-5.webp)

When we drew this flower on December 11, six petals were in place. We had stable repositories, extensions, kernel forks, a package matrix across 16 platforms, monitoring for PG15–19 and 30 volumes of documentation. The last petal was TimescaleDB. You can now install TimescaleDB 2.32.3 on PG19. Next up is Pigsty 5.0.

A few things to watch when upgrading from v4.6. The native PG14 repositories are retired, so keep `pg_version` explicit in your inventory. If your environment needs admin mutual trust, set `node_admin_ssh_exchange` back to `true`. Public certificates are now issued by lego, and the old `certbot` fields still work. After the page-checksum setting changes on Mimus, Percona TDE and AgensGraph clusters, take a full backup first. The release notes cover each item in detail. [Single-node installation](/docs/setup/install/) · [Offline installation](/docs/setup/offline/) · [Upgrade notes](/docs/about/release/#v470-upgrade) · [Full release notes](/docs/about/release/#v470)
