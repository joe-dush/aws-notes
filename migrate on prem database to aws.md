[[_use_case]]

Heterogeneous migration is a two step process

1) [[schema_conversion_tool]] to convert the schema of the source [[database]] e.g. [[oracle]] to match the schema of the target
2) [[database_migration_service]] to do the actual migration

[[glue]] is not for database migration, it's for ETL

[[dms_basic_schema_copy]] is great for homogeneous migrations (e.g. [[postgres]] to postgres), but can't be used for move complex schema conversion