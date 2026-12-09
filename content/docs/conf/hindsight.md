---
title: app/hindsight
weight: 890
description: Deploy the Hindsight AI long-term memory service with Pigsty-managed PostgreSQL
icon: fa-solid fa-brain
categories: [Reference]
---

The `app/hindsight` template deploys Hindsight.

In the 2026-11-30 amd64 startup check, `latest` resolved to Hindsight `1.3.0`, with external PG18.7 and the LLM provider set to `none`. `make health` uses the container’s Python runtime to probe both API readiness and the UI proxy.
It replaces the built-in development database with external PostgreSQL managed by Pigsty.

For details, see: **[Hindsight Deployment Tutorial](/docs/app/hindsight/)**


--------

## Overview

- Config Name: `app/hindsight`
- Node Count: Single node
- Description: Deploy the Hindsight all-in-one container, create an external PostgreSQL database, and configure UI/API entrypoints
- OS Distro: `el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- OS Arch: `x86_64`, `aarch64`
- Related: [`meta`](/docs/conf/meta/)

Usage:

```bash
./configure -c app/hindsight [-i <primary_ip>]
```


--------

## Content

Source: [`pigsty/conf/app/hindsight.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/hindsight.yml)

{{< include file="yaml/app/hindsight.yml" code=true lang="yaml" >}}


--------

## Explanation

The `app/hindsight` template deploys by default:

- Hindsight container: `ghcr.io/vectorize-io/hindsight:latest`
- UI port: `9999`
- API port: `8888`
- PostgreSQL database: `hindsight`
- Default vector extension: `vector`; also creates `pg_trgm` in `public`
- Persists models in the `hindsight-cache` named volume, with `HF_HUB_OFFLINE=1` by default
- Nginx entrypoints: `hs.pigsty` -> `9999`, `hs-api.pigsty` -> `8888`

**Access**:

```bash
http://hs.pigsty
http://hs-api.pigsty
http://<IP>:9999
http://<IP>:8888
```

With the default `HINDSIGHT_API_LLM_PROVIDER=none`, Hindsight can retain text and recall it using local models. Fact extraction and reflection require a real LLM backend. To use an uncached Hugging Face model, set `HF_HUB_OFFLINE=0` and provide outbound network access.
