---
title: Update
weight: 2208
description: Upgrade PostgreSQL extension versions
icon: fas fa-arrow-up
module: [PGSQL]
categories: [Reference]
---

Update extensions at two levels: **packages** in the operating system, and **extension objects** in the database.


--------

## Update Packages

Use package managers to update extension packages:

```bash
# EL systems
sudo yum update pgvector_18

# Debian/Ubuntu systems
sudo apt update && sudo apt install --only-upgrade postgresql-18-pgvector
```

Use Pigsty to update packages on multiple nodes:

```bash
# Update extension packages for specified cluster
./pgsql.yml -l pg-meta -t pg_extension -e '{"pg_extensions":["pgvector"]}'

# Using pig package manager
pig ext update pgvector -v 18
```

[PIG extension update command](https://pig.pgsty.com/ext/#ext-update)


--------

## Update Extension Objects

After you update packages, you may also need to update the extension objects in the database.

### View Updatable Extensions

```sql
-- View installed extensions and their versions
SELECT name, default_version, installed_version
FROM pg_available_extensions
WHERE installed_version IS NOT NULL;

-- View upgradable extensions
SELECT e.name, e.installed_version, e.default_version
FROM pg_available_extensions e
WHERE e.installed_version <> e.default_version
  AND EXISTS (
    SELECT 1 FROM pg_extension_update_paths(e.name) p
    WHERE p.source = e.installed_version AND p.target = e.default_version
      AND p.path IS NOT NULL
  );
```

### Execute Extension Update

```sql
-- Update to latest version
ALTER EXTENSION vector UPDATE;
```

### View Update Paths

```sql
-- View available upgrade paths for extension
SELECT * FROM pg_extension_update_paths('vector');
```


--------

## Important Notes

1. **Backup first**: Back up the database before you update extensions. This is particularly important if the update changes data types.

2. **Check compatibility**: Some major version upgrades may be incompatible. Read the extension's upgrade documentation.

3. **Preloaded extensions**: If you update a preloaded extension, such as `timescaledb`, you may need to restart the database.

4. **Dependencies**: If other extensions depend on the updated extension, update them in dependency order.

5. **Physical replication.** Test the update on a separate cluster and install compatible packages on the primary and all standbys. Run the SQL update in each target database on the primary. Standbys replay the changes through WAL.


--------

## Common Issues

### Update Failure

If `ALTER EXTENSION UPDATE` fails, it may be because:

- No available upgrade path
- Extension is in use
- Insufficient permissions

```sql
-- Direct dependencies on the extension, including member objects
SELECT * FROM pg_depend WHERE refclassid = 'pg_extension'::regclass AND refobjid = (SELECT oid FROM pg_extension WHERE extname = 'vector');
```

### Rollback Update

Check the extension’s documented downgrade paths. If it has no supported path, restore a pre-upgrade backup on a separate instance using matching extension binaries and verify the restored database.
