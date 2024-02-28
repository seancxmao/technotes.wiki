# Flink

## Dev Setup

```
./mvnw clean install -DskipTests -Dfast -Pskip-webui-build -T 1C
```

* https://nightlies.apache.org/flink/flink-docs-release-1.19/docs/flinkdev/building/
* https://nightlies.apache.org/flink/flink-docs-release-1.19/docs/flinkdev/ide_setup/
* https://nightlies.apache.org/flink/flink-docs-release-1.19/docs/flinkdev/ide_setup/#compilation-fails-with-package-sunmisc-does-not-exist

## Flink Versions

* https://cwiki.apache.org/confluence/display/FLINK/2.0+Release


## State Management

### State Evolution

Currently, schema evolution is supported only for POJO and Avro types. Therefore, if you care about schema evolution for state, it is currently recommended to always use either Pojo or Avro for state data types.

Note that Scala Case classes are not POJOs.

* https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/serialization/schema_evolution/
* https://issues.apache.org/jira/browse/FLINK-10896
* https://github.com/immerok/recipes/tree/main/kryo-migration
* https://stackoverflow.com/questions/64497904/state-schema-evolution-with-pojos
* https://stackoverflow.com/questions/64704634/flink-schema-evolution-not-working-for-pojo-class

### TTL

