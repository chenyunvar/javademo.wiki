# ETCD 基础架构
![image](https://user-images.githubusercontent.com/64128942/190074477-bcfe16bb-e640-4342-b3b5-bede48c9d22f.png)
1. client层：提供简单易用的API
2. API层：client和server之间在etcdv2使用http协议，在etcdv3使用grpc协议，server之间通信使用raft算法保证数据一致性使用http协议
3. raft算法层：保证etcd多个节点之间数据的一致性，是etcd的基石和亮点
4. 逻辑层：kvserver模块、lease模块、auth鉴权模块
5. 存储层：boltdb数据库保证用户写入数据，日志模块WAL可保证etcd crash后数据不丢失

# ZK基础架构
![image](https://user-images.githubusercontent.com/64128942/190074688-e6ab05e1-73f2-4253-b8d1-66be9e291d4f.png)
1. Leader：负责进行投票的发起和决议，更新系统状态，Leader 是由选举产生;
2. Follower： 用于接受客户端请求并向客户端返回结果，在选主过程中参与投票;
3. Observer：为客户端提供读服务，如果是写服务则转发给 Leader。不参与选举过程中的投票，也不参与“过半写成功”策略。在不影响写性能的情况下提升集群的读性能。
4. Client：Zookeeper 的客户端，请求发起方。

# 应用场景
## 服务发现
在同一个分布式集群中的服务，要如何才能找到对方并建立连接。本质上来说，服务发现就是想要了解集群中是否有进程在监听 udp 或 tcp 端口，并且通过名字就可以查找和连接。
![image](https://user-images.githubusercontent.com/64128942/190075036-efa6f0a7-d8be-4c96-adda-28c1cb387202.png)

## 数据发布与订阅(配置中心)
将一些配置信息放到 ETCD/ZK 上进行集中管理。

这类场景的使用方式通常是这样：应用在启动的时候主动从 ETCD/ZK 获取一次配置信息，同时，在节点上注册一个 Watcher 并等待，以后每次配置有更新的时候，ETCD/ZK 都会实时通知订阅者，以此达到获取最新配置信息的目的。

## 分布式锁
分布式锁，这个主要得益于 etcd/zk 为我们保证了数据的强一致性。锁服务可以分为两类，一个是保持独占，另一个是控制时序。

* 所谓保持独占，就是所有试图来获取这个锁的客户端，最终只有一个可以成功获得这把锁。
* 控制时序，就是所有试图来获取这个锁的客户端，最终都是会被安排执行，只是有个全局时序了。

## 分布式队列

队列方面，简单地讲有两种，一种是常规的先进先出队列，另一种是要等到队列成员聚齐之后的才统一按序执行。

# ETCD VS ZK
* 应用场景：ETCD与ZK基本一样；
* 一致性协议： ETCD使用Raft协议， ZK使用ZAB（类PAXOS协议），前者容易理解，方便工程实现；
* 运维方面：ETCD部署简单方便运维，ZK使用Java编写引入大量的依赖，运维人员维护起来比较麻烦；
* API：ETCD提供HTTP+JSON, gRPC接口，跨平台跨语言，ZK需要使用其客户端；
* 访问安全方面：ETCD支持HTTPS访问，ZK在这方面缺失；