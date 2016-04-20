One of the benefits of Ignite Cassandra module is that - you don't need to care about Cassandra DDL syntax for table creation and Java to Cassandra type mapping details. 

You just need to build XML configuration document ([persistence descriptor](https://github.com/irudyak/ignite/wiki/Base-concepts#persistence)) which specifies how Ignite cache keys and values should be serialized/deserialized to/from Cassandra. Based on this settings all the absent Cassandra keyspaces and tables will be created automatically. The only requirement for all this "magic" to work:

***
**IN THE CONNECTION SETTINGS FOR CASSANDRA, YOU SHOULD SPECIFY USER HAVING ENOUGH PERMISSIONS TO CREATE KEYSPACES/TABLES**
***

However, for some of the deployments it's not possible - because of the very strict security policy. Thus the only solution in a such situation is to provide DDL scripts for DevOps team to create all the necessary Cassandra keyspaces/tables in advance. 

That's the exact use-case for DDL generator utility - it generates DDLs from [persistence descriptors](https://github.com/irudyak/ignite/wiki/Base-concepts#persistence)

Syntax sample:

`java org.apache.ignite.cache.store.cassandra.utils.DDLGenerator /opt/dev/ignite/persistence-settings-1.xml /opt/dev/ignite/persistence-settings-2.xml`

Output sample:

``````
-------------------------------------------------------------
DDL for keyspace/table from file: /opt/dev/ignite/persistence-settings-1.xml
-------------------------------------------------------------

create keyspace if not exists test1
with replication = {'class' : 'SimpleStrategy', 'replication_factor' : 3} and durable_writes = true;

create table if not exists test1.primitive_test1
(
 key int,
 value int,
 primary key ((key))
);

-------------------------------------------------------------
DDL for keyspace/table from file: /opt/dev/ignite/persistence-settings-2.xml
-------------------------------------------------------------

create keyspace if not exists test1
with REPLICATION = {'class' : 'SimpleStrategy', 'replication_factor' : 3} AND DURABLE_WRITES = true;

create table if not exists test1.pojo_test3
(
 company text,
 department text,
 number int,
 first_name text,
 last_name text,
 age int,
 married boolean,
 height bigint,
 weight float,
 birth_date timestamp,
 phones blob,
 primary key ((company, department), number)
) 
with comment = 'A most excellent and useful table' AND read_repair_chance = 0.2 and clustering order by (number desc);

``````

Just don't forget to set **CLASSPATH** environment variable correctly:

1. Include jar file for Ignite Cassandra module (`ignite-cassandra-<version-number>.jar`) in your CLASSPATH.
2. If you are using **POJO** persistence strategy for some of your custom java classes you need to include jars with these classes in your CLASSPATH as well.