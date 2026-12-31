# RocketMQ Streams 概览
RocketMQ Streams是基于RocketMQ的轻量级流计算引擎。能以SDK方式被应用依赖，无须部署复杂的流计算服务端即可获得流计算能力。
因此具有资源消耗少、扩展性好、支持流计算算子丰富的特点。

## 整体架构
![总体架构](https://raw.githubusercontent.com/apache/rocketmq-site/c2d994cb755407a9874a722bcb4a714c146d4591/docs/picture/33rocketmq-streams/%E6%80%BB%E4%BD%93-1.png)

数据从RocketMQ中被RocketMQ-streams消费，经过处理最终被写回到RocketMQ。

![总体架构](https://raw.githubusercontent.com/apache/rocketmq-site/c2d994cb755407a9874a722bcb4a714c146d4591/docs/picture/33rocketmq-streams/%E6%80%BB%E4%BD%93-2.png)

数据被RocketMQ Consumer消费，进入处理拓扑被算子处理，如果流处理任务中含有算子keyBy，则需要将数据按照Key进行分组，将分组数据写入shuffle topic。后续算子从
shuffle topic消费。如果还涉及count之类有状态算子，那么计算时需要读写state topic，计算结束后，将结果写回到RocketMQ中。


## 消费模型

![img_2.png](https://raw.githubusercontent.com/apache/rocketmq-site/c2d994cb755407a9874a722bcb4a714c146d4591/docs/picture/33rocketmq-streams/%E6%B6%88%E8%B4%B9%E6%A8%A1%E5%9E%8B.png)

计算实例实质上是依赖了Rocket-streams SDK的client，因此，计算实例消费的MQ依赖RocketMQ rebalance分配，
计算实例总个数也不能大于消费总MQ个数，否则将有部分计算实例处于等待状态，消费不到数据。

一个计算实例可以消费多个MQ，一个实例内也只有一张计算拓扑图。

## 状态
![img_3.png](https://raw.githubusercontent.com/apache/rocketmq-site/c2d994cb755407a9874a722bcb4a714c146d4591/docs/picture/33rocketmq-streams/%E7%8A%B6%E6%80%81%E5%AD%98%E5%82%A8.png)

对于有状态算子，比如count，需要先对count算子进行分组，然后才能求和。分组算子keyBy会将数据按照分组的key重新写回RocketMQ，并且使相同key写入同一分区（这一过程称作shuffle），
保证这个含有相同key的数据被同一个消费者消费。 状态本地依赖RocksDB加速读取，远程依赖RocketMQ做持久化。


## 扩缩容

![img.png](https://raw.githubusercontent.com/apache/rocketmq-site/c2d994cb755407a9874a722bcb4a714c146d4591/docs/picture/33rocketmq-streams/RocketMQ-streams%E6%89%A9%E7%BC%A9%E5%AE%B9.png)

当计算实例从3个缩容到2个，借助于RocketMQ集群消费模式下的rebalance功能，被消费的分片MQ会在计算实例之间重新分配。Instance1上消费的MQ2和MQ3被分配到Instance2和Instance3上，
这两个MQ的状态数据也需要迁移到Instance2和Instance3上，这也暗示，状态数据是根据源数据分片MQ保存的；扩容则是刚好相反的过程。

