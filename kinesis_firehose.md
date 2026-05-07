[[_aws_service]] [[kinesis]] [[streaming]]

> for streaming high throughput data into AWS destinations


- Auto scales to handle throughput
	- reduces the likelyhood of throttling, without requiring a limit increase
- Buffers data based on size and time
	- the buffer size changes proportionally and inversely to the capacity change. I.e. higher capacity, lots of small files
	- if there is a lag in the source system, firehose increases the buffer size to catch up, and make sure all data is delivered to dest (e.g. [[s3]])
- supports on the fly transformations using lambda
	- in some cases this can be inefficient though

- sources
	- direct PUT
	- [[kinesis_data_streams]]
	- [[msk]]
	- [[iot]]

- backup
	- everyhting, or only failed

Not for periodic event-based ingestion

- limits
	- 1mb per record
- charged based on volume of data loaded