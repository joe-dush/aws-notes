[[_aws_service]] [[database]]

- costly for variable, low-volume usage patterns


# logging
When you turn audit logging on (not on by default), redshift uploads the created logs to s3. Currently you can only use [[sse_s3]] encryption


# performance
- distkey
	- can only have one distkey per table, no composites
	- values from this column are distributed across nodes according to dist style
	- dist style
		- key
			- distributes according to the values of the column
			- great for joins if both tables are distributed on their joining key
			- can cause skew with low [[cardinality]] columns (i.e. you have 3 offices and one office has loads more rows)
		- all
			- every row copied to all nodes
			- good for dimension tables
		- even
			- allocates rows to each node in round robin. Doesn't care about any column values
		- auto
			- as the table grows, starts off all, then key, then even (if no cols are suitable for key dist)
- sortkey
	- rows in the table are sorted by this column
	- good in where clauses as bits of the data can be skipped

- vaccum
	- cleans up free space in a table (created when deleting or updating rows)
	- sorts it
	- manual operation
		- could do an automated vacuum which waits for low load times


# streaming
Can [[streaming|stream]] data into redshift from [[msk]] and [[kinesis_data_streams]]. Data lands in and is permanently stored in a materialised view. Each time you query the view it gets itself up to date with the stream. Can then build views on top of that to join with normal tables.