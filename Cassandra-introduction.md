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

### Cassandra Data Model

Cassandra database is distributed over several machines that operate together. The outermost container is known as the Cluster. For failure handling, every node contains a replica, and in case of a failure, the replica takes charge. Cassandra arranges the nodes in a cluster, in a ring format, and assigns data to them.

Keyspace is the outermost container for data in Cassandra. The basic attributes of a Keyspace in Cassandra are − Column families − Keyspace is a container for a list of one or more column families. A column family, in turn, is a container of a collection of rows. Each row contains ordered columns. Column families represent the structure of your data. Each keyspace has at least one and often many column families.

![](https://www.tutorialspoint.com/cassandra/images/keyspace.jpg)

A column family is a container for an ordered collection of rows. Each row, in turn, is an ordered collection of columns. The following table lists the points that differentiate a column family from a table of relational databases.

![](https://www.tutorialspoint.com/cassandra/images/cassandra_column_family.jpg)

A column is the basic data structure of Cassandra with three values, namely key or column name, value, and a time stamp. Given below is the structure of a column.

![](https://www.tutorialspoint.com/cassandra/images/cassandra_structure_of_column.jpg)

### Create Keyspace

CREATE KEYSPACE <identifier> WITH <properties>

CREATE KEYSPACE “KeySpace Name”
WITH replication = {'class': ‘Strategy name’, 'replication_factor' : ‘No.Of   replicas’};

CREATE KEYSPACE “KeySpace Name”
WITH replication = {'class': ‘Strategy name’, 'replication_factor' : ‘No.Of  replicas’}

AND durable_writes = ‘Boolean value’;

### Create Table

You can create a table using the command CREATE TABLE. Given below is the syntax for creating a table.

CREATE TABLE tablename(
   column1 name datatype PRIMARYKEY,
   column2 name data type,
   column3 name data type.
   )

### Create data using cql

You can insert data into the columns of a row in a table using the command INSERT. Given below is the syntax for creating data in a table.

INSERT INTO <tablename>
(<column1 name>, <column2 name>....)
VALUES (<value1>, <value2>....)
USING <option>


cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city,
   emp_phone, emp_sal) VALUES(1,'ram', 'Hyderabad', 9848022338, 50000);

cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city,
   emp_phone, emp_sal) VALUES(2,'robin', 'Hyderabad', 9848022339, 40000);
 