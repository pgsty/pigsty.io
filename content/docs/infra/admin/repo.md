---
title: Software Repository
weight: 3104
description: Create and maintain Pigsty local RPM/APT repositories with SOW, including completion markers, ModuleMD, and forced rebuild semantics.
icon: fa-solid fa-box-archive
categories: [Task]
---


Pigsty's REPO role downloads required packages and creates a local YUM/APT repository under `/www/pigsty`. Nginx can serve this repository.

The current package candidate is **SOW 0.3.0**. SOW generates metadata for both repository types. The source no longer calls `createrepo_c`, `modifyrepo_c`, or `dpkg-scanpackages` separately.


----------------

## Quick Start

Add packages to [`repo_packages`](/docs/infra/param#repo_packages) or [`repo_extra_packages`](/docs/infra/param#repo_extra_packages), then run:

```bash
./infra.yml -t repo         # Check /www/pigsty/repo_complete; build if absent, reuse if present
./node.yml -t node_repo     # Refresh repository definitions and caches on each node
```

Running `-t repo` executes `repo_check` first to test `/www/pigsty/repo_complete` and skips building when it exists. Invoking `-t repo_build` directly bypasses `repo_check` and always builds whenever `repo_enabled: true`; passing `-e repo_build=true` forces a build even with `repo_check` or when `repo_enabled: false`:

```bash
./infra.yml -t repo_build -e repo_build=true
```

To rebuild metadata for packages already present without downloading new ones:

```bash
./infra.yml -t repo_create
```


----------------

## SOW Prerequisites

Both `repo_create` and `cache_create` require `sow` on the target node. A fresh online build automatically adds `infra` to the effective [`repo_modules`](/docs/infra/param#repo_modules) list. It installs SOW from the Pigsty INFRA upstream repository.

Offline bundles and local repositories created before this change may not contain SOW. Before you rebuild from old media, refresh the bundle or local repository. Alternatively, install the current SOW 0.3.0 candidate from Pigsty INFRA. Do not assume that older environments can still fall back to `createrepo_c`.

On a fresh installation, the role checks whether `/www` exists. If absent, it creates `/data/nginx` and points `/www` to it. It preserves existing directories and symlinks.


----------------

## Build Flow

| Task | Purpose |
|:---|:---|
| `repo_check` | Check `repo_complete` to determine whether the local repository is complete |
| `repo_prepare` | Configure and use an existing repository |
| `repo_dir` | Create `/www/pigsty` and ACME directories |
| `repo_upstream` | Back up and add upstream YUM or APT definitions |
| `repo_url_pkg` | Download packages from direct URLs |
| `repo_cache` | Run `yum makecache` or `apt update` |
| `repo_boot_pkg` | Install `sow` and the RPM platform's `dnf-utils` / `yum-utils` |
| `repo_pkg` | Download packages and dependencies |
| `repo_create` | Run SOW to clean and atomically publish repository metadata |
| `repo_use` | Write the local Pigsty repository definition on the current host |
| `repo_nginx` | Start a temporary Nginx when no service is already running |
{.full-width .wide .expand}

The command executed by `repo_create` is:

```bash
sow create --pigsty --timeout 10m -- /www/pigsty
```

`--pigsty` removes unneeded packages and packages likely to cause conflicts. It atomically publishes the result only after all metadata is complete. A typical layout is:

```text
/www/pigsty/
├── *.rpm / *.deb
├── repodata/            # RPM repository
├── Packages             # APT repository
├── Packages.gz
└── repo_complete        # SHA-256 manifest and completion marker
```

`repo_complete` contains SHA-256 checksums. Do not treat it as an empty marker. Its presence means SOW completed publication of local repository metadata. It does not prove that remote mirrors, signed repositories, or offline bundles have been synchronized.

### Verify the repository from a target node

Check the package files, the generated index and access from the target node. On a node using the local repository, request the index for its distribution. Replace the default admin address and repository name below as needed.

```bash
repo=http://10.10.10.10/pigsty
# RPM
curl -fsS -o /dev/null -w '%{http_code}\n' "$repo/repodata/repomd.xml"
# APT
curl -fsS -o /dev/null -w '%{http_code}\n' "$repo/Packages.gz"
```

- **403**. On the repository server, inspect each component with `namei -l /www/pigsty/repodata/repomd.xml` or `namei -l /www/pigsty/Packages.gz`. Follow the `/www` symlink to its target. The Nginx worker needs search permission on every directory and read permission on the file. Check the Nginx error log and SELinux contexts. `bootstrap` creates a new `/data/nginx` with mode `0755` and preserves permissions on existing directories.
- **404**. Compare `repo_home` and `repo_name` with the URL on the node. Confirm the requested index exists.
- **200 with missing packages**. Refresh the cache on the target node and check its OS, architecture and enabled repositories. If a package is absent, review `repo_modules`, `repo_packages` and `repo_extra_packages`. The default package set needs the `pgsql` repository even for standalone [VAULT](/docs/conf/vault/), [object storage](/docs/conf/minio/) or [MySQL](/docs/conf/mysql84/) deployments. If `repo_complete` already exists, force a rebuild as described above to fetch newly requested packages.


----------------

## DNF Module Streams

Pigsty no longer fabricates `modules.yaml` / ModuleMD metadata for the aggregated local repository. System upstream repositories retain native DNF module filtering. Only an upstream repository that truly needs to replace an EL module stream should set `meta` explicitly:

```yaml
- name: example
  module: pgsql
  # ... releases, arch, baseurl ...
  meta: { module_hotfixes: 1 }
```

The aggregated local repository uses `module_hotfixes=1`. This prevents system module streams from hiding local PostgreSQL packages. It does not generate artificial ModuleMD metadata.


----------------

## Package Aliases

The default [`repo_packages`](/docs/infra/param#repo_packages) uses these alias groups:

```yaml
[node-bootstrap, infra-package, infra-addons, node-package1,
 node-package2, node-package3, pgsql-utility, extra-modules]
```

`node-bootstrap` includes Ansible, Python dependencies, SOW, and SSH tools. `infra-package` includes Nginx, `dnsmasq`, etcd, HAProxy, `vip-manager`, Prometheus exporters (`node-exporter`, `keepalived-exporter`, `pg-exporter`, `pgbackrest-exporter`, `redis-exporter`), Redis/Valkey, Silo, `mcli`, SOW, Pig, and lego; the Victoria stack, Grafana, Vector, and Alertmanager are in `infra-addons`. Exact names vary by operating-system mapping. Use `roles/node_id/vars/<os>.<arch>.yml` as the authoritative source.


----------------

## Common Commands

```bash
./infra.yml -t repo                           # Check, prepare, or build, then start repository service
./infra.yml -t repo_check,repo_prepare        # Only check and use an existing repository
./infra.yml -t repo_upstream                  # Refresh upstream repository definitions
./infra.yml -t repo_pkg                       # Download configured packages and dependencies
./infra.yml -t repo_create                    # Rebuild metadata in the existing directory with SOW
./infra.yml -t repo_build -e repo_build=true  # Force the complete build stage
./infra.yml -t repo_nginx                     # Configure/start repository Nginx
./node.yml -t node_repo                       # Refresh managed-node repository caches
./cache.yml -l infra                          # Rebuild metadata with SOW, then create an offline bundle from infra nodes
```
