[[_aws_service]] [[storage]]

> block storage for EC2 instances

After you attach a volume to an [[ec2]] instance, think of it as a hard drive that's plugged into a computer.

Data is persisted when the ec2 instance shuts down and starts up. (the instance also has ephemeral storage)

Can be "plugged in" to multiple ec2 instances (including [[ecs]] cluster instances), if it's an io1 or io2 and the instances are nitro type


- volume types
	- ssd backed
		- transactional workloads (frequent read/write with small IO size)
		- IOPS optimised
		- e.g. database workloads
	- hdd backed
		- throughput intensive workloads
		- Mb/s optimised
		- e.g. large streaming workloasds

- volume type codes
	- gp2/gp3 (general purpose SSD)
		- transactional workloads
		- virtual desktops
		- mid size, single instance [[database]]
		- interactive applications
		- boot volumes
		- dev/test env
		- gp3 is same as gp2 but can go bigger and better (size, iops, throughput)
	- io1 (provisioned iops SSD)
		- workloads that need high sustained IOPS
		- io intensive db
	- io2 block express
		- consistent sub millisecond latency
		- sustained iops
		- loads of iops and throughput
	- st1 (throughput HDD)
		- big data
		- warehousing
		- log processing
		- not boot vol
	- sc1 (cold)
		- low cost
		- infrequent access

Can scale or tune performance with no downtime (change to a different ebs type)

Must be in same AZ as the ec2

[[encryption]]: at rest and in transit to the connected ec2 instance

Data is replicated within the selected AZ