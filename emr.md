[[_aws_service]] [[_thing]]

- can be not cost effective 
    - fixed costs, overhead
	- not ideal for small files

- natively supports
	- [[hive]]
	- [[spark]]
- external metadata options
	- [[glue_data_catalog]]
	- [[lake_formation]]
	- [[rds]]
	- [[aurora]]
- storage options
	- [[dynamo_db]]
	- [[s3]]
	- [[hdfs]][[?]]
		- it's ephemeral storage. Reclaimed when you terminate an emr cluster
	- [[emrfs]] an implementation of hdfs that all emr clusters use. emr <-> s3
		- persistent
- scaling
	- [[emr_managed_scaling]]
- HA
	- can provision multiple [[emr_master_nodes]]
	- emr cluster can only reside in one AZ!

- metrics
	- YARNMemoryAvailablePercentage
		- % of memory available to YARN, useful for scaling of an [[emr_instance_group]]
	- CapacityRemainingGB
		- remaining [[hdfs]] disk space
		- useful for monitoring cluster progress and health, not autoscaling based on compute demand

- instance types
	- instance fleet
	- [[emr_instance_group]]
		- allows [[emr_managed_scaling]]

- configuration
	- you configure [[ec2]] instances