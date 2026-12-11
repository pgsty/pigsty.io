---
title: Roadmap
weight: 121
description: Future feature planning, new feature release schedule, and todo list.
icon: fas fa-map
module: [PIGSTY]
categories: [Reference]
---


----------------

## Release Strategy

Pigsty uses semantic versioning: `<major>.<minor>.<patch>`. Alpha/Beta/RC versions will have suffixes like `-a1`, `-b1`, `-c1` appended to the version number.

Major versions introduce incompatible foundational changes and major features. Minor versions usually add features and small API changes. Patch versions provide bug fixes and package updates.

Pigsty plans one major release per year and usually 4-6 minor releases. Minor releases generally follow PostgreSQL minor releases within one month. See [**Release Notes**](/docs/about/release) for the full history.

> [!IMPORTANT] Deploy with Specific Version Numbers
> Pigsty develops using the **main** trunk branch. Please always use [**Releases**](https://github.com/pgsty/pigsty/releases) with version numbers.
>
> Unless you know what you're doing, do not use GitHub's **main** branch. Always check out and use a specific version.



----------------

## Features Under Consideration

- [x] Agent Native CLI - PIG
- [ ] DBA Agent - basic integration
- [ ] Grafana dashboard improvements
- [ ] Boar management console

Here are our [**Active Issues**](https://github.com/pgsty/pigsty/issues) and [**Roadmap**](https://github.com/users/Vonng/projects/2/views/3).



----------

## Extensions and Packages

The [extension matrix](https://pgext.cloud/matrix) lists supported platforms and PostgreSQL versions. Request a missing extension or package in the [PGEXT issue tracker](https://github.com/pgsty/pgext/issues).


### Under Consideration

- walminer https://gitee.com/movead/XLogMiner
- pg_kafka https://github.com/xstevens/pg_kafka
- pg_paxos https://github.com/microsoft/pg_paxos
- PipelineDB https://github.com/pipelinedb/pipelinedb
- SQL Firewall https://github.com/uptimejp/sql_firewall
- zcurve https://github.com/bmuratshin/zcurve
- PG dot net https://github.com/Brick-Abode/pldotnet/releases
- pg_scws: https://github.com/jaiminpan/pg_scws
- themsis: https://github.com/cossacklabs/pg_themis
- pgspeck https://github.com/johto/pgspeck
- lsm3 https://github.com/postgrespro/lsm3
- monq https://github.com/postgrespro/monq
- pg_badplan https://github.com/trustly/pg_badplan
- pg_recall https://github.com/mreithub/pg_recall
- pgfsm https://github.com/michelp/pgfsm
- pg_trgm pro https://github.com/postgrespro/pg_trgm_pro
- pgsql-fio: https://github.com/csimsek/pgsql-fio

### Not Considering for Now

- [pg_tier](https://github.com/tembo-io/pg_tier)：not ready due to incomplete dep parquet_s3_fdw
- [parquet_s3_fdw](https://github.com/pgspider/parquet_s3_fdw)：not ready due to compiler version
- pg_top: not ready due to cmake error
- pg_timeseries, we already have timescaledb
- pg_quack, we already have a pg_lakehouse
- embedding: obsolete
- FEAT zson https://github.com/postgrespro/zson MIT C (too old)
- https://github.com/Zeleo/pg_natural_sort_order (too old)
- https://github.com/postgrespro/pg_query_state
- https://github.com/no0p/pgsampler
- pg_lz4 https://github.com/zilder/pg_lz4
- pg_amqp https://github.com/omniti-labs/pg_amqp
- tinyint https://github.com/umitanuki/tinyint-postgresql
- pg_blkchain https://github.com/blkchain/pg_blkchain
- hashtypes https://github.com/pandrewhk/hashtypes
- foreign_table_exposer https://github.com/komamitsu/foreign_table_exposer
- ldap_fdw https://github.com/guedes/ldap_fdw
- pg_backtrace https://github.com/postgrespro/pg_backtrace
- connection_limits https://github.com/tvondra/connection_limits
- fixeddecimal https://github.com/2ndQuadrant/fixeddecimal
