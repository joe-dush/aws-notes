[[_aws_service]] [[global]]

> A CDN, content delivery network

- origin
	- where the data is created/lives e.g. [[s3]]
- edge locations
	- where the data gets copied to 

- can configure cloudfront with [[s3]] as the origin

- to restrict access to an [[s3]] origin, use [[oac]]
	- still need to update the bucket policy to only allow the oac to read/write
- can provide in-transit data encryption