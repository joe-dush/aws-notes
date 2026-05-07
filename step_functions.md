[[_aws_service]]

- states
	- map
		- run a set of workflow steps for each item in a dataset (a json list, list of s3 obj, csv list)
		- processing modes
			- inline (default)
				- list as json only, up to 40 concurrent iterations
			- distributed
				- massively concurrent
	- parallel
		- starts a branch in your step functions state machine
		- runs all branches concurrently
		- continues only when both branches are done
	- choice
		- used for adding conditional logic to your state machine