Based on what it says in [FLIP-25](https://cwiki.apache.org/confluence/display/FLINK/FLIP-25%3A+Support+User+State+TTL+Natively), StateTTL is only for keyed state.

Items stored in BroadcastState can only be written or cleared in the processBroadcastElement method of a BroadcastProcessFunction (or Keyed BroadcastProcessFunction) -- which means you'll have to do it as part of handling the receipt of another broadcast element. And you need to take care to use exactly the same logic in all of the parallel instances, as Flink expects every instance to be consistent about the contents of BroadcastState, and strange things could result if you do anything non-deterministic or instance-specific here.

One solution would be to broadcast stream records that are interpreted by the recipients as commands to expire earlier records from the broadcast state.

References:

* https://stackoverflow.com/questions/57424622/does-flink-support-state-ttl-for-broadcaststate

## Connectors

## General

* [FLIP-27: Refactor Source Interface](https://cwiki.apache.org/confluence/display/FLINK/FLIP-27%3A+Refactor+Source+Interface)
* [FLIP-143: Unified Sink API](https://cwiki.apache.org/confluence/display/FLINK/FLIP-143%3A+Unified+Sink+API)


### StreamingFileSink

We use StreamingFileSink to dump data from Kafka to HDFS. The file name on HDFS is like part-<subtaskIndex>-<partFileIndex>. Information about partFileIndex will be saved inside savepoint. When restarting from savepoint, the information about partFileIndex will be used to create new inprogress part files. If the savepoint is relatively old, the partFileIndex will be the same as existing complete files. On checkpointing, inprogress files are renamed to complete files. Flink has a bug that it invokes FileSystem.rename and supposes it will throw Exception if the complete file already exists. Actually FileSystem.rename for DistributedFileSystem will return false instead of throw Exception if rename fails. Thus Flink silently ignore rename failure and fails to move inprogress files to complete files. Since Spark does not read inprogress files which starts with ".", this leads to data loss.

* [FLINK-23725: HadoopFsCommitter, file rename failure](https://issues.apache.org/jira/browse/FLINK-23725)
* https://www.jianshu.com/p/ddb0593a1594
* https://github.com/apache/hadoop/blob/b6d19718204af02da6e2ed0b83d5936824371fc0/hadoop-hdfs-project/hadoop-hdfs-client/src/main/java/org/apache/hadoop/hdfs/protocol/ClientProtocol.java#L520

### Kafka Connector

flink job fail because of kafka producer create fail of "javax.management.InstanceAlreadyExistsException"

* https://issues.apache.org/jira/browse/FLINK-8093

FlinkKafkaConsumer同groupId消费问题深入分析

* https://guosmilesmile.github.io/2021/05/16/FlinkKafkaConsumer%E5%90%8CgroupId%E6%B6%88%E8%B4%B9%E9%97%AE%E9%A2%98%E6%B7%B1%E5%85%A5%E5%88%86%E6%9E%90/


## Monitoring and Alerting

* https://www.alibabacloud.com/blog/metrics-principles-and-practices-flink-advanced-tutorials_596634

## Misc

### Rate limit

* http://apache-flink-user-mailing-list-archive.2336050.n4.nabble.com/Flink-operator-throttle-td35133.html
* https://stackoverflow.com/questions/47228544/dynamically-throttle-flink-kafka-sources
* http://apache-flink-user-mailing-list-archive.2336050.n4.nabble.com/Rate-limit-processing-td11174.html#a11315
* http://apache-flink-mailing-list-archive.1008284.n3.nabble.com/Ratelimiting-in-the-Flink-Kafka-connector-td26581.html
* http://apache-flink-user-mailing-list-archive.2336050.n4.nabble.com/Rate-limit-processing-td11174.html
* http://apache-flink-mailing-list-archive.1008284.n3.nabble.com/Ratelimiting-in-the-Flink-Kafka-connector-td26581.html#a26716
* https://github.com/google/guava/blob/master/guava/src/com/google/common/util/concurrent/RateLimiter.java
* https://www.alibabacloud.com/blog/detailed-explanation-of-guava-ratelimiters-throttling-mechanism_594820
* https://www.baeldung.com/guava-rate-limiter

## Java and Scala

* [Support Java 17 (LTS)](https://issues.apache.org/jira/browse/FLINK-15736)
* https://flink.apache.org/2022/02/22/scala-free-in-one-fifteen/
* https://github.com/apache/flink-shaded
* https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/debugging/debugging_classloading/#inverted-class-loading-and-classloader-resolution-order
* https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/filesystems/plugins/
* https://cwiki.apache.org/confluence/display/FLINK/FLIP-265+Deprecate+and+remove+Scala+API+support
* [Remove all Scala APIs](https://issues.apache.org/jira/browse/FLINK-29741)

## RPC
In 1.18 release notes: October 24, 2023

> A year ago, [Lightbend announced](https://flink.apache.org/2022/09/08/regarding-akkas-licensing-change/) changing the license of future versions of Akka (2.7+) from Apache 2.0 to BSL. It was also announced that Akka 2.6, the version that Apache Flink uses, would receive security updates and critical bug fixes until September of 2023. As September 2023 was approaching, we decided to switch from Akka to [Apache Pekko](https://pekko.apache.org/) (incubating). Apache Pekko (incubating) is a fork of Akka 2.6.x, prior to the Akka project’s adoption of the Business Source License. Pekko recently released Apache Pekko 1.0.1-incubating, which enabled us to already use it in Flink 1.18 - just in time. While our mid-term plan is to drop the dependency on Akka or Pekko altogether (see [FLINK-29281](https://issues.apache.org/jira/browse/FLINK-29281)), the switch to Pekko presents a good short-term solution and ensures that the Apache Pekko and Apache Flink Community can address critical bug fixes and security vulnerabilities throughout our software supply chain.

* [Replace Akka by gRPC-based RPC implementation](https://issues.apache.org/jira/browse/FLINK-29281)
* [Replace Akka by Pekko](https://issues.apache.org/jira/browse/FLINK-32468)
* https://flink.apache.org/2023/10/24/announcing-the-release-of-apache-flink-1.18/#apache-pekko-instead-of-akka

## SDK/API

* [FLIP-131: Consolidate the user-facing Dataflow SDKs/APIs (and deprecate the DataSet API)](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=158866741)
* [FLIP-265 Deprecate and remove Scala API support](https://cwiki.apache.org/confluence/display/FLINK/FLIP-265+Deprecate+and+remove+Scala+API+support)
* [FLIP-408: [Umbrella] Introduce DataStream API V2](https://cwiki.apache.org/confluence/display/FLINK/FLIP-408%3A+%5BUmbrella%5D+Introduce+DataStream+API+V2)

## Documentation

* [FLIP-60: Restructure the Table API & SQL documentation](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=127405685)
* [FLIP-133: Rework PyFlink Documentation](https://cwiki.apache.org/confluence/display/FLINK/FLIP-133%3A+Rework+PyFlink+Documentation)
* [FLIP-157: Migrate Flink Documentation from Jekyll to Hugo](https://cwiki.apache.org/confluence/display/FLINK/FLIP-157%3A+Migrate+Flink+Documentation+from+Jekyll+to+Hugo)
* [Document FLIP-366: Support standard YAML for FLINK configuration](https://issues.apache.org/jira/browse/FLINK-34247)

