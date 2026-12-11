---
title: app/silo
weight: 875
description: Deploy Silo with Docker Compose or the MINIO module
icon: fa-solid fa-box-archive
categories: [Reference]
---

Pigsty v4.7.0 removes the `app/silo` template from `configure`. For a single Docker host, use the [Silo Compose application](/docs/app/silo/). For a Pigsty-managed cluster, backup repository, and monitoring, use the [MINIO module](/docs/minio/) and the [`demo/minio` inventory](/docs/conf/minio/).

The [archived inventory](https://github.com/pgsty/pigsty/blob/d71d9de86bf63aa4aa2886baeb542af66dbdfba6/conf/app/silo.yml) is available for existing deployments.
