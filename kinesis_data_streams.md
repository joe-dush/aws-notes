[[kinesis]] [[_thing]]

> scalable and durable real-time streaming service. Captures data. This is just the stream, processing is done by other services, but they're integrated well.

- can cope with gigabites of data per second
- sub second latency
- max 1mb per record though
- stores data temporarily (default 25h, but up to 365 days), so you can replay it if the dest system fails
	- ordering is maintained (data with the same partition key stays ordered within it's shard)

- use cases
	- clickstream logs
	- location data
	- database event streams
	- financial transactions
	- multiple consumers all hooking into the same feed

- activities (using kds as a part of the activity)
	1) streaming etl
	2) always updating metrics
	3) stream querying
	4) real time analytics

1) source
2) kinesis data stream
	1) ingests, stores and maintains the data stream for things to read from
3) processing
	1) [[lambda]]
	2) custom code on [[ec2]]
	3) [[kinesis_data_analytics]]
	4) spark on [[emr]]
4) dest

Throughput
- input
	- 1mb/sec/shard or 1000 records
- output
	- by default all consumers share output capacity of 2mb/shard/s
	- with advanced fan out, consumers can register themselves and get their own 2mb/shard/s feed