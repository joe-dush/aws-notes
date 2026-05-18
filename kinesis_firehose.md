[[_aws_service]] [[kinesis]] [[streaming]]

> for streaming high throughput data into AWS destinations


- Auto scales to handle throughput
	- reduces the likelyhood of throttling, without requiring a limit increase
- Buffers data based on size and time
	- the buffer size changes proportionally and inversely to the capacity change. I.e. higher capacity, lots of small files
	- if there is a lag in the source system, firehose increases the buffer size to catch up, and make sure all data is delivered to dest (e.g. [[s3]])
	- this is great for no data loss, but means you've got a min 60sec latency
- supports on the fly transformations using lambda
	- in some cases this can be inefficient though
- 1:1 producer:consumer. It's for streaming data from a source into one destination (see below)
- no data replay (see [[kinesis_data_streams]])
- known as an ITL solution (ingest, rather than extract)

- sources
	- direct PUT
	- [[kinesis_data_streams]]
	- [[msk]]
	- [[iot]]
- destinations
	- [[s3]]
	- [[redshift]]
	- [[opensearch|elasticsearch]]
	- [[splunk]]
	- other http endpoints from supported suppliers (e.g. datadog)

- backup
	- everyhting, or only failed

Not for periodic event-based ingestion

- limits
	- 1mb per record
- charged based on volume of data loaded