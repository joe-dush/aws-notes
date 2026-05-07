[[_aws_service]] [[storage]]

> distributed file storage. Enables massively parallel access from [[ec2]] [[ecs]] [[lambda]] etc

- provisioned throughput mode
	- you're charged for the amount of throughput you specify
	- good for high throughput per storage ratios (i.e. not much data but you're accessing it all the time)
- busting throughput mode
	- good for use cases where the throughput increases as the amount of storage increases