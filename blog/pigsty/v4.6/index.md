# Pigsty v4.6, 625 Extensions and a Secrets Store

> PostgreSQL 18.7 can search a Chinese catalog with BM25 and run reports with DuckDB 2.0. How do you back up OpenBao, retire a Kafka controller, or pick the right MySQL node after a complete outage?

---

LLMS index: [llms.txt](/llms.txt)

---

We released Pigsty v4.6.0 on November 13, 2026. My favorite row in the package changelog is the one for `acdat`. Old version, 0.1.1. New version, also 0.1.1. So what did we add?

`acdat` does multi-pattern string matching. Say you have ten thousand product aliases to look for in each day’s new listings. It compiles the whole dictionary up front, so each description takes one pass. For this release, we packaged it for PostgreSQL 14 through 18 on eight Linux releases and two CPU architectures. That works out to **80 main packages**. Someone running Debian on ARM can now install it from their repository just as someone running Rocky Linux on x86 can. [acdat extension](/ext/e/acdat/)

Since v4.5 in August, the catalog bundled with `pig` 1.11.0 gained 52 entries and dropped two, taking the packaged count from 575 to **625**. Some solve very specific problems. Give `pg_money` ten dollars to split three ways and it can account for the last cent. Others are experiments. Install `pgs3` in PG17 or PG18 and an S3 client can write objects directly into the database. Object contents and metadata then travel together through WAL and backups. In v4.6, `pgs3` was still in alpha. Pigsty continued to use Silo for its object-storage backup repository. [pg_money](/ext/e/pg_money/) · [pgs3](/ext/e/pgs3/)

## Two words for a computer mouse {#search}

Imagine adding search to a Chinese product catalog. A shopper types “滑鼠”, the word commonly used in Taiwan. The listing says “鼠标”, the word commonly used in mainland China. Converting between traditional and simplified characters alone leaves the two terms distinct. The OpenCC extension brings regional vocabulary conversion into SQL. Apply the same conversion at ingestion and at query time and you can keep the original description while matching either term. [OpenCC extension](/ext/e/opencc/)

```sql
SELECT opencc.tw2sp('滑鼠');
-- 鼠标
```

Now suppose the shopper searches for “无线鼠标” (“wireless mouse”). Where should a listing that contains both words appear? Earlier versions of `vchord_bm25` needed a tokenizer to turn the words into IDs and a dedicated `bm25vector` column to store them. In v4.6, our builds of `vchord_bm25` and `pg_tokenizer` both reached **1.1.0**. The tokenizer can write terms and positions to a native PostgreSQL `tsvector`, and a BM25 index can read it. An existing `tsvector` column with positions is enough to build a relevance index. You can use Jieba to segment Chinese and PostgreSQL’s own dictionaries for English.

