[[_aws_service]] [[compute]]

- assumes files starting with a _ or a dot are placeholders
- be sure to keep data for each table in separate folder hierachies. `s3://bucket/table1/table1_000.csv`
	- `ALTER TABLE table1 SET LOCATION 's3://...'`

Can optionally use glue catalog with athena

- partition projection
	- can calculate the partitions you expect to be there instead of reading them from a metastore
	- usually athena calls GetPartitions on a [[glue_data_catalog]] which can be slow if loads of partitions

# joins
Put the smaller table on the rh side of the join. That's the table that'll get distributed to all the worker nodes (in a distributed has join). At least for equality based joins.

## [[spark]]
To use spark on athena, configure a new spark-enabled athena workgroup. Within this workgroup you work in notebooks which submit spark code and receive results without having to manage spark clusters

## versioning/updates
The athena engine is updated from time to time, you can have individual workgroups on different engine versions if needed