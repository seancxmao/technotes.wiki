# Flink

## State Management

### State Evolution

Currently, schema evolution is supported only for POJO and Avro types. Therefore, if you care about schema evolution for state, it is currently recommended to always use either Pojo or Avro for state data types.

Note that Scala Case classes are not POJOs.

* https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/serialization/schema_evolution/
* https://issues.apache.org/jira/browse/FLINK-10896
* https://github.com/immerok/recipes/tree/main/kryo-migration
* https://stackoverflow.com/questions/64497904/state-schema-evolution-with-pojos
* https://stackoverflow.com/questions/64704634/flink-schema-evolution-not-working-for-pojo-class

## Connectors

### StreamingFileSink

We use StreamingFileSink to dump data from Kafka to HDFS. The file name on HDFS is like part-<subtaskIndex>-<partFileIndex>. Information about partFileIndex will be saved inside savepoint. When restarting from savepoint, the information about partFileIndex will be used to create new inprogress part files. If the savepoint is relatively old, the partFileIndex will be the same as existing complete files. On checkpointing, inprogress files are renamed to complete files. Flink has a bug that it invokes FileSystem.rename and supposes it will throw Exception if the complete file already exists. Actually FileSystem.rename for DistributedFileSystem will return false instead of throw Exception if rename fails. Thus Flink silently ignore rename failure and fails to move inprogress files to complete files. Since Spark does not read inprogress files which starts with ".", this leads to data loss.

* [FLINK-23725: HadoopFsCommitter, file rename failure](https://issues.apache.org/jira/browse/FLINK-23725)
* https://www.jianshu.com/p/ddb0593a1594
* https://github.com/apache/hadoop/blob/b6d19718204af02da6e2ed0b83d5936824371fc0/hadoop-hdfs-project/hadoop-hdfs-client/src/main/java/org/apache/hadoop/hdfs/protocol/ClientProtocol.java#L520
