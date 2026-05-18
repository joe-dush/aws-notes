[[_aws_service]] [[streaming]]

A custom applications using the kinesis client library (called a [[kcl_consumer_application]]) can coordinate shard processing across multiple workers (ec2 instances, or containers in [[ecs]], [[eks]], or ecs/eks on [[fargate]]), respond to worker failures, manage checkpointing, respond to resharding

Checkpoints are stored in [[dynamo_db]] and represent the last sucessfully processed record. This is so the stream can be restarted from the last successful run if something fails.

Each shard is associated with at most one record processor (you define the custom logic for a record processor). A worker can run multiple record processors