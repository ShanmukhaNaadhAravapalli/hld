### Elastic Seaerch
Developed by Shay Banon
Elasticsearch is a distributed, open-source search and analytics engine built on Apache Lucene. It's designed for handling large volumes of data and performing lightning-fast searches. It is the central component of the Elastic Stack, which also includes Logstash for data ingestion and Kibana for data visualization.
Elasticsearch handles the distributed systems aspects: cluster coordination, APIs, aggregations, and real-time capabilities while the "heart" of the search functionality is handled by Lucene.\
It's a distributed, RESTful search and analytics engine built on Apache Lucene. It stores data as JSON documents and allows powerful full-text search.\
Elasticsearch routes queries to relevant shards across nodes and merges results.
1. Not your primary database.
2. Best withh read-heavy workloads.
3. Must tolearte eventual consitency
4. Denormalization is key Elasticsearch 
It is often described as "schema-less" or having a "flexible schema" because of a key feature called dynamic mapping.\
Unlike SQL databases, you don’t have to declare a full schema before indexing data.\
You are correct that when you define a mapping, like in the combined-search-query-example, you are explicitly telling Elasticsearch how to handle specific fields. This is called schema-on-write, where the schema is defined when the data is written./
However, the "less" part comes from dynamic mapping, which is enabled by default. If you index a document that contains a new field not mentioned in your mapping, Elasticsearch doesn't throw an error. Instead, it intelligently guesses the data type of that new field (e.g., text, number, date) and adds it to the index's mapping on the fly using dynamic mapping../

Elasticsearch is a distributed search engine. When you spin up an Elasticsearch cluster, you're actually spinning up multiple nodes. Nodes can be of 5 types which are specified when the instance is started./

When the cluster starts, you'll specify a list of seed nodes (these are master-eligible) which will perform a leader election algorithm to choose a master for the cluster. Only one node should be the active master at a time, while the other master-eligible nodes are on standby./

`Master Node` is responsible for coordinating the cluster. It's the only node that can perform cluster-level operations like adding or removing nodes, and creating or deleting indices. Think of it like the "admin".Each time a cluster state is changed, the master node broadcasts the changes to other nodes in the cluster
`Cluster State` : This is a centralized data structure that holds metadata about:
* All indices (like products)
* Shard assignments (primary and replicas)
* Node mappings
* Routing tables
* Index settings and mappings
When you create or modify an index, the master node updates the cluster state and propagates it to all nodes.

`Internal Storage`: Metadata is stored in internal system indices and persisted on disk in the data directory of each node. These files include:
* global-*.st files for cluster-wide metadata
* metadata-*.st files for index-specific metadata

`Data Node` is responsible for holding the data in the shards and performing data related operations such as create, read, update, delete, search, and aggregations. We can have many data nodes in the cluster. If one of the data nodes stops, the cluster still operates and re-organizes the data on other nodes. You'll have lots of these in a big cluster.

`Coordinating/Client Node` is responsible for coordinating the search requests across the cluster. It's the node that receives the search request from the client and sends it to the appropriate nodes. This is the frontend for your cluster.Coordinator decides where using index metadata + shard routing.

`Ingest Node` is responsible for data ingestion. It's where your data is transformed and prepared for indexing. is responsible for pre-processing documents before the actual indexing takes into account.

`Machine Learning Node` is responsible for machine learning tasks. Anomaly Detection: This is the most common use case. An ML node analyzes time-series data to learn a baseline of normal behavior and automatically identifies unusual patterns or outliers in real-time. For example, it can detect a sudden spike in login failures or a drop in a server's CPU usage that deviates from its typical pattern

`Tribe node` is special type of client node that is able to talk to multiple clusters to perform search and other operations.

![alt text](image.png)

What is the ELK Stack?\
Elasticsearch: Search engine
Logstash: Data ingestion
Kibana: Visualization\
How does Kibana interact with Elasticsearch? It queries Elasticsearch and visualizes data via dashboards.\
What is Logstash used for? It collects, transforms, and sends data to Elasticsearch


### Shards
A shard is a single, self-contained, and fully functional index. When you create an index, Elasticsearch breaks it down into one or more shards. Sharding allows for horizontal scaling by distributing a large index's data and operations across multiple nodes in a cluster. This enables parallel processing for both indexing and search operations. The number of primary shards for an index is fixed at creation and cannot be changed later without reindexing

