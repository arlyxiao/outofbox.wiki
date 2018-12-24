### utf8mb4 database
`CREATE DATABASE your-db-name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
`ALTER DATABASE your-db-name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
`SELECT default_character_set_name FROM information_schema.SCHEMATA 
WHERE schema_name = "schemaname";`

