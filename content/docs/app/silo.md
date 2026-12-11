---
title: "Silo: S3 Object Storage"
aliases: [/docs/app/minio/]
weight: 615
description: Deploy standalone Silo object storage with Docker Compose, providing an S3 API and web console.
module: [SOFTWARE]
categories: [Reference]
---

`app/silo/` contains the Docker Compose files for a single Silo host. Pigsty v4.7.0 retires its `conf/app/silo.yml` inventory. Use the [MINIO module](/docs/minio/) for a shared backup repository, bucket and user provisioning, TLS, monitoring, or a multi-node cluster.

## Run Compose Directly

On a host with Docker Compose installed:

```bash
cd ~/pigsty/app/silo
vi .env
make up
make health
```

| Parameter | Default | Purpose |
|:----------|:--------|:--------|
| `SILO_IMAGE` | `docker.io/pgsty/silo:latest` | Application image; pin a tag or digest as needed |
| `SILO_ROOT_USER` | `siloadmin` | Root user; change before deployment |
| `SILO_ROOT_PASSWORD` | `S3User.Silo` | Root password; change before deployment |
| `SILO_DATA` | `/data/silo` | Persistent object directory on the host |
| `SILO_PORT` | `9000` | S3 API host port |
| `SILO_CONSOLE_PORT` | `9001` | Console host port |
| `SILO_BROWSER_REDIRECT_URL` | Empty string | Full external console URL |

When accessing the console through a non-default port or reverse proxy, set `SILO_BROWSER_REDIRECT_URL`, for example `https://silo.example.com` or `http://silo.example.com:19001`. The container cannot infer the external hostname and published port.

The APP exposes `SILO_*` settings; Compose maps credentials to compatible `MINIO_ROOT_*` container variables. When sharing a host with the native MINIO module, use separate data directories and ports.

## Operations and Data

```bash
make view     # show access endpoints
make log      # view logs
make info     # inspect container status
make health   # check S3 readiness and the console HTTP endpoint
make stop     # stop the service
make clean    # remove containers, retaining host data
make pull     # pull the configured image
make save     # save the image to /tmp/docker/silo.tgz
make load     # load the cached image
```

Objects reside in `SILO_DATA` and need separate backups; recreating a container is not a data backup. Before migrating from `app/minio`, preserve the original data and configuration, prepare the new deployment, and verify object reads and writes. Never run two services against the same data directory.
