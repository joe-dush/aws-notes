[[_aws_service]] [[kinesis]] [[streaming]]

> for streaming high throughput data into AWS destinations

, [[kinesis_data_streams]] is for INGESTING and processing data (real time), [[kinesis_firehose]] is for LOADING data to destinations (near real time)

- Auto scales to handle throughput
- Buffers data based on size and time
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