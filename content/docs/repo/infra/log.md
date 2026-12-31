---
title: "Release Log"
weight: 5442
description: pigsty-infra repository changelog and observability package release notes
icon: fa-solid fa-clipboard-list
categories: [Reference]
---

## 2026-12-26 {.update date="2026-12-26"}

Both the China and global APT and YUM mirrors carry PIG 1.15.0 for x86_64 and ARM64.

| Name | Old | New | Comment |
| :--- | :---: | :---: | :--- |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.15.0) | 1.14.1 | 1.15.0 | [PIG 1.15.0](https://pig.pgsty.com/release/pig-1.15.0/) defaults to PG 19 on fresh hosts. EL 8 and Babelfish cap automatic selection at PG 18. Use `-v 18` for PG 18. |
{.wide .expand}

## 2026-12-16 {.update date="2026-12-16"}

The China and global APT and YUM [**package indexes**](/docs/repo/infra/list/) carried 31 of the 34 target versions below on both x86_64 and ARM64 on December 16. The three exceptions were `pig` 1.14.0, `pgext` 1.11.1 and `etcd` 3.7.4.

[PIG 1.14.1](https://pig.pgsty.com/release/pig-1.14.1/) is available as standalone RPMs, DEBs and binary archives. It rejects leading zeros in recovery targets passed to `--xid`, detects YAML key type changes in inventory diffs and adds `pg_pinecone`. Verify manual downloads against the [SHA-256 manifest](https://github.com/pgsty/pig/releases/download/v1.14.1/checksums.txt).

| Name | Old | New | Comment |
| :--- | :---: | :---: | :--- |
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.52.0) | 0.51.0 | 0.52.0 |  |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.7.0) | 1.6.0 | 1.7.0 | Restoring a snapshot overwrites VM disks |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) | 2.1.345 | 2.1.348 |  |
| [cli-proxy-api](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.27) | 8.1.20 | 8.1.27 | Switch to `/v8/management` before 2027-01-01 |
| [code](https://code.visualstudio.com/updates/v1_151) | 1.150.0 | 1.151.0 |  |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.178.0) | 0.177.1 | 0.178.0 |  |
| [doggo](https://github.com/mr-karan/doggo/releases/tag/v1.5.0) | 1.4.2 | 1.5.0 |  |
| [etcd](https://github.com/etcd-io/etcd/releases/tag/v3.7.5) | 3.7.4 | 3.7.5 | Fixes an RBAC authorization issue |
| [grafana-gcx](https://github.com/grafana/gcx/releases/tag/v1.11.0) | 1.10.0 | 1.11.0 | OAuth requires direct k6 API access |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.36.1) | 0.36.0 | 0.36.1 | Errors no longer expose the server URL |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.172.3) | 0.172.0 | 0.172.3 |  |
| [kes](https://github.com/pgsty/kes/releases/tag/RELEASE.2026-12-16T00-00-00Z) | 20261207070000.0.0 | 20261216000000.0.0 | Rotate Transit keys after the full rollout and rollback window |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.10.3) | 5.10.0 | 5.10.3 |  |
| [magpie-cli](https://github.com/yetone/magpie-releases/releases/tag/v0.1.6157) | 0.1.5560 | 0.1.6157 |  |
| [mcli](https://github.com/pgsty/mc/releases/tag/RELEASE.2026-12-16T00-00-00Z) | 20261207070000.0.0 | 20261216000000.0.0 | Dry-run mirror deletions in both directions |
| [mtail](https://github.com/jaqx0r/mtail/releases/tag/v3.5.1) | 3.5.0 | 3.5.1 |  |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) | 1.19.6 | 2.5.1 | Health checks require authenticated `GET /api/info` |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.311) | 1.4.305 | 1.4.311 |  |
| [packslip](https://github.com/jdx/packslip/releases/tag/v1.12.1) | 1.12.0 | 1.12.1 |  |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.8.0) | 1.7.2 | 1.8.0 | Merge the updated collector YAML |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.11.2) | 1.10.0 | 1.11.2 | Run [`pgext schema`](https://github.com/pgsty/pgext/releases/tag/v1.11.0#upgrade-the-standalone-catalog) and rebuild the matrix. [`pg_pinecone` ID → 1995](https://github.com/pgsty/pgext/releases/tag/v1.11.2#refresh-a-standalone-catalog) |
| [pgstream](https://github.com/xataio/pgstream/releases/tag/v1.7.0) | 1.6.0 | 1.7.0 |  |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.10.0) | 1.9.1 | 1.10.0 | Use `pi.registerPendingNamespace()` for deferred registration |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.14.1) | 1.13.0 | 1.14.1 | [Confirm `pig do` removals](https://github.com/pgsty/pig/releases/tag/v1.14.0#upgrade-notes). Use decimal `--xid` without leading zeros |
| [redis-exporter](https://github.com/oliver006/redis_exporter/releases/tag/v1.100.0) | 1.99.0 | 1.100.0 | Fixes a cluster discovery crash on invalid URLs |
| [sabiql](https://github.com/riii111/sabiql/releases/tag/v3.4.0) | 3.3.0 | 3.4.0 |  |
| [seaweedfs](https://github.com/seaweedfs/seaweedfs/releases/tag/4.58) | 4.57 | 4.58 |  |
| [silo](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-12-16T00-00-00Z) | 20261207070000.0.0 | 20261216000000.0.0 | Pause writes and restart all nodes together |
| [silo-console](https://github.com/pgsty/silo-console/releases/tag/v2.8.5) | 2.8.2 | 2.8.5 |  |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.10.0) | 0.9.1 | 0.10.0 | `--trim` deletes optional packages in place |
| [sub2api](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.29) | 0.2.28 | 0.2.29 | Review relay billing settings |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16) | 0.1.15 | 0.1.16 |  |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.15) | 0.13.14 | 0.13.15 |  |
| [vector](https://github.com/vectordotdev/vector/releases/tag/v0.64.0) | 0.63.0 | 0.64.0 | Review [configuration and metric changes](https://vector.dev/releases/0.64.0/#upgrade-guide) |
{.wide .expand}

## 2026-12-12 {.update date="2026-12-12"}

On December 12, the local APT and YUM repositories received 12 upgrades for amd64 and arm64, totaling 24 DEBs and 24 RPMs. This table records those builds. See the [**December 16 update**](#2026-12-16) for subsequent releases in the public repositories.

| Name | Old | New | Comment |
| :--- | :---: | :---: | :--- |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) | 2.1.345 | 2.1.346 |  |
| [cli-proxy-api](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.23) | 8.1.20 | 8.1.23 |  |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.177.3) | 0.177.1 | 0.177.3 |  |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.36.1) | 0.36.0 | 0.36.1 | Connection tests and the query editor no longer expose the VictoriaLogs URL in error messages |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.172.1) | 0.172.0 | 0.172.1 |  |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.10.2) | 5.10.0 | 5.10.2 |  |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) | 1.19.6 | 2.5.1 | `opencode serve` uses the v2 API. For health checks, replace `/global/health` with an authenticated `GET /api/info` request and check the `version` field |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.307) | 1.4.305 | 1.4.307 |  |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.8.0) | 1.7.2 | 1.8.0 | Merge the new collector YAML on upgrade. On standbys, `pg_lag` reports `NaN` when streaming cannot be confirmed. `pg_seq_last_value` is now a gauge |
| [pgstream](https://github.com/xataio/pgstream/releases/tag/v1.7.0) | 1.6.0 | 1.7.0 |  |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.10.0) | 1.9.1 | 1.10.0 | `codemode.reachesTools` now returns an empty list. Use `pi.registerPendingNamespace()` for deferred tool registration |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.10.0) | 0.9.1 | 0.10.0 | Workspaces stay on schema v13. `sow create --pigsty --trim` deletes optional packages in place |
{.wide .expand}

## 2026-12-11 {.update date="2026-12-11"}

On the evening of December 11, both the China and global APT and YUM indexes listed all 41 packages below on x86_64 and ARM64, including 18 additions. The table gives upstream versions. DEB and RPM release revisions can differ. [China APT](https://repo.pigsty.cc/apt/infra/dists/generic/main/binary-amd64/Packages.gz) · [China YUM](https://repo.pigsty.cc/yum/infra/x86_64/repodata/repomd.xml) · [Global APT](https://repo.pigsty.io/apt/infra/dists/generic/main/binary-amd64/Packages.gz) · [Global YUM](https://repo.pigsty.io/yum/infra/x86_64/repodata/repomd.xml)

PIG 1.13.0 also provides standalone DEB and RPM release assets and adds Mimus 19 package and instance management. [1.13.0 release assets](https://github.com/pgsty/pig/releases/tag/v1.13.0)

| Package | Previous | Published |
|:---|:---|:---|
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.51.0) | 0.50.0 | 0.51.0 |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) | 2.1.340 | 2.1.345 |
| [code-server](https://github.com/coder/code-server/releases/tag/v4.150.0) | 4.149.1 | 4.150.0 |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.177.1) | 0.175.0 | 0.177.1 |
| [crush](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) | 0.105.0 | 1.0.0 |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.36.0) | 0.35.0 | 0.36.0 |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.10.0) | 5.9.0 | 5.10.0 |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.305) | 1.4.301 | 1.4.305 |
| [pg-hardstorage](https://github.com/cybertec-postgresql/pg_hardstorage/releases/tag/v1.7.2) | 1.7.1 | 1.7.2 |
| [pgschema](https://github.com/pgplex/pgschema/releases/tag/v2.0.1) | 2.0.0 | 2.0.1 |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.9.1) | 1.8.0 | 1.9.1 |
| [postgrest](https://github.com/PostgREST/postgrest/releases/tag/v16.8) | 16.7 | 16.8.0 |
| [rclone](https://github.com/rclone/rclone/releases/tag/v1.76.1) | 1.76.0 | 1.76.1 |
| [tigerbeetle](https://github.com/tigerbeetle/tigerbeetle/releases/tag/0.18.1) | 0.18.0 | 0.18.1 |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.14) | 0.13.13 | 0.13.14 |
| [vip-manager](https://github.com/cybertec-postgresql/vip-manager/releases/tag/v5.1.0) | 5.0.0 | 5.1.0 |
| [bifrost-http](https://github.com/maximhq/bifrost/releases/tag/transports/v2.9.1) | — | 2.9.1 |
| [cli-proxy-api](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.20) | — | 8.1.20 |
| [doggo](https://github.com/mr-karan/doggo/releases/tag/v1.4.2) | — | 1.4.2 |
| [gh](https://github.com/cli/cli/releases/tag/v2.107.0) | — | 2.107.0 |
| [grafana-gcx](https://github.com/grafana/gcx/releases/tag/v1.10.0) | — | 1.10.0 |
| [herdr](https://github.com/herdrdev/herdr/releases/tag/v0.9.5) | — | 0.9.5 |
| [magpie-cli](https://github.com/yetone/magpie-releases/releases/tag/v0.1.5560) | — | 0.1.5560 |
| [mcp-grafana](https://github.com/grafana/mcp-grafana/releases/tag/v2.7.0) | — | 2.7.0 |
| [nexttrace](https://github.com/nxtrace/nexttrace-debs/releases/tag/v1.7.7) | — | 1.7.7 |
| [obi](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v1.0.1) | — | 1.0.1 |
| [packslip](https://github.com/jdx/packslip/releases/tag/v1.12.0) | — | 1.12.0 |
| [pgfathom](https://github.com/lvcas-dotcom/pgfathom/releases/tag/v0.2.0) | — | 0.2.0 |
| [pgvector-filterbench](https://github.com/lame13/pgvector-filterbench/releases/tag/v0.1.2) | — | 0.1.2 |
| [sccache](https://github.com/mozilla/sccache/releases/tag/v0.21.0) | — | 0.21.0 |
| [squawk](https://github.com/sbdchd/squawk/releases/tag/v2.75.0) | — | 2.75.0 |
| [sub2api](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.28) | — | 0.2.28 |
| [syft](https://github.com/anchore/syft/releases/tag/v1.57.2) | — | 1.57.2 |
| [waggle](https://github.com/danielloader/waggle/releases/tag/v0.22.1) | — | 0.22.1 |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.13.0) | 1.12.2 | 1.13.0 |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.10.0) | 1.9.2 | 1.10.0 |
| [prometheus](https://github.com/prometheus/prometheus/releases/tag/v3.17.0) | 3.16.0 | 3.17.0 |
| [victoria-logs](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | 1.55.0 | 1.56.0 |
| [vlagent](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | 1.55.0 | 1.56.0 |
| [vlogscli](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | 1.55.0 | 1.56.0 |
| [mcp-toolbox](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.20.0) | 1.19.0 | 1.20.0 |
{.wide .expand}

## 2026-12-09

Both public mirrors now serve the 17 December 9 updates for amd64 and arm64 through APT and YUM. [APT index](https://repo.pigsty.io/apt/infra/dists/generic/main/binary-amd64/Packages) · [YUM index](https://repo.pigsty.io/yum/infra/x86_64/repodata/repomd.xml)

| Name                                                                                              |        Old         |         New         | Comment                                                                                                                                          |
| :------------------------------------------------------------------------------------------------ | :----------------: | :-----------------: | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.50.0)                          |       0.49.1       |       0.50.0        | Indexed                                                                                                                     |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.6.0) | 1.4.0 | 1.6.0 | barn ps lists guests across homes. By default barn nuke removes the discovered Linux VMs and their disks. Published |
| [blackbox-exporter](https://github.com/prometheus/blackbox_exporter/releases/tag/v0.30.0)         |       0.29.1       |       0.30.0        | TLS key exchange metric. Indexed                                                                                            |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) | 2.1.333-1 | 2.1.340-1 | Official Anthropic APT and RPM packages. Published |
| [cloudflared](https://github.com/cloudflare/cloudflared/releases/tag/2026.12.0)                   |     2026.11.2      |      2026.12.0      | Indexed                                                                                                                     |
| [code](https://github.com/microsoft/vscode/releases/tag/1.150.0) | 1.148.0 | 1.150.0 | Official Microsoft packages with the vendor release number for each format and architecture. Published |
| [code-server](https://github.com/coder/code-server/releases/tag/v4.149.1) | 4.146.0 | 4.149.1 | Bundles VS Code 1.149.1 with configurable cookie lifetime and --app-icon. Published |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.175.0) | 0.172.0 | 0.175.0 | Includes the upstream CLI, helpers and voice runtime. Published |
| [crush](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)                             |      0.104.0       |       0.105.0       | Indexed                                                                                                                     |
| [dblab](https://github.com/danvergara/dblab/releases/tag/v0.55.3)                                 |       0.55.2       |       0.55.3        | Indexed                                                                                                                     |
| [golang](https://go.dev/doc/devel/release#go1.27.5) | 1.27.4 | 1.27.5 | Security fixes for the JSON, MIME and HTTP standard libraries. Published |
| [grafana](https://grafana.com/api/grafana/versions/13.4.0) | 13.3.2 | 13.4.0 | OSS build 47910217634. The DEB drops its systemd dependency. Published |
| [grafana-infinity-ds](https://github.com/grafana/grafana-infinity-datasource/releases/tag/v4.1.9) | 4.1.8 | 4.1.9 | Checks allowed hosts and the base URL on each redirect. Published |
| [grafana-plugins](https://grafana.com/api/plugins/marcusolsson-json-datasource)                   |       13.3.1       |       13.3.2        | Noarch, JSON datasource 1.4.6. Indexed                                                                                      |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.172.0) | 0.171.0 | 0.172.0 | Hugo Extended adds built-in client-side search and fixes shared resource links and rebuilds after a failed build. Published |
| [ivorysql](https://github.com/IvorySQL/IvorySQL/releases/tag/IvorySQL_6.0)                        |        5.6         |         6.0         | PG 19.0. New package names ivorysql-6 (DEB) and ivorysql6 (RPM). Indexed                                                    |
| [k3s](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1)                                  |    1.37.2+k3s1     |     1.37.3+k3s1     | Indexed                                                                                                                     |
| [k3s-images](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1)                           |    1.37.2+k3s1     |     1.37.3+k3s1     | Requires the matching K3s build. Indexed                                                                                    |
| [kafka-exporter](https://github.com/danielqsj/kafka_exporter/releases/tag/v1.12.0)                |       1.11.0       |       1.12.0        | Indexed                                                                                                                     |
| [kes](https://github.com/pgsty/kes/releases/tag/RELEASE.2026-12-07T07-00-00Z)                     | 20261026000000.0.0 | 20261207070000.0.0  | Updates cloud KMS SDKs. Indexed                                                                                             |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.9.0)                                       |         —          |    5.9.0-1PGSTY     | ACME client. For [v4](https://go-acme.github.io/lego/migration/cli/), run `lego migrate`, renew with `lego run`. Indexed |
| [mcli](https://github.com/pgsty/mc/releases/tag/RELEASE.2026-12-07T07-00-00Z)                     | 20261112000000.0.0 | 20261207070000.0.0  | Client for SILO 20261207. Indexed                                                                                           |
| [mcp-toolbox](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.19.0)                     |       1.18.0       |       1.19.0        | Built from source for glibc ≥ 2.28. Indexed                                                                                 |
| [mtail](https://github.com/jaqx0r/mtail/releases/tag/v3.5.0)                                      |       3.4.23       |        3.5.0        | Adds the ipmatch() function. Indexed                                                                                        |
| [nginx-exporter](https://github.com/nginx/nginx-prometheus-exporter/releases/tag/v1.5.4)          |       1.5.3        |        1.5.4        | Indexed                                                                                                                     |
| [nodejs](https://nodejs.org/dist/v26.15.0/) | 26.14.0 | 26.15.0 | Lithium LTS. RPM retains epoch 2. Published |
| [npgsqlrest](https://github.com/NpgsqlRest/NpgsqlRest/releases/tag/v4.2.0)                        |       4.1.0        |        4.2.0        | Indexed                                                                                                                     |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.301) | 1.4.284 | 1.4.301 | Linux desktop. Multi-repo support, worktree fixes and updated install scripts. Published |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.7.2) | 1.6.1 | 1.7.2 | Optimizes statistics queries and handles two-part PgBouncer versions. Fixes HTTP 503 on concurrent scrapes of the same target and rebuilds with Go 1.27.5. Published |
| [pg-hardstorage](https://github.com/cybertec-postgresql/pg_hardstorage/releases/tag/v1.7.1) | 1.7.0 | 1.7.1 | Adds selective database restore and fixes blocked backups after a backup process is killed. Published |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.9.2) | 1.8.0 | 1.9.2 | Adds 16 catalog entries and retains the 1.9.1 extension IDs. Standalone 1.9.0 catalogs require the four-ID migration. Published |
| [pgschema](https://github.com/pgplex/pgschema/releases/tag/v2.0.0) | 1.15.0 | 2.0.0 | Moves ignore rules from .pgschemaignore to pgschema.toml. Published |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.8.0)                       |       1.7.0        |        1.8.0        | Indexed                                                                                                                     |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.12.2) | 1.11.0 | 1.12.2 | PG19 support, 632 extensions. Refreshes 161 records and fills 26 PG19 platform/architecture gaps. Version 1.12.2 updates metadata for 19 extensions, adds `wg` to the common package sets, and replaces `certbot` with `lego`. Published |
| [postgrest](https://github.com/PostgREST/postgrest/releases/tag/v16.7)                            |        16.6        |        16.7         | Indexed                                                                                                                     |
| [seaweedfs](https://github.com/seaweedfs/seaweedfs/releases/tag/4.57)                             |        4.56        |        4.57         | Package version `4.57.0-1PGSTY`. Indexed                                                                                    |
| [silo](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-12-07T07-00-00Z)                   | 20261112000000.0.0 | 20261207070000.0.0  | Embeds Console 2.8.2 and mcli 20261207. Indexed                                                                             |
| [silo-console](https://github.com/pgsty/silo-console/releases/tag/v2.8.2)                         |       2.7.2        |        2.8.2        | Standalone console for SILO 20261207. Indexed                                                                               |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.9.1) | 0.9.0 | 0.9.1 | Keeps workspace schema v13. Let active writers finish before upgrading. Published |
| [stalwart](https://github.com/stalwartlabs/stalwart/releases/tag/v1.2.3)                          |       1.2.1        |        1.2.1        | 1.2.3 held pending SELv2 redistribution authorization                                                                                            |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.15)                                |       0.1.13       |       0.1.15        | Official DEBs, RPMs use the same payload. Indexed                                                                           |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.13)                                        |      0.13.10       |       0.13.13       | Indexed                                                                                                                     |
| [victoria-metrics](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.158.0)      |      1.157.0       |       1.158.0       | Includes `victoria-metrics-cluster` and `vmutils`. Snapshots and other state changes require POST. Indexed                  |
| [wg](https://git.zx2c4.com/wireguard-tools/tag/?h=v1.0.20260223)                                  |         —          | 1.0.20260223-1PGSTY | WireGuard userspace tools. Conflicts with `wireguard-tools`. Both architectures Indexed                                     |
{.wide .expand}

## 2026-12-01 {.update date="2026-12-01"}

| Name                                                                                                            | Old           | New           | Comment                                                                             |
|-----------------------------------------------------------------------------------------------------------------|---------------|---------------|-------------------------------------------------------------------------------------|
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.49.1)                                        | 0.47.0        | 0.49.1        |                                                                                     |
| [alertmanager](https://github.com/prometheus/alertmanager/releases/tag/v0.35.1)                                 | 0.35.0        | 0.35.1        |                                                                                     |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.4.0)                                                       | 1.2.0         | 1.4.0         | Upgrade Barn before refreshing the Rocky 10 and Ubuntu 26.04 catalog                |
| [cargo-pgrx-0194](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.19.4)                             | —             | 0.19.4        | PG13–19, rebuild extensions for CVE-2026-6460                                       |
| [cargo-pgrx-0195](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.19.5)                             | —             | 0.19.5        | PG13–19, Rust 1.96+                                                                 |
| [cargo-pgrx-0200](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.20.0)                             | —             | 0.20.0        | PG15–19, rebuild extensions for CVE-2026-6460                                       |
| [cargo-pgrx-0201](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.20.1)                             | —             | 0.20.1        | PG15–19, Rust 1.99.1+                                                               |
| [claude-code](https://downloads.claude.ai/claude-code/apt/latest/dists/latest/main/binary-amd64/Packages.gz)    | 2.1.322       | 2.1.333-1     |                                                                                     |
| [cloudflared](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2)                                 | 2026.10.7     | 2026.11.2     |                                                                                     |
| [code](https://code.visualstudio.com/updates)                                                                   | 1.146.0       | 1.148.0       | arm64 socket filtering needs `apply-seccomp`                                        |
| [code-server](https://github.com/coder/code-server/releases/tag/v4.146.0)                                       | 4.145.2       | 4.146.0       | arm64 socket filtering needs `apply-seccomp`                                        |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.172.0)                                             | 0.167.2       | 0.172.0       |                                                                                     |
| [crush](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)                                           | 0.100.0       | 0.104.0       |                                                                                     |
| [duckdb](https://github.com/duckdb/duckdb/releases/tag/v2.0.1)                                                  | 2.0.0         | 2.0.1         |                                                                                     |
| [etcd](https://github.com/etcd-io/etcd/releases/tag/v3.7.4)                                                     | 3.7.3         | 3.7.4         |                                                                                     |
| [garage](https://git.deuxfleurs.fr/Deuxfleurs/garage/releases/tag/v2.6.0)                                       | 2.5.0         | 2.6.0         |                                                                                     |
| [grafana](https://grafana.com/grafana/download/13.3.2)                                                          | 13.3.1        | 13.3.2        |                                                                                     |
| [grafana-infinity-ds](https://github.com/grafana/grafana-infinity-datasource/releases/tag/v4.1.8)               | 4.1.6         | 4.1.8         |                                                                                     |
| [grafana-plugins](https://grafana.com/grafana/plugins/marcusolsson-json-datasource/)                            | 13.3.0        | 13.3.1        | JSON datasource 1.4.5                                                               |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.35.0)      | 0.34.0        | 0.35.0        | VictoriaLogs ≥ 1.54.0                                                               |
| [grafana-victoriametrics-ds](https://github.com/VictoriaMetrics/victoriametrics-datasource/releases/tag/v1.0.3) | 1.0.1         | 1.0.3         |                                                                                     |
| [headscale](https://github.com/juanfont/headscale/releases/tag/v0.29.8)                                         | 0.29.7        | 0.29.8        | Tailscale client ≥ 1.80.0                                                           |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.171.0)                                                  | 0.169.0       | 0.171.0       |                                                                                     |
| [logcli](https://github.com/grafana/loki/releases/tag/v3.7.11)                                                  | 3.7.9         | 3.7.11        |                                                                                     |
| [loki](https://github.com/grafana/loki/releases/tag/v3.7.11)                                                    | 3.7.9         | 3.7.11        |                                                                                     |
| [loki-canary](https://github.com/grafana/loki/releases/tag/v3.7.11)                                             | 3.7.9         | 3.7.11        |                                                                                     |
| [maddy](https://github.com/foxcpp/maddy/releases/tag/v0.9.8)                                                    | 0.9.7         | 0.9.8         |                                                                                     |
| [mcp-toolbox](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.18.0)                                   | 1.16.0        | 1.18.0        | glibc 2.28+                                                                         |
| [mongodb-exporter](https://github.com/percona/mongodb_exporter/releases/tag/v0.55.0)                            | 0.54.0        | 0.55.0        |                                                                                     |
| [mtail](https://github.com/jaqx0r/mtail/releases/tag/v3.4.23)                                                   | 3.4.20        | 3.4.23        |                                                                                     |
| [node-exporter](https://github.com/prometheus/node_exporter/releases/tag/v1.13.1)                               | 1.12.1        | 1.13.1        |                                                                                     |
| [nodejs](https://nodejs.org/dist/v26.14.0/)                                                                     | 26.13.1       | 26.14.0       | RPM epoch 2                                                                         |
| [npgsqlrest](https://github.com/NpgsqlRest/NpgsqlRest/releases/tag/v4.1.0)                                      | 3.21.0        | 4.1.0         | Login and authorization changed, amd64 needs x86-64-v2                              |
| [openbao](https://github.com/openbao/openbao/releases/tag/v2.7.3)                                               | 2.7.2         | 2.7.3         |                                                                                     |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v1.19.6)                                          | 1.19.5-2PGSTY | 1.19.6-1PGSTY |                                                                                     |
| [opentofu](https://github.com/opentofu/opentofu/releases/tag/v1.13.11)                                          | 1.13.9        | 1.13.11       | Package `tofu`, fixes GO-2026-6859                                                  |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.284)                                              | —             | 1.4.284       | Official DEBs and RPMs                                                              |
| [pgbot](https://github.com/pgrundev/pgbot/releases/tag/v0.11.1)                                                 | 0.9.0         | 0.11.1        |                                                                                     |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.8.0)                                                     | 1.7.1         | 1.8.0         | Use `pgext repo` on build hosts                                                     |
| [pgschema](https://github.com/pgplex/pgschema/releases/tag/v1.15.0)                                             | 1.14.1        | 1.15.0        |                                                                                     |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.7.0)                                     | 1.5.2         | 1.7.0         |                                                                                     |
| [postgrest](https://github.com/PostgREST/postgrest/releases/tag/v16.6)                                          | 16.5          | 16.6          |                                                                                     |
| [redis-exporter](https://github.com/oliver006/redis_exporter/releases/tag/v1.99.0)                              | 1.97.0        | 1.99.0        |                                                                                     |
| [restic](https://github.com/restic/restic/releases/tag/v0.20.0)                                                 | 0.19.1        | 0.20.0        |                                                                                     |
| [rust-toolchain](https://static.rust-lang.org/dist/2026-11-27/channel-rust-stable.toml)                         | 1.99.1        | 1.100.1       | glibc ≥ 2.17                                                                        |
| [rustfs](https://github.com/rustfs/rustfs/releases/tag/1.0.7)                                                   | 1.0.5         | 1.0.7         |                                                                                     |
| [sabiql](https://github.com/riii111/sabiql/releases/tag/v3.3.0)                                                 | 3.0.3         | 3.3.0         | glibc ≥ 2.39                                                                        |
| [sealos](https://github.com/labring/sealos/releases/tag/v5.0.1)                                                 | 5.1.1         | 5.0.1-2PGSTY  | Apache-2.0 pin, manual downgrade                                                    |
| [seaweedfs](https://github.com/seaweedfs/seaweedfs/releases/tag/4.56)                                           | 4.53          | 4.56          | Packaged as 4.56.0                                                                  |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.9.0)                                                         | 0.7.1         | 0.9.0         | Finish interrupted GC on 0.7.1. Use `--strict` for validation                       |
| [sql-studio](https://github.com/frectonz/sql-studio/releases/tag/0.1.54)                                        | 0.1.53        | 0.1.54        |                                                                                     |
| [sqlcmd](https://github.com/microsoft/go-sqlcmd/releases/tag/v1.11.0)                                           | 1.10.0        | 1.11.0        |                                                                                     |
| [stalwart](https://github.com/stalwartlabs/stalwart/releases/tag/v1.2.1)                                        | 1.1.0         | 1.2.1         | 1.2.2 held pending SELv2 redistribution authorization                               |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.13)                                              | —             | 0.1.13        | glibc 2.34+ (optional helpers 2.39+)                                                |
| [tailcat](https://github.com/tailscale/tailcat/releases/tag/v0.8.0)                                             | 0.7.0         | 0.8.0         |                                                                                     |
| [tigerbeetle](https://github.com/tigerbeetle/tigerbeetle/releases/tag/0.18.0)                                   | 0.17.9        | 0.18.0        | Upgrade replicas from 0.17.6+ first. Minimum client 0.16.4                          |
| [timescaledb-tools](https://github.com/timescale/timescaledb-parallel-copy/releases/tag/v0.14.1)                | 0.19.1-1PGSTY | 0.19.1-3PGSTY | parallel-copy 0.13.2 → 0.14.1                                                       |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.10)                                                      | 0.13.7        | 0.13.10       |                                                                                     |
| [vector](https://vector.dev/releases/0.63.0/)                                                                   | 0.61.0        | 0.63.0        | VRL metric fields and Kubernetes CA handling changed. MongoDB source needs 4.4+     |
| [victoria-logs](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.55.0)                           | 1.53.0        | 1.55.0        |                                                                                     |
| [victoria-metrics](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.157.0)                    | 1.156.0       | 1.157.0       | Includes cluster and vmutils. `vmctl vm-native` needs `--vm-native-filter-time-end` |
| [vlagent](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.55.0)                                 | 1.53.0        | 1.55.0        |                                                                                     |
| [vlogscli](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.55.0)                                | 1.53.0        | 1.55.0        |                                                                                     |
{.wide .expand}

## 2026-11-12 {.update date="2026-11-12"}

| Name                                                                                                      | Old                | New                | Comment                                                       |
|-----------------------------------------------------------------------------------------------------------|--------------------|--------------------|---------------------------------------------------------------|
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.47.0)                                  | 0.46.1             | 0.47.0             |                                                               |
| [alertmanager](https://github.com/prometheus/alertmanager/releases/tag/v0.35.0)                           | 0.34.1             | 0.35.0             |                                                               |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.2.0)                                                 | 1.1.0              | 1.2.0              |                                                               |
| [claude-code](https://downloads.claude.ai/claude-code/apt/latest/dists/latest/main/binary-amd64/Packages) | 2.1.319            | 2.1.322            | Official package. Migrate existing `claude` installs manually |
| [code](https://update.code.visualstudio.com/api/update/linux-deb-x64/stable/latest)                       | 1.145.2            | 1.146.0            |                                                               |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.167.2)                                       | 0.167.0            | 0.167.2            | Full runtime with `bwrap`                                     |
| [dblab](https://github.com/danvergara/dblab/releases/tag/v0.55.2)                                         | 0.55.1             | 0.55.2             |                                                               |
| [golang](https://go.dev/dl/?mode=json)                                                                    | 1.27.3             | 1.27.4             |                                                               |
| [grafana](https://github.com/grafana/grafana/releases/tag/v13.3.1)                                        | 13.3.0             | 13.3.1             |                                                               |
| [ivorysql](https://github.com/IvorySQL/IvorySQL/releases/tag/IvorySQL_5.6)                                | 5.4                | 5.6                | PG 18.6. DEB `ivorysql-5`, RPM `ivorysql5`                    |
| [mcli](https://github.com/pgsty/mc/releases/tag/RELEASE.2026-11-12T00-00-00Z)                             | 20261109000000.0.0 | 20261112000000.0.0 |                                                               |
| [nodejs](https://nodejs.org/dist/index.json)                                                              | 24.22.1            | 26.13.1            | Node 26 LTS, RPM epoch 2, npm global prefix `/usr/local`      |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v1.19.5)                                    | 1.19.5-1PGSTY      | 1.19.5-2PGSTY      | Packaging revision only                                       |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.256)                                        | —                  | 1.4.256            | Official DEBs and RPMs verified, pending import               |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.6.1)                                   | 1.6.0              | 1.6.1              |                                                               |
| [pg-hardstorage](https://github.com/cybertec-postgresql/pg_hardstorage/releases/tag/v1.7.0)               | 1.6.0              | 1.7.0              |                                                               |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.7.1)                                               | 1.6.0              | 1.7.1              |                                                               |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.5.2)                               | —                  | 1.5.2              | First indexed with full runtime                               |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.11.0)                                                  | 1.10.4             | 1.11.0             | Pigsty 4.6.0 support, 625 extensions in the catalog           |
| [rainfrog](https://github.com/achristmascarl/rainfrog/releases/tag/v0.4.7)                                | 0.4.6              | 0.4.7              |                                                               |
| [rustfs](https://github.com/rustfs/rustfs/releases/tag/1.0.5)                                             | 1.0.4              | 1.0.5              |                                                               |
| [sabiql](https://github.com/riii111/sabiql/releases/tag/v3.0.3)                                           | 3.0.2              | 3.0.3              |                                                               |
| [sealos](https://github.com/labring/sealos/releases/tag/v5.1.1)                                           | 5.0.1              | 5.1.1              | Sustainable Use License in source, Apache 2.0 in RPM          |
| [silo](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-11-12T00-00-00Z)                           | 20261026000000.0.0 | 20261112000000.0.0 | Embeds Console 2.7.2                                          |
| [silo-console](https://github.com/pgsty/silo-console/releases/tag/v2.7.2)                                 | 2.7.0              | 2.7.2              | Matches SILO 20261112                                         |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.7.1)                                                   | 0.7.0              | 0.7.1              |                                                               |
| [stalwart](https://github.com/stalwartlabs/stalwart/releases/tag/v1.1.0)                                  | 1.0.3              | 1.1.0              |                                                               |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.9)                                         | —                  | 0.1.9              | Built, pending import. RPM uses the official DEB payload      |
| [timescaledb-tools](https://github.com/timescale/timescaledb-tune/releases/tag/v0.19.1)                   | 0.19.0             | 0.19.1             | tune 0.19.1, parallel-copy 0.13.2                             |
| [victoria-metrics](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.156.0)              | 1.155.0            | 1.156.0            | Updates victoria-metrics-cluster and vmutils                  |
| [xray](https://github.com/XTLS/Xray-core/releases/tag/v26.11.9)                                           | 26.10.31           | 26.11.9            |                                                               |
{.wide .expand}

## 2026-11-09 {.update date="2026-11-09"}

Consolidated the November 8 and 9 scans and rechecked PGEXT and SILO Console. Sixteen recipes produced 62 verified packages (31 DEB and 31 RPM), covering `amd64` / `arm64` except the noarch Grafana plugin bundle. Package/index signatures and checksums passed verification.

| Name                           | Previous           | Current            | Notes                                 |
|--------------------------------|--------------------|--------------------|---------------------------------------|
| barn                           | 1.0.0              | 1.1.0              | Upstream native packages              |
| claude                         | 2.1.318            | 2.1.319            | Repacked for both architectures       |
| code                           | 1.145.1            | 1.145.2            | Upstream native packages              |
| code-server                    | 4.145.0            | 4.145.2            | Upstream native packages              |
| grafana-plugins                | 13.2.3             | 13.3.0             | noarch; six plugins updated below     |
| grafana-victorialogs-ds        | 0.33.1             | 0.34.0             | Repacked for both architectures       |
| mcli                           | 20261026000000.0.0 | 20261109000000.0.0 | Upstream native packages              |
| mtail                          | 3.4.19             | 3.4.20             | Repacked for both architectures       |
| pg-exporter                    | 1.5.0              | 1.6.0              | Repacked for both architectures       |
| pgext                          | —                  | 1.6.0              | New recipe; previous scan found 1.5.0 |
| pgschema                       | 1.13.4             | 1.14.1             | Repacked for both architectures       |
| pgstream                       | 1.5.0              | 1.6.0              | Source build from pinned commit       |
| rclone                         | 1.75.2             | 1.76.0             | Repacked for both architectures       |
| seaweedfs                      | 4.52               | 4.53               | Package version: 4.53.0               |
| silo-console                   | 2.6.0              | 2.7.0              | Upstream draft; local acceptance      |
| sow                            | 0.6.1              | 0.7.0              | Repacked for both architectures       |
| marcusolsson-dynamictext-panel | 6.3.0              | 6.3.1              | grafana-plugins                       |
| marcusolsson-json-datasource   | 1.4.3              | 1.4.4              | grafana-plugins                       |
| volkovlabs-echarts-panel       | 7.2.5              | 7.3.0              | grafana-plugins                       |
| volkovlabs-form-panel          | 6.3.5              | 6.3.6              | grafana-plugins                       |
| volkovlabs-image-panel         | 7.3.3              | 7.3.4              | grafana-plugins                       |
| volkovlabs-table-panel         | 3.6.8              | 3.6.9              | grafana-plugins                       |
| nFPM                           | 2.43.1             | 2.48.0             | Build tool; three platforms cached    |
| Zig                            | 0.15.2             | 0.17.1             | Download only; Linux amd64/arm64      |
{.wide .expand}

[**PGEXT 1.6.0**](https://github.com/pgsty/pgext/releases/tag/v1.6.0) is released, superseding the previously scanned 1.5.0, with a new native `pgext` recipe. SILO Console 2.7.0 was still an upstream draft at verification time, with public latest at 2.6.0. Four draft artifacts were verified by SHA-256 and retained locally without changing native package bytes or publishing the draft.

[**PGStream 1.6.0**](https://github.com/xataio/pgstream/releases/tag/v1.6.0) has no upstream binary artifacts. It was built from pinned commit `97d7ab464f0accf6cf1373b3c3f7b328debae4b9`, Go 1.27.3, and upstream `go.mod`/`go.sum`, with `BUILDINFO`. Six Grafana plugins were updated and the other eight retained unchanged. nFPM 2.48.0 was used for this batch; Zig 0.17.1 only updates the Linux download cache for both architectures.

## 2026-11-06 {.update date="2026-11-06"}

| Name                       | Old     | New     | Comment                    |
| :------------------------- | :------ | :------ | :------------------------- |
| barn                       | 0.9.3   | 1.0.0   | First stable release       |
| caddy                      | 2.11.7  | 2.11.9  | FastCGI security fixes     |
| claude                     | 2.1.316 | 2.1.318 |                            |
| code                       | 1.143.1 | 1.145.1 |                            |
| code-server                | 4.144.0 | 4.145.0 |                            |
| codex                      | 0.166.0 | 0.167.0 |                            |
| crush                      | 0.99.0  | 0.100.0 |                            |
| dblab                      | 0.54.0  | 0.55.1  |                            |
| grafana-infinity-ds        | 4.1.5   | 4.1.6   | Security / gRPC fixes      |
| grafana-victoriametrics-ds | 0.26.1  | 1.0.1   | POST/WITH / security fixes |
| k3s                        | 1.37.1  | 1.37.2  | k3s1; 2PGSTY               |
| k3s-images                 | 1.37.1  | 1.37.2  | Air-gap images; 2PGSTY     |
| maddy                      | 0.9.6   | 0.9.7   | DMARC/IMAP fixes           |
| mcp-toolbox                | 1.15.0  | 1.16.0  | CGO; glibc 2.28            |
| opentofu                   | 1.13.2  | 1.13.9  | State persistence fix      |
| pgbackrest-exporter        | 0.24.0  | 0.25.0  | Source build               |
| pig                        | 1.10.3  | 1.10.4  | 626 entries; alias fix     |
| prometheus                 | 3.15.1  | 3.16.0  | TLS / Remote Write changes |
| redis-exporter             | 1.96.0  | 1.97.0  | Redis 8 KEYSIZES           |
| seaweedfs                  | 4.51    | 4.52    | Package: 4.52.0            |
| silo-console               | 2.5.1   | 2.6.0   | Usage scans                |
| stalwart                   | 1.0.1   | 1.0.3   | OAuth permissions          |
| uv                         | 0.13.6  | 0.13.7  |                            |
| victoria-traces            | 0.12.1  | 0.13.0  | gRPC TLS now opt-in        |

## 2026-11-01 {.update date="2026-11-01"}

| Name                | Old       | New       | Comment                   |
| :------------------ | :-------- | :-------- | :------------------------ |
| alertmanager        | 0.34.1    | 0.34.2    |                           |
| barn                | 0.9.1     | 0.9.3     | Prerelease                |
| claude              | 2.1.311   | 2.1.316   |                           |
| cloudflared         | 2026.10.4 | 2026.10.7 |                           |
| code-server         | 4.143.1   | 4.144.0   |                           |
| codex               | 0.164.0   | 0.166.0   |                           |
| crush               | 0.98.2    | 0.99.0    |                           |
| grafana             | 13.2.4    | 13.3.0    |                           |
| grafana-infinity-ds | 4.1.3     | 4.1.5     |                           |
| headscale           | 0.29.6    | 0.29.7    |                           |
| hugo                | 0.168.0   | 0.169.0   |                           |
| mtail               | 3.4.18    | 3.4.19    |                           |
| nodejs              | 24.22.1   | 26.13.0   | 26 LTS                    |
| opencode            | 1.19.4    | 1.19.5    |                           |
| pg-hardstorage      | 1.5.0     | 1.6.0     |                           |
| pgschema            | 1.13.3    | 1.13.4    |                           |
| pig                 | 1.10.2    | 1.10.3    |                           |
| stalwart            | 1.0.0     | 1.0.1     | 0.16.x requires migration |
| uv                  | 0.13.5    | 0.13.6    |                           |
| vector              | 0.60.0    | 0.61.0    |                           |
| xray                | 26.10.21  | 26.10.31  |                           |

## 2026-10-27 {.update date="2026-10-27"}

| Name                     | Old                | New                | Comment                          |
|:-------------------------|:-------------------|:-------------------|:---------------------------------|
| silo                     | 20261018000000.0.0 | 20261026000000.0.0 | S3 object storage                |
| silo-console             | —                  | 2.5.1              | New standalone console           |
| kes                      | 20261018000000.0.0 | 20261026000000.0.0 | Key management service           |
| mcli                     | 20261018000000.0.0 | 20261026000000.0.0 | S3 client                        |
| pig                      | 1.10.0             | 1.10.2             |                                  |
| barn                     | 0.9.0              | 0.9.1              | 0.x prerelease                   |
| sow                      | 0.6.0              | 0.6.1              |                                  |
| agentsview               | 0.45.0             | 0.46.1             |                                  |
| blackbox-exporter        | 0.29.0             | 0.29.1             |                                  |
| claude                   | 2.1.303            | 2.1.311            | Official native binary           |
| cloudflared              | 2026.10.1          | 2026.10.4          |                                  |
| code                     | 1.142.0            | 1.143.1            |                                  |
| code-server              | 4.141.0            | 4.143.1            |                                  |
| codex                    | 0.163.0            | 0.164.0            |                                  |
| crush                    | 0.98.1             | 0.98.2             |                                  |
| dblab                    | 0.53.0             | 0.54.0             |                                  |
| duckdb                   | 1.5.6              | 2.0.0              |                                  |
| etcd                     | 3.7.2              | 3.7.3              |                                  |
| garage                   | 2.4.1              | 2.5.0              |                                  |
| golang                   | 1.27.2             | 1.27.3             |                                  |
| grafana-infinity-ds      | 4.1.1              | 4.1.3              |                                  |
| headscale                | 0.29.5             | 0.29.6             |                                  |
| juicefs                  | 1.4.1              | 1.4.2              |                                  |
| kafka-exporter           | 1.10.0             | 1.11.0             |                                  |
| logcli                   | 3.7.8              | 3.7.9              |                                  |
| loki                     | 3.7.8              | 3.7.9              |                                  |
| loki-canary              | 3.7.8              | 3.7.9              |                                  |
| mcp-toolbox              | 1.14.0             | 1.15.0             | CGO; glibc 2.28                  |
| mongodb-exporter         | 0.53.0             | 0.54.0             |                                  |
| mtail                    | 3.4.17             | 3.4.18             |                                  |
| mysqld-exporter          | 0.20.0             | 0.21.0             | Metric type changes              |
| nodejs                   | 24.22.0            | 24.22.1            | 24.x LTS security update         |
| openbao                  | 2.7.1              | 2.7.2              |                                  |
| opencode                 | 1.19.3             | 1.19.4             | Bun security fixes               |
| opentofu                 | 1.13.1             | 1.13.2             | Package: tofu                    |
| pev2                     | 1.24.0             | 1.25.0             | noarch RPM / all DEB             |
| pg-exporter              | 1.4.1              | 1.5.0              |                                  |
| pgbot                    | —                  | 0.9.0              | New; beta                        |
| pggo                     | —                  | 0.1.1              | New                              |
| pgsync                   | —                  | 0.1.1              | New; beta                        |
| pgterm                   | —                  | 0.4.0              | New; beta                        |
| postgrest                | 16.4               | 16.5               |                                  |
| prometheus               | 3.15.0             | 3.15.1             |                                  |
| promtail                 | 3.6.7              | 3.6.11             | EOL artifact backfill            |
| redis-exporter           | 1.94.0             | 1.96.0             |                                  |
| rustfs                   | 1.0.3              | 1.0.4              |                                  |
| sabiql                   | 3.0.1              | 3.0.2              |                                  |
| seaweedfs                | 4.48               | 4.51               |                                  |
| stalwart                 | 0.16.27            | 1.0.0              | Major release                    |
| uv                       | 0.13.1             | 0.13.5             |                                  |
| vector                   | 0.59.0             | 0.60.0             |                                  |
| victoria-metrics         | 1.154.0            | 1.155.0            | Updated with cluster and vmutils |
| victoria-metrics-cluster | 1.154.0            | 1.155.0            |                                  |
| vmutils                  | 1.154.0            | 1.155.0            |                                  |
| victoria-traces          | 0.12.0             | 0.12.1             |                                  |
| xray                     | 26.3.27            | 26.10.21           | Security update                  |
{.wide .expand}




## 2026-10-19 {.update date="2026-10-19"}

| Name                    | Old                | New                | Comment                                                                                                                              |
|:------------------------|:-------------------|:-------------------|:-------------------------------------------------------------------------------------------------------------------------------------|
| barn                    | —                  | 0.9.0              | New; upstream prerelease; native DEB/RPM for both architectures; imported locally; repository RPM copies signed                      |
| claude                  | 2.1.301            | 2.1.303            | Official checksums and actual Linux binary versions verified for both architectures; imported locally                                |
| grafana-victorialogs-ds | 0.33.0             | 0.33.1             | Both architectures; imported locally                                                                                                 |
| kes                     | —                  | 20261018000000.0.0 | New PGSTY KES package; native DEB/RPM for both architectures; original bytes and upstream RPM signatures preserved; imported locally |
| mcli                    | 20260916000000.0.0 | 20261018000000.0.0 | Both architectures; imported locally                                                                                                 |
| mtail                   | 3.4.16             | 3.4.17             | Both architectures; imported locally                                                                                                 |
| opencode                | 1.19.2             | 1.19.3             | Both architectures; imported locally                                                                                                 |
| pig                     | 1.9.0              | 1.10.0             | Both architectures; imported locally                                                                                                 |
| rustfs                  | 1.0.1              | 1.0.3              | Both architectures; imported locally                                                                                                 |
| silo                    | 20260916000000.0.0 | 20261018000000.0.0 | Formal release; native DEB/RPM for both architectures; original bytes and upstream RPM signatures preserved; imported locally        |
| sow                     | 0.5.0              | 0.6.0              | Both architectures; imported locally                                                                                                 |
| stalwart                | 0.16.26            | 0.16.27            | Both architectures; imported locally                                                                                                 |
{.wide .expand}




## 2026-10-16 {.update date="2026-10-16"}

| Name                    | Old           | New           | Comment                                                                                                                  |
|:------------------------|:--------------|:--------------|:-------------------------------------------------------------------------------------------------------------------------|
| claude                  | 2.1.296       | 2.1.301       | Official checksums and actual Linux binary versions verified for both architectures; imported locally                    |
| cloudflared             | 2026.10.0     | 2026.10.1     | Both architectures; imported locally                                                                                     |
| code                    | 1.141.0       | 1.142.0       | Upstream native DEB/RPM for both architectures; imported locally; repository RPM copies signed                           |
| codex                   | 0.162.1       | 0.163.0       | Both architectures; imported locally                                                                                     |
| dblab                   | 0.52.1        | 0.53.0        | Both architectures; imported locally                                                                                     |
| grafana                 | 13.2.3        | 13.2.4        | Upstream native DEB/RPM for both architectures; imported locally; repository RPM copies signed                           |
| grafana-victorialogs-ds | 0.32.0        | 0.33.0        | Both architectures; imported locally                                                                                     |
| headscale               | 0.29.4        | 0.29.5        | Both architectures; imported locally                                                                                     |
| hugo                    | 0.167.0       | 0.168.0       | Both architectures; imported locally                                                                                     |
| kafka                   | 4.3.1         | 4.4.0         | Noarch RPM and all DEB; upstream SHA512 verified; imported locally                                                       |
| mtail                   | 3.4.15        | 3.4.16        | Both architectures; imported locally                                                                                     |
| nodejs                  | 24.21.0       | 24.22.0       | Both architectures; imported locally                                                                                     |
| opencode                | 1.18.35       | 1.19.2        | Both architectures; imported locally                                                                                     |
| pgschema                | 1.13.1        | 1.13.3        | Both architectures; imported locally                                                                                     |
| redis-exporter          | 1.93.0        | 1.94.0        | Both architectures; imported locally                                                                                     |
| rust-toolchain          | 1.99.0        | 1.99.1        | Upstream signatures and dual-architecture ELF ABI checks passed; imported locally                                        |
| stalwart                | 0.16.25       | 0.16.26       | Both architectures; imported locally                                                                                     |
| timescaledb-tools       | 0.19.0-1PGSTY | 0.19.0-2PGSTY | parallel-copy 0.13.0 to 0.13.1, built with Go 1.27.2; tune remains 0.19.0; package release incremented; imported locally |
| uv                      | 0.13.0        | 0.13.1        | Both architectures; imported locally                                                                                     |
| victoria-metrics        | 1.153.0       | 1.154.0       | Updates victoria-metrics, victoria-metrics-cluster and vmutils together; imported locally                                |
{.wide .expand}




## 2026-10-11 {.update date="2026-10-11"}

| Name                | Old      | New       | Comment                                         |
|:--------------------|:---------|:----------|:------------------------------------------------|
| agentsview          | 0.44.0   | 0.45.0    | Both architectures; imported locally            |
| blackbox-exporter   | 0.28.0   | 0.29.0    | Both architectures; imported locally            |
| claude              | 2.1.289  | 2.1.296   | Both architectures; imported locally            |
| cloudflared         | 2026.9.3 | 2026.10.0 | Both architectures; imported locally            |
| code                | 1.140.0  | 1.141.0   | Upstream DEB/RPM; imported locally              |
| code-server         | 4.140.0  | 4.141.0   | Upstream DEB/RPM; imported locally              |
| codex               | 0.160.0  | 0.162.1   | Both architectures; imported locally            |
| crush               | 0.97.1   | 0.98.1    | Both architectures; imported locally            |
| dblab               | 0.51.0   | 0.52.1    | Both architectures; imported locally            |
| golang              | 1.27.1   | 1.27.2    | Both architectures; imported locally            |
| grafana-infinity-ds | 4.0.0    | 4.1.1     | Both architectures; imported locally            |
| grafana-plugins     | 13.2.2   | 13.2.3    | Noarch; JSON datasource 1.4.3; imported locally |
| jmx-exporter        | 1.6.0    | 1.7.0     | Noarch; imported locally                        |
| mcp-toolbox         | 1.13.1   | 1.14.0    | CGO source build; glibc 2.28; imported locally  |
| opencode            | 1.18.34  | 1.18.35   | Both architectures; imported locally            |
| pig                 | 1.8.1    | 1.9.0     | Both architectures; imported locally            |
| pushgateway         | 1.11.3   | 1.11.4    | Both architectures; imported locally            |
| rclone              | 1.75.1   | 1.75.2    | Both architectures; imported locally            |
| stalwart            | 0.16.24  | 0.16.25   | Both architectures; imported locally            |
| uv                  | 0.12.23  | 0.13.0    | Both architectures; imported locally            |
| vector              | 0.58.0   | 0.59.0    | Upstream DEB/RPM; imported locally              |
{.wide .expand}




## 2026-10-05 {.update date="2026-10-05"}

| Name            | Old     | New     | Comment                                                                                                                              |
|-----------------|---------|---------|--------------------------------------------------------------------------------------------------------------------------------------|
| caddy           | 2.11.4  | 2.11.7  | Verified and built dual-architecture RPM/DEB                                                                                         |
| claude          | 2.1.284 | 2.1.289 | Official manifest SHA256 and both Linux binary versions verified                                                                     |
| code            | 1.139.1 | 1.140.0 | Official native dual-arch DEB/RPM preserved byte-for-byte                                                                            |
| code-server     | 4.139.1 | 4.140.0 | Official native dual-arch DEB/RPM preserved byte-for-byte                                                                            |
| codex           | 0.159.0 | 0.160.0 | Verified and built dual-architecture RPM/DEB                                                                                         |
| crush           | 0.96.1  | 0.97.1  | Verified and built dual-architecture RPM/DEB                                                                                         |
| grafana         | 13.2.2  | 13.2.3  | Official native dual-arch DEB/RPM preserved byte-for-byte                                                                            |
| k3s             | 1.37.0  | 1.37.1  | Upstream v1.37.1+k3s1; stable channel remains 1.36.5+k3s1                                                                            |
| k3s-images      | 1.37.0  | 1.37.1  | Dual-arch air-gap images and exact K3s dependency updated together                                                                   |
| maddy           | 0.9.5   | 0.9.6   | Verified and built dual-architecture RPM/DEB                                                                                         |
| mcp-toolbox     | 1.12.0  | 1.13.1  | Dual-arch source build with Go 1.27.1, CGO and Zig 0.15.2; glibc 2.28 target; release 2PGSTY preserves the existing repository build |
| mtail           | 3.4.14  | 3.4.15  | Verified and built dual-architecture RPM/DEB                                                                                         |
| openbao         | 2.7.0   | 2.7.1   | Official native dual-arch DEB/RPM preserved byte-for-byte                                                                            |
| opencode        | 1.18.33 | 1.18.34 | Verified and built dual-architecture RPM/DEB                                                                                         |
| opentofu        | 1.12.6  | 1.13.1  | Official native dual-arch DEB/RPM preserved byte-for-byte                                                                            |
| pg-hardstorage  | 1.4.2   | 1.5.0   | Verified and built dual-architecture RPM/DEB                                                                                         |
| redis-exporter  | 1.92.1  | 1.93.0  | Verified and built dual-architecture RPM/DEB                                                                                         |
| rust-toolchain  | 1.98.1  | 1.99.0  | Upstream signatures and dual-architecture ELF ABI checks passed                                                                      |
| rustfs          | 1.0.0   | 1.0.1   | Verified and built dual-architecture RPM/DEB                                                                                         |
| uv              | 0.12.20 | 0.12.23 | Verified and built dual-architecture RPM/DEB                                                                                         |
| victoria-logs   | 1.52.0  | 1.53.0  | victoria-logs, vlogscli and vlagent updated together                                                                                 |
| victoria-traces | 0.11.1  | 0.12.0  | Verified and built dual-architecture RPM/DEB                                                                                         |
{.wide .expand}




## 2026-09-29 {.update date="2026-09-29"}

| Name             | Old      | New      | Comment                                                                                    |
|------------------|----------|----------|--------------------------------------------------------------------------------------------|
| agentsview       | 0.43.0   | 0.44.0   | Verified and built dual-architecture RPM/DEB                                               |
| cargo-pgrx-0193  | -        | 0.19.3   | New exact 0.19.3 slot; 0191/0192 retained; native EL8 source builds for both architectures |
| claude           | 2.1.278  | 2.1.284  | Downloaded via port 8888; official manifest SHA256 and both Linux binary versions verified |
| cloudflared      | 2026.9.1 | 2026.9.3 | Verified and built dual-architecture RPM/DEB                                               |
| code             | 1.138.0  | 1.139.1  | Official native dual-arch DEB/RPM preserved byte-for-byte                                  |
| code-server      | 4.137.0  | 4.139.1  | Official native dual-arch DEB/RPM preserved byte-for-byte                                  |
| codex            | 0.155.1  | 0.159.0  | Verified and built dual-architecture RPM/DEB                                               |
| crush            | 0.95.0   | 0.96.1   | Verified and built dual-architecture RPM/DEB                                               |
| dblab            | 0.50.0   | 0.51.0   | Verified and built dual-architecture RPM/DEB                                               |
| duckdb           | 1.5.5    | 1.5.6    | Verified and built dual-architecture RPM/DEB                                               |
| etcd             | 3.7.1    | 3.7.2    | Verified and built dual-architecture RPM/DEB                                               |
| headscale        | 0.29.3   | 0.29.4   | Verified and built dual-architecture RPM/DEB                                               |
| hugo             | 0.166.0  | 0.167.0  | Verified and built dual-architecture RPM/DEB                                               |
| mtail            | 3.4.12   | 3.4.14   | Verified and built dual-architecture RPM/DEB                                               |
| openbao          | 2.6.2    | 2.7.0    | Official native dual-arch DEB/RPM preserved byte-for-byte                                  |
| opencode         | 1.18.31  | 1.18.33  | Verified and built dual-architecture RPM/DEB                                               |
| pgschema         | 1.13.0   | 1.13.1   | Verified and built dual-architecture RPM/DEB                                               |
| postgrest        | 16.3     | 16.4     | Verified and built dual-architecture RPM/DEB                                               |
| prometheus       | 3.14.0   | 3.15.0   | Verified and built dual-architecture RPM/DEB                                               |
| rainfrog         | 0.4.5    | 0.4.6    | Verified and built dual-architecture RPM/DEB                                               |
| redis-exporter   | 1.91.1   | 1.92.1   | Verified and built dual-architecture RPM/DEB                                               |
| seaweedfs        | 4.47     | 4.48     | Verified and built dual-architecture RPM/DEB                                               |
| sow              | 0.4.0    | 0.5.0    | Existing 0.3/0.4 Managed workspaces require explicit migration                             |
| stalwart         | 0.16.22  | 0.16.24  | Verified and built dual-architecture RPM/DEB                                               |
| tailcat          | 0.6.0    | 0.7.0    | Verified and built dual-architecture RPM/DEB                                               |
| uv               | 0.12.17  | 0.12.20  | Verified and built dual-architecture RPM/DEB                                               |
| victoria-metrics | 1.152.0  | 1.153.0  | Single-node, cluster, and vmutils packages updated together                                |
{.wide .expand}




## 2026-09-19 {.update date="2026-09-19"}

| Name                       | Old                | New                | Comment                                                                                       |
|----------------------------|--------------------|--------------------|-----------------------------------------------------------------------------------------------|
| agentsview                 | 0.41.1             | 0.43.0             | Verified and built dual-architecture RPM/DEB                                                  |
| alertmanager               | 0.34.0             | 0.34.1             | Verified and built dual-architecture RPM/DEB                                                  |
| cargo-pgrx-0192            | -                  | 0.19.2             | New exact 0.19.2 slot; 0191 retained; native EL8 builds                                       |
| claude                     | 2.1.252            | 2.1.278            | Downloaded through port 8118, manifest verified; version executed on both Linux architectures |
| cloudflared                | 2026.8.3           | 2026.9.1           | Verified and built dual-architecture RPM/DEB                                                  |
| code                       | 1.135.0            | 1.138.0            | Official native dual-arch DEB/RPM preserved byte-for-byte                                     |
| code-server                | 4.135.0            | 4.137.0            | Official native dual-arch DEB/RPM preserved byte-for-byte                                     |
| codex                      | 0.152.0            | 0.155.1            | Verified and built dual-architecture RPM/DEB                                                  |
| crush                      | 0.92.0             | 0.95.0             | Verified and built dual-architecture RPM/DEB                                                  |
| dblab                      | 0.49.0             | 0.50.0             | Verified and built dual-architecture RPM/DEB                                                  |
| garage                     | 2.3.0              | 2.4.1              | Verified and built dual-architecture RPM/DEB                                                  |
| golang                     | 1.27.0             | 1.27.1             | Verified and built dual-architecture RPM/DEB                                                  |
| grafana                    | 13.2.0             | 13.2.2             | Official native dual-arch DEB/RPM preserved byte-for-byte                                     |
| grafana-plugins            | 13.0.0             | 13.2.2             | Curated bundle: 10 plugins updated, 4 retained; official ZIP SHA256 verified                  |
| grafana-victorialogs-ds    | 0.31.0             | 0.32.0             | Verified and built dual-architecture RPM/DEB                                                  |
| grafana-victoriametrics-ds | 0.25.2             | 0.26.1             | Verified and built dual-architecture RPM/DEB                                                  |
| hugo                       | 0.165.0            | 0.166.0            | Verified and built dual-architecture RPM/DEB                                                  |
| k3s                        | 1.36.4             | 1.37.0             | Upstream v1.37.0+k3s1; images updated together; stable channel remains 1.36.4                 |
| k3s-images                 | 1.36.4             | 1.37.0             | Dual-architecture air-gap images pinned to v1.37.0+k3s1                                       |
| kafka-exporter             | 1.9.0              | 1.10.0             | Verified and built dual-architecture RPM/DEB                                                  |
| logcli                     | 3.7.7              | 3.7.8              | Verified and built dual-architecture RPM/DEB                                                  |
| loki                       | 3.7.7              | 3.7.8              | Verified and built dual-architecture RPM/DEB                                                  |
| loki-canary                | 3.7.7              | 3.7.8              | Verified and built dual-architecture RPM/DEB                                                  |
| mcli                       | 20260901000000.0.0 | 20260916000000.0.0 | Maps to RELEASE.2026-09-16T00-00-00Z                                                          |
| mcp-toolbox                | 1.8.0              | 1.12.0             | New cached-binary recipe; dual-arch CGO source builds targeting glibc 2.28                    |
| mtail                      | 3.4.10             | 3.4.12             | Verified and built dual-architecture RPM/DEB                                                  |
| nodejs                     | 24.20.0            | 24.21.0            | Node.js 24 LTS                                                                                |
| opencode                   | 1.18.25            | 1.18.31            | Verified and built dual-architecture RPM/DEB                                                  |
| pev2                       | 1.23.0             | 1.24.0             | Verified and built noarch RPM/DEB                                                             |
| pg-hardstorage             | 1.3.4              | 1.4.2              | Verified and built dual-architecture RPM/DEB                                                  |
| pgschema                   | 1.12.5             | 1.13.0             | Verified and built dual-architecture RPM/DEB                                                  |
| pgstream                   | 1.4.1              | 1.5.0              | Verified and built dual-architecture RPM/DEB                                                  |
| pig                        | 1.8.0              | 1.8.1              | Verified and built dual-architecture RPM/DEB                                                  |
| postgrest                  | 16.2               | 16.3               | Verified and built dual-architecture RPM/DEB                                                  |
| rclone                     | 1.75.0             | 1.75.1             | Verified and built dual-architecture RPM/DEB                                                  |
| redis-exporter             | 1.90.0             | 1.91.1             | Verified and built dual-architecture RPM/DEB                                                  |
| rust-toolchain             | 1.97.1             | 1.98.1             | Upstream signature verification and dual-architecture ELF ABI checks                          |
| rustfs                     | 1.0.0-rc.4         | 1.0.0              | Stable 1.0.0 replaces rc.4; prerelease package metadata removed                               |
| sabiql                     | 2.0.1              | 3.0.1              | Adds MySQL support; Oracle MySQL CLI 8.4 is required for MySQL connections                    |
| seaweedfs                  | 4.45               | 4.47               | Verified and built dual-architecture RPM/DEB                                                  |
| silo                       | 20260806000000.0.0 | 20260916000000.0.0 | Official native dual-arch RPM/DEB; upstream security and correctness release                  |
| stalwart                   | 0.16.20            | 0.16.22            | Verified and built dual-architecture RPM/DEB                                                  |
| tailcat                    | 0.4.0              | 0.6.0              | Verified and built dual-architecture RPM/DEB                                                  |
| uv                         | 0.12.8             | 0.12.17            | Verified and built dual-architecture RPM/DEB                                                  |
| victoria-metrics           | 1.151.0            | 1.152.0            | Single-node, cluster, and vmutils packages updated together                                   |
| victoria-traces            | 0.10.0             | 0.11.1             | Verified and built dual-architecture RPM/DEB                                                  |
{.wide .expand}




## 2026-09-01 {.update date="2026-09-01"}

| Name               | Old                               | New                | Comment                                                      |
|:-------------------|:----------------------------------|:-------------------|:-------------------------------------------------------------|
| `claude`           | 2.1.241                           | 2.1.252            | Official manifest verified through proxy; dual-arch built    |
| `cloudflared`      | 2026.8.2                          | 2026.8.3           | Verified binaries repacked as dual-arch RPM/DEB              |
| `code`             | 1.134.0                           | 1.135.0            | Official native DEB/RPM preserved byte-for-byte              |
| `code-server`      | 4.133.0                           | 4.135.0            | Checksum-pinned official native DEB/RPM                      |
| `codex`            | 0.149.0                           | 0.152.0            | Stable tag `rust-v0.152.0`; dual-arch RPM/DEB built          |
| `crush`            | 0.91.0                            | 0.92.0             | Official tarballs repacked with legal files                  |
| `dblab`            | 0.48.1                            | 0.49.0             | Verified release assets; dual-arch RPM/DEB built             |
| `k3s`              | 1.36.3                            | 1.36.4             | Upstream `v1.36.4+k3s1`; dual-arch RPM/DEB built             |
| `k3s-images`       | 1.36.3                            | 1.36.4             | Exact-match dual-architecture air-gap images built           |
| `logcli`           | 3.7.6                             | 3.7.7              | Dual-architecture RPM/DEB built                              |
| `loki`             | 3.7.6                             | 3.7.7              | Dual-architecture RPM/DEB built                              |
| `loki-canary`      | 3.7.6                             | 3.7.7              | Dual-architecture RPM/DEB built                              |
| `mcli`             | 20260806000000.0.0                | 20260901000000.0.0 | pgsty fork release assets rebuilt as `1PGSTY` RPM/DEB        |
| `mtail`            | 3.4.9                             | 3.4.10             | Dual-architecture RPM/DEB built                              |
| `nodejs`           | 24.19.0                           | 24.20.0            | Node.js 24 LTS archives verified and rebuilt                 |
| `opencode`         | 1.18.21                           | 1.18.25            | Dual-architecture RPM/DEB built                              |
| `pg-hardstorage`   | 1.2.4                             | 1.3.4              | Verified static binaries repacked as `1PGSTY` RPM/DEB        |
| `pg-timetable`     | 7.0.0                             | 7.1.0              | Dual-architecture RPM/DEB built                              |
| `pgschema`         | 1.12.4                            | 1.12.5             | Verified raw binaries repacked as `1PGSTY` RPM/DEB           |
| `rainfrog`         | 0.4.4                             | 0.4.5              | Dual-architecture RPM/DEB built                              |
| `redis-exporter`   | 1.89.0                            | 1.90.0             | Dual-architecture RPM/DEB built                              |
| `rustfs`           | 1.0.0-rc.3                        | 1.0.0-rc.4         | Latest non-preview prerelease; packaged as `1.0.0~rc4`       |
| `seaweedfs`        | 4.44                              | 4.45               | Dual-architecture RPM/DEB built                              |
| `sow`              | 0.3.0                             | 0.4.0              | Dual-architecture RPM/DEB built                              |
| `sql-studio`       | 0.1.51                            | 0.1.53             | Dual-architecture RPM/DEB built                              |
| `stalwart`         | 0.16.18                           | 0.16.20            | Dual-architecture RPM/DEB built                              |
| `tailcat`          | 0.0.0-20260830010511-7c2a6ea60429 | 0.4.0              | Official release tarballs replace the pinned source snapshot |
| `uv`               | 0.12.5                            | 0.12.8             | Dual-architecture RPM/DEB built                              |
| `vector`           | 0.57.0                            | 0.58.0             | Official native DEB/RPM preserved byte-for-byte              |
| `victoria-metrics` | 1.150.0                           | 1.151.0            | Single-node, cluster, and vmutils packages built             |
{.wide .expand}




## 2026-08-30 {.update date="2026-08-30"}

| Name      | Old | New                               | Comment                                                                   |
|:----------|:----|:----------------------------------|:--------------------------------------------------------------------------|
| `tailcat` | -   | 0.0.0-20260830010511-7c2a6ea60429 | Untagged source and offline vendor pinned; dual-arch static RPM/DEB built |
{.wide .expand}




## 2026-08-24 {.update date="2026-08-24"}

| Name                  | Old        | New        | Comment                                                    |
|:----------------------|:-----------|:-----------|:-----------------------------------------------------------|
| `agentsview`          | 0.40.1     | 0.41.1     | Verified release assets; dual-arch RPM/DEB built           |
| `alertmanager`        | 0.33.1     | 0.34.0     | Verified release assets; dual-arch RPM/DEB built           |
| `claude`              | 2.1.227    | 2.1.241    | Official manifest verified through proxy; dual-arch built  |
| `cloudflared`         | 2026.7.3   | 2026.8.2   | Verified binaries repacked as dual-arch RPM/DEB            |
| `code`                | 1.133.0    | 1.134.0    | Official native DEB/RPM preserved byte-for-byte            |
| `code-server`         | 4.132.0    | 4.133.0    | Checksum-pinned official native DEB/RPM                    |
| `codex`               | 0.147.0    | 0.149.0    | Stable tag `rust-v0.149.0`; dual-arch RPM/DEB built        |
| `crush`               | 0.88.1     | 0.91.0     | Official tarballs repacked with legal files                |
| `dblab`               | 0.47.4     | 0.48.1     | Verified release assets; dual-arch RPM/DEB built           |
| `golang`              | 1.26.5     | 1.27.0     | Official stable toolchain archives verified and rebuilt    |
| `grafana`             | 13.1.3     | 13.2.0     | Official native OSS DEB/RPM preserved byte-for-byte        |
| `grafana-infinity-ds` | 3.11.3     | 4.0.0      | Dual-architecture plugin RPM/DEB built                     |
| `hugo`                | 0.164.0    | 0.165.0    | Extended dual-architecture RPM/DEB built                   |
| `mongodb-exporter`    | 0.52.0     | 0.53.0     | Dual-architecture RPM/DEB built                            |
| `mtail`               | 3.4.7      | 3.4.9      | Dual-architecture RPM/DEB built                            |
| `mysqld-exporter`     | 0.19.0     | 0.20.0     | Dual-architecture RPM/DEB built                            |
| `nginx-exporter`      | 1.5.1      | 1.5.3      | Dual-architecture RPM/DEB built                            |
| `opencode`            | 1.18.16    | 1.18.21    | Dual-architecture RPM/DEB built                            |
| `openbao`             | -          | 2.6.2      | New checksum-pinned official native DEB/RPM recipe         |
| `opentofu`            | -          | 1.12.6     | New checksum-pinned official native DEB/RPM recipe         |
| `pg-hardstorage`      | 1.2.1      | 1.2.4      | Verified static binaries repacked as `1PGSTY` RPM/DEB      |
| `pgschema`            | 1.12.2     | 1.12.4     | Verified raw binaries repacked as `1PGSTY` RPM/DEB         |
| `pgstream`            | 1.3.1      | 1.4.1      | Dual-architecture RPM/DEB built                            |
| `pig`                 | 1.7.0      | 1.8.0      | Dual-architecture RPM/DEB built                            |
| `postgrest`           | 16.1       | 16.2       | Static dual-architecture RPM/DEB; PostgreSQL 14+           |
| `prometheus`          | 3.13.2     | 3.14.0     | Dual-architecture RPM/DEB built                            |
| `rainfrog`            | 0.4.3      | 0.4.4      | Dual-architecture RPM/DEB built                            |
| `rustfs`              | 1.0.0-rc.1 | 1.0.0-rc.3 | Verified prerelease assets; packaged as `1.0.0~rc3-1PGSTY` |
| `sabiql`              | 1.15.1     | 2.0.1      | Dual-architecture RPM/DEB built                            |
| `seaweedfs`           | 4.41       | 4.44       | Dual-architecture RPM/DEB built                            |
| `stalwart`            | 0.16.17    | 0.16.18    | Dual-architecture RPM/DEB built                            |
| `uv`                  | 0.12.3     | 0.12.5     | Dual-architecture RPM/DEB built                            |
| `v2ray`               | 5.52.0     | 5.53.0     | Dual-architecture RPM/DEB built                            |
| `victoria-metrics`    | 1.149.0    | 1.150.0    | Single-node, cluster, and vmutils packages built           |
{.wide .expand}




## 2026-08-12 {.update date="2026-08-12"}

| Name                    | Old      | New      | Comment                                                       |
|:------------------------|:---------|:---------|:--------------------------------------------------------------|
| `claude`                | 2.1.226  | 2.1.227  | Official manifest verified via proxy; dual-arch RPM/DEB built |
| `code-server`           | 4.131.0  | 4.132.0  | Official dual-architecture RPM/DEB downloaded and verified    |
| `grafana-infinity-ds`   | 3.11.2   | 3.11.3   | Built as dual-architecture RPM/DEB                            |
| `mtail`                 | 3.4.6    | 3.4.7    | Built as dual-architecture RPM/DEB                            |
| `opencode`              | 1.18.15  | 1.18.16  | Built as dual-architecture RPM/DEB                            |
| `pg-hardstorage`        | 1.1.1    | 1.2.1    | Official dual-architecture RPM/DEB downloaded and verified    |
| `pig`                   | 1.6.1    | 1.7.0    | Official dual-architecture RPM/DEB downloaded and verified    |
| `postgrest`             | 16.0     | 16.1     | Static dual-architecture RPM/DEB; requires PostgreSQL 14+     |
| `redis-exporter`        | 1.88.0   | 1.89.0   | Built as dual-architecture RPM/DEB                            |
| `sow`                   | 0.2.0    | 0.3.0    | Official dual-architecture RPM/DEB downloaded and verified    |
| `stalwart`              | 0.16.16  | 0.16.17  | Built as dual-architecture RPM/DEB                            |
{.wide .expand}




## 2026-08-08 {.update date="2026-08-08"}

| Name        | Old       | New       | Comment                                                  |
|:------------|:----------|:----------|:---------------------------------------------------------|
| `claude`    | 2.1.223   | 2.1.226   | Official manifest verified via proxy; dual-arch built    |
| `codex`     | 0.146.1   | 0.147.0   | Stable tag `rust-v0.147.0`; dual-arch built              |
| `crush`     | 0.88.0    | 0.88.1    | Official tarballs repacked as `1PGSTY` with license      |
| `grafana`   | 13.1.2    | 13.1.3    | Official dual-architecture RPM/DEB artifacts             |
| `opencode`  | 1.18.14   | 1.18.15   | Built as dual-architecture RPM/DEB                       |
| `postgrest` | 14.16     | 16.0      | Static dual-architecture assets; requires PostgreSQL 14+ |
| `rainfrog`  | 0.4.2     | 0.4.3     | Built as dual-architecture RPM/DEB                       |
| `rustfs`    | 1.0.0-b12 | 1.0.0-rc1 | Upstream `rc.1-preview.1`; dual-arch RPM/DEB built       |
| `uv`        | 0.12.2    | 0.12.3    | Built as dual-architecture RPM/DEB                       |
{.wide .expand}




## 2026-08-07 {.update date="2026-08-07"}

| Name                      | Old                  | New            | Comment                                                   |
|:--------------------------|:---------------------|:---------------|:----------------------------------------------------------|
| `claude`                  | 2.1.222              | 2.1.223        | Official manifest verified via proxy; built               |
| `codex`                   | 0.146.0              | 0.146.1        | Stable tag `rust-v0.146.1`; built                         |
| `code`                    | 1.131.0              | 1.132.0        | Official dual-architecture RPM/DEB verified               |
| `dblab`                   | 0.47.2               | 0.47.4         | Built as dual-architecture RPM/DEB                        |
| `grafana-infinity-ds`     | 3.11.1               | 3.11.2         | Built as dual-architecture RPM/DEB                        |
| `grafana-victorialogs-ds` | 0.30.1               | 0.31.0         | Built as dual-architecture RPM/DEB                        |
| `k3s`                     | 1.36.2               | 1.36.3         | Official stable channel `v1.36.3+k3s1`; built             |
| `k3s-images`              | 1.36.2               | 1.36.3         | Exact-match dual-architecture airgap images; built        |
| `mcli`                    | 20260804000000       | 20260806000000 | Official pgsty fork dual-architecture RPM/DEB verified    |
| `opencode`                | 1.18.13              | 1.18.14        | Built as dual-architecture RPM/DEB                        |
| `pgschema`                | 1.12.1               | 1.12.2         | Official dual-architecture RPM/DEB verified               |
| `seaweedfs`               | 4.40                 | 4.41           | Built as dual-architecture RPM/DEB                        |
| `silo`                    | minio 20260804000000 | 20260806000000 | Official replacement; dual-architecture RPM/DEB verified  |
| `uv`                      | 0.12.1               | 0.12.2         | Built as dual-architecture RPM/DEB                        |
| `victoria-metrics`        | 1.148.0              | 1.149.0        | Main, cluster, and vmutils packages built for both arches |
{.wide .expand}




The batch also rebuilt `ferretdb2` version `2.7.0` for both architectures. The `silo` package officially replaced `minio`. The Infra repository includes `silo` and `mcli`.


## 2026-08-05 {.update date="2026-08-05"}

| Name                  | Old            | New            | Comment                                                  |
|:----------------------|:---------------|:---------------|:---------------------------------------------------------|
| `agentsview`          | 0.39.0         | 0.40.1         | Built as dual-architecture RPM/DEB                       |
| `claude`              | 2.1.220        | 2.1.222        | Official manifest verified via proxy; built              |
| `code-server`         | 4.130.0        | 4.131.0        | Official artifacts downloaded and verified               |
| `crush`               | 0.87.0         | 0.88.0         | Official links only; redistribution blocked              |
| `grafana`             | 13.1.1         | 13.1.2         | Official artifacts verified; security fix                |
| `juicefs`             | 1.4.0          | 1.4.1          | Built as dual-architecture RPM/DEB                       |
| `mcli`                | 20260417000000 | 20260804000000 | pgsty fork artifacts downloaded and verified             |
| `minio`               | 20260618000000 | 20260804000000 | pgsty fork artifacts downloaded and verified             |
| `mongodb-exporter`    | 0.51.0         | 0.52.0         | Built as dual-architecture RPM/DEB                       |
| `mtail`               | 3.0.8          | 3.4.6          | Built as dual-architecture RPM/DEB                       |
| `nodejs`              | 24.18.1        | 24.19.0        | Node.js 24.x LTS; built                                  |
| `opencode`            | 1.18.9         | 1.18.13        | Built as dual-architecture RPM/DEB                       |
| `pg-hardstorage`      | 1.0.17         | 1.1.1          | Official artifacts downloaded and verified               |
| `pgbackrest-exporter` | 0.23.0         | 0.24.0         | Built as dual-architecture RPM/DEB                       |
| `pgstream`            | 1.2.5          | 1.3.1          | Built as dual-architecture RPM/DEB                       |
| `rclone`              | 1.74.4         | 1.75.0         | Official artifacts downloaded and verified               |
| `rustfs`              | 1.0.0-b11      | 1.0.0-b12      | Beta line; built as dual-architecture RPM/DEB            |
| `stalwart`            | 0.16.15        | 0.16.16        | Built as dual-architecture RPM/DEB                       |
| `uv`                  | 0.12.0         | 0.12.1         | Built as dual-architecture RPM/DEB                       |
| `vray`                | 5.51.2         | 5.52.0         | Latest stable; built as dual-architecture RPM/DEB        |
| `xray`                | 26.3.27        | 26.7.28        | Latest dated release; built as dual-architecture RPM/DEB |
| `prometheus`          | 3.13.1         | 3.13.2         | Security and stability release                           |
| `pig`                 | 1.6.0          | 1.6.1          | Refreshed extension catalog                              |
{.wide .expand}




## 2026-07-30 {.update date="2026-07-30"}

| Name              | Old           | New           | Comment                                        |
|:------------------|:--------------|:--------------|:-----------------------------------------------|
| `agentsview`      | 0.38.1        | 0.39.0        |                                                |
| `claude`          | 2.1.218       | 2.1.220       |                                                |
| `cloudflared`     | 2026.7.2      | 2026.7.3      |                                                |
| `code`            | 1.130.0       | 1.131.0       |                                                |
| `code-server`     | 4.129.0       | 4.130.0       |                                                |
| `codex`           | 0.145.0       | 0.146.0       | Release tag `rust-v0.146.0`                    |
| `crush`           | 0.86.0        | 0.87.0        |                                                |
| `dblab`           | 0.46.0        | 0.47.2        |                                                |
| `etcd`            | 3.7.0         | 3.7.1         |                                                |
| `genai-toolbox`   | 1.7.0         | 1.8.0         | Source build; Rocky 8/9 and Debian 12 verified |
| `headscale`       | 0.29.2        | 0.29.3        |                                                |
| `nodejs`          | 24.18.0       | 24.18.1       | Security release                               |
| `opencode`        | 1.18.4        | 1.18.9        |                                                |
| `pg-exporter`     | 1.4.0         | 1.4.1         | Official release artifacts                     |
| `pg-hardstorage`  | 1.0.13        | 1.0.17        |                                                |
| `pgschema`        | 1.12.0        | 1.12.1        |                                                |
| `pgstream`        | 1.2.2         | 1.2.5         |                                                |
| `pig`             | 1.5.1         | 1.6.0         |                                                |
| `postgrest`       | 14.15         | 14.16         |                                                |
| `rainfrog`        | 0.3.20        | 0.4.2         |                                                |
| `redis-exporter`  | 1.87.0        | 1.88.0        |                                                |
| `rustfs`          | 1.0.0-beta.10 | 1.0.0-beta.11 | Preview releases excluded                      |
| `stalwart`        | 0.16.14       | 0.16.15       |                                                |
| `uv`              | 0.11.31       | 0.12.0        |                                                |
| `victoria-traces` | 0.9.4         | 0.10.0        |                                                |
{.wide .expand}




## 2026-07-23 {.update date="2026-07-23"}

| Name                       | Old      | New      | Comment                                            |
|:---------------------------|:---------|:---------|:---------------------------------------------------|
| `claude`                   | 2.1.215  | 2.1.218  | Verified against the official manifest via proxy   |
| `codex`                    | 0.144.6  | 0.145.0  | Release tag `rust-v0.145.0`                        |
| `dblab`                    | 0.44.1   | 0.46.0   |                                                    |
| `duckdb`                   | 1.5.4    | 1.5.5    |                                                    |
| `grafana-infinity-ds`      | 3.8.0    | 3.11.1   |                                                    |
| `grafana-victorialogs-ds`  | 0.30.0   | 0.30.1   |                                                    |
| `opencode`                 | 1.18.3   | 1.18.4   |                                                    |
| `pg-timetable`             | 6.3.0    | 7.0.0    | Major release                                      |
| `pgstream`                 | 1.2.0    | 1.2.2    |                                                    |
| `stalwart`                 | 0.16.13  | 0.16.14  |                                                    |
| `uv`                       | 0.11.29  | 0.11.31  |                                                    |
| `grafana`                  | 13.1.0   | 13.1.1   | Direct-download artifacts                          |
| `pg-hardstorage`           | 1.0.12   | 1.0.13   | Direct-download artifacts                          |
| `crush`                    | 0.85.0   | 0.86.0   | Direct-download artifacts                          |
| `code`                     | 1.129.1  | 1.130.0  | Direct-download artifacts                          |
{.wide .expand}




## 2026-07-20 {.update date="2026-07-20"}

Renamed `xxx_exporter` RPM packages to `xxx-exporter` to match the DEB package naming convention.

| Name                       | Old      | New       | Comment                                                              |
|:---------------------------|:---------|:----------|:---------------------------------------------------------------------|
| `pg-exporter`              | 1.3.0    | 1.4.0     | Repackaged from the upstream Linux tarball                           |
| `victoria-metrics`         | 1.147.0  | 1.148.0   | VictoriaMetrics main package                                         |
| `victoria-metrics-cluster` | 1.147.0  | 1.148.0   | VictoriaMetrics companion package                                    |
| `vmutils`                  | 1.147.0  | 1.148.0   | VictoriaMetrics companion package                                    |
| `victoria-logs`            | 1.51.0   | 1.52.0    | VictoriaLogs main package                                            |
| `vlogscli`                 | 1.51.0   | 1.52.0    | VictoriaLogs companion package                                       |
| `vlagent`                  | 1.51.0   | 1.52.0    | VictoriaLogs companion package                                       |
| `grafana-victorialogs-ds`  | 0.29.0   | 0.30.0    |                                                                      |
| `seaweedfs`                | 4.39     | 4.40      |                                                                      |
| `rustfs`                   | 1.0.0-b9 | 1.0.0-b10 | Prerelease line; preview releases excluded                           |
| `sabiql`                   | 1.14.0   | 1.15.1    |                                                                      |
| `timescaledb-tools`        | 0.19.0-1 | 0.19.0-2  | Bundles timescaledb-parallel-copy 0.13.0                             |
| `claude`                   | 2.1.211  | 2.1.215   | Downloaded through the 8118 proxy and verified                       |
| `codex`                    | 0.144.4  | 0.144.6   | Release tag `rust-v0.144.6`                                          |
| `genai-toolbox`            | 1.6.0    | 1.7.0     | External build from official GCS binary and arm64 container artifact |
| `opencode`                 | 1.18.2   | 1.18.3    |                                                                      |
| `pg-hardstorage`           | 1.0.10   | 1.0.12    | Direct-download artifacts                                            |
| `code`                     | 1.129.0  | 1.129.1   | Direct-download artifacts                                            |
| `code-server`              | 4.128.0  | 4.129.0   | Direct-download artifacts                                            |
| `pev2`                     | 1.22.0   | 1.23.0    | Noarch package                                                       |
| `k3s`                      | -        | 1.36.2    | Upstream `v1.36.2+k3s1`; amd64 and arm64                             |
| `k3s-images`               | -        | 1.36.2    | Exact-match system image package for both architectures              |
{.wide .expand}




## 2026-07-16 {.update date="2026-07-16"}

| Name               | Old      | New      | Comment                                        |
|:-------------------|:---------|:---------|:-----------------------------------------------|
| `jmx-exporter`     | -        | 1.6.0    | New noarch package                             |
| `node_exporter`    | 1.11.1   | 1.12.1   |                                                |
| `redis_exporter`   | 1.86.0   | 1.87.0   |                                                |
| `etcd`             | 3.6.13   | 3.7.0    |                                                |
| `dblab`            | 0.43.0   | 0.44.1   |                                                |
| `pgstream`         | 1.1.1    | 1.2.0    |                                                |
| `rainfrog`         | 0.3.19   | 0.3.20   |                                                |
| `rustfs`           | 1.0.0-b8 | 1.0.0-b9 | Prerelease line                                |
| `agentsview`       | 0.37.5   | 0.38.1   |                                                |
| `claude`           | 2.1.206  | 2.1.211  | Downloaded through the 8118 proxy and verified |
| `codex`            | 0.144.1  | 0.144.4  | Release tag `rust-v0.144.4`                    |
| `stalwart`         | 0.16.12  | 0.16.13  |                                                |
| `npgsqlrest`       | 3.20.0   | 3.21.0   |                                                |
| `postgrest`        | 14.14    | 14.15    |                                                |
| `opencode`         | 1.17.18  | 1.18.2   |                                                |
| `uv`               | 0.11.28  | 0.11.29  |                                                |
| `vector`           | 0.56.0   | 0.57.0   | Direct-download artifacts                      |
| `pg-hardstorage`   | 1.0.8    | 1.0.10   | Direct-download artifacts                      |
| `crush`            | 0.84.0   | 0.85.0   | Direct-download artifacts                      |
| `code`             | 1.128.0  | 1.129.0  | Direct-download artifacts                      |
| `code-server`      | 4.127.0  | 4.128.0  | Direct-download artifacts                      |
| `cloudflared`      | 2026.7.1 | 2026.7.2 | Direct-download artifacts                      |
{.wide .expand}




## 2026-07-10 {.update date="2026-07-10"}

| Name          | Old      | New      | Comment                                        |
|:--------------|:---------|:---------|:-----------------------------------------------|
| `prometheus`  | 3.13.0   | 3.13.1   |                                                |
| `seaweedfs`   | 4.38     | 4.39     |                                                |
| `agentsview`  | 0.36.1   | 0.37.5   |                                                |
| `claude`      | 2.1.204  | 2.1.206  | Downloaded through the 8118 proxy and verified |
| `codex`       | 0.143.0  | 0.144.1  | Release tag `rust-v0.144.1`                    |
| `npgsqlrest`  | 3.19.0   | 3.20.0   |                                                |
| `opencode`    | 1.17.15  | 1.17.18  |                                                |
| `crush`       | 0.82.0   | 0.84.0   | Direct-download artifacts                      |
| `rclone`      | 1.74.3   | 1.74.4   | Direct-download artifacts                      |
| `cloudflared` | 2026.6.1 | 2026.7.1 | Direct-download artifacts                      |
{.wide .expand}




## 2026-07-08 {.update date="2026-07-08"}

| Name                         | Old     | New     | Comment |
|:-----------------------------|:--------|:--------|:--------|
| `pg-hardstorage`             | -       | 1.0.8   |         |
| `alertmanager`               | 0.33.0  | 0.33.1  |         |
| `victoria-metrics`           | 1.146.0 | 1.147.0 |         |
| `victoria-metrics-cluster`   | 1.146.0 | 1.147.0 |         |
| `vmutils`                    | 1.146.0 | 1.147.0 |         |
| `restic`                     | 0.19.0  | 0.19.1  |         |
| `juicefs`                    | 1.3.1   | 1.4.0   |         |
| `dblab`                      | 0.42.1  | 0.43.0  |         |
| `pgstream`                   | 1.1.0   | 1.1.1   |         |
| `tigerbeetle`                | 0.17.8  | 0.17.9  |         |
| `grafana-victoriametrics-ds` | 0.25.1  | 0.25.2  |         |
| `hugo`                       | 0.163.3 | 0.164.0 |         |
| `seaweedfs`                  | 4.37    | 4.38    |         |
| `v2ray`                      | 5.49.0  | 5.51.2  |         |
| `sabiql`                     | 1.13.0  | 1.14.0  |         |
| `claude`                     | 2.1.201 | 2.1.204 |         |
| `codex`                      | 0.142.5 | 0.143.0 |         |
| `stalwart`                   | 0.16.11 | 0.16.12 |         |
| `opencode`                   | 1.17.13 | 1.17.15 |         |
| `uv`                         | 0.11.26 | 0.11.28 |         |
| `golang`                     | 1.26.4  | 1.26.5  |         |
| `pgschema`                   | 1.11.1  | 1.12.0  |         |
| `crush`                      | 0.81.0  | 0.82.0  |         |
| `code`                       | 1.127.0 | 1.128.0 |         |
| `pig`                        | 1.5.0   | 1.5.1   |         |
{.wide .expand}




## 2026-07-04 {.update date="2026-07-04"}

| Name                         | Old     | New     | Comment |
|:-----------------------------|:--------|:--------|:--------|
| `prometheus`                 | 3.12.0  | 3.13.0  |         |
| `victoria-traces`            | 0.9.3   | 0.9.4   |         |
| `etcd`                       | 3.6.12  | 3.6.13  |         |
| `dblab`                      | 0.42.0  | 0.42.1  |         |
| `grafana-victoriametrics-ds` | 0.25.0  | 0.25.1  |         |
| `headscale`                  | 0.29.1  | 0.29.2  |         |
| `seaweedfs`                  | 4.35    | 4.37    |         |
| `agentsview`                 | 0.34.5  | 0.36.1  |         |
| `claude`                     | 2.1.187 | 2.1.201 |         |
| `codex`                      | 0.142.0 | 0.142.5 |         |
| `stalwart`                   | 0.16.10 | 0.16.11 |         |
| `genai-toolbox`              | 1.5.0   | 1.6.0   |         |
| `npgsqlrest`                 | 3.18.1  | 3.19.0  |         |
| `postgrest`                  | 14.13   | 14.14   |         |
| `opencode`                   | 1.17.9  | 1.17.13 |         |
| `uv`                         | 0.11.24 | 0.11.26 |         |
| `grafana`                    | 13.0.2  | 13.1.0  |         |
| `crush`                      | 0.79.1  | 0.81.0  |         |
| `code`                       | 1.125.1 | 1.127.0 |         |
| `code-server`                | 4.125.0 | 4.127.0 |         |
| `pig`                        | 1.4.2   | 1.5.0   |         |
{.wide .expand}




## 2026-07-01 {.update date="2026-07-01"}

| Name                         | Old Ver        | New Ver        | Note |
|:-----------------------------|:---------------|:---------------|:-----|
| `agentsview`                 | 0.32.1         | 0.34.5         |      |
| `alertmanager`               | 0.32.2         | 0.33.0         |      |
| `asciinema`                  | 3.2.0          | 3.2.1          |      |
| `claude`                     | 2.1.172        | 2.1.187        |      |
| `codex`                      | 0.139.0        | 0.142.0        |      |
| `dblab`                      | 0.40.1         | 0.42.0         |      |
| `duckdb`                     | 1.5.3          | 1.5.4          |      |
| `grafana-victorialogs-ds`    | 0.28.0         | 0.29.0         |      |
| `headscale`                  | 0.28.0         | 0.29.1         |      |
| `hugo`                       | 0.163.0        | 0.163.3        |      |
| `kafka`                      | 4.3.0          | 4.3.1          |      |
| `minio`                      | 20260417000000 | 20260618000000 |      |
| `nodejs`                     | 24.16.0        | 24.18.0        |      |
| `npgsqlrest`                 | 3.16.3         | 3.18.1         |      |
| `opencode`                   | 1.17.3         | 1.17.9         |      |
| `pev2`                       | 1.21.0         | 1.22.0         |      |
| `pg_exporter`                | 1.2.2          | 1.3.0          |      |
| `pgschema`                   | 1.11.0         | 1.11.1         |      |
| `pgstream`                   | 1.0.3          | 1.1.0          |      |
| `pig`                        | 1.4.1          | 1.4.2          |      |
| `rainfrog`                   | 0.3.18         | 0.3.19         |      |
| `sabiql`                     | 1.12.3         | 1.13.0         |      |
| `seaweedfs`                  | 4.32           | 4.35           |      |
| `stalwart`                   | 0.16.8         | 0.16.10        |      |
| `tigerbeetle`                | 0.17.6         | 0.17.8         |      |
| `uv`                         | 0.11.20        | 0.11.24        |      |
| `victoria-logs`              | 1.50.0         | 1.51.0         |      |
| `vlagent`                    | 1.50.0         | 1.51.0         |      |
| `vlogscli`                   | 1.50.0         | 1.51.0         |      |
| `victoria-metrics`           | 1.145.0        | 1.146.0        |      |
| `victoria-metrics-cluster`   | 1.145.0        | 1.146.0        |      |
| `vmutils`                    | 1.145.0        | 1.146.0        |      |
| `victoria-traces`            | 0.9.2          | 0.9.3          |      |
| `code`                       | 1.124.0        | 1.125.1        |      |
| `code-server`                | 4.123.0        | 4.125.0        |      |
| `cloudflared`                | 2026.6.0       | 2026.6.1       |      |
| `crush`                      | 0.76.0         | 0.79.1         |      |
| `genai-toolbox`              | 1.1.0          | 1.5.0          |      |
{.wide .expand}




## 2026-06-12 {.update date="2026-06-12"}

| Name                         | Old Ver  | New Ver  | Note                                           |
|:-----------------------------|:---------|:---------|:-----------------------------------------------|
| `prometheus`                 | 3.11.3   | 3.12.0   |                                                |
| `pushgateway`                | 1.11.2   | 1.11.3   |                                                |
| `alertmanager`               | 0.32.1   | 0.32.2   |                                                |
| `node_exporter`              | 1.11.1   | 1.11.1   | Tarball cache restored; version metadata fixed |
| `redis_exporter`             | 1.83.0   | 1.86.0   |                                                |
| `victoria-metrics`           | 1.143.0  | 1.145.0  | Base package                                   |
| `victoria-metrics-cluster`   | 1.143.0  | 1.145.0  | VictoriaMetrics companion package              |
| `vmutils`                    | 1.143.0  | 1.145.0  | VictoriaMetrics companion package              |
| `victoria-traces`            | 0.8.2    | 0.9.2    |                                                |
| `duckdb`                     | 1.5.2    | 1.5.3    |                                                |
| `etcd`                       | 3.6.11   | 3.6.12   |                                                |
| `restic`                     | 0.18.1   | 0.19.0   |                                                |
| `tigerfs`                    | 0.6.0    | 0.7.0    |                                                |
| `dblab`                      | 0.38.0   | 0.40.1   |                                                |
| `pgstream`                   | 1.0.2    | 1.0.3    |                                                |
| `tigerbeetle`                | 0.17.4   | 0.17.6   |                                                |
| `grafana-victorialogs-ds`    | 0.26.3   | 0.28.0   |                                                |
| `grafana-victoriametrics-ds` | 0.24.0   | 0.25.0   |                                                |
| `kafka`                      | 4.2.0    | 4.3.0    |                                                |
| `caddy`                      | 2.11.2   | 2.11.4   |                                                |
| `hugo`                       | 0.161.1  | 0.163.0  |                                                |
| `seaweedfs`                  | 4.23     | 4.32     |                                                |
| `rustfs`                     | 1.0.0-b2 | 1.0.0-b8 | Prerelease line                                |
| `v2ray`                      | 5.48.0   | 5.49.0   |                                                |
| `sabiql`                     | 1.12.2   | 1.12.3   |                                                |
| `agentsview`                 | 0.29.0   | 0.32.1   | Upstream moved to kenn-io/agentsview           |
| `claude`                     | 2.1.138  | 2.1.172  | Downloaded through the 8118 proxy and verified |
| `codex`                      | 0.130.0  | 0.139.0  | Release tag `rust-v0.139.0`                    |
| `stalwart`                   | 0.16.4   | 0.16.8   |                                                |
| `maddy`                      | 0.9.4    | 0.9.5    |                                                |
| `npgsqlrest`                 | 3.15.1   | 3.16.3   |                                                |
| `postgrest`                  | 14.11    | 14.13    |                                                |
| `opencode`                   | 1.14.48  | 1.17.3   |                                                |
| `uv`                         | 0.11.13  | 0.11.20  |                                                |
| `golang`                     | 1.26.3   | 1.26.4   |                                                |
| `nodejs`                     | 24.15.0  | 24.16.0  | Stayed on the 24.x policy line                 |
| `grafana`                    | 13.0.1   | 13.0.2   | Skipped 13.1 nightly                           |
| `vector`                     | 0.55.0   | 0.56.0   |                                                |
| `pgschema`                   | 1.9.0    | 1.11.0   |                                                |
| `crush`                      | 0.66.1   | 0.76.0   | Direct-download artifact refresh               |
| `rclone`                     | 1.74.1   | 1.74.3   | Direct-download artifact refresh               |
| `code`                       | 1.118.1  | 1.124.0  | Direct-download artifact refresh               |
| `code-server`                | 4.118.0  | 4.123.0  | Direct-download artifact refresh               |
| `cloudflared`                | 2026.3.0 | 2026.6.0 | Direct-download artifact refresh               |
{.wide .expand}




## 2026-05-11 {.update date="2026-05-11"}

| Name                       | Old Ver  | New Ver  | Note                                           |
|:---------------------------|:---------|:---------|:-----------------------------------------------|
| `victoria-metrics`         | 1.142.0  | 1.143.0  |                                                |
| `victoria-metrics-cluster` | 1.142.0  | 1.143.0  | VictoriaMetrics companion package              |
| `vmutils`                  | 1.142.0  | 1.143.0  | VictoriaMetrics companion package              |
| `mongodb_exporter`         | 0.50.0   | 0.51.0   |                                                |
| `redis_exporter`           | 1.82.0   | 1.83.0   |                                                |
| `etcd`                     | 3.6.10   | 3.6.11   |                                                |
| `pgstream`                 | 1.0.1    | 1.0.2    |                                                |
| `seaweedfs`                | 4.22     | 4.23     |                                                |
| `rustfs`                   | 1.0.0-b1 | 1.0.0-b2 | Prerelease line                                |
| `tigerbeetle`              | 0.17.2   | 0.17.4   |                                                |
| `sabiql`                   | 1.11.1   | 1.12.2   |                                                |
| `agentsview`               | 0.26.0   | 0.29.0   |                                                |
| `claude`                   | 2.1.123  | 2.1.138  | Downloaded through the 8118 proxy and verified |
| `codex`                    | 0.125.0  | 0.130.0  |                                                |
| `stalwart`                 | 0.16.2   | 0.16.4   |                                                |
| `maddy`                    | 0.9.3    | 0.9.4    |                                                |
| `npgsqlrest`               | 3.12.0   | 3.15.1   |                                                |
| `postgrest`                | 14.10    | 14.11    |                                                |
| `opencode`                 | 1.14.30  | 1.14.48  |                                                |
| `uv`                       | 0.11.8   | 0.11.13  |                                                |
| `golang`                   | 1.26.2   | 1.26.3   |                                                |
| `crush`                    | 0.64.0   | 0.66.1   | Direct-download artifact refresh               |
| `rclone`                   | 1.73.5   | 1.74.1   | Direct-download artifact refresh               |
| `code-server`              | 4.117.0  | 4.118.0  | Direct-download artifact refresh               |
| `cloudflared`              | 2026.2.0 | 2026.3.0 | Direct-download artifact refresh               |
{.wide .expand}




## 2026-05-01 {.update date="2026-05-01"}

| Name                       | Old Ver        | New Ver      | Note                                           |
|:---------------------------|:---------------|:-------------|:-----------------------------------------------|
| `prometheus`               | 3.11.2         | 3.11.3       |                                                |
| `alertmanager`             | 0.32.0         | 0.32.1       |                                                |
| `victoria-metrics`         | 1.140.0        | 1.142.0      |                                                |
| `victoria-metrics-cluster` | 1.140.0        | 1.142.0      | VictoriaMetrics companion package              |
| `vmutils`                  | 1.140.0        | 1.142.0      | VictoriaMetrics companion package              |
| `victoria-traces`          | 0.8.1          | 0.8.2        |                                                |
| `tigerbeetle`              | 0.17.1         | 0.17.2       |                                                |
| `loki`                     | 3.6.7          | 3.6.7        | Obsolete and kept frozen                       |
| `promtail`                 | 3.6.7          | 3.6.7        | Obsolete and kept frozen                       |
| `logcli`                   | 3.6.7          | 3.6.7        | Obsolete and kept frozen with Loki             |
| `hugo`                     | 0.160.1        | 0.161.1      |                                                |
| `seaweedfs`                | 4.21           | 4.22         |                                                |
| `rustfs`                   | 1.0.0-alpha.94 | 1.0.0-b1     | Prerelease line                                |
| `sabiql`                   | 1.11.0         | 1.11.1       |                                                |
| `timescaledb-tools`        | 0.18.2         | 0.19.0       | Rebuilt timescaledb-tune Linux binaries        |
| `agentsview`               | 0.25.0         | 0.26.0       |                                                |
| `claude`                   | 2.1.119        | 2.1.123      | Downloaded through the 8118 proxy and verified |
| `stalwart`                 | 0.16.0         | 0.16.2       |                                                |
| `opencode`                 | 1.14.24        | 1.14.30      |                                                |
| `uv`                       | 0.11.7         | 0.11.8       |                                                |
| `vip-manager`              | 4.0.0          | 4.2.0        | Direct-download metadata refresh               |
| `crush`                    | 0.62.1         | 0.64.0       | Direct-download metadata refresh               |
| `code`                     | 1.115.0        | 1.118.1      | Direct-download metadata refresh               |
| `pig`                      | 1.4.0          | 1.4.1        | Metadata only                                  |
{.wide .expand}




## 2026-04-25 {.update date="2026-04-25"}

| Name                   | Old Ver | New Ver | Note                                           |
|:-----------------------|:--------|:--------|:-----------------------------------------------|
| `grafana`              | 13.0.0  | 13.0.1  | Direct-download metadata refresh               |
| `vector`               | 0.54.0  | 0.55.0  | Direct-download metadata refresh               |
| `keepalived_exporter`  | 1.7.0   | 1.7.1   |                                                |
| `seaweedfs`            | 4.20    | 4.21    |                                                |
| `tigerbeetle`          | 0.17.0  | 0.17.1  |                                                |
| `agentsview`           | 0.22.2  | 0.25.0  |                                                |
| `claude`               | 2.1.114 | 2.1.119 | Downloaded through the 8118 proxy and verified |
| `codex`                | 0.121.0 | 0.125.0 |                                                |
| `stalwart`             | 0.15.5  | 0.16.0  |                                                |
| `opencode`             | 1.4.11  | 1.14.24 |                                                |
| `crush`                | 0.57.0  | 0.62.1  | Direct-download metadata refresh               |
| `rclone`               | 1.73.4  | 1.73.5  | Direct-download metadata refresh               |
| `code-server`          | 4.115.0 | 4.117.0 | Direct-download metadata refresh               |
{.wide .expand}




## 2026-04-19 {.update date="2026-04-19"}

| Name                         | Old Ver         | New Ver        | Note                                                             |
|:-----------------------------|:----------------|:---------------|:-----------------------------------------------------------------|
| `victoria-logs`              | 1.49.0          | 1.50.0         | base package                                                     |
| `vlagent`                    | 1.49.0          | 1.50.0         | VictoriaLogs companion package                                   |
| `vlogscli`                   | 1.49.0          | 1.50.0         | VictoriaLogs companion package                                   |
| `victoria-traces`            | 0.8.0           | 0.8.1          |                                                                  |
| `dblab`                      | 0.37.1          | 0.38.0         |                                                                  |
| `grafana-victoriametrics-ds` | 0.23.4          | 0.24.0         |                                                                  |
| `grafana-plugins`            | 12.3.0          | 13.0.0         | Noarch plugin bundle, manually curated                           |
| `garage`                     | 2.2.0           | 2.3.0          |                                                                  |
| `rustfs`                     | 1.0.0-alpha.93  | 1.0.0-alpha.94 |                                                                  |
| `claude`                     | 2.1.107         | 2.1.114        | Refactored to versioned templates and converged on latest stable |
| `codex`                      | 0.121.0-alpha.7 | 0.121.0        | Switched to the stable release and rebuilt                       |
| `genai-toolbox`              | 1.0.0           | 1.1.0          | Synced build artifacts from the genai-toolbox project            |
| `postgrest`                  | 14.9            | 14.10          |                                                                  |
| `opencode`                   | 1.4.3           | 1.4.11         | Switched to versioned cache and rebuilt                          |
| `uv`                         | 0.11.6          | 0.11.7         |                                                                  |
| `nodejs`                     | 24.14.1         | 24.15.0        | Stayed on the 24.x policy line                                   |
| `minio`                      | 20260325000000  | 20260417000000 | Direct-link metadata refresh; rebuilt from the pgsty fork        |
| `mcli`                       | 20260321000000  | 20260417000000 | Direct-link metadata refresh; rebuilt from the pgsty fork        |
| `sabiql`                     | 1.10.0          | 1.11.0         |                                                                  |
| `etcd`                       | 3.6.8           | 3.6.10         | Unified package version                                          |
| `pig`                        | 1.3.4           | 1.4.0          |                                                                  |
{.wide .expand}




## 2026-04-14 {.update date="2026-04-14"}

| Name                         | Old Ver        | New Ver         | Note                                                   |
|:-----------------------------|:---------------|:----------------|:-------------------------------------------------------|
| `prometheus`                 | 3.10.0         | 3.11.2          |                                                        |
| `alertmanager`               | 0.31.1         | 0.32.0          |                                                        |
| `node_exporter`              | 1.10.2         | 1.11.1          |                                                        |
| `mongodb_exporter`           | 0.49.0         | 0.50.0          |                                                        |
| `victoria-metrics`           | 1.138.0        | 1.140.0         |                                                        |
| `victoria-metrics-cluster`   | 1.138.0        | 1.140.0         | VictoriaMetrics companion package                      |
| `vmutils`                    | 1.138.0        | 1.140.0         | VictoriaMetrics companion package                      |
| `victoria-logs`              | 1.48.0         | 1.49.0          |                                                        |
| `vlagent`                    | 1.48.0         | 1.49.0          | VictoriaLogs companion package                         |
| `vlogscli`                   | 1.48.0         | 1.49.0          | VictoriaLogs companion package                         |
| `grafana`                    | 12.4.1         | 13.0.0          | Major release upgrade                                  |
| `duckdb`                     | 1.5.0          | 1.5.2           |                                                        |
| `dblab`                      | 0.34.3         | 0.37.1          |                                                        |
| `grafana-victoriametrics-ds` | 0.23.1         | 0.23.4          |                                                        |
| `grafana-infinity-ds`        | 3.7.4          | 3.8.0           |                                                        |
| `seaweedfs`                  | 4.17           | 4.20            |                                                        |
| `rustfs`                     | 1.0.0-alpha.89 | 1.0.0-alpha.93  | Switched to versioned release asset names              |
| `v2ray`                      | 5.47.0         | 5.48.0          |                                                        |
| `xray`                       | 26.2.6         | 26.3.27         |                                                        |
| `agentsview`                 | 0.15.0         | 0.22.2          |                                                        |
| `claude`                     | 2.1.81         | 2.1.107         | Rebuilt; Makefile now pulls from a versioned bucket    |
| `codex`                      | 0.116.0        | 0.121.0-alpha.7 | Prerelease chain upgrade; rebuilt                      |
| `maddy`                      | 0.8.2          | 0.9.3           |                                                        |
| `genai-toolbox`              | 0.27.0         | 1.0.0           | Metadata-only refresh; upstream renamed to mcp-toolbox |
| `npgsqlrest`                 | 3.11.1         | 3.12.0          |                                                        |
| `postgrest`                  | 14.7           | 14.9            |                                                        |
| `rainfrog`                   | 0.3.17         | 0.3.18          |                                                        |
| `sqlcmd`                     | 1.9.0          | 1.10.0          |                                                        |
| `opencode`                   | 1.2.27         | 1.4.3           | Rebuilt                                                |
| `uv`                         | 0.10.12        | 0.11.6          |                                                        |
| `golang`                     | 1.26.1         | 1.26.2          |                                                        |
| `nodejs`                     | 24.14.0        | 24.14.1         | Stayed on the 24.x policy line                         |
| `pgschema`                   | 1.7.4          | 1.9.0           |                                                        |
| `crush`                      | 0.51.2         | 0.57.0          |                                                        |
| `rclone`                     | 1.73.2         | 1.73.4          |                                                        |
| `code`                       | 1.112.0        | 1.115.0         |                                                        |
| `code-server`                | 4.112.0        | 4.115.0         |                                                        |
| `tigerbeetle`                | 0.16.77        | 0.17.0          |                                                        |
| `tigerfs`                    | 0.5.0          | 0.6.0           |                                                        |
| `sabiql`                     | 1.8.2          | 1.10.0          |                                                        |
| `hugo`                       | 0.158.0        | 0.160.1         |                                                        |
| `etcd`                       | 3.6.9          | 3.6.8           | Frozen at 3.6.8 and README corrected                   |
| `loki`                       | 3.6.7          | 3.6.7           | Deprecated and kept frozen                             |
| `promtail`                   | 3.6.7          | 3.6.7           | Deprecated and kept frozen                             |
| `pg_exporter`                | 1.2.1          | 1.2.2           | Direct-link metadata refresh                           |
| `pig`                        | 1.3.2          | 1.3.4           | Direct-link metadata refresh                           |
{.wide .expand}




## 2026-03-21 {.update date="2026-03-21"}

| Name                       | Old Ver        | New Ver        | Note |
|:---------------------------|:---------------|:---------------|:-----|
| `grafana`                  | 12.4.0         | 12.4.1         |      |
| `pgbackrest_exporter`      | 0.22.0         | 0.23.0         |      |
| `redis_exporter`           | 1.81.0         | 1.82.0         |      |
| `victoria-logs`            | 1.47.0         | 1.48.0         |      |
| `vlagent`                  | 1.47.0         | 1.48.0         |      |
| `vlogscli`                 | 1.47.0         | 1.48.0         |      |
| `victoria-traces`          | 0.7.1          | 0.8.0          |      |
| `duckdb`                   | 1.4.4          | 1.5.0          |      |
| `pg_timetable`             | 6.2.0          | 6.3.0          |      |
| `pgschema`                 | 1.4.2          | 1.7.4          |      |
| `pgstream`                 | -              | 1.0.1          | new  |
| `tigerbeetle`              | 0.16.75        | 0.16.77        |      |
| `grafana-victorialogs-ds`  | 0.26.2         | 0.26.3         |      |
| `grafana-infinity-ds`      | 3.7.3          | 3.7.4          |      |
| `caddy`                    | 2.11.1         | 2.11.2         |      |
| `npgsqlrest`               | 3.10.0         | 3.11.1         |      |
| `postgrest`                | 14.5           | 14.7           |      |
| `opencode`                 | 1.2.17         | 1.2.27         |      |
| `pev2`                     | 1.20.2         | 1.21.0         |      |
| `golang`                   | 1.26.0         | 1.26.1         |      |
| `vector`                   | 0.53.0         | 0.54.0         |      |
| `rclone`                   | 1.73.1         | 1.73.2         |      |
| `code-server`              | 4.109.5        | 4.112.0        |      |
| `code`                     | 1.109.4        | 1.112.0        |      |
| `seaweedfs`                | 4.15           | 4.17           |      |
| `uv`                       | 0.10.8         | 0.10.12        |      |
| `codex`                    | 0.110.0        | 0.116.0        |      |
| `v2ray`                    | 5.44.1         | 5.47.0         |      |
| `sabiql`                   | 1.6.2          | 1.8.2          |      |
| `sql-studio`               | -              | 0.1.51         | new  |
| `rainfrog`                 | -              | 0.3.17         | new  |
| `agentsview`               | 0.10.0         | 0.15.0         |      |
| `crush`                    | -              | 0.51.2         | new  |
| `tigerfs`                  | -              | 0.5.0          | new  |
| `victoria-metrics`         | 1.137.0        | 1.138.0        |      |
| `victoria-metrics-cluster` | 1.137.0        | 1.138.0        |      |
| `vmutils`                  | 1.137.0        | 1.138.0        |      |
| `hugo`                     | 0.157.0        | 0.158.0        |      |
| `rustfs`                   | 1.0.0-alpha.85 | 1.0.0-alpha.89 |      |
| `mysqld_exporter`          | 0.18.0         | 0.19.0         |      |
| `pg_exporter`              | 1.2.0          | 1.2.1          |      |
| `pig`                      | 1.3.1          | 1.3.2          |      |
| `minio`                    | 20260214       | 20260321000000 |      |
| `mcli`                     | 20260213       | 20260321000000 |      |
| `claude`                   | 2.1.68         | 2.1.81         |      |
| `ivroysql`                 | 5.1            | 5.3            |      |
{.wide .expand}




## 2026-03-05 {.update date="2026-03-05"}

| Name                         | Old Ver         | New Ver         | Note |
|:-----------------------------|:----------------|:----------------|:-----|
| `asciinema`                  | 3.1.0           | 3.2.0           |      |
| `grafana-infinity-ds`        | 3.7.2           | 3.7.3           |      |
| `victoria-metrics`           | 1.136.0         | 1.137.0         |      |
| `victoria-metrics-cluster`   | 1.136.0         | 1.137.0         |      |
| `vmutils`                    | 1.136.0         | 1.137.0         |      |
| `hugo`                       | 0.155.3         | 0.157.0         |      |
| `opencode`                   | 1.2.15          | 1.2.17          |      |
| `rustfs`                     | 1.0.0-alpha.83  | 1.0.0-alpha.85  |      |
| `seaweedfs`                  | 4.13            | 4.15            |      |
| `tigerbeetle`                | 0.16.74         | 0.16.75         |      |
| `uv`                         | 0.10.4          | 0.10.8          |      |
| `codex`                      | 0.105.0         | 0.110.0         |      |
| `claude`                     | 2.1.59          | 2.1.68          |      |
| `xray`                       | -               | 26.2.6          | new  |
| `gost`                       | -               | 2.12.0          | new  |
| `sabiql`                     | -               | 1.6.2           | new  |
| `agentsview`                 | -               | 0.10.0          | new  |
{.wide .expand}




## 2026-02-26 {.update date="2026-02-26"}

| Name                         | Old Ver | New Ver | Note |
|:-----------------------------|:--------|:--------|:-----|
| `grafana`                    | 12.3.3  | 12.4.0  |      |
| `prometheus`                 | 3.9.1   | 3.10.0  |      |
| `mongodb_exporter`           | 0.47.2  | 0.49.0  |      |
| `victoria-logs`              | 1.45.0  | 1.47.0  |      |
| `vlagent`                    | 1.45.0  | 1.47.0  |      |
| `vlogscli`                   | 1.45.0  | 1.47.0  |      |
| `tigerbeetle`                | 0.16.73 | 0.16.74 |      |
| `loki`                       | 3.6.6   | 3.6.7   |      |
| `promtail`                   | 3.6.6   | 3.6.7   |      |
| `logcli`                     | 3.6.6   | 3.6.7   |      |
| `grafana-victorialogs-ds`    | 0.25.0  | 0.26.2  |      |
| `grafana-victoriametrics-ds` | 0.22.0  | 0.23.1  |      |
| `grafana-infinity-ds`        | 3.7.1   | 3.7.2   |      |
| `caddy`                      | 2.10.2  | 2.11.1  |      |
| `npgsqlrest`                 | 3.8.0   | 3.10.0  |      |
| `opencode`                   | 1.2.10  | 1.2.15  |      |
| `nodejs`                     | 24.13.1 | 24.14.0 |      |
| `pev2`                       | 1.20.1  | 1.20.2  |      |
| `claude`                     | 2.1.45  | 2.1.59  |      |
| `codex`                      | 0.104.0 | 0.105.0 |      |
| `pig`                        | 1.2.0   | 1.3.0   |      |
{.wide .expand}




## 2026-02-22 {.update date="2026-02-22"}

| Name                       | Old Ver | New Ver | Note |
|:---------------------------|:--------|:--------|:-----|
| `victoria-metrics`         | 1.135.0 | 1.136.0 |      |
| `victoria-metrics-cluster` | 1.135.0 | 1.136.0 |      |
| `vmutils`                  | 1.135.0 | 1.136.0 |      |
| `loki`                     | 3.6.5   | 3.6.6   |      |
| `promtail`                 | 3.6.5   | 3.6.6   |      |
| `logcli`                   | 3.6.5   | 3.6.6   |      |
| `opencode`                 | 1.2.6   | 1.2.10  |      |
| `pig`                      | 1.1.2   | 1.2.0   |      |
| `stalwart`                 | -       | 0.15.5  | new  |
| `maddy`                    | -       | 0.8.2   | new  |
{.wide .expand}




## 2026-02-18 {.update date="2026-02-18"}

| Name                         | Old Ver        | New Ver        | Note |
|:-----------------------------|:---------------|:---------------|:-----|
| `grafana`                    | 12.3.2         | 12.3.3         |      |
| `grafana-victorialogs-ds`    | 0.24.1         | 0.25.0         |      |
| `grafana-victoriametrics-ds` | 0.21.0         | 0.22.0         |      |
| `grafana-infinity-ds`        | 3.7.0          | 3.7.1          |      |
| `redis_exporter`             | 1.80.2         | 1.81.0         |      |
| `etcd`                       | 3.6.7          | 3.6.8          |      |
| `dblab`                      | 0.34.2         | 0.34.3         |      |
| `tigerbeetle`                | 0.16.72        | 0.16.73        |      |
| `seaweedfs`                  | 4.09           | 4.13           |      |
| `rustfs`                     | 1.0.0-alpha.82 | 1.0.0-alpha.83 |      |
| `uv`                         | 0.10.0         | 0.10.4         |      |
| `kafka`                      | 4.1.1          | 4.2.0          |      |
| `npgsqlrest`                 | 3.7.0          | 3.8.0          |      |
| `postgrest`                  | 14.4           | 14.5           |      |
| `opencode`                   | 1.1.59         | 1.2.6          |      |
| `genai-toolbox`              | 0.25.0         | 0.27.0         |      |
| `claude`                     | 2.1.37         | 2.1.45         |      |
| `rclone`                     | 1.73.0         | 1.73.1         |      |
| `code-server`                | 4.108.2        | 4.109.2        |      |
| `code`                       | 1.109.2        | 1.109.4        |      |
{.wide .expand}




## 2026-02-12 {.update date="2026-02-12"}

| Name                  | Old Ver        | New Ver        | Note       |
|:----------------------|:---------------|:---------------|:-----------|
| `alertmanager`        | 0.31.0         | 0.31.1         |            |
| `tigerbeetle`         | 0.16.70        | 0.16.72        |            |
| `grafana-infinity-ds` | 3.7.0          | 3.7.1          |            |
| `nodejs`              | 24.13.0        | 24.13.1        |            |
| `opencode`            | 1.1.53         | 1.1.59         |            |
| `golang`              | 1.25.7         | 1.26.0         |            |
| `minio`               | 20251203120000 | 20260214120000 | pgsty fork |
| `pig`                 | 1.1.0          | 1.1.1          |            |
{.wide .expand}




## 2026-02-08 {.update date="2026-02-08"}

| Name                         | Old Ver        | New Ver        | Note |
|:-----------------------------|:---------------|:---------------|:-----|
| `alertmanager`               | 0.30.1         | 0.31.0         |      |
| `victoria-metrics`           | 1.134.0        | 1.135.0        |      |
| `victoria-metrics-cluster`   | 1.134.0        | 1.135.0        |      |
| `vmutils`                    | 1.134.0        | 1.135.0        |      |
| `victoria-logs`              | 1.43.1         | 1.45.0         |      |
| `vlagent`                    | 1.43.1         | 1.45.0         |      |
| `vlogscli`                   | 1.43.1         | 1.45.0         |      |
| `grafana-victorialogs-ds`    | 0.23.5         | 0.24.1         |      |
| `grafana-victoriametrics-ds` | 0.20.1         | 0.21.0         |      |
| `tigerbeetle`                | 0.16.68        | 0.16.70        |      |
| `loki`                       | 3.1.1          | 3.6.5          |      |
| `promtail`                   | 3.0.0          | 3.6.5          |      |
| `logcli`                     | 3.1.1          | 3.6.5          |      |
| `redis_exporter`             | 1.80.1         | 1.80.2         |      |
| `timescaledb-tools`          | 0.18.1         | 0.18.2         |      |
| `seaweedfs`                  | 4.06           | 4.09           |      |
| `rustfs`                     | 1.0.0-alpha.80 | 1.0.0-alpha.82 |      |
| `uv`                         | 0.9.26         | 0.10.0         |      |
| `garage`                     | 2.1.0          | 2.2.0          |      |
| `headscale`                  | 0.27.1         | 0.28.0         |      |
| `hugo`                       | 0.154.5        | 0.155.2        |      |
| `pev2`                       | 1.20.0         | 1.20.1         |      |
| `postgrest`                  | 14.3           | 14.4           |      |
| `npgsqlrest`                 | 3.4.7          | 3.7.0          |      |
| `opencode`                   | 1.1.34         | 1.1.53         |      |
| `golang`                     | 1.25.6         | 1.25.7         |      |
| `nodejs`                     | 24.12.0        | 24.13.0        |      |
| `claude`                     | 2.1.19         | 2.1.37         |      |
| `vector`                     | 0.52.0         | 0.53.0         |      |
| `code`                       | 1.108.0        | 1.109.0        |      |
| `code-server`                | 4.108.0        | 4.108.2        |      |
| `rclone`                     | 1.72.1         | 1.73.0         |      |
| `pg_exporter`                | 1.1.2          | 1.2.0          |      |
| `grafana`                    | 12.3.1         | 12.3.2         |      |
| `pig`                        | 1.0.0          | 1.1.0          |      |
| `cloudflared`                | 2026.1.1       | 2026.2.0       |      |
{.wide .expand}




## 2026-01-25 {.update date="2026-01-25"}

| Name                         | Old Ver | New Ver  | Note |
|:-----------------------------|:--------|:---------|:-----|
| `alertmanager`               | 0.30.0  | 0.30.1   |      |
| `victoria-metrics`           | 1.133.0 | 1.134.0  |      |
| `victoria-traces`            | 0.5.1   | 0.7.1    |      |
| `grafana-victorialogs-ds`    | 0.23.3  | 0.23.5   |      |
| `grafana-victoriametrics-ds` | 0.20.0  | 0.20.1   |      |
| `npgsqlrest`                 | 3.4.3   | 3.4.7    |      |
| `claude`                     | 2.1.9   | 2.1.19   |      |
| `opencode`                   | 1.1.23  | 1.1.34   |      |
| `caddy`                      | -       | 2.10.2   | new  |
| `hugo`                       | -       | 0.154.5  | new  |
| `cloudflared`                | -       | 2026.1.1 | new  |
| `headscale`                  | -       | 0.27.1   | new  |
| `pig`                        | 0.9.0   | 1.0.0    |      |
| `duckdb`                     | 1.4.3   | 1.4.4    |      |
{.wide .expand}




## 2026-01-16 {.update date="2026-01-16"}

| Name                         | Old Ver  | New Ver  | Note |
|:-----------------------------|:---------|:---------|:-----|
| `prometheus`                 | 3.8.1    | 3.9.1    |      |
| `victoria-metrics`           | 1.132.0  | 1.133.0  |      |
| `tigerbeetle`                | 0.16.65  | 0.16.68  |      |
| `kafka`                      | 4.0.0    | 4.1.1    |      |
| `grafana-victoriametrics-ds` | 0.19.7   | 0.20.0   |      |
| `grafana-victorialogs-ds`    | 0.23.2   | 0.23.3   |      |
| `grafana-infinity-ds`        | 3.6.0    | 3.7.0    |      |
| `uv`                         | 0.9.18   | 0.9.26   |      |
| `seaweedfs`                  | 4.01     | 4.06     |      |
| `rustfs`                     | alpha.71 | alpha.80 |      |
| `v2ray`                      | 5.28.0   | 5.44.1   |      |
| `sqlcmd`                     | 1.8.0    | 1.9.0    |      |
| `opencode`                   | 1.0.223  | 1.1.23   |      |
| `claude`                     | 2.1.1    | 2.1.9    |      |
| `golang`                     | 1.25.5   | 1.25.6   |      |
| `asciinema`                  | 3.0.1    | 3.1.0    |      |
| `code`                       | 1.107.0  | 1.108.0  |      |
| `code-server`                | 4.107.0  | 4.108.0  |      |
| `npgsqlrest`                 | 3.3.0    | 3.4.3    |      |
| `genai-toolbox`              | 0.24.0   | 0.25.0   |      |
| `pg_exporter`                | 1.1.1    | 1.1.2    |      |
| `pig`                        | 0.9.0    | 0.9.1    |      |
{.wide .expand}




## 2026-01-08 {.update date="2026-01-08"}

| Name            | Old Ver  | New Ver   | Note                         |
|-----------------|----------|-----------|------------------------------|
| `pg_exporter`   | `1.1.0`  | `1.1.1`   | new pg_timeline collector    |
| `npgsqlrest`    |          | `3.3.3`   | new                          |
| `postgrest`     |          | `14.3`    | new                          |
| `opencode`      |          | `1.0.223` | new                          |
| `code-server`   |          | `4.107.0` | new                          |
| `claude`        | `2.0.76` | `2.1.1`   | update                       |
| `genai-toolbox` | `0.23.0` | `0.24.0`  | removed broken oracle driver |
| `golang`        |          | `1.25.5`  | new                          |
| `nodejs`        |          | `24.12.0` | new                          |
{.wide .expand}




## 2025-12-25 {.update date="2025-12-25"}

| Name                        | Old Ver        | New Ver        | Note                       |
|-----------------------------|----------------|----------------|----------------------------|
| `pig`                       | `0.8.0`        | `0.9.0`        | routine update             |
| `etcd`                      | `3.6.6`        | `3.6.7`        | routine update             |
| `uv`                        | -              | `0.9.18`       | new python package manager |
| `ccm`                       | -              | `2.0.76`       | new claude code            |
| `asciinema`                 | -              | `3.0.1`        | new terminal recorder      |
| `ivorysql`                  | `5.0`          | `5.1`          |                            |
| `grafana`                   | `12.3.0`       | `12.3.1`       |                            |
| `vector`                    | `0.51.1`       | `0.52.0`       |                            |
| `prometheus`                | `3.8.0`        | `3.8.1`        |                            |
| `alertmanager`              | `0.29.0`       | `0.30.0`       |                            |
| `victoria-logs`             | `1.41.0`       | `1.43.1`       |                            |
| `pgbackrest_exporter`       | `0.21.0`       | `0.22.0`       |                            |
| `grafana-victorialogs-ds`   | `0.22.4`       | `0.23.2`       |                            |
{.wide .expand}




## 2025-12-16 {.update date="2025-12-16"}

| Name                | Old Ver          | New Ver          | Note     |
|---------------------|------------------|------------------|----------|
| `victoria-metrics`  | `1.131.0`        | `1.132.0`        |          |
| `victoria-logs`     | `1.40.0`         | `1.41.0`         |          |
| `blackbox_exporter` | `0.27.0`         | `0.28.0`         |          |
| `duckdb`            | `1.4.2`          | `1.4.3`          |          |
| `rclone`            | `1.72.0`         | `1.72.1`         |          |
| `pev2`              | `1.17.0`         | `1.19.0`         |          |
| `pg_exporter`       | `1.0.3`          | `1.1.0`          |          |
| `pig`               | `0.7.4`          | `0.8.0`          |          |
| `genai-toolbox`     | `0.22.0`         | `0.23.0`         |          |
| `minio`             | `20250907161309` | `20251203120000` | by pgsty |
{.wide .expand}




## 2025-12-04 {.update date="2025-12-04"}

| Name                        | Old Ver     | New Ver       | Note |
|-----------------------------|-------------|---------------|------|
| `rustfs`                    | -           | `1.0.0-a71`   | new  |
| `seaweedfs`                 | -           | `4.1.0`       | new  |
| `garage`                    | -           | `2.1.0`       | new  |
| `rclone`                    | `1.71.2`    | `1.72.0`      |      |
| `vector`                    | `0.51.0`    | `0.51.1`      |      |
| `prometheus`                | `3.7.3`     | `3.8.0`       |      |
| `victoria-metrics`          | `0.130.0`   | `0.131.0`     |      |
| `victoria-logs`             | `0.38.0`    | `0.40.0`      |      |
| `victoria-traces`           | -           | `0.5.1`       | new  |
| `grafana-victorialogs-ds`   | `0.22.1`    | `0.22.4`      |      |
| `redis_exporter`            | `1.80.0`    | `1.80.1`      |      |
| `mongodb_exporter`          | `0.47.1`    | `0.47.2`      |      |
| `genai-toolbox`             | `0.21.0`    | `0.22.0`      |      |
{.wide .expand}




## 2025-11-23 {.update date="2025-11-23"}

| Name                           | Old Ver     | New Ver     | Note                      |
|--------------------------------|-------------|-------------|---------------------------|
| `pgschema`                     | -           | `1.4.2`     | new                       |
| `pgflo`                        | -           | `0.0.15`    | new                       |
| `vector`                       | `0.51.0`    | `0.51.1`    | bug fix                   |
| `sealos`                       | `5.0.1`     | `5.1.1`     |                           |
| `etcd`                         | `3.6.5`     | `3.6.6`     |                           |
| `duckdb`                       | `1.4.1`     | `1.4.2`     |                           |
| `pg_exporter`                  | `1.0.2`     | `1.0.3`     |                           |
| `pig`                          | `0.7.1`     | `0.7.2`     |                           |
| `grafana`                      | `12.1.0`    | `12.3.0`    |                           |
| `pg_timetable`                 | `6.1.0`     | `6.2.0`     |                           |
| `genai-toolbox`                | `0.16.0`    | `0.21.0`    |                           |
| `timescaledb-tools`            | `0.18.0`    | `0.18.1`    | moved from PGSQL to INFRA |
| `timescaledb-event-streamer`   | `0.12.0`    | `0.20.0`    |                           |
| `tigerbeetle`                  | `0.16.60`   | `0.16.65`   |                           |
| `victoria-metrics`             | `1.129.1`   | `1.130.0`   |                           |
| `victoria-logs`                | `1.37.2`    | `1.38.0`    |                           |
| `grafana-victorialogs-ds`      | `0.21.4`    | `0.22.1`    |                           |
| `grafana-victoriametrics-ds`   | `0.19.6`    | `0.19.7`    |                           |
| `grafana-plugins`              | `12.0.0`    | `12.3.0`    |                           |
{.wide .expand}




## 2025-11-11 {.update date="2025-11-11"}

| Name                           | Old Ver     | New Ver     | Note                |
|--------------------------------|-------------|-------------|---------------------|
| `grafana`                      | `12.1.0`    | `12.2.1`    | download url change |
| `prometheus`                   | `3.6.0`     | `3.7.3`     |                     |
| `pushgateway`                  | `1.11.1`    | `1.11.2`    |                     |
| `alertmanager`                 | `0.28.1`    | `0.29.0`    |                     |
| `nginx_exporter`               | `1.5.0`     | `1.5.1`     |                     |
| `node_exporter`                | `1.9.1`     | `1.10.2`    |                     |
| `pgbackrest_exporter`          | `0.20.0`    | `0.21.0`    |                     |
| `redis_exporter`               | `1.77.0`    | `1.80.0`    |                     |
| `duckdb`                       | `1.4.0`     | `1.4.1`     |                     |
| `dblab`                        | `0.33.0`    | `0.34.2`    |                     |
| `pg_timetable`                 | `5.13.0`    | `6.1.0`     |                     |
| `vector`                       | `0.50.0`    | `0.51.0`    |                     |
| `rclone`                       | `1.71.1`    | `1.71.2`    |                     |
| `victoria-metrics`             | `1.126.0`   | `1.129.1`   |                     |
| `victoria-logs`                | `1.35.0`    | `1.37.2`    |                     |
| `grafana-victorialogs-ds`      | `0.21.0`    | `0.21.4`    |                     |
| `grafana-victoriametrics-ds`   | `0.19.4`    | `0.19.6`    |                     |
| `grafana-infinity-ds`          | `3.5.0`     | `3.6.0`     |                     |
| `genai-toolbox`                | `0.16.0`    | `0.18.0`    |                     |
| `pev2`                         | `1.16.0`    | `1.17.0`    |                     |
| `pig`                          | `0.6.2`     | `0.7.1`     |                     |
{.wide .expand}




## 2025-10-18 {.update date="2025-10-18"}

| Name                           | Old Ver          | New Ver          | Note |
|--------------------------------|------------------|------------------|------|
| `prometheus`                   | `3.5.0`          | `3.6.0`          |      |
| `nginx_exporter`               | `1.4.2`          | `1.5.0`          |      |
| `mysqld_exporter`              | `0.17.2`         | `0.18.0`         |      |
| `redis_exporter`               | `1.75.0`         | `1.77.0`         |      |
| `mongodb_exporter`             | `0.47.0`         | `0.47.1`         |      |
| `victoria-metrics`             | `1.121.0`        | `1.126.0`        |      |
| `victoria-logs`                | `1.25.1`         | `1.35.0`         |      |
| `duckdb`                       | `1.3.2`          | `1.4.0`          |      |
| `etcd`                         | `3.6.4`          | `3.6.5`          |      |
| `restic`                       | `0.18.0`         | `0.18.1`         |      |
| `tigerbeetle`                  | `0.16.54`        | `0.16.60`        |      |
| `grafana-victorialogs-ds`      | `0.19.3`         | `0.21.0`         |      |
| `grafana-victoriametrics-ds`   | `0.18.3`         | `0.19.4`         |      |
| `grafana-infinity-ds`          | `3.3.0`          | `3.5.0`          |      |
| `genai-toolbox`                | `0.9.0`          | `0.16.0`         |      |
| `grafana`                      | `12.1.0`         | `12.2.0`         |      |
| `vector`                       | `0.49.0`         | `0.50.0`         |      |
| `rclone`                       | `1.70.3`         | `1.71.1`         |      |
| `minio`                        | `20250723155402` | `20250907161309` |      |
| `mcli`                         | `20250721052808` | `20250813083541` |      |
{.wide .expand}




## 2025-08-15 {.update date="2025-08-15"}

| Name                           | Old Ver     | New Ver     | Note |
|--------------------------------|-------------|-------------|------|
| `grafana`                      | `12.0.0`    | `12.1.0`    |      |
| `pg_exporter`                  | `1.0.1`     | `1.0.2`     |      |
| `pig`                          | `0.6.0`     | `0.6.1`     |      |
| `vector`                       | `0.48.0`    | `0.49.0`    |      |
| `redis_exporter`               | `1.74.0`    | `1.75.0`    |      |
| `mongodb_exporter`             | `0.46.0`    | `0.47.0`    |      |
| `victoria-metrics`             | `1.121.0`   | `1.123.0`   |      |
| `victoria-logs`                | `1.25.0`    | `1.28.0`    |      |
| `grafana-victoriametrics-ds`   | `0.17.0`    | `0.18.3`    |      |
| `grafana-victorialogs-ds`      | `0.18.3`    | `0.19.3`    |      |
| `grafana-infinity-ds`          | `3.3.0`     | `3.4.1`     |      |
| `etcd`                         | `3.6.1`     | `3.6.4`     |      |
| `ferretdb`                     | `2.3.1`     | `2.5.0`     |      |
| `tigerbeetle`                  | `0.16.50`   | `0.16.54`   |      |
| `genai-toolbox`                | `0.9.0`     | `0.12.0`    |      |
{.wide .expand}




## 2025-07-24 {.update date="2025-07-24"}

| Name       | Old Ver | New Ver                | Note                       |
|------------|---------|------------------------|----------------------------|
| `ferretdb` | -       | `2.4.0`                | pair with documentdb 1.105 |
| `etcd`     | -       | `3.6.3`                |                            |
| `minio`    | -       | `20250723155402`       |                            |
| `mcli`     | -       | `20250721052808`       |                            |
| `ivorysql` | -       | `4.5-0ffca11-20250709` | fix libxcrypt dep issue    |
{.wide .expand}




## 2025-07-16 {.update date="2025-07-16"}

| Name                           | Old Ver     | New Ver     | Note                         |
|--------------------------------|-------------|-------------|------------------------------|
| `genai-toolbox`                | `0.8.0`     | `0.9.0`     | MCP toolbox for various DBMS |
| `victoria-metrics`             | `1.120.0`   | `1.121.0`   | split into various packages  |
| `victoria-logs`                | `1.24.0`    | `1.25.0`    | split into various packages  |
| `prometheus`                   | `3.4.2`     | `3.5.0`     |                              |
| `duckdb`                       | `1.3.1`     | `1.3.2`     |                              |
| `etcd`                         | `3.6.1`     | `3.6.2`     |                              |
| `tigerbeetle`                  | `0.16.48`   | `0.16.50`   |                              |
| `grafana-victoriametrics-ds`   | `0.16.0`    | `0.17.0`    |                              |
| `rclone`                       | `1.69.3`    | `1.70.3`    |                              |
| `pig`                          | `0.5.0`     | `0.6.0`     |                              |
| `pev2`                         | `1.15.0`    | `1.16.0`    |                              |
| `pg_exporter`                  | `1.0.0`     | `1.0.1`     |                              |
{.wide .expand}




## 2025-07-04 {.update date="2025-07-04"}

| Name                           | Old Ver     | New Ver     | Note |
|--------------------------------|-------------|-------------|------|
| `prometheus`                   | `3.4.1`     | `3.4.2`     |      |
| `grafana`                      | `12.0.1`    | `12.0.2`    |      |
| `vector`                       | `0.47.0`    | `0.48.0`    |      |
| `rclone`                       | `1.69.0`    | `1.70.2`    |      |
| `vip-manager`                  | `3.0.0`     | `4.0.0`     |      |
| `blackbox_exporter`            | `0.26.0`    | `0.27.0`    |      |
| `redis_exporter`               | `1.72.1`    | `1.74.0`    |      |
| `duckdb`                       | `1.3.0`     | `1.3.1`     |      |
| `etcd`                         | `3.6.0`     | `3.6.1`     |      |
| `ferretdb`                     | `2.2.0`     | `2.3.1`     |      |
| `dblab`                        | `0.32.0`    | `0.33.0`    |      |
| `tigerbeetle`                  | `0.16.41`   | `0.16.48`   |      |
| `grafana-victorialogs-ds`      | `0.16.3`    | `0.18.1`    |      |
| `grafana-victoriametrics-ds`   | `0.15.1`    | `0.16.0`    |      |
| `grafana-infinity-ds`          | `3.2.1`     | `3.3.0`     |      |
| `victoria-logs`                | `1.22.2`    | `1.24.0`    |      |
| `victoria-metrics`             | `1.117.1`   | `1.120.0`   |      |
{.wide .expand}




## 2025-06-01 {.update date="2025-06-01"}

| Name                        | Old Ver | New Ver     | Note |
|-----------------------------|---------|-------------|------|
| `grafana`                   | -       | `12.0.1`    |      |
| `prometheus`                | -       | `3.4.1`     |      |
| `keepalived_exporter`       | -       | `1.7.0`     |      |
| `redis_exporter`            | -       | `1.73.0`    |      |
| `victoria-metrics`          | -       | `1.118.0`   |      |
| `victoria-logs`             | -       | `1.23.1`    |      |
| `tigerbeetle`               | -       | `0.16.42`   |      |
| `grafana-victorialogs-ds`   | -       | `0.17.0`    |      |
| `grafana-infinity-ds`       | -       | `3.2.2`     |      |
{.wide .expand}




## 2025-05-22 {.update date="2025-05-22"}

| Name                           | Old Ver | New Ver          | Note                        |
|--------------------------------|---------|------------------|-----------------------------|
| `dblab`                        | -       | `0.32.0`         |                             |
| `prometheus`                   | -       | `3.4.0`          |                             |
| `duckdb`                       | -       | `1.3.0`          |                             |
| `etcd`                         | -       | `3.6.0`          |                             |
| `pg_exporter`                  | -       | `1.0.0`          |                             |
| `ferretdb`                     | -       | `2.2.0`          |                             |
| `rclone`                       | -       | `1.69.3`         |                             |
| `minio`                        | -       | `20250422221226` | last version with admin GUI |
| `mcli`                         | -       | `20250416181326` |                             |
| `nginx_exporter`               | -       | `1.4.2`          |                             |
| `keepalived_exporter`          | -       | `1.6.2`          |                             |
| `pgbackrest_exporter`          | -       | `0.20.0`         |                             |
| `redis_exporter`               | -       | `1.27.1`         |                             |
| `victoria-metrics`             | -       | `1.117.1`        |                             |
| `victoria-logs`                | -       | `1.22.2`         |                             |
| `pg_timetable`                 | -       | `5.13.0`         |                             |
| `tigerbeetle`                  | -       | `0.16.41`        |                             |
| `pev2`                         | -       | `1.15.0`         |                             |
| `grafana`                      | -       | `12.0.0`         |                             |
| `grafana-victorialogs-ds`      | -       | `0.16.3`         |                             |
| `grafana-victoriametrics-ds`   | -       | `0.15.1`         |                             |
| `grafana-infinity-ds`          | -       | `3.2.1`          |                             |
| `grafana-plugins`              | -       | `12.0.0`         |                             |
{.wide .expand}




## 2025-04-23 {.update date="2025-04-23"}

| Name                  | Old Ver | New Ver          | Note |
|-----------------------|---------|------------------|------|
| `mtail`               | -       | `3.0.8`          | new  |
| `pig`                 | -       | `0.4.0`          |      |
| `pg_exporter`         | -       | `0.9.0`          |      |
| `prometheus`          | -       | `3.3.0`          |      |
| `pushgateway`         | -       | `1.11.1`         |      |
| `keepalived_exporter` | -       | `1.6.0`          |      |
| `redis_exporter`      | -       | `1.70.0`         |      |
| `victoria-metrics`    | -       | `1.115.0`        |      |
| `victoria-logs`       | -       | `1.20.0`         |      |
| `duckdb`              | -       | `1.2.2`          |      |
| `pg_timetable`        | -       | `5.12.0`         |      |
| `vector`              | -       | `0.46.1`         |      |
| `minio`               | -       | `20250422221226` |      |
| `mcli`                | -       | `20250416181326` |      |
{.wide .expand}




## 2025-04-05 {.update date="2025-04-05"}

| Name               | Old Ver | New Ver          | Note |
|--------------------|---------|------------------|------|
| `pig`              | -       | `0.3.4`          |      |
| `etcd`             | -       | `3.5.21`         |      |
| `restic`           | -       | `0.18.0`         |      |
| `ferretdb`         | -       | `2.1.0`          |      |
| `tigerbeetle`      | -       | `0.16.34`        |      |
| `pg_exporter`      | -       | `0.8.1`          |      |
| `node_exporter`    | -       | `1.9.1`          |      |
| `grafana`          | -       | `11.6.0`         |      |
| `zfs_exporter`     | -       | `3.8.1`          |      |
| `mongodb_exporter` | -       | `0.44.0`         |      |
| `victoria-metrics` | -       | `1.114.0`        |      |
| `minio`            | -       | `20250403145628` |      |
| `mcli`             | -       | `20250403170756` |      |
{.wide .expand}




## 2025-03-23 {.update date="2025-03-23"}

| Name                  | Old Ver | New Ver   | Note    |
|-----------------------|---------|-----------|---------|
| `etcd`                | -       | `3.5.20`  |         |
| `pgbackrest_exporter` | -       | `0.19.0`  | rebuilt |
| `victoria-logs`       | -       | `1.17.0`  |         |
| `vlogscli`            | -       | `1.17.0`  |         |
{.wide .expand}




## 2025-03-17 {.update date="2025-03-17"}

| Name                           | Old Ver | New Ver   | Note |
|--------------------------------|---------|-----------|------|
| `kafka`                        | -       | `4.0.0`   |      |
| `prometheus`                   | -       | `3.2.1`   |      |
| `alertmanager`                 | -       | `0.28.1`  |      |
| `blackbox_exporter`            | -       | `0.26.0`  |      |
| `node_exporter`                | -       | `1.9.0`   |      |
| `mysqld_exporter`              | -       | `0.17.2`  |      |
| `kafka_exporter`               | -       | `1.9.0`   |      |
| `redis_exporter`               | -       | `1.69.0`  |      |
| `duckdb`                       | -       | `1.2.1`   |      |
| `etcd`                         | -       | `3.5.19`  |      |
| `ferretdb`                     | -       | `2.0.0`   |      |
| `tigerbeetle`                  | -       | `0.16.31` |      |
| `vector`                       | -       | `0.45.0`  |      |
| `victoria-metrics`             | -       | `1.114.0` |      |
| `victoria-logs`                | -       | `1.16.0`  |      |
| `rclone`                       | -       | `1.69.1`  |      |
| `pev2`                         | -       | `1.14.0`  |      |
| `grafana-victorialogs-ds`      | -       | `0.16.0`  |      |
| `grafana-victoriametrics-ds`   | -       | `0.14.0`  |      |
| `grafana-infinity-ds`          | -       | `3.0.0`   |      |
| `timescaledb-event-streamer`   | -       | `0.12.0`  | new  |
| `restic`                       | -       | `0.17.3`  | new  |
| `juicefs`                      | -       | `1.2.3`   | new  |
{.wide .expand}




## 2025-02-12 {.update date="2025-02-12"}

| Name                  | Old Ver          | New Ver          | Note |
|-----------------------|------------------|------------------|------|
| `pushgateway`         | `1.10.0`         | `1.11.0`         |      |
| `alertmanager`        | `0.27.0`         | `0.28.0`         |      |
| `nginx_exporter`      | `1.4.0`          | `1.4.1`          |      |
| `pgbackrest_exporter` | `0.18.0`         | `0.19.0`         |      |
| `redis_exporter`      | `1.66.0`         | `1.67.0`         |      |
| `mongodb_exporter`    | `0.43.0`         | `0.43.1`         |      |
| `victoria-metrics`    | `1.107.0`        | `1.111.0`        |      |
| `victoria-logs`       | `1.3.2`          | `1.9.1`          |      |
| `duckdb`              | `1.1.3`          | `1.2.0`          |      |
| `etcd`                | `3.5.17`         | `3.5.18`         |      |
| `pg_timetable`        | `5.10.0`         | `5.11.0`         |      |
| `ferretdb`            | `1.24.0`         | `2.0.0`          |      |
| `tigerbeetle`         | `0.16.13`        | `0.16.27`        |      |
| `grafana`             | `11.4.0`         | `11.5.1`         |      |
| `vector`              | `0.43.1`         | `0.44.0`         |      |
| `minio`               | `20241218131544` | `20250207232109` |      |
| `mcli`                | `20241121172154` | `20250208191421` |      |
| `rclone`              | `1.68.2`         | `1.69.0`         |      |
{.wide .expand}




## 2024-11-19 {.update date="2024-11-19"}

| Name                  | Old Ver   | New Ver   | Note |
|-----------------------|-----------|-----------|------|
| `prometheus`          | `2.54.0`  | `3.0.0`   |      |
| `victoria-metrics`    | `1.102.1` | `1.106.1` |      |
| `victoria-logs`       | `0.28.0`  | `1.0.0`   |      |
| `mysqld_exporter`     | `0.15.1`  | `0.16.0`  |      |
| `redis_exporter`      | `1.62.0`  | `1.66.0`  |      |
| `mongodb_exporter`    | `0.41.2`  | `0.42.0`  |      |
| `keepalived_exporter` | `1.3.3`   | `1.4.0`   |      |
| `duckdb`              | `1.1.2`   | `1.1.3`   |      |
| `etcd`                | `3.5.16`  | `3.5.17`  |      |
| `tigerbeetle`         | `16.8`    | `0.16.13` |      |
| `grafana`             | -         | `11.3.0`  |      |
| `vector`              | -         | `0.42.0`  |      |
{.wide .expand}
