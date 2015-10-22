Ignite Cassandra module implements [persistent store](https://apacheignite.readme.io/docs/persistent-store) for Ignite caches by utilizing Cassandra as a persistent storage for expired cache records.

It functions pretty much the same way like [CacheJdbcBlobStore](https://apacheignite.readme.io/docs/persistent-store#cachejdbcblobstore) and [CacheJdbcPojoStore](https://apacheignite.readme.io/docs/persistent-store#cachejdbcpojostore), but provides such additional benefits:

1. Utilizes [Apache Cassandra](http://cassandra.apache.org/), which is a very high performance and scalable key-value storage.
2. Combines functionality of Blob and Pojo storage, allowing to specify 