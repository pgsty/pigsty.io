# Open-Source Impact

> Impact comparison of PostgreSQL ecosystem projects, mainly measured by GitHub star counts.

---

LLMS index: [llms.txt](/llms.txt)

---

## China PostgreSQL Ecosystem Projects

Sorted by the GitHub repository API's `stargazers_count` in descending order. Last updated on 2026-12-11 (Beijing time).

| Project                                                                                                 |                                      Star                                       | Author                   |     Type     | Summary                                               |
|---------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------:|--------------------------|:------------:|-------------------------------------------------------|
| [`pgsty/pigsty`](https://github.com/pgsty/pigsty) | [**5995**](https://github.com/pgsty/pigsty/stargazers) | Ruohang Feng @ **PGSTY** | Distribution | PostgreSQL distribution that works out of the box |
| [`polardb/PolarDB-for-PostgreSQL`](https://github.com/polardb/PolarDB-for-PostgreSQL) | [**3214**](https://github.com/polardb/PolarDB-for-PostgreSQL/stargazers) | Alibaba Cloud | Kernel | Open-source PolarDB for PostgreSQL kernel |
| [`tensorchord/pgvecto.rs`](https://github.com/tensorchord/pgvecto.rs)                                   |        [**2189**](https://github.com/tensorchord/pgvecto.rs/stargazers)         | TensorChord              |  Extension   | Vector search extension written in Rust               |
| [`supervc-stack/VectorChord`](https://github.com/supervc-stack/VectorChord) | [**1848**](https://github.com/supervc-stack/VectorChord/stargazers) | TensorChord | Extension | Next-generation vector search extension |
| [`apache/cloudberry`](https://github.com/apache/cloudberry) | [**1455**](https://github.com/apache/cloudberry/stargazers) | HashData | Kernel | Open-source MPP data warehouse kernel |
| [`Tencent/TBase`](https://github.com/Tencent/TBase)                                                     |             [**1442**](https://github.com/Tencent/TBase/stargazers)             | Tencent Cloud            |    Kernel    | Tencent distributed HTAP database kernel              |
| [`pgplex/pgschema`](https://github.com/pgplex/pgschema) | [**1106**](https://github.com/pgplex/pgschema/stargazers) | Tianzhou Chen | Tool | Declarative PostgreSQL schema migration CLI |
| [`IvorySQL/IvorySQL`](https://github.com/IvorySQL/IvorySQL) | [**1084**](https://github.com/IvorySQL/IvorySQL/stargazers) | HighGo | Kernel | Oracle-compatible PostgreSQL fork |
| [`amutu/zhparser`](https://github.com/amutu/zhparser)                                                   |             [**876**](https://github.com/amutu/zhparser/stargazers)             | Jov                      |  Extension   | Chinese full-text parser based on SCWS                |
| [`opengauss-mirror/openGauss-server`](https://github.com/opengauss-mirror/openGauss-server)             |   [**798**](https://github.com/opengauss-mirror/openGauss-server/stargazers)    | Huawei                   |    Kernel    | Early PostgreSQL 9.2 kernel fork                      |
| [`jaiminpan/pg_jieba`](https://github.com/jaiminpan/pg_jieba)                                           |           [**427**](https://github.com/jaiminpan/pg_jieba/stargazers)           | Pan Jiamin               |  Extension   | Chinese full-text search extension based on Jieba     |
| [`alitrack/duckdb_fdw`](https://github.com/alitrack/duckdb_fdw)                                         |          [**420**](https://github.com/alitrack/duckdb_fdw/stargazers)           | Li Hongyan               |  Extension   | DuckDB foreign data wrapper                           |
| [`HaloTech-Co-Ltd/openHalo`](https://github.com/HaloTech-Co-Ltd/openHalo)                               |        [**419**](https://github.com/HaloTech-Co-Ltd/openHalo/stargazers)        | HaloTech                 |    Kernel    | PostgreSQL kernel compatible with MySQL wire protocol |
| [`supervc-stack/VectorChord-bm25`](https://github.com/supervc-stack/VectorChord-bm25)                       |      [**382**](https://github.com/supervc-stack/VectorChord-bm25/stargazers)      | TensorChord              |  Extension   | Native BM25 ranking index for PostgreSQL              |
| [`pgsty/pg_exporter`](https://github.com/pgsty/pg_exporter)                                             |           [**371**](https://github.com/pgsty/pg_exporter/stargazers)            | Ruohang Feng @ **PGSTY** |     Tool     | Metrics exporter for PostgreSQL and Pgbouncer         |
| [`ChenHuajun/pg_roaringbitmap`](https://github.com/ChenHuajun/pg_roaringbitmap)                         |      [**293**](https://github.com/ChenHuajun/pg_roaringbitmap/stargazers)       | Chen Huajun @ Suning     |  Extension   | PostgreSQL RoaringBitmap bitmap extension             |
| [`pgsty/pig`](https://github.com/pgsty/pig) | [**206**](https://github.com/pgsty/pig/stargazers) | Ruohang Feng @ **PGSTY** | Tool | PostgreSQL extension package manager |
| [`wublabdubdub/PDU-PostgreSQLDataUnloader`](https://github.com/wublabdubdub/PDU-PostgreSQLDataUnloader) | [**124**](https://github.com/wublabdubdub/PDU-PostgreSQLDataUnloader/stargazers) | Zhang Chen               |     Tool     | PostgreSQL database rescue and unloading tool         |
| [`tensorchord/pg_bestmatch.rs`](https://github.com/tensorchord/pg_bestmatch.rs)                         |       [**99**](https://github.com/tensorchord/pg_bestmatch.rs/stargazers)      | TensorChord              |  Extension   | BM25 sparse-vector generation in PostgreSQL           |
| [`supervc-stack/pg_tokenizer.rs`](https://github.com/supervc-stack/pg_tokenizer.rs)                         |       [**46**](https://github.com/supervc-stack/pg_tokenizer.rs/stargazers)       | TensorChord              |  Extension   | Full-text search tokenizer extension                  |
| [`jaiminpan/pg_scws`](https://github.com/jaiminpan/pg_scws)                                             |            [**41**](https://github.com/jaiminpan/pg_scws/stargazers)            | Pan Jiamin               |  Extension   | Chinese tokenizer extension based on SCWS             |
| [`pgsty/pgext`](https://github.com/pgsty/pgext)                                                         |               [**37**](https://github.com/pgsty/pgext/stargazers)               | Ruohang Feng @ **PGSTY** |     Tool     | PostgreSQL extension catalog and metadata tool        |
{.full-width .impact-table .wide .expand}

<script>
window.OinkEchartsFunctions = window.OinkEchartsFunctions || {};
(function (registry) {
var fnum = function(n) {
  n = Number(n);
  return Number.isFinite(n) ? n.toLocaleString("en-US") : '';
};
var labfmt = function(params) {
  if (!params || params.value == null) return '';
  return fnum(params.value);
};
var tipfmt = function(params) {
  if (!params || !params.length) return '';
  return '<b>' + params[0].name + '</b><br/>' + params[0].marker + ' Star: ' + fnum(params[0].value);
};
var barclr = function(params) {
  if (params.name === 'pgsty/pigsty') {
    return new echarts.graphic.LinearGradient(0, 0, 1, 0, [
      { offset: 0, color: '#d94841' },
      { offset: 1, color: '#f97316' }
    ]);
  }
  return '#7aa6c2';
};
registry["fnum"] = fnum;
registry["labfmt"] = labfmt;
registry["tipfmt"] = tipfmt;
registry["barclr"] = barclr;
})(window.OinkEchartsFunctions);
</script>

```echarts {height="820px"}
tooltip:
  trigger: axis
  axisPointer: { type: shadow }
  formatter: $fn:tipfmt
grid: { left: 320, right: 72, top: 20, bottom: 26 }
xAxis:
  type: value
  name: GitHub Star
  nameLocation: middle
  nameGap: 24
  axisLabel: { formatter: $fn:fnum }
  splitLine: { show: true, lineStyle: { type: dashed, opacity: 0.45 } }
yAxis:
  type: category
  inverse: true
  axisLabel:
    align: right
    margin: 8
    width: 300
    overflow: truncate
    fontSize: 11
    fontFamily: monospace
  data:
    - 'pgsty/pigsty'
    - 'polardb/PolarDB-for-PostgreSQL'
    - 'tensorchord/pgvecto.rs'
    - 'supervc-stack/VectorChord'
    - 'apache/cloudberry'
    - 'Tencent/TBase'
    - 'pgplex/pgschema'
    - 'IvorySQL/IvorySQL'
    - 'amutu/zhparser'
    - 'opengauss-mirror/openGauss-server'
    - 'jaiminpan/pg_jieba'
    - 'alitrack/duckdb_fdw'
    - 'HaloTech-Co-Ltd/openHalo'
    - 'supervc-stack/VectorChord-bm25'
    - 'pgsty/pg_exporter'
    - 'ChenHuajun/pg_roaringbitmap'
    - 'pgsty/pig'
    - 'wublabdubdub/PDU-PostgreSQLDataUnloader'
    - 'tensorchord/pg_bestmatch.rs'
    - 'supervc-stack/pg_tokenizer.rs'
    - 'jaiminpan/pg_scws'
    - 'pgsty/pgext'
series:
  - name: Star
    type: bar
    barWidth: 20
    showBackground: true
    backgroundStyle: { color: "rgba(148, 163, 184, 0.16)" }
    itemStyle:
      color: $fn:barclr
      borderRadius: [0, 5, 5, 0]
    label:
      show: true
      position: right
      formatter: $fn:labfmt
      fontWeight: 600
    data: [5995, 3214, 2189, 1848, 1455, 1442, 1106, 1084, 876, 798, 427, 420, 419, 382, 371, 293, 206, 124, 99, 46, 41, 37]
media:
  - query: { maxWidth: 600 }
    option:
      grid: { left: 160, right: 48 }
      xAxis:
        splitNumber: 2
        axisLabel: { fontSize: 10, hideOverlap: true }
      yAxis:
        axisLabel: { width: 144, fontSize: 9 }
      series:
        - label: { fontSize: 10 }
  - option:
      grid: { left: 320, right: 72 }
      xAxis:
        splitNumber: 5
        axisLabel: { fontSize: 12 }
      yAxis:
        axisLabel: { width: 300, fontSize: 11 }
      series:
        - label: { fontSize: 12 }
```

## PostgreSQL Distribution Impact Metrics

Sorted by GitHub stars in descending order, with commercial products without public star counts listed last. Last updated on 2026-12-11 (Beijing time).

| Project                                                                                                   |                                     Star                                     | Vendor        | Type         | License     | Summary                                                                |
|-----------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------:|---------------|--------------|-------------|------------------------------------------------------------------------|
| [CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg) | [**9728**](https://github.com/cloudnative-pg/cloudnative-pg/stargazers) | EDB | K8S Native | Apache-2.0 | Popular PG operator without a Patroni dependency. |
| [Pigsty](https://github.com/pgsty/pigsty) | [**5995**](https://github.com/pgsty/pigsty/stargazers) | **PGSTY** | Linux Native | Apache-2.0 | Ansible-driven integrated PG distribution. |
| [Zalando Postgres Operator](https://github.com/zalando/postgres-operator) | [**5276**](https://github.com/zalando/postgres-operator/stargazers) | Zalando | K8S Native | MIT | Established PG operator based on Patroni/Spilo. |
| [Autobase](https://github.com/autobase-tech/autobase) | [**4459**](https://github.com/autobase-tech/autobase/stargazers) | Autobase.tech | Linux Native | MIT | Automated deployment with Patroni/etcd/Consul. |
| [PGO](https://github.com/CrunchyData/postgres-operator) | [**4458**](https://github.com/CrunchyData/postgres-operator/stargazers) | Crunchy Data | K8S Native | Apache-2.0 | Production operator with integrated backups and monitoring. |
| [KubeBlocks](https://github.com/apecloud/kubeblocks) | [**3178**](https://github.com/apecloud/kubeblocks/stargazers) | ApeCloud | K8S Native | AGPL-3.0 | Unified operator platform for multiple databases. |
| [StackGres](https://github.com/ongres/stackgres) | [**1450**](https://github.com/ongres/stackgres/stargazers) | OnGres | K8S Native | AGPL-3.0 | Integrated PG operator with CRDs, CLI, and web UI. |
| [Kubegres](https://github.com/reactive-tech/kubegres)                                                     |       [**1348**](https://github.com/reactive-tech/kubegres/stargazers)       | Reactive Tech | K8S Native   | Apache-2.0  | Minimal operator built on native streaming replication                 |
| [Tembo (former Operator)](https://github.com/tembo/tembo)                                                          |            [**1265**](https://github.com/tembo/tembo/stargazers)             | Tembo         | Historical   | Unspecified | Current default branch contains only a README, with no Operator code                                   |
| [pgEdge (Spock)](https://github.com/pgEdge/spock) | [**774**](https://github.com/pgEdge/spock/stargazers) | pgEdge | Linux Native | PostgreSQL | Distributed PG with Spock multi-master replication. |
| [KubeDB (CLI)](https://github.com/kubedb/cli)                                                                   |             [**733**](https://github.com/kubedb/cli/stargazers)              | AppsCode      | K8S Native   | [AppsCode Community 1.0.0](https://github.com/kubedb/cli/blob/master/LICENSE.md)     | Multi-database operator with kubectl plugin                            |
| [Percona Operator for PostgreSQL](https://github.com/percona/percona-postgresql-operator) | [**392**](https://github.com/percona/percona-postgresql-operator/stargazers) | Percona | K8S Native | Apache-2.0 | PG operator in the Percona ecosystem. |
| [EDB TPA](https://github.com/EnterpriseDB/tpa)                                                            |           [**89**](https://github.com/EnterpriseDB/tpa/stargazers)           | EDB           | Linux Native | GPL-3.0     | EDB official Ansible delivery toolkit                                  |
| [Percona Distribution for PostgreSQL](https://www.percona.com/software/postgresql-distribution)           |                                      -                                       | Percona       | Linux Native | Multi       | Integrated PostgreSQL distribution bundle                              |
| [ClusterControl](https://www.severalnines.com/product/clustercontrol)                                     |                                      -                                       | Severalnines  | Linux Native | Commercial  | Multi-database deploy, monitoring, backup, and failover platform       |
| [CYBERTEC PGEE](https://www.cybertec-postgresql.com/en/products/cybertec-postgresql-enterprise-edition/)  |                                      -                                       | CYBERTEC      | Linux Native | Commercial  | Enterprise PostgreSQL distribution focused on security and performance |
| [Crunchy Postgres for Ansible](https://www.crunchydata.com/)                                              |                                      -                                       | Crunchy Data  | Linux Native | Commercial  | Crunchy bare-metal/VM automation solution                              |
| [EDB Postgres Advanced Server (EPAS)](https://www.enterprisedb.com/products/edb-postgres-advanced-server) |                                      -                                       | EDB           | Linux Native | Commercial  | EDB flagship distribution with Oracle-compatibility features           |
{.full-width .impact-table .wide .expand}

### Star History and Growth

The [official Star History chart](https://www.star-history.com/) below was fetched on 2026-12-11. It covers eight PostgreSQL distribution and high-availability projects. Star History caches the chart, so its counts may lag behind the GitHub API snapshot below.

<!-- Star History SVG fetched 2026-12-11T14:49:21Z: https://api.star-history.com/chart?repos=pgsty%2Fpigsty%2Cautobase-tech%2Fautobase%2Ccloudnative-pg%2Fcloudnative-pg%2Czalando%2Fpostgres-operator%2Csorintlab%2Fstolon%2Ccrunchydata%2Fpostgres-operator%2Capecloud%2Fkubeblocks%2Congres%2Fstackgres&type=date&size=desktop&legend=top-left -->

![Star History of PostgreSQL distributions and high-availability projects (2026-12-11)](/img/pigsty/star-history-20261211.svg)

The table below compares star growth from 2026-07-01 to 2026-12-11 (Beijing time). Both sets of values are exact snapshots of each repository's `stargazers_count`.

<div class="td-table-scroll td-table-scroll--full" tabindex="0" role="region" aria-label="GitHub star growth comparison">
  <table class="full-width star-history-table">
    <thead>
      <tr>
        <th scope="col">Project</th>
        <th scope="col">2026-07-01</th>
        <th scope="col">2026-12-11</th>
        <th scope="col">Growth</th>
        <th scope="col">Growth (%)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><a href="https://github.com/cloudnative-pg/cloudnative-pg"><code>cloudnative-pg/cloudnative-pg</code></a></td>
        <td>8899</td>
        <td><strong>9728</strong></td>
        <td>+829</td>
        <td>+9.32%</td>
      </tr>
      <tr>
        <td><a href="https://github.com/pgsty/pigsty"><code>pgsty/pigsty</code></a></td>
        <td>5195</td>
        <td><strong>5995</strong></td>
        <td>+800</td>
        <td>+15.40%</td>
      </tr>
      <tr>
        <td><a href="https://github.com/zalando/postgres-operator"><code>zalando/postgres-operator</code></a></td>
        <td>5192</td>
        <td><strong>5276</strong></td>
        <td>+84</td>
        <td>+1.62%</td>
      </tr>
      <tr>
        <td><a href="https://github.com/sorintlab/stolon"><code>sorintlab/stolon</code></a></td>
        <td>4821</td>
        <td><strong>4832</strong></td>
        <td>+11</td>
        <td>+0.23%</td>
      </tr>
      <tr>
        <td><a href="https://github.com/autobase-tech/autobase"><code>autobase-tech/autobase</code></a></td>
        <td>4282</td>
        <td><strong>4459</strong></td>
        <td>+177</td>
        <td>+4.13%</td>
      </tr>
      <tr>
        <td><a href="https://github.com/CrunchyData/postgres-operator"><code>CrunchyData/postgres-operator</code></a></td>
        <td>4428</td>
        <td><strong>4458</strong></td>
        <td>+30</td>
        <td>+0.68%</td>
      </tr>
      <tr>
        <td><a href="https://github.com/apecloud/kubeblocks"><code>apecloud/kubeblocks</code></a></td>
        <td>3069</td>
        <td><strong>3178</strong></td>
        <td>+109</td>
        <td>+3.55%</td>
      </tr>
      <tr>
        <td><a href="https://github.com/ongres/stackgres"><code>ongres/stackgres</code></a></td>
        <td>1411</td>
        <td><strong>1450</strong></td>
        <td>+39</td>
        <td>+2.76%</td>
      </tr>
    </tbody>
  </table>
</div>


## Other Resources

- Map of GitHub: [Pigsty](https://anvaka.github.io/map-of-github/#2.25/0/0)
- DeepWiki: [pgsty/pigsty](https://deepwiki.com/pgsty/pigsty)
- OSS Insight: [`pgsty/pigsty`](https://next.ossinsight.io/analyze/pgsty/pigsty#overview)
- OSS Insight: [pgsty](https://next.ossinsight.io/analyze/pgsty#overview)
- GitHub API: [**Get repository star history**](https://docs.github.com/en/rest/activity/starring#get-repository-star-history)
- Star History: [**The new GitHub Star History API**](https://www.star-history.com/blog/new-github-star-history-api/)
