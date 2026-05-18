[[_aws_service]] [[compute]]

Can set up an event source mapping to let lambda trigger your lambda function based on some [[streaming|stream]]. Can optionally configure a batch size.
	- [[sqs]]
	- [[mq]]
	- [[kinesis]]
	- [[document_db]]
	- [[dynamo_db]]
	- [[msk]]

# concurrency
This is the number of instances of your lambda function that are allowed to run at once

- provisioned concurrency
	- number of pre-initialised environments allocated to your functoin
	- extra charges
	- keeps the function warm (i.e. ready to go, all dependencies installed)
		- reduced cold start time (to 10s of ms)
- reserved concurrency
	- you set the maximum and min number of concurrent instances allocated you your fcn
	- no other function can use this concurrency
		- i.e. if min=2 you'll always have two instances ready to spin up
		- good to ensure your fcn always have enough concurrency 
	- no additional charges