There is a migration cost. Pigsty v4.5 shipped `vchord_bm25` 0.3.0. Its old columns contain token IDs, which are insufficient to reconstruct the original text. Keep the old installation and retokenize the source text in a separate, fresh database before rebuilding the indexes. I like to save a few common searches and compare the top ten results side by side. Installing the extension is easy to verify. Those queries tell you whether customers can still find what they found yesterday. [BM25 migration instructions](https://github.com/pgsty/vchord_bm25/blob/1.1.0/README.md#migration-from-030)

For vector search, `pgvector` reached 0.8.7 and VectorChord went from 1.1.1 to 1.3.0. I was especially interested in what happens to the graph index after deletions. A batch of discontinued products might have provided the links between two similar products still on sale. In 1.3.0, `VACUUM` follows deleted nodes to their neighbors and tries to reconnect the graph locally. After taking a large batch of products off sale, I’d rerun the original queries and measure recall. [VectorChord 1.3.0 graph maintenance](https://github.com/pgsty/vchord/blob/1.3.0/README.md#graph-maintenance-in-130)

If products and stock levels live in separate tables, the query also needs a join. ParadeDB’s `pg_search` 0.26.6 can handle a join ordered by vector distance, so you can filter to products in stock and then take the closest matches. PGroonga, another full-text search extension, reached 4.1.0. It fixed a race between index creation and maintenance in another session. Maintenance could reclaim objects the new index still needed, leaving a user’s search to discover they were missing. [ParadeDB 0.26.6](https://github.com/paradedb/paradedb/releases/tag/v0.26.6) · [PGroonga 4.1.0](https://pgroonga.github.io/news/#version-4-1-0)

## One trades table, two ways to read it {#analytics}

During trading hours, every trade needs to reach the database as it happens. After the close, the reporting query wants to scan the whole day by instrument. With `pg_mooncake`, a PostgreSQL row table can have an Iceberg columnar mirror. The application keeps writing to PostgreSQL, and DuckDB reads the mirror for reports. If the source table is called `trades` and logical replication is configured, one call creates the mirror.

```sql
CALL mooncake.create_table(
    'trades_iceberg', 'trades'
);
```

Three pieces of software have to agree for that call to work. Pigsty v4.6 updated `pg_duckdb` to 1.2.0, which embeds **DuckDB 2.0.0**. The Mooncake plugin built for DuckDB 1.4 could no longer load. We released `pg_mooncake` 0.3.0 on the PGSTY fork, building and packaging the PostgreSQL and DuckDB extensions together. A separate way to access DuckDB is through foreign tables, and `duckdb_fdw` reached 2.0.2. The two integrations conflict inside a single PostgreSQL instance. The trades mirror uses `pg_duckdb`. [Mooncake 0.3.0](https://github.com/pgsty/pg_mooncake/releases/tag/v0.3.0) · [DuckDB foreign data wrapper](/ext/e/duckdb_fdw/)

One small Mooncake fix matters at closing time. Once trading stops, other tables still receive writes and the database-wide WAL position keeps advancing. A request for a newer snapshot used to be able to wait indefinitely for another change to `trades`. Mooncake now recognizes when changes elsewhere have advanced the log far enough. The closing report can run before the market opens again. [Mooncake changelog](https://github.com/pgsty/pg_mooncake/blob/v0.3.0/CHANGELOG.md)

If historical trades are already in Iceberg tables in object storage, `pg_lake` 3.6.0 can read them directly. Another common setup keeps market data in TimescaleDB. We upgraded it from 2.29.1 to **2.31.0**. The new `move_to_columnstore()` can accept writes while converting a historical chunk to columnar storage, so an ingestion job can still record a late trade from the feed. [pg_lake 3.6.0](https://github.com/Snowflake-Labs/pg_lake/releases/tag/v3.6.0) · [TimescaleDB 2.31.0](https://github.com/timescale/timescaledb/releases/tag/2.31.0)

For geospatial users, there’s a packaging change worth checking. PostGIS **3.7.0** split its address standardizer and US TIGER geocoder into separate projects. We supplied the corresponding packages for EL8 and brought its dependents MobilityDB 1.3.1 and DocumentDB 1.0 along. If an existing database uses `address_standardizer` to clean addresses, list it explicitly when planning the upgrade. [PostGIS 3.7.0](https://postgis.net/2026/10/PostGIS-3.7.0/) · [v4.6 package changes](/docs/about/release/#v460-packages)

## PostgreSQL’s first commit {#postgres}

The default PostgreSQL version in this release was **18.7**. One fix that doesn’t show up in the extension list determines whether a strict synchronous cluster can finish installation. The `crit` template makes transactions wait for a synchronous standby to acknowledge them. Yet the first primary has to commit its initialization SQL before the playbook can start that standby. Each step was waiting for the other.

In v4.6, the connections opened by the initialization scripts use `synchronous_commit=local`. The primary commits those transactions to its own WAL, the playbook proceeds to the standby, and application connections follow the synchronous policy in the inventory. There’s a related change for clients connecting after failover. When the cluster VIP is enabled, the server certificate includes it, so clients connecting to the virtual IP can still verify the peer with `sslmode=verify-full`. [Strict synchronous bootstrap fix](https://github.com/pgsty/pigsty/commit/e6735935c0b4fc027b67f3ab010ddc5d4f73e260)

## Recovering the secrets store {#vault}

In v4.5, Silo became the backend for object storage and gave database backups a home. Suppose you take an encrypted database backup to a second data center. Where do you get the key to restore it? Pigsty v4.6 added the **VAULT** module, powered by the open-source OpenBao 2.7.2. One member is enough to try it. A three-member deployment uses built-in Raft replication for high availability. The secrets service can start even when the entire PostgreSQL cluster is down.

An application can authenticate with AppRole and read a password it is authorized to access under `secret/`. Or it can send data to `transit/` and take back the ciphertext while the key stays on the server. We also changed how reads work. An application might write a credential and then reach a standby that hasn’t seen that write yet. In a cluster with one active member and two standbys, I’d take the extra hop. In v4.6, the standby forwards the request to the active member, so the application can read back its write through the same endpoint. [VAULT usage examples](/docs/vault/usage/) · [Why standby reads are forwarded](https://github.com/pgsty/pigsty/commit/95cdcfcd29976b744c09dfb44f3bfc6a9b021070)

What unseals the store after a reboot? We chose static-key auto-unseal so a routine restart needn’t wake the on-call engineer to assemble key shares. The unseal key and recovery material in `files/pki/vault/` on the admin node need separate safekeeping. Every member takes a daily Raft snapshot from the active member and keeps the latest seven locally. To restore the store in another data center, take an off-site copy of a snapshot and the matching unseal key. In the dashboard below, all three members are online. The Backup Age panel on the left shows how long it has been since the last snapshot.

![Vault Overview showing three unsealed members, one active and two standbys, and the age of the most recent backup](/img/dashboard/vault-overview.jpg)

VAULT was in **beta** in v4.6. If you wanted transparent database encryption with Percona’s `pg_tde`, or object encryption with Silo’s KES, the key service was ready. Each cluster’s key paths, permissions and credentials still needed to be configured manually. [VAULT administration](/docs/vault/admin/)

## Is zero lag enough to restart Kafka? {#kafka}

Kafka joined Pigsty in v4.5. It uses KRaft for cluster metadata, and a majority of voting controllers must agree on membership changes. With the update to Kafka **4.4.0** in v4.6, there’s one detail I’d like anyone doing rolling restarts to know. A controller reporting zero replication lag might be caught up. It might also have caught up the last time it fetched the log and never returned. When the cluster is quiet, comparing the two log-end positions can’t tell you which happened.

Before restarting the next controller, we now check when each voter last fetched and when it last caught up. A member that has been silent for too long fails that check even with a reported lag of zero. Order matters for retirement, too. Let the remaining members confirm the voting configuration has changed before stopping the process. If the quorum is temporarily down to two voters and you stop one first, the remaining vote can’t change the membership. When retiring a machine that also serves as a broker, move its application partition replicas separately. [Kafka cluster administration](/docs/kafka/admin/)

That lag measures replication of controller metadata. To answer the more familiar question of how many records a consumer is behind, Pigsty uses a separate exporter that speaks the Kafka protocol. In this release you can turn off the in-JVM JMX agent and still see topics, partitions and consumer-group lag. With JMX enabled, the broker request handler idle metric now covers the last minute. When a broker that’s been up for six months suddenly gets busy, its lifetime average is a poor guide to what’s happening now. [Kafka monitoring](/docs/kafka/monitor/)

## Which MySQL node comes back first? {#mysql}

Native MySQL 8.4 was another pilot from the previous release. When setting up a three-node InnoDB Cluster for the first time, you might number the machines one, two and three. After a complete outage those numbers tell you very little. In one EL9 drill, we deliberately left node one a few transactions behind and stopped the entire cluster. Once all three nodes were reachable, MySQL Shell compared their executed GTID sets and selected node two. After recovery the test table still had all 259 rows and its checksum matched.

In another drill, each member had transactions that neither of the others had. Automatic recovery stopped and all three histories stayed intact. A machine number can’t tell you which writes to keep. Replacing a failed member with an empty machine at the same address is a different case. A healthy donor can supply a complete copy through InnoDB Clone, and the replacement can rejoin. The drill caught a bug, too. A fresh instance’s group ID was SQL `NULL`. The old code converted it to the string `"null"` and mistook the new machine for a member of another cluster. A clean-install test alone would have missed it. [MySQL 8.4 test record, in Chinese](https://github.com/pgsty/pigsty/blob/v4.6.0/roles/mysql/TESTING.zh-CN.md)

We also brought the public MySQL parameter count down to 16. Pigsty sizes the InnoDB buffer pool from host memory and allocates less when MySQL shares a host with PostgreSQL. Daily XtraBackup full backups follow the current primary and keep three copies locally by default. Check one path when moving from v4.5. New deployments use `/data/mysql`. If an existing instance still uses `/var/lib/mysql`, point `mysql_data` to that directory. For native MySQL 8.4 choose the `demo/mysql` template. For OpenHalo, the PostgreSQL fork that speaks the MySQL protocol, use `fork/halo`. [MySQL operations guide](/docs/mysql/admin/)

## Installing again with the network disconnected {#offline}

At the start I counted 80 packages for `acdat`. For an isolated data center, you only need the combination that fits your Linux release and CPU. We made 14 offline archives for v4.6, covering EL9 and EL10, Debian 12 and 13, and Ubuntu 22.04, 24.04 and 26.04 on both x86_64 and ARM64. Each archive came in under **2 GiB**.

To build them, we had APT and DNF resolve the whole set of dependencies in clean environments. The `hdfs_fdw` package is small, but selecting it pulls in a Java runtime, so we left it for users who need HDFS to install separately. For acceptance, we gave each archive a fresh VM without Ansible, disconnected external networking and the host proxy, and installed from scratch with the `rich` template. All 14 brought up PostgreSQL 18.7 with pgvector, PostGIS, TimescaleDB and `pg_wait_sampling` enabled. We counted a machine as verified only after pgBackRest had written its first full backup to Silo. [Archive sizes and offline validation results](/docs/about/release/#v460-offline)

To try v4.6 on a connected machine, start with the single-node guide and select v4.6.0. For an offline installation, use the release asset `pigsty-v4.6.0.tgz` or the copy bundled in the offline archive. Both include the offline dependency fixes made after tagging. The release notes list the individual package changes for comparison with your own inventory. [Download v4.6.0](https://github.com/pgsty/pigsty/releases/tag/v4.6.0) · [Single-node installation](/docs/setup/install/) · [Offline installation](/docs/setup/offline/) · [Full release notes](/docs/about/release/#v460)
