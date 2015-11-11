To setup Cassandra as a persistent store you should set `CacheStoreFactory` to for your Ignite cache to `org.apache.ignite.cache.store.cassandra.CassandraCacheStoreFactory`. 

This could be done using Spring context configuration like this:

```xml
<bean id="ignite.cfg" class="org.apache.ignite.configuration.IgniteConfiguration">
    <property name="cacheConfiguration">
        <list>
            ...
            <!-- Configuring persistence for "cache1" cache -->
            <bean class="org.apache.ignite.configuration.CacheConfiguration">
                <property name="name" value="cache1"/>
                <!-- Tune on Read-Through and Write-Through mode -->
                <property name="readThrough" value="true"/>
                <property name="writeThrough" value="true"/>
                <!-- Specifying CacheStoreFactory -->
                <property name="cacheStoreFactory">
                    <bean class="org.apache.ignite.cache.store.cassandra.CassandraCacheStoreFactory">
                        <!-- Datasource configuration bean which is responsible for Cassandra connection details -->
                        <property name="dataSourceBean" value="cassandraDataSource"/>
                        <!-- Persistent settings bean which is responsible for the details of how objects will be persisted to Cassandra -->
                        <property name="persistenceSettingsBean" value="cache1_persistence_settings"/>
                    </bean>
                </property>
            </bean>
            ...
        </list>
        ...
    </property>
</bean>

```

There are two main properties which should be specified for `CassandraCacheStoreFactory`:
- **dataSourceBean** - instance of `org.apache.ignite.cache.store.cassandra.utils.datasource.DataSource` class responsible for all the aspects of Cassandra database connection (credentials, contact points, read/write consistency level, load balancing policy and etc...)
- **persistenceSettingsBean** - instance of `org.apache.ignite.cache.store.cassandra.utils.persistence.KeyValuePersistenceSettings` class responsible for all the aspects of how objects should be persisted into Cassandra (keyspace and its options, table and its options, partition and cluster key options, POJO object fields mapping, secondary indexes, serializer for BLOB objects and etc...)

><sup>**Current implementation of `org.apache.ignite.cache.store.cassandra.utils.datasource.DataSource` doesn't implement `Serializable`, thus for distributed Ignite clusters, `CassandraCacheStoreFactory` could only be setup through Spring XML file, but not from code.**

In the below section these two beans and their configuration settings will be described in details.

##DataSourceBean

This bean stores all the details required for Cassandra database connection and CRUD operations. In the table below you can find all the bean properties:

| Property      | Default          | Description |
| :-------------| :----------------| :-----|
| user      |  | <sup>User name used to connect to Cassandra |
| password  |  |   <sup>User password used to connect to Cassandra |
| port |  | <sup>Port to use to connect to Cassandra (if it's not provided in connection point specification) |
| contactPoints |  | <sup>Array of contact points (**hostaname:[port]**) to use for Cassandra connection |
| maxSchemaAgreementWaitSeconds | 10 sec | <sup>Maximum time to wait for schema agreement before returning from a DDL query |
| protocolVersion | 3 | <sup>Specifies what version of Cassandra driver protocol should be used (could be helpful for backward compatibility with old versions of Cassandra) |
| compression |  | <sup>Compression to use for the transport. Supported compressions: **snappy**, **lz4** |
| useSSL | false | <sup>Enables the use of SSL |
| sslOptions | false | <sup>Enable the use of SSL using the provided options |


**TBD**