---
title: app/silo
weight: 875
description: The v4.6.0 Silo inventory and deployment options in v4.7
icon: fa-solid fa-box-archive
categories: [Reference]
---

Pigsty v4.7 removes the `app/silo` template from `configure`. For a single Docker host, use the [Silo Compose application](/docs/app/silo/). For a Pigsty-managed cluster, backup repository, and monitoring, use the [MINIO module](/docs/minio/) and the [`demo/minio` inventory](/docs/conf/minio/).

The [original v4.6.0 inventory](https://github.com/pgsty/pigsty/blob/v4.6.0/conf/app/silo.yml) is available for existing deployments.
