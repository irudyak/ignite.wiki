AWS infrastructure deployment framework simplifies deployment of `Cassandra/Ignite/Tests` clusters in Amazon and automates all the routine related to:

1. Creation and bootstrapping of required amount of EC2 instances for `Ignite/Cassandra/Tests` clusters
2. Runs load tests and wait for their completion
3. Collects all the load tests statistics from each EC2 instance and produce summary report
4. Provides Ganglia monitoring for your `Ignite/Cassandra/Tests` clusters