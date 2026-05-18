---
aliases:
  - simple_queue_service
---
[[_aws_service]] [[streaming]]

> message queuing service (pull only, not a push+pull data stream). Allows you to decouple microservices.

- Two types of queue
	- FIFO
		- order is preserved
		- up to 300 send, receive or delete messages per second
		- But can batch up to 10 messages to get 3000
	- standard
		- order is mostly preserved
		- messages delivered at least once
		- almost unlimited throughput