### utf8mb4 database

Create database
```
CREATE DATABASE your-db-name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Alter database
```
ALTER DATABASE your-db-name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Check database server charset
```
SHOW VARIABLES LIKE 'char%'; SHOW VARIABLES LIKE 'collation%';
```

Check database charset
```
SELECT default_character_set_name FROM information_schema.SCHEMATA
WHERE schema_name = "schemaname";
```

Check table charset
```
SELECT CCSA.character_set_name FROM information_schema.`TABLES` T,
       information_schema.`COLLATION_CHARACTER_SET_APPLICABILITY` CCSA
WHERE CCSA.collation_name = T.table_collation
  AND T.table_schema = "schemaname"
  AND T.table_name = "tablename";
```

Check columns charset
```
SELECT character_set_name FROM information_schema.`COLUMNS` 
WHERE table_schema = "schemaname"
  AND table_name = "tablename"
  AND column_name = "columnname";
```

