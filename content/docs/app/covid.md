---
title: WHO COVID-19 Pandemic Dashboard
date: 2022-01-18
weight: 680
description: Visualize World Health Organization COVID-19 data in PostgreSQL and Grafana
module: [APP]
categories: [Reference]
---


The `covid` example in the `pigsty-app` repository uses PostgreSQL and Grafana to visualize World Health Organization pandemic data.

Browse COVID-19 infections and deaths by country and region, and view global pandemic trends.



-----------

## Overview

GitHub Repository: [https://github.com/Vonng/pigsty-app/tree/master/covid](https://github.com/Vonng/pigsty-app/tree/master/covid)

[Grafana dashboard definition](https://github.com/Vonng/pigsty-app/blob/master/covid/ui/covid/covid-overview.json)

[![COVID-19 analytics dashboard](/img/docs/app/covid.jpg)](https://github.com/Vonng/pigsty-app/blob/master/covid/ui/covid/covid-overview.json)


-----------

## Installation

On the admin node, fetch the example repository linked above, enter its `covid/` directory, and run `make`.

```bash
make            # Complete all configuration
```

Other sub-tasks:

```bash
make reload     # download latest data and pour it again
make ui         # install grafana dashboards
make sql        # install database schemas
make download   # download latest data
make load       # load downloaded data into database
make reload     # download latest data and pour it into database
```
