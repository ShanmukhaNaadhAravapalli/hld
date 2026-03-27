# 1. ACID properties
## a. Atomicity:
Atomicity guarantees that a transaction is treated as a single, indivisible unit of work. This means the transaction either completes entirely or does not happen at all. There is no "in-between" state.

How Databases Implement Atomicity
- Transaction Logs(write-a-head-logs): Every operation is recorded in a write-ahead log before it’s applied to the actual database table.If a failure occurs, the database uses this log to undo incomplete changes.
- Commit/Rollback Protocols: Databases provide commands like BEGIN TRANSACTION, COMMIT, and ROLLBACK
references: https://blog.algomaster.io/p/what-are-acid-transactions-in-databases

## b. Consistency
Consistency in the context of ACID transactions ensures that any transaction will bring the database from one valid state to another valid state—never leaving it in a broken or “invalid” state.\
It means that all the data integrity constraints, such as primary key constraints (no duplicate IDs), foreign key constraints (related records must exist in parent tables), and check constraints (age can’t be negative), are satisfied before and after the transaction.\
If a transaction tries to violate these rules, it will not be committed, and the database will revert to its previous state.\

How to Implement Consistency
1. Database Schema Constraints
2. Triggers and Stored Procedures:
- Triggers can automatically check additional rules whenever rows are inserted, updated, or deleted.
- Stored procedures can contain logic to validate data before committing.
3. Application-Level Safeguards: While the database enforces constraints at a lower level, applications often add extra checks—like ensuring business rules are followed or data is validated before it even reaches the database layer.

## c. Isolation
Isolation ensures that concurrently running trasactions do not interfere with each other's intermediate states. From the perspective of each transaction, it appears as if it is the only transaction running on the system.\
Essentially, while a transaction is in progress, its updates (or intermediate data) remain invisible to other ongoing transactions—giving the illusion that each transaction is running sequentially, one at a time.
Here are common problems that isolation protects against:
| Problem                 | Description                                                          | Example                                                                                                                               |
| ----------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Dirty Read**          | Reading data from another transaction that hasn’t committed yet      | Transaction A updates a balance. Transaction B reads it before A commits. If A rolls back, B read incorrect data.                     |
| **Non-Repeatable Read** | Getting different results from the same query within one transaction | Transaction A reads a product price. Meanwhile, Transaction B updates the price. When A reads again, the price has changed.           |
| **Phantom Read**        | New rows appear (or disappear) when the same query is run twice      | Transaction A reads all orders > \$100. Transaction B inserts a new qualifying order. When A runs the query again, it gets more rows. |

| Isolation Level      | Dirty Reads    | Non-Repeatable Reads | Phantom Reads  |
| -------------------- | -------------- | -------------------- | -------------- |
| **Read Uncommitted** | ✅ Possible     | ✅ Possible           | ✅ Possible     |
| **Read Committed**   | ❌ Not possible | ✅ Possible           | ✅ Possible     |
| **Repeatable Read**  | ❌ Not possible | ❌ Not possible       | ✅ Possible     |
| **Serializable**     | ❌ Not possible | ❌ Not possible       | ❌ Not possible |

common isolation levels
1. Read Uncommitted
- Allows dirty reads; transactions can see uncommitted changes.
2. Read Committed
- A transaction sees only data that has been committed at the moment of reading.Prevents dirty reads, but non-repeatable reads and phantom reads can still occur.
3. Repeatable Read
- Ensures if you read the same rows multiple times within a transaction, you’ll get the same values (unless you explicitly modify them).A transaction is guaranteed to read the same data every time it reads a row. The database uses locks to prevent other transactions from updating rows that are being read. However, it does not prevent phantom reads.
4. Serializable
- All three problems (Dirty, Non-Repeatable, and Phantom Reads).This is the highest level of isolation. Transactions are executed in a way that is mathematically equivalent to a serial execution. The database will place locks on entire tables or data ranges to prevent any other transactions from inserting, updating, or deleting rows in the data set that is being accessed.

