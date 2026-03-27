# CAP theorem
CAP theorem, formulated by Eric Brewer, states that in a distributed data store, only two out of the following three guarantees can be achieved at the same time:
1. Consistency: Every read from the database gets the latest (or most recent) write or an error. In our party analogy, this is like ensuring that every guest hears the latest song being played, no matter which hall they're in.
2. Availability: Every request (read/write) receives a response, without the guarantee that it contains the most recent write. In the party context, this means that everyone gets into a hall and hears a song, but it might not be the latest one playing in other halls.
3. Partition Tolerance: The system continues to operate despite an arbitrary number of messages being dropped (or delayed) by the network between nodes. If one of our party halls loses connection to the others, the party in that hall still goes on.

Real-World Implications:

1. CP (Consistency + Partition Tolerance): Ideal for systems where accuracy is crucial, like banking systems. If a partition happens, the system might choose to refuse transactions until consistency can be guaranteed.
2. AP (Availability + Partition Tolerance): Great for systems where service availability is crucial, and it's okay to serve slightly stale data. Social media platforms often follow this model.
3. CA (Consistency + Availability): This is not a realistic choice for distributed systems since partition tolerance is a must-have in any networked system. However, traditional RDBMS (Relational Database Management Systems) often fit into this category in non-distributed setups.
![alt text](image.png)
## PACLEC Theorem
The PACELC theorem states that in a system that replicates data:

if there is a partition ('P'), a distributed system can tradeoff between availability and consistency (i.e., 'A' and 'C');
else ('E'), when the system is running normally in the absence of partitions, the system can tradeoff between latency ('L') and consistency ('C').
Examples
1. Dynamo and Cassandra are PA/EL systems: They choose availability over consistency when a partition occurs; otherwise, they choose lower latency.
2. BigTable and HBase are PC/EC systems: They will always choose consistency, giving up availability and lower latency.
3. MongoDB can be considered PA/EC (default configuration):  MongoDB works in a primary/secondaries configuration. In the default configuration, all writes and reads are performed on the primary. As all replication is done asynchronously (from primary to secondaries), when there is a network partition in which primary is lost or becomes isolated on the minority side, there is a chance of losing data that is unreplicated to secondaries, hence there is a loss of consistency during partitions. Therefore it can be concluded that in the case of a network partition, MongoDB chooses availability, but otherwise guarantees consistency. Alternately, when MongoDB is configured to write on majority replicas and read from the primary, it could be categorized as PC/EC.