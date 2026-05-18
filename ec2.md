[[_aws_service]]  [[_thing]] 

[[spot_fleet]]


- when stopped
	- doesn't incurr charges
	- can be started again
	- release public ips (eips stay)
- when terminated
	- [[ebs]] volumes are retained (depending on "delete on termination" setting)
		- by default ebs root volumes are deleted but ebs data volumes aren't
	- ram and [[ec2_instance_store_volume]] are erased
	- [[eip]]s are detached, but remain for when the instance restarts
	- normal public and private ipv4/6 addresses are released/deleted
- there is termination protection

- graviton instances are arm cpu's rather than amd
	- cheaper and less energy intensive
	- can have compatibility issues