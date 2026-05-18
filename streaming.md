[[_concept]]

# kds vs firhose
[[kinesis_data_streams]] is for INGESTING and processing data (real time, s), [[kinesis_firehose]] is for LOADING data to destinations (near real time, minutes)

Use **Kinesis Data Streams** when you need to build your own real-time applications or need data to be shared across many different systems. Use **Firehose** when you just want to get data into a database or data lake with zero management.

KDS keeps stream data (default 24h but up to 365 days) so you can replay streams or have multiple consumers consume the same stream. Firehose is one and done for ingesting into a dest

# msk
Use msk when you've got big records (can't use firehose or kds for records over 1mb)


# sqs vs kds
- **SQS (One-and-Done):** Once a consumer pulls a message and processes it successfully, it is **deleted** from the queue. If you have two different services that need the same data, you have to create two separate queues.
    
- **Kinesis (Pub/Sub):** The data stays in the stream even after it is read. Multiple "consumers" (e.g., an analytics engine, a security monitor, and a backup process) can all read the **same data** independently at their own pace.