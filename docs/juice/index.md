# Module: JUICE

> Use JuiceFS distributed filesystem with PostgreSQL metadata to provide shared POSIX storage.

---

LLMS index: [llms.txt](/llms.txt)

---

[JuiceFS](https://juicefs.com/) is a high-performance, POSIX-compatible distributed filesystem. It can mount object storage or databases as a local filesystem.

The `JUICE` module depends on [`NODE`](/docs/node/) for infrastructure and the package repository. It typically uses [`PGSQL`](/docs/pgsql/) as the metadata engine.

File data can reside in a PostgreSQL `jfs_blob` table. It can also reside in Silo or S3-compatible object storage from the [`MINIO`](/docs/minio/) module. Monitoring uses VictoriaMetrics from [`INFRA`](/docs/infra/).

```mermaid
flowchart LR
    subgraph Client["App/User"]
        app["POSIX Access"]
    end

    subgraph JUICE["JUICE"]
        jfs["JuiceFS Mount"]
    end

    subgraph PGSQL["PGSQL"]
        meta["Metadata DB"]
        blob["Data DB / jfs_blob (optional)"]
    end

    subgraph Object["Object Storage (optional)"]
        s3["Silo / S3"]
    end

    subgraph INFRA["INFRA (optional)"]
        vm["VictoriaMetrics"]
    end

    app --> jfs
    jfs --> meta
    jfs -.->|alternative data backend| blob
    jfs -.->|alternative data backend| s3
    jfs -->|/metrics| vm

    style JUICE fill:#5B9CD5,stroke:#4178a8,color:#fff
    style PGSQL fill:#3E668F,stroke:#2d4a66,color:#fff
    style Object fill:#FCDB72,stroke:#d4b85e,color:#333
    style INFRA fill:#999,stroke:#666,color:#fff
```

--------

## Features

- **PostgreSQL metadata**: Metadata stored in PostgreSQL for easy management and backup
- **Multi-instance**: One node can mount multiple independent filesystem instances
- **Multiple data backends**: PostgreSQL, Silo/MinIO, S3, and more. Metadata and file data remain separate roles.
- **Monitoring integration**: Each instance exposes a Prometheus / Victoria-format metrics port
- **Simple config**: Describe instances with the [**`juice_instances`**](/docs/juice/param/#juice_instances) dict

--------

## Quick Start

Minimal config example (single instance):

```yaml
juice_instances:
  jfs:
    path: /fs
    meta: postgres://dbuser_meta:DBUser.Meta@10.10.10.10:5432/meta
    data: --storage postgres --bucket 10.10.10.10:5432/meta --access-key dbuser_meta --secret-key DBUser.Meta
    port: 9567
```

Deploy:

```bash
./juice.yml -l <host>
```

Supports Ansible 2.9+ controllers (and EL 8+ targets on Enterprise Linux). The playbook skips hosts where `juice_instances` is undefined, `null`, or an empty dict, and hosts without a matching instance when `-e fsname=<name>` is set. Instance names are JuiceFS volume names: 3–63 lowercase letters, digits, or hyphens, with no leading or trailing hyphen. See [**Configuration Validation**](/docs/juice/config/#configuration-validation).

---

Section pages:

- [Configuration](/docs/juice/config/): JUICE module configuration, instance definition, storage backends, and mount options.
- [Parameters](/docs/juice/param/): JUICE module parameters (2 total).
- [Playbook](/docs/juice/playbook/): JUICE module playbook guide.
- [Administration](/docs/juice/admin/): JUICE module operations and troubleshooting guide.
- [Monitoring](/docs/juice/monitor/): JUICE module monitoring and metrics.
- [FAQ](/docs/juice/faq/): JUICE module frequently asked questions.
