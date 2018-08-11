# java系统学习及知识点掌握

### 基础知识
> 了解HashMap、HashTable、ConcurrentHashmap的区别与实现(*必须掌握HashMap*)

>> 了解hashMap的实现原理，了解hash碰撞原理，了解hashmap在扩容时出现线程不安全的原因。

> 了解List、ArrayList、LinkList、Set、vector的区别

> 参数的值传递与地址传递

> 掌握阻塞队列与非阻塞队列的区别与应用场景

> 了解堆、栈的基本实现原理

> 了解下jdk1.8后的新特性，尤其lambda表达式

### maven
> 了解install、package、deploy的区别

> 了解maven的生命周期

### 多线程
** 建议阅读多线程方面的书籍 **
> 了解多线程如何发生并发问题

> 了解实现锁的方法

> synchronized锁的形式，类锁、对象锁的区别与并发的现象。

> 了解Lock、ReentrantLock、ReentrantReadWriteLock

> 掌握如何使用synchronized与Lock锁

> 掌握可重入锁与非可重入锁的概念

> 掌握公平锁与非公平锁的概念，并区别synchronized与Lock能否实现公平锁，如何实现

> 了解学习java.concurrent包

### 设计模式
> 介绍几种自己熟悉或使用到的设计模式

> 掌握单例模式，必须能写出一个完美的单例模式的代码

> 了解代理模式

### jvm虚拟机
买本jvm虚拟机的书看看，掌握下jvm

### mysql
> mybatis中${param1}与#{param1}的区别，采用方式及原因

> 如何排查慢sql

> 如何优化慢sql

> 了解索引实现的原理

> 了解悲观锁与乐观锁，了解如何实现乐观锁及优缺点

### nosql数据库
> 掌握redis的几种数据类型

> 了解redis的hashmap如何实现
> 了解redis的生存时间
> 了解redis的SortSet怎么实现排序
> 了解redis集群、了解redis分片
> 了解RabbitMQ

### 分布式
> 了解分布式系统如何生成唯一订单编号
> 了解分布式系统如何划分项目模块
> 了解分布式系统的注册中心（zookpeer、erueka）
> 了解erueka的节点数量及原理
> 了解eureka/zookpeer如何实现调用
> 了解分布式事务如何实现