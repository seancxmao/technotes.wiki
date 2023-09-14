# Hadoop

## Compatibility


Wire compatibility

* Hadoop 3 preserves wire compatibility with Hadoop 2 clients
* Distcp/WebHDFS compatibility is preserved

API compatibility

Hadoop 3 doesn’t preserve full API level compatibility due to the following changes

* Classpath – Dependency version bumps like guava
* Removal of deprecated APIs and tools
* Shell script rewrites
* Incompatible bug fixes

Hadoop’s wire protocols MUST also be forward compatible across minor releases within a major version according to the following:

* Client-Server compatibility MUST be maintained so as to allow users to continue using older clients even after upgrading the server (cluster) to a later version (or vice versa). For example, a Hadoop 2.1.0 client talking to a Hadoop 2.3.0 cluster.
* Client-Server compatibility MUST be maintained so as to allow users to upgrade the client before upgrading the server (cluster). For example, a Hadoop 2.4.0 client talking to a Hadoop 2.3.0 cluster. This allows deployment of client-side bug fixes ahead of full cluster upgrades. Note that new cluster features invoked by new client APIs or shell commands will not be usable. YARN applications that attempt to use new APIs (including new fields in data structures) that have not yet been deployed to the cluster can expect link exceptions.
* Client-Server compatibility MUST be maintained so as to allow upgrading individual components without upgrading others. For example, upgrade HDFS from version 2.1.0 to 2.2.0 without upgrading MapReduce.
* Server-Server compatibility MUST be maintained so as to allow mixed versions within an active cluster so the cluster may be upgraded without downtime in a rolling fashion.

References:

* https://stackoverflow.com/questions/57581636/can-hadoop-3-2-hdfs-client-be-used-to-work-with-hadoop-2-x-hdfs-nodes
* https://blog.cloudera.com/upgrading-clusters-workloads-hadoop-2-hadoop-3/
* https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/Compatibility.html