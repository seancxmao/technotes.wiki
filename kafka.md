# Kafka

## General

* https://www.confluent.io/blog/5-things-every-kafka-developer-should-know


## Transaction

* https://www.confluent.io/blog/transactional-systems-with-apache-kafka/
* https://www.confluent.io/blog/transactions-apache-kafka/
* https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/
* http://mail-archives.apache.org/mod_mbox/kafka-users/201810.mbox/%3C7a242a4f-b284-c5af-52bf-2786194dc556@clarus.tech%3E

## Performance Tuning

### Compression

https://blog.cloudflare.com/squeezing-the-firehose/

* HDD to SSD
* compression with zstd

https://www.confluent.io/blog/apache-kafka-message-compression/

### Rebalance

https://hashedin.com/blog/re-balance-your-kafka-cluster/

### Client (Consumer and Producer)

* https://kafka.apache.org/documentation/#consumerconfigs
* https://kafka.apache.org/documentation/#producerconfigs
* https://learning.oreilly.com/library/view/kafka-the-definitive/9781491936153/ch04.html#idm45788273524792
* https://newrelic.com/blog/best-practices/kafka-best-practices
* https://strimzi.io/blog/2021/01/07/consumer-tuning/
* https://strimzi.io/blog/2020/10/15/producer-tuning/
* https://medium.com/@rinu.gour123/kafka-performance-tuning-ways-for-kafka-optimization-fdee5b19505b
* https://docs.confluent.io/cloud/current/client-apps/optimizing/index.html

```
receive.buffer.bytes
The size of the TCP receive buffer (SO_RCVBUF) to use when reading data. If the value is -1, the OS default will be used.

Type:	int
Default:	65536 (64 kibibytes)
Valid Values:	[-1,...]
Importance:	medium
```

```
max.partition.fetch.bytes
The maximum amount of data per-partition the server will return. Records are fetched in batches by the consumer. If the first record batch in the first non-empty partition of the fetch is larger than this limit, the batch will still be returned to ensure that the consumer can make progress. The maximum record batch size accepted by the broker is defined via message.max.bytes (broker config) or max.message.bytes (topic config). See fetch.max.bytes for limiting the consumer request size.

Type:	int
Default:	1048576 (1 mebibyte)
Valid Values:	[0,...]
Importance:	high
```

```
fetch.max.bytes
The maximum amount of data the server should return for a fetch request. Records are fetched in batches by the consumer, and if the first record batch in the first non-empty partition of the fetch is larger than this value, the record batch will still be returned to ensure that the consumer can make progress. As such, this is not a absolute maximum. The maximum record batch size accepted by the broker is defined via message.max.bytes (broker config) or max.message.bytes (topic config). Note that the consumer performs multiple fetches in parallel.

Type:	int
Default:	52428800 (50 mebibytes)
Valid Values:	[0,...]
Importance:	medium
```

```
fetch.min.bytes
The minimum amount of data the server should return for a fetch request. If insufficient data is available the request will wait for that much data to accumulate before answering the request. The default setting of 1 byte means that fetch requests are answered as soon as that many byte(s) of data is available or the fetch request times out waiting for data to arrive. Setting this to a larger value will cause the server to wait for larger amounts of data to accumulate which can improve server throughput a bit at the cost of some additional latency.

Type:	int
Default:	1
Valid Values:	[0,...]
Importance:	high
```

```
fetch.max.wait.ms
The maximum amount of time the server will block before answering the fetch request if there isn't sufficient data to immediately satisfy the requirement given by fetch.min.bytes.

Type:	int
Default:	500
Valid Values:	[0,...]
Importance:	low
```

```
max.poll.records
The maximum number of records returned in a single call to poll(). Note, that max.poll.records does not impact the underlying fetching behavior. The consumer will cache the records from each fetch request and returns them incrementally from each poll.

Type:	int
Default:	500
Valid Values:	[1,...]
Importance:	medium
```

```
send.buffer.bytes
The size of the TCP send buffer (SO_SNDBUF) to use when sending data. If the value is -1, the OS default will be used.

Type:	int
Default:	131072 (128 kibibytes)
Valid Values:	[-1,...]
Importance:	medium
```

## Send large messages

### broker side

It is recommended to leave the max message size default for the Kafka brokers and only override this at the topic level through topic-level configurations. The broker-side setting is message.max.bytesand the topic-side setting is max.message.bytes.

* max.message.bytes

You must also set the setting replica.fetch.max.bytes=10485880 so that your brokers can replicate the large messages correctly. This setting can only be set in the Kafka config files server.properties and must require a broker restart.

* replica.fetch.max.bytes

### Consumer Side

You must also change the max.partition.fetch.bytes configuration on the consumer side and your consumer clients. If this value is smaller than message.max.bytes the consumer will fail to fetch these messages and will get stuck on processing, which is very undesirable.

* max.partition.fetch.bytes

### Producer side

You must change the property max.request.size producer-side to ensure large messages can be sent.

* max.request.size

### References

* https://www.conduktor.io/kafka/how-to-send-large-messages-in-apache-kafka/
* https://stackoverflow.com/questions/54193852/is-this-possible-producer-batch-size-max-request-size-broker-max-message-by

## Resilience and Disaster Recovery

* https://innovation.ebayinc.com/tech/engineering/resiliency-and-disaster-recovery-with-kafka/

## Monitoring

* https://docs.confluent.io/platform/current/kafka/monitoring.html

* https://sematext.com/blog/kafka-metrics-to-monitor/

## MirrorMaker

* https://aiven.io/blog/5-reasons-why-you-should-be-using-mirrormaker-2

