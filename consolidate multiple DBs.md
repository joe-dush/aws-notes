[[_use_case]] 

[[database_migration_service]]

Don't use [[glue]], [[glue_job]]s are meant for batch ETL. Glue would require development overhead

Don't use [[emr]], it requires significant infra management to set up the cluster, and needs custom scripts to migrate

Don't use [[kinesis_data_streams]] , you have to manually provision shards