### Replicas
A replica is a copy of a shard. Its primary purposes are to provide high availability and to improve read performance.
* High Availability: If a node containing a primary shard fails, a replica can be promoted to become the new primary shard, ensuring that the data remains available.
* Read Performance: Search requests can be distributed across both the primary and its replica shards, increasing the overall throughput and speed of your searches. You can adjust the number of replicas for an index at any time

* Index: A collection of documents (like a database)./
* Document: A JSON object representing data./
* It contains shards and replicas for each index we create 
* Each shard is a Lucene index, composed of multiple immutable segments.

### What are Segments?
* A segment is a small, immutable Lucene index inside a shard.
* Every shard is made up of many segments.
* When you index documents into Elasticsearch, they are written into in-memory buffers and eventually flushed to disk as new segments.
* When documents are indexed, new small segments are created frequently.
* Over time, Elasticsearch runs a background merge process on the data nodes themselves to merge smaller segments into larger ones.
* This merging process runs automatically according to a merge policy and does not interrupt indexing or searching.
* segment merging is not performed by the coordinator node but by the individual data nodes

### Create (Indexing a Document)
When you add a new document, it is first buffered in memory. Lucene's IndexWriter collects these documents and, when a certain threshold is met (either by RAM usage or number of documents), it "flushes" them to disk. This flush creates a new, complete segment.
Each new segment is a self-contained, fully searchable mini-index. It contains its own inverted index, stored fields, and other files. The main index then consists of all these segments, and a commit point file (segments_N) that lists all the currently active segments.

### Read (Searching)
Searching is one of the most efficient operations in Lucene due to this segment-based architecture. When a search query is executed, Lucene doesn't search one large file. Instead, it performs the search across all active segments in parallel. The results from each segment are then collected, merged, and ranked to return the final result set.\
The immutable nature of segments means that searches can be executed without any locking issues, making concurrent reads highly performant.\

### Delete
Since segments are immutable, documents are not physically removed from a segment when you delete them. Instead, Lucene uses a .del file, which is essentially a bitset that marks a document as "deleted".
When a search is performed, Lucene checks this .del file for each segment and simply skips over any documents that are marked as deleted. The actual disk space and resources for a deleted document are not reclaimed until the segment is merged with others.

### Update
An "update" is essentially a two-part process that combines a deletion and a creation. When you update a document, Lucene performs the following steps:
1. The original document is marked as deleted in its segment using the process described above.
2. The new, updated version of the document is then indexed as a new document, which creates a new entry in a new segment.

### Elasticsearch, Logstash, and Kibana
1. Elasticsearch: This is the heart of the stack. It's a distributed search and analytics engine built on Apache Lucene. It stores data in a schema-free JSON format, which makes it highly flexible. Its main role is to index and search large volumes of data incredibly fast, making it ideal for real-time analysis
2. Logstash: This acts as the data processing pipeline. Logstash collects data from multiple sources (like logs, web applications, and system metrics), transforms it by parsing and enriching it, and then sends it to Elasticsearch. It's a flexible tool that can handle a wide variety of data formats.
3. Kibana: This is the user interface and visualization tool. Kibana connects to Elasticsearch and allows you to explore, analyze, and visualize the data in various formats like charts, graphs, and maps. You can use it to create interactive dashboards that provide a clear view of your data, making it easier to spot trends and anomalies.

The three components form a streamlined data flow:
1. Ingestion: Logstash collects raw, unstructured data from multiple sources.
2. Processing: Logstash transforms and structures the data, preparing it for analysis.
3. Storage & Search: Elasticsearch receives the processed data, indexes it, and provides powerful search capabilities.
4. Visualization: Kibana pulls the data from Elasticsearch and presents it in a user-friendly, visual format

### What is the difference between an index and an alias?
An index is where the documents are physically stored. An alias is a virtual name that points to one or more indices. Aliases are incredibly useful for managing time-based data. For example, you can have an alias named logs that points to a series of daily indices like logs-2025-08-20 and logs-2025-08-21. This allows you to search across all your log data without having to specify each individual index. You can also re-index data and seamlessly switch the alias to point to the new index without downtime.

Elasticsearch never keeps your raw JSON document in Lucene.
#### Source (_source):
* The original JSON is stored in a special _source field (binary blob) inside the index.
* This is what gets returned when you do a GET /index/_doc/id.
* Stored in columnar format (compressed, efficient storage).


Elasticsearch does not automatically take backups (snapshots) by default, but it offers a feature called Snapshot Lifecycle Management (SLM) that you can configure to automate the process of taking snapshots (backups) on a schedule.