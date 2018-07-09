### What is Cassandra 

Apache Cassandra is a highly scalable, high-performance **distributed database** designed to handle large amounts of data across many commodity servers, providing **high availability with no single point of failure**. It is a type of **NoSQL** database. It is a **column-oriented** database.

### Difference between SQL and NoSQL 

The following table lists the points that differentiate a relational database from a NoSQL database.

Relational Database 	 <-->  NoSql Database
* Supports powerful query language. <--> 	Supports very simple query language.
* It has a fixed schema. <-->	No fixed schema.
* Follows ACID (Atomicity, Consistency, Isolation, and Durability). <-->  It is only “eventually consistent”.
* Supports transactions. <-->  Does not support transactions.

### Architecture of Cassandra

In Cassandra, one or more of the nodes in a cluster act as replicas for a given piece of data. If it is detected that some of the nodes responded with an out-of-date value, Cassandra will return the most recent value to the client. After returning the most recent value, Cassandra performs a read repair in the background to update the stale values.

The following figure shows a schematic view of how Cassandra uses data replication among the nodes in a cluster to ensure no single point of failure.

![](https://www.tutorialspoint.com/cassandra/images/data_replication.jpg)

### Cassandra Query Language 

Users can access Cassandra through its nodes using Cassandra Query Language (CQL). CQL treats the database (Keyspace) as a container of tables. Programmers use cqlsh: a prompt to work with CQL or separate application language drivers.