## Redis streams

streams 是 Redis 在 2018年5月 release 的 5.0 版本中新加入的特性，提供了类似 kafka 的语义。

    Consumer groups were initially introduced by the popular messaging system called Kafka (TM). Redis reimplements a similar idea in completely different terms, but the goal is the same: to allow a group of clients to cooperate consuming a different portion of the same stream of messages.

Redis streams 对任何一个 stream (类似 kafka 中的 topic) 提供了两种获取 message 方式:

1. client 通过指定 offset 获取消息，该种方式需要 client 自己保存已处理完成消息的 offset
2. 创建一个 consumer group, 在同一个 group 的多个消费者共享一段数据，redis server 保存所有 group 已消费的 message offset 记录，消费者消费完某条 message 后向 redis server 发送 ack, 否则，已 deliver 未 ack 的消息在 redis server 中呈 pending 状态，同一个消费者挂掉重启后可继续获取属于自己的 pending message，见我写的 golib 中 redis Subscriber [实现](http://git.tianrang-inc.com/ai-traffic-light/golib/blob/master/pubsub/redis/redis.go)

关于redis streams 更多说明，详见[Introduction to Redis Streams](https://redis.io/topics/streams-intro)

目前，我们所有使用 redis streams 的服务都是采用创建 consumer group 的方式进行消费。这种方式的缺陷在于，处理 message 和 ack 之间存在 gap, 如果服务在处理完 message 和向 redis server 发送 ack 之间挂掉，会导致该条 message 被消费多于一次。但考虑到在人工智能信号灯服务中该种情况并不会造成什么太大的问题，而追求严格的 exactly-once 花费太大，所以至少在目前的需求下，该种方式没有特别大的问题。

### 和 kafka 的一些区别

+ redis streams 没有 partition 的概念，如果一定需要的话，只能自己在应用层面把数据放到不同的 streams 里模拟 partition
+ redis 的 AOF 持久化机制, 如果设置 ```appendfsync always ```, 对性能影响实在太大，目前都是配置成 ```appendfsync everysec```, 所以如果 redis 挂掉的话，会丢失最近的一秒数据。采用搭建 redis cluster的方式可能能够缓解这种状况，提高可靠性。


## Spark streaming

### Api

spark 目前存在两套 streaming 的 api:

1. 老的 Spark Streaming(DStreams), 不支持 event time 的处理，并且可以预见 spark 官方对其的支持也会越来越少。如果是要对 event time 做处理，使用这套 api 并不会比手工写代码省多少事。
2. Structured Streaming, 基于 google 论文 [The Dataflow Model](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf)，从2016年开始开发的新流处理引擎。支持针对 event time 的处理，在 input replayable(例如 kafka, redis streams 理论上也可以，但目前还没有支持) 的情况下提供 exactly-once 的语义。

但请注意，这里 exactly-once 的语义仅仅指的是 streaming 计算过程中，当输出计算结果的的时候，Output 一定要支持 idempotent write 才能保证 end-to-end exactly-once。

很明显,kakfa 并不支持 idempotent write, 所以如果使用 structured streaming 处理完数据后输出到 kafka 形成新的流，新流只能保证 at-least-once 而非 exactly-once, 仍然需要下游应用自己处理 message 重复的问题。更详细的论述，请参考 Structured Streaming [doc](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) 和 [paper](https://cs.stanford.edu/~matei/papers/2018/sigmod_structured_streaming.pdf)

### 支持

message queue

+ kafka: 基本已经成为业界标准，spark对其有官方支持
+ redis: 首先，spark 官方基本上不太可能支持 redis, 见 [pull request](https://github.com/apache/spark/pull/2348)。RedisLabs 实现了第三方支持 redis 的库 [spark-redis](https://github.com/RedisLabs/spark-redis)。但目前该库只支持 DStreams 的 Api, 对 Structured Streaming 的支持还在开发中，见 [pull request](https://github.com/RedisLabs/spark-redis/pull/129)，并且不支持 python api.

语言

+ Python: 目前看来,如果只限于使用官方支持的工具的话，Python 还勉强能使用，但一旦要使用例如 spark-redis 这样的第三方库，Python 就会非常麻烦。
+ Scala: 毫无疑问，有能力使用 Scala 的话，Scala 是最适合的。

### 可能的优缺点

优点

+ 处理单机没法处理的数据量(是不是真的有这种量？)
+ 不用手工处理 event time 和 fault tolerance，减少心智负担。

缺点

+ 开发者必须学习 spark api 的使用，内部运行机制，可能还要学习 Scala 或 Java
+ 灵活性上必然不如手工写代码
+ 大部分情况, 尤其在单机能够 handle 的情况下，这类框架生成的任务性能必然不如良好的手工代码，见 [Command-line Tools can be 235x Faster than your Hadoop Cluster](https://adamdrake.com/command-line-tools-can-be-235x-faster-than-your-hadoop-cluster.html)

## 应用

因为并不完全清楚公司内部对流式数据处理的具体需求，以下仅是一些可能应用的猜想。

微软内部有一套名叫 cosmos 的大数据处理系统，提供了相对比较友好的 gui 操作界面(尽管对不喜欢用 gui 的程序员不算友好)。用户可以在界面上拖拽各种数据源和数据处理脚本拼接成一个数据处理 DAG，组合成一个相对复杂的 pipeline, 然后提交任务，系统就会自动调度执行。

这个系统有如下优点:

1. 数据源大都是公开的，比如 bing 的 query 记录，任何人都可以直接将这些数据源引用到自己的 pipeline 中。同时，各类 pipeline 生成的结果也可以输出到系统中作为其它任务的数据源，如从 query 记录中生成的 n-gram model
2. 数据处理脚本同样是公开共享的，只要输入符合格式，可以将别人的数据处理脚本甚至 pipeline 直接应用到自己的数据流程中。
3. 只要数据源输入和数据处理脚本没有修改，中间结果会被缓存防止重复计算。

虽然 cosmos 平台只是针对静态数据的批处理，并不涉及流计算(至少当时是)，但可以给设计类似的系统带来一些启发。

例如系统中可能会存在两种数据形式，存在于 kafka 中动态的流数据，或是数据库中静态的表数据，应该有平台让用户对数据源进行观察和管理 (例如修改数据源的 name, description, 提供数据源的 schema 和一些 stat 信息)。

同时，无论是让外部用户自定义计算方式，或是给内部运营人员提供效率工具，针对每种数据源，应提供一些通用的算子(算子的范围和使用方式可能是个难点)供用户自定义计算流程，后台生成相对应的批/流处理任务执行。

处理任务可能直接给出一个最终结果供用户查看(比如统计上个月的某某指标)，或者是一个旧流到新流的转换，比如交通中的 link 速度数据流计算得到路段均速数据流，针对流到流的情况，因为它是一个理论上永远在运行的任务，很容易挤占服务资源，如何进行管理可能需要针对应用场景进行进一步分析。