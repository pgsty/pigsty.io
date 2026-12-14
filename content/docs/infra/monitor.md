---
title: Monitoring
description: How to perform self-monitoring of infrastructure in Pigsty?
weight: 3050
icon: fa-solid fa-binoculars
categories: [Reference]
---


This document describes monitoring dashboards and alert rules for the INFRA module in Pigsty.


----------------

## Dashboards

The current [`files/grafana/infra`](https://github.com/pgsty/pigsty/tree/main/files/grafana/infra) directory contains **12 dashboards**. The table also includes **Pigsty Home** from the root directory. See [Monitoring System](/docs/concept/monitor/) for overall dashboard and rule counts, and [Metrics](/docs/infra/metric/) for endpoints and labels.

| Dashboard | Description |
|:-----|:-----|
| [Pigsty Home](https://demo.pigsty.cc/ui/d/pigsty) | Pigsty monitoring system homepage |
| [INFRA Overview](https://demo.pigsty.cc/ui/d/infra-overview) | Pigsty infrastructure self-monitoring overview |
| [Nginx Instance](https://demo.pigsty.cc/ui/d/nginx-instance) | Nginx metrics and logs |
| [Grafana Instance](https://demo.pigsty.cc/ui/d/grafana-instance) | Grafana metrics and logs |
| [VictoriaMetrics Instance (definition)](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/vmetrics-instance.json) | VictoriaMetrics scraping/query status |
| [VMAlert Instance (definition)](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/vmalert-instance.json) | Alert rule execution status |
| [Alertmanager Instance (definition)](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/alertmanager-instance.json) | Alert aggregation and notifications |
| [VictoriaLogs Instance (definition)](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/vlogs-instance.json) | Log ingestion, querying, and indexing |
| [Logs Instance (definition)](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/logs-instance.json) | View log information on a single node |
| [VictoriaTraces Instance (definition)](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/vtraces-instance.json) | Trace storage and querying |
| [Inventory CMDB (definition)](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/inventory-cmdb.json) | Browse PostgreSQL clusters, instances, services, and databases plus Redis clusters, instances, and nodes from CMDB views |
| [ETCD Overview](https://demo.pigsty.cc/ui/d/etcd-overview) | etcd cluster monitoring |
| [Vault Overview](https://demo.pigsty.cc/ui/d/vault-overview) | Vault (OpenBao) secrets cluster monitoring |
{.wide .expand}

On Pigsty Home, a dark red tile under `Instances` indicates a failed check. PostgreSQL and Node checks are independent even on the same host. Select a tile to open its instance dashboard.

On Pigsty Home and INFRA Overview, the `Firing` and `Pending` counts reflect the end of the selected time range. The list groups alerts still firing at that point by name and severity. Use the history chart to find alerts that have already resolved.

- **Nginx Instance** measures uptime from the start of the Nginx exporter. The `stub_status` endpoint does not report the Nginx start time.
- **Grafana Instance** groups `queryData` request rates, mean duration, and mean request size by data source plugin. One request can batch multiple queries.
- **VictoriaLogs and VictoriaTraces** include metadata requests under `/select/` in their request rates. Concurrent queries count only running queries. A single trace request may carry several spans, so check both insert requests and ingested spans per second.

----------------

## Alert Rules

Pigsty provides the following two alert rules for the INFRA module:

| Alert | Severity | For | Condition | Description |
|---|:---:|:---:|---|---|
| `InfraDown` | CRIT | 1m | `infra_up < 1` | Infrastructure scrape target unavailable |
| `AgentDown` | CRIT | 1m | `agent_up < 1` | Agent scrape target unavailable |
{.full-width}

`InfraDown` identifies the target by `ins` and `instance` in the `infra` job. `AgentDown` covers the targets selected by [the `agent_up` exclusion list](/docs/infra/metric#current-recording-rules). Check the scrape job’s `job` label as well.

You can modify or add new infrastructure alert rules in [`files/victoria/rules/infra.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/infra.yml).


### Alert Rule Configuration

```yaml
- name: infra-alert
  rules:


    #==============================================================#
    #                       Infra Aliveness                        #
    #==============================================================#
    # infrastructure target down for 1m
    - alert: InfraDown
      expr: infra_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: "CRIT InfraDown {{ $labels.ins }}@{{ $labels.instance }}"
        description: |
          infra_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1

    #==============================================================#
    #                       Agent Aliveness                        #
    #==============================================================#

    # agent_up selects scrape targets outside the dedicated jobs listed above
    - alert: AgentDown
      expr: agent_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: 'CRIT AgentDown {{ $labels.ins }}@{{ $labels.instance }}'
        description: |
          agent_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1
```


### Update and reload rules

After editing `files/victoria/rules/*.yml` on the control node, review the targets and tasks, then distribute the rules.

```bash
./infra.yml -i pigsty.yml -l infra -t vmetrics_config --list-hosts --list-tasks
./infra.yml -i pigsty.yml -l infra -t vmetrics_config
```

`vmetrics_config` updates the VictoriaMetrics configuration, scripts, and rule files in `/infra/rules/`. The `vmalert_config` tag renders the VMAlert unit and environment file only. If you deleted or renamed a source file, check each node for leftover `.yml` files.

On each INFRA node running VMAlert, validate the rules, reload the service after validation succeeds, and inspect the loaded rules. The example uses the default port.

```bash
sudo -u victoria /usr/bin/vmalert -dryRun -rule='/infra/rules/*.yml' &&
  sudo systemctl reload vmalert
curl -fsS http://127.0.0.1:8880/api/v1/rules |
  jq '[.data.groups[].rules[]] | {total: length, unhealthy: [.[] | select(.health != "ok") | .name]}'
```

Wait for an evaluation cycle, confirm your changes are active, and check that `unhealthy` is empty. The default set contains **872** rules, with **791** recording rules and **81** alerting rules. Custom rules change the total.
