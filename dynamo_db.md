[[_aws_service]] [[database]]

> nosql database, key-value and document

- read capacity units
	- for an item up to 4kb
		- 1 rcu = 1 strongly consistent read/s
		- 1 rcu = 2 eventually consistent read/s
- write capacity units
	- up to 1kb
		- 1 wcu = 1 write/s

- transactional operations
	- Transactional Write: Requires 2 WCUs per 1 KB (one to prepare, one to commit).
	- Transactional Read: Requires 2 RCUs per 4 KB (one to prepare, one to commit).

- provisioned capacity mode (this is per table)
	- you define (and are charged for) the number of read/write capacity units
	- can still use autoscaling to add more capacity when access reqs change
		- set min and max read and write units, and target utilisation percentage
		- creates and manages cloudwatch alarms that trigger scaling when the utilisation deviates from the target

# Indices & Querying

Every table must have a **Partition Key (PK)**. It can optionally have a **Sort Key (SK)** to create a **Composite Primary Key**.
- **Queries:** Highly efficient when using the PK.
- **Scans:** Inefficient; reads every item in the table. Avoid these for large datasets.
    

## Local Secondary Index (LSI)
- **Constraint:** **Must be defined at table creation.** You cannot add an LSI to an existing table.
- **Structure:** Uses the _same_ Partition Key as the base table but a _different_ Sort Key.
- **Scope:** Limited to 10 GB per partition.
    

## Global Secondary Index (GSI)
Called global because the index can span all the data in the table (multiple partitions) because it doesn't use the base table's partition key, it defines it's own.
- **Flexibility:** Can be created, modified, or deleted at any time.
- **Structure:** Defines a **brand new** Partition Key and Sort Key for the table.
- **Note:** GSIs have their own provisioned capacity settings independent of the main table.
    

---

## Example: Users Table

**Base Table:** `user_id` (PK), `order_id` (SK), `order_date`, `status`, `dest_city`

- **To get a user's orders sorted by date:** * Use an **LSI** with `user_id` (PK) and `order_date` (SK).
    
- **To get all orders per city:** * Use a **GSI** with `dest_city` (PK) and `order_date` (SK).
    
    - _Why?_ This allows you to query "How many orders are in New York?" without scanning the entire `user_id` database. I.e. it knows which book (partition) to go to without having to read every book in the library
	
