## kafka the definitive guide

### Broker

A single Kafka server is called a broker.

### Clusters

Within a cluster of brokers, one broker will also function as the cluster controller

一个 partition 会被分配给多个 broker, 但所有的消费者和生产者只会连接 leader 进行操作

### Producer

发送步骤

1. create ProducerRecord 包含 topic, key(可选 partition), value
2. 序列化
3. partitioner 根据 key 分配
4. msg加入batch，另一个线程发送
5. broker收到，写入成功返回topic，partition，offset

发送模式

1. Fire-and-forget 
2. Synchronous
3. Asynchronous

config

+ acks: 指定写入成功需 ack 的 partition replicas 数目
  + 0: 不等待任何写入成功，性能最高
  + 1: 等待leader写入成功，可能单点失败
  + all: 最安全，性能最低

+ max.in.flight.requests.per.connection 
  
    This controls how many messages the producer will send to the server without receiving responses.

    设置为1能保序

### Consumer

config

+ enable.auto.commit 
  
  default true

+ partition.assignment.strategy 
  + Range
  + RoundRobin

### Internals

Cluster Membership

register: create a ephemeral node in zookeeper

#### Controller

first broker: create /controler in zookeeper

When the controller notices that a broker left the cluster (by watching the relevant Zookeeper path), it knows that all the partitions that had a leader on that broker will need a new leader. It goes over all the partitions that need a new leader, determines who the new leader should be (simply the next replica in the replica list of that parti‐ tion), and sends a request to all the brokers that contain either the new leaders or the existing followers for those partitions. The request contains information on the new leader and the followers for the partitions. 

When the controller notices that a broker joined the cluster, it uses the broker ID to check if there are replicas that exist on this broker. If there are, the controller notifies both new and existing brokers of the change, and the replicas on the new broker start replicating messages from the existing leaders. 


### Replication

+ Leader replica
+ Follower replica 

Most clients can only read messages that were written to all in-sync replicas 

Partition Allocation 

+ To spread replicas evenly among brokers
+ To make sure that for each partition, each replica is on a different broker.
+ If the brokers have rack information (available in Kafka release 0.10.0 and higher), then assign the replicas for each partition to different racks if possible. 

count the number of partitions on each direc‐ tory and add the new partition to the directory with the fewest partitions. This means that if you add a new disk, all the new partitions will be created on that disk. 

split each partition into segments. By default, each segment contains either 1 GB of data or a week of data, whichever is smaller. As a Kafka broker is writing to a partition, if the seg‐ ment limit is reached, we close the file and start a new one. 

The segment we are currently writing to is called an active segment. The active seg‐ ment is never deleted, so if you set log retention to only store a day of data but each segment contains five days of data, you will really keep data for five days because we can’t delete the data before the segment is closed. 

If the producer is sending compressed messages, all the messages in a single producer batch are compressed together and sent as the “value” of a “wrapper message” 

#### Compaction

To compact a partition, the cleaner thread reads the dirty section of the partition and creates an in-memory map.

Once the cleaner thread builds the offset map, it will start reading off the clean seg‐ ments, starting with the oldest, and check their contents against the offset map. For each message it checks, if the key of the message exists in the offset map. If the key does not exist in the map, the value of the message we’ve just read is still the latest and we copy over the message to a replacement segment. If the key does exist in the map, we omit the message because there is a message with an identical key but newer value later in the partition. Once we’ve copied over all the messages that still contain the latest value for their key, we swap the replacement segment for the original and move on to the next segment. 

### Reliable

+ unclean.leader.election.enable: True
  
  allow out-of-sync replicas to become leaders

+ min.insync.replicas

when encountering a retriable error, to write it to a separate topic and continue. A separate consumer group can be used to handle retries from the retry topic, or one consumer can subscribe to both the main topic and to the retry topic, but pause the retry topic between retries.

### Pipeline



