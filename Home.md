Ignite Cassandra module implements [persistent store](https://apacheignite.readme.io/docs/persistent-store) for Ignite caches by utilizing Cassandra as a persistent storage for expired cache records.

It functions pretty much the same way like [CacheJdbcBlobStore](https://apacheignite.readme.io/docs/persistent-store#cachejdbcblobstore) and [CacheJdbcPojoStore](https://apacheignite.readme.io/docs/persistent-store#cachejdbcpojostore), but provides such additional benefits:

1. Utilizes [Apache Cassandra](http://cassandra.apache.org/), which is a very high performance and scalable key-value storage.
2. Automatically creates all necessary tables (and keyspaces) in Cassandra if they are absent. 
3. You can optionally specify the settings (replication factor, replication strategy, bloom filter and etc.) for Cassandra tables which should be created.
4. Combines functionality of BLOB and POJO storage, allowing to specify how you prefer to store (as a BLOB or as a POJO) key-value pairs from your Ignite cache.
5. Supports [Standard Java](https://docs.oracle.com/javase/tutorial/jndi/objects/serial.html) and [Kryo](https://github.com/EsotericSoftware/kryo) serialization for key-values which should be stored as a BLOB in Cassandra
6. Supports Cassandra [secondary indexes](http://docs.datastax.com/en/cql/3.0/cql/cql_reference/create_index_r.html) (including custom indexes) through persistence configuration settings for particular Ignite cache or such settings could be detected automatically if you configured [SQL Indexes by Annotations](https://apacheignite.readme.io/docs/sql-queries#configuring-sql-indexes-by-annotations) using `@QuerySqlField` annotation
7. Supports [Affinity Collocation](https://apacheignite.readme.io/docs/affinity-collocation) for the POJO key classes having one of their fields annotated by `@AffinityKeyMapped`. In a such way, key-values pairs which were stored on one node in Ignite cache will be also stored (collocated) on one node in Cassandra.