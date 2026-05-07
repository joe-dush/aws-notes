[[_thing]] [[athena]]


As well as s3 you can query from other stuff either:
- directly
- extract data into s3, then query from there

Connectors run on [[lambda]] to translate between data source and [[athena]]. 
Prebuilt connectors:
- [[cloudwatch_logs]]
- [[dynamo_db]]
- [[document_db]]
- [[rds]]
- non aws DBs via jdbc
	- [[mysql]]
	- [[postgres]]