How Databases Enforce Isolation
### Locking: 
Pessimistic Concurrency Control.Rows or tables are locked so that no other transaction can read or write them until the lock is released. Can lead to blocking or deadlocks if multiple transactions compete for the same locks.
- Shared Lock (S-lock): Multiple transactions can read the data.No transaction can write to it while shared locks exist.
- Exclusive Lock (X-lock): One transaction can read and write the data. No other transaction can access it — not even to read.
### MVCC (Multi-Version Concurrency Control):
Optimistic Concurrency Control. Instead of blocking reads, the database keeps multiple versions of a row. Each transaction sees a snapshot of the database at a point in time.This approach reduces lock contention but requires carefully managing row versions and cleanup. It is storage Overhead.
### Timestamps & Serialization: 
Each transaction is assigned a timestamp when it starts.\
The system uses timestamps to decide: 
- Which transaction is older
- Which operations should be allowed or rolled back

⚠️ Downsides:
Most complex to implement
May cause more rollbacks under high contention

## d.Durability
Durability ensures that once a transaction has been committed, the changes it made will survive, even in the face of power failures, crashes, or other catastrophic events.
How Databases Ensure Durability
1. Transaction Logs (Write-Ahead Logging): If the database crashes, it uses the WAL during recovery:
- Redo: Any committed transactions not yet reflected in the main files are reapplied.
- Undo: Any incomplete (uncommitted) transactions are rolled back to keep the database consistent.
2. Replication / Redundancy:
- In addition to WAL, many systems use replication to ensure data remains durable even if hardware or an entire data center fails.
- Synchronous Replication: Writes are immediately copied to multiple nodes or data centers. A transaction is marked committed only if the primary and at least one replica confirm it’s safely stored.
- Asynchronous Replication: Changes eventually sync to other nodes, but there is a (small) window where data loss can occur if the primary fails before the replica is updated.
3. Backups: Store copies in a separate building or city. A fire in one place won’t touch the backup.Capture the entire database at a point in time.
4. Redundant storage/ RAIS ? SSDs
5. Transaction Commit Protocols(2PC, 3PC)
6. fsync() or Flush to Disk: After writing to the WAL or data files, the database uses system calls like fsync() to force the OS to write data to physical disk (not just memory/cache).🔒 Without this step, data might still be in a volatile OS buffer and could be lost in a crash
7. Checkpoint: For performance, a database doesn't write every change directly to the disk. It first writes changes to a fast, in-memory buffer cache.A checkpoint is a special event triggered by the database that forces all committed changes from the volatile in-memory cache to be written to the persistent storage (disk). It essentially synchronizes the state of the data files on the disk with the committed state in memory.

# 2.Consistent hashing
Consistent hashing is a distributed hashing technique used to efficiently distribute data across multiple nodes (servers) in a way that minimizes reorganization when nodes are added or removed.
Instead of mapping keys to servers directly, both keys and servers are mapped to a circular hash space (called a hash ring).
📍 Steps:
1. Hash each node (server) to a position on the circle.
2. Hash each key to a position on the same circle.
3. A key is stored in the first server clockwise from its hash value.
If a node is added, only the keys between the new node and its predecessor need to be remapped.
If a node is removed, only its keys need to be reassigned.
This results in minimal disruption\
🌀 Virtual Nodes (VNodes)\
To improve load balancing, each physical node is assigned multiple virtual nodes, each placed randomly on the hash ring.\
- It helps avoid uneven key distribution
- Makes the system more resilient to system failure
references:
https://blog.algomaster.io/p/consistent-hashing-explained
https://www.hellointerview.com/learn/system-design/deep-dives/consistent-hashing

