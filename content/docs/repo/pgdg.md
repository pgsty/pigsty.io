---
title: "PGDG Repo"
icon: fas fa-republican
description: "The official PostgreSQL APT/YUM repository"
weight: 5410
---

Use the Pigsty PGSQL repository with the official PostgreSQL Global Development Group ([PGDG](https://www.postgresql.org/download/linux/)) repository. Together, they provide [{{< param pgext_count >}} packaged PostgreSQL extensions](/ext/).

> The PGDG mirror is continuously synchronized. Refer to each repository's `InRelease` or `repomd.xml` metadata for its actual state.


---------

## Quick Start

We recommend that you install the [pig](https://pig.pgsty.com/repo/#repo-add) CLI tool. Use it to add the PGDG repository:

```bash
pig repo add pgdg                           # add pgdg repo file
pig repo add pgdg -u                        # add pgdg repo and update cache
pig repo add pgdg -u --region=default       # add pgdg repo, enforce using the default repo (postgresql.org)
pig repo add pgdg -u --region=china         # use the China region (Tencent Cloud first for RPM)
pig repo add pgsql -u                       # pgsql = pgdg + pigsty-pgsql (add pigsty + official PGDG)
pig repo reload                             # refresh the repository catalog if using the 1.12.1 copy
pig repo add extra -u --region=default      # enable optional repositories, including pgdg19-nonfree
pig repo add -u                             # all = node + pgsql (pgdg + pigsty) + infra
```


---------

## Mirror

In 2025-05, PGDG closed the rsync/ftp synchronization channel. As a result, almost all mirror sites stopped receiving updates.

Currently, Pigsty, Yandex, and Xtom provide regularly synchronized mirrors.

Pigsty mirrors a subset of PGDG. The v4.7.0 `pgsql` module provides PG15–18 on EL8 and PG15–19 on EL9/10, Debian 12/13, and Ubuntu 22.04/24.04/26.04. Native PG19 uses the stable repositories.

> [!NOTE] 2025-11 Update Notice: Aliyun/Tsinghua TUNA Resumed
> Currently, the Aliyun/Tsinghua TUNA mirror sites have resumed PGDG repository synchronization.


---------

## Compatibility

| Platform (x86_64 and aarch64) | PostgreSQL majors in `pgsql` |
|:---|:---|
| EL8 | 15–18 |
| EL9/10, Debian 12/13, Ubuntu 22.04/24.04/26.04 | 15–19 |
{.wide .expand}

---------

## Repo Configuration

### EL YUM/DNF Repo

Pigsty targets EL 9.9 and 10.3 for new deployments. Its PGDG mirror also syncs the 9.8 and 10.2 repositories for existing hosts.

PIG has included `pgdg19-nonfree` in its bundled repository catalog since 1.12.2. If you still use the 1.12.1 catalog, run `pig repo reload` before enabling `extra`. The entry covers EL9 and EL10 on x86_64 and includes PG19 extensions such as `db2_fdw_19` and `oracle_fdw_19`. As of December 9, the Pigsty mirror has yet to publish those two non-free/19 directories. Select `--region=default` to use PGDG upstream. [Repository catalog](https://github.com/pgsty/pig/blob/v1.12.2/cli/repo/assets/repo.yml)

```yaml
- { name: pgdg-common    ,description: 'PostgreSQL Common'  ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/common/redhat/rhel-$releasever-$basearch'      ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/common/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/common/redhat/rhel-$releasever-$basearch' ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/common/redhat/rhel-$releasever-$basearch' } ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg15         ,description: 'PostgreSQL 15'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/15/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/15/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/15/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg16         ,description: 'PostgreSQL 16'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/16/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/16/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg17         ,description: 'PostgreSQL 17'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/17/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/17/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg18         ,description: 'PostgreSQL 18'      ,module: pgsql   ,releases: [8,9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/18/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/18/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/18/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg19         ,description: 'PostgreSQL 19'      ,module: pgsql   ,releases: [  9,10] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/19/redhat/rhel-$releasever-$basearch'          ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/19/redhat/rhel-$releasever-$basearch'         ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/19/redhat/rhel-$releasever-$basearch' }     ,meta: { priority: 40 ,module_hotfixes: 1 }}
- { name: pgdg19-nonfree ,description: 'PostgreSQL 19+'     ,module: extra   ,releases: [  9,10] ,arch: [x86_64         ] ,baseurl: { default: 'https://download.postgresql.org/pub/repos/yum/non-free/19/redhat/rhel-$releasever-$basearch' ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/yum/non-free/19/redhat/rhel-$releasever-$basearch https://repo.pigsty.cc/yum/pgdg/non-free/19/redhat/rhel-$releasever-$basearch' ,europe: 'https://mirrors.xtom.de/postgresql/repos/yum/non-free/19/redhat/rhel-$releasever-$basearch' } ,meta: { module_hotfixes: 1 ,skip_if_unavailable: 1 }}
```


### Debian / Ubuntu APT Repo

```yaml
- { name: pgdg           ,description: 'PGDG'               ,module: pgsql   ,releases: [11,12,13,22,24,26] ,arch: [x86_64, aarch64] ,baseurl: { default: 'https://apt.postgresql.org/pub/repos/apt/ ${distro_codename}-pgdg main'            ,china: 'https://mirrors.cloud.tencent.com/postgresql/repos/apt/ ${distro_codename}-pgdg main' }}
```


---------

## APT GPG Key

PGDG APT repo is signed with the following GPG key: `B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8` (`ACCC4CF8`)

MD5 checksum is `f54c5c1aa1329dc26e33b29762faaec4`, see https://www.postgresql.org/download/linux/debian/ for details.

```bash {tab="Official" group="official-mirror" value="official"}
sudo curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc
. /etc/os-release
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
```

```bash {tab="Mirror" value="mirror"}
sudo curl -fsSL https://repo.pigsty.cc/apt/pgdg/ACCC4CF8.key -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc
. /etc/os-release
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://repo.pigsty.cc/apt/pgdg/ $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
```


---------

## YUM GPG Key

PGDG signs its YUM repository with keys from `https://ftp.postgresql.org/pub/repos/yum/keys/`. Select the keys that you need.
