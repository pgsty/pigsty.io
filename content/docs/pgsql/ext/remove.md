---
title: Remove
weight: 2209
description: Uninstall PostgreSQL extensions
icon: fas fa-trash
module: [PGSQL]
categories: [Reference]
---

Extension removal has two levels: **drop extension objects** from the database, and **uninstall packages** from the operating system.


--------

## Drop Extension Objects

Use `DROP EXTENSION` to remove extensions from the database:

```sql
-- Drop extension
DROP EXTENSION vector;

-- If there are dependent objects, cascade delete is required
DROP EXTENSION vector CASCADE;
```

> **Warning**: `CASCADE` will drop all objects that depend on this extension (tables, functions, views, etc.). Use with caution.

### Check Extension Dependencies

We recommend that you check dependencies before you drop an extension:

```sql
-- External objects with a direct normal dependency on an extension member
WITH members AS (
    SELECT classid, objid
    FROM pg_depend
    WHERE refclassid = 'pg_extension'::regclass
      AND refobjid = (SELECT oid FROM pg_extension WHERE extname = 'vector')
      AND deptype = 'e'
)
SELECT DISTINCT pg_describe_object(d.classid, d.objid, d.objsubid) AS dependent_object
FROM members m
JOIN pg_depend d ON d.refclassid = m.classid AND d.refobjid = m.objid
WHERE d.deptype = 'n'
  AND NOT EXISTS (
    SELECT 1 FROM members own WHERE own.classid = d.classid AND own.objid = d.objid
  );

-- View tables using extension types
SELECT
    c.relname AS table_name,
    a.attname AS column_name,
    t.typname AS type_name
FROM pg_attribute a
JOIN pg_class c ON a.attrelid = c.oid
JOIN pg_type t ON a.atttypid = t.oid
WHERE t.typname = 'vector';
```


--------

## Remove Preload

If the extension is in `shared_preload_libraries`, remove it from the preload list after you drop it:

```bash
# Modify shared_preload_libraries, remove extension
# Edit the existing list and remove only the target library
pg edit-config pg-meta

# Restart to apply configuration
pg restart pg-meta
```


--------

## Uninstall Packages

Uninstall the package only after every database and instance using that installation has stopped using the extension.

```bash
# EL systems
sudo yum remove pgvector_18

# Debian/Ubuntu systems
sudo apt remove postgresql-18-pgvector

# Using pig package manager
pig ext rm pgvector -v 18
```

> You can usually keep the package without problems. Uninstall it only to free disk space or resolve conflicts.


--------

## Important Notes

1. **Data loss risk**: `CASCADE` drops dependent objects. This can cause data loss.

2. **Application compatibility**: Before you drop the extension, make sure that applications no longer use its features.

3. **Preload order**: If you drop a preloaded extension, also remove it from `shared_preload_libraries`. Otherwise, the database may fail to start.

4. **Replication.** Physical standbys replay extension DDL from the primary. With built-in logical replication, manage extensions separately on the subscriber.


--------

## Operation Sequence

Use this sequence to remove an extension completely:

```bash
# 1. Check dependencies
# Run the dependency query above in mydb and check other databases using the extension.

# 2. Drop extension from database
psql -d mydb -c "DROP EXTENSION vector;"

# 3. If it's a preloaded extension, remove from shared_preload_libraries
# Edit the existing list and remove only the target library
pg edit-config pg-meta

# 4. Restart database (if preload configuration was modified)
pg restart pg-meta

# 5. Optional: Uninstall package
sudo yum remove pgvector_18
```