# 3.Rate Limiting
Rate limiting helps protects services from being overwhelmed by too many requests from a single user or client like DDOS attack.
## a.Token Bucket
- Imagine a bucket that holds tokens.
- The bucket has a maximum capacity of tokens.
- Tokens are added to the bucket at a fixed rate(e.g , 10 tokens per second).
- When a request arrives, it must obtain a token from the bucket to proceed.
- If there are enough tokens, the request is allowed and tokens are removes.
- If there aren't enough tokens, the request is dropped.\

`Example`:Let's say you have a token bucket with a capacity of 100 tokens and a refill rate of 10 tokens per second.\
`Scenario A: Steady Traffic`
- Requests come in at 5 per second.
- The bucket refills at 10 per second.
- The bucket always has tokens available, and all requests are accepted.

`Scenario B: Burst of Traffic`
- The bucket is full (100 tokens).
- Suddenly, 100 requests arrive at once.
- All 100 requests are accepted immediately because there are enough tokens in the bucket to handle the burst. The bucket is now empty.
- For the next 10 seconds, the system will only accept new requests at a rate of 10 per second as the tokens refill.

The Token Bucket algorithm allows for bursts of traffic up to the capacity of the bucket. It is excellent for services that have periods of low traffic followed by sudden spikes, as it can handle the spike gracefully.
## b.Leaky Bucket
- Imagine a bucket with a small hole in the bottom.
- Requests enter the bucket from the top
- The bucket process("leaks") requests at a constant rate through the hole
- If the bucket is full(queue size equals max capacity), new requests are disregarded

`Example`: Let's say you have a leaky bucket with a capacity of 100 requests and a leak rate of 10 requests per second.\
`Scenario A: Steady Traffic`
1. Requests arrive at 5 per second.
2. The bucket can easily process all 5 requests because the leak rate (10/sec) is faster than the arrival rate. The queue remains empty. All requests are accepted.

`Scenario B: Burst of Traffic`
1. Suddenly, 100 requests arrive at once.
2. All 100 requests are placed in the queue.
3. The system begins processing the requests at a constant rate of 10 per second. The requests that arrived in the burst are now processed in a smooth, steady stream.
4. If more than 100 requests were to arrive in that single burst, the subsequent requests would be denied because the bucket (queue) is full.

The Leaky Bucket algorithm smoothes out bursts of traffic and processes them at a predictable, constant rate. This is ideal for systems where you want to ensure a very stable and predictable workload.
## c.Fixed Window Counter
- Time is divided into fixed windows (e.g., 1-minute intervals).
- Each window has a counter that starts at zero
- New requests increment the counter for the current window
- If the counter exceeds the limit, requests are denied until the next window.
## d.Sliding Window Log
Sliding Window Log keeps a log of timestamps for each request and use this to determine if a new request should be allowed
- Keep a log of request timestamps
- When a new request comes in, rempves all entries older than the window size
- count the remaining entries
- If the count is less then the limit , allow the request and add its timestamp to the log
- If the count exceeds the limit, request is denies
Cons:Can be memory-intensive for high-volume APIs.,Requires storing and searching through timestamps.
## e.Sliding Window Counter
This algorithm combines the Fixed size Counter and slifing Log appproaches for a more accurate and effecient solution
- Keep track of request count for the current and previous window.
- Calculate weighted sum of requests based on the overlap with the sliding window
- If the weighted is less than the limit allow the request

Let's use an example with a limit of 10 requests per minute.\
Window Size: 60 seconds.\
Time: 1:00:00 PM. The current window is 1:00:00 - 1:01:00. The previous window is 12:59:00 - 1:00:00.\
Let's say in the previous window (12:59:00 - 1:00:00), there were 5 requests.\
In the current window (1:00:00 - 1:01:00), you've already made 3 requests.\
A new request arrives at 1:00:15 PM.\
Calculation:
fraction of previous window = (60-15) * 5 = 3.75. checks 3.75 + 3 < 10. true. so increment current window counter to 4.

# Lambda vs Kappa architecture


references:
https://blog.algomaster.io/p/rate-limiting-algorithms-explained-with-code