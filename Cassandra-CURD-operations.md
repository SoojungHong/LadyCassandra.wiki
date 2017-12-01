--------------------------
check Cassandra Status  
--------------------------
In the path 'C:\Users\a613274\apache-cassandra-3.11.1\bin'
Do 'nodetool status' 
If cassandra is not running, run cassandra by executing 'cassandra.bat' 

To run cqlsh, go to path C:\Users\a613274\apache-cassandra-3.11.1\bin
and run command 'cqlsh'

-----------------
Create keyspace
-----------------
CREATE KEYSPACE <identifier> WITH <properties>

(example)
CREATE KEYSPACE “KeySpace Name”
WITH replication = {'class': ‘Strategy name’, 'replication_factor' : ‘No.Of   replicas’};

CREATE KEYSPACE “KeySpace Name”
WITH replication = {'class': ‘Strategy name’, 'replication_factor' : ‘No.Of  replicas’}
AND durable_writes = ‘Boolean value’;

--------------
Create table
--------------
CREATE TABLE tablename(
   column1 name datatype PRIMARYKEY,
   column2 name data type,
   column3 name data type.
   )

------------------------------------------------
CURD operations (Create, Update, Read, Delete)
------------------------------------------------
INSERT INTO <tablename>
(<column1 name>, <column2 name>....)
VALUES (<value1>, <value2>....)
USING <option>

(example) 
cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city,
   emp_phone, emp_sal) VALUES(1,'ram', 'Hyderabad', 9848022338, 50000);

cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city,
   emp_phone, emp_sal) VALUES(2,'robin', 'Hyderabad', 9848022339, 40000);

cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city,
   emp_phone, emp_sal) VALUES(3,'rahman', 'Chennai', 9848022330, 45000);


--------------------------------------------------
 How to check which tables are in given Keyspace
--------------------------------------------------
Describe Keyspaces; 
- This command lists all the keyspaces in a cluster. Given below is the usage of this command.
