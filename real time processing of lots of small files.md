[[_use_case]] 

Small file size, think serverless, scale down, cost efficient

Triggering a [[lambda]] per file on the fly with [[kinesis_firehose]] is inefficient for lots of small files

Use
- [[glue]] for processing
	- because serverless [[etl]]
	- probably would unzip and batch the small files?
- [[s3_event_notifications]] to trigger [[lambda]]
	- near real time
- [[athena]] on demand ad-hoc queries
	- works with [[s3]] straight away, no infra provisioning
- [[quicksight]] dashboard
