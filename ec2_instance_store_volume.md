[[ec2]]

> ephemeral storage associated with an ec2. Good for short lived storage e.g. caching, scratch, buffers, temp stuff

- not all instance types get an instance store, some can have many
- physically on the same server hardware as the compute
- This (along with RAM) gets erased when the instance terminates
- can be used to store temp data that you replicate across instances, e.g. a load balanced pool of web servers 