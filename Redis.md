#Redis

##一、介绍
Redis是一款开源的软件,基于BSD许可的,高级键值(key-value)缓存(cache)和存储(store)系统。Redis 采用内存 (in-memory) 数据集 (dataset),由于Redis的键包括string,hash,list,set,sorted set,bitmap和hyperloglog所以常常被称为数据结构服务器.


###1.Redis的优势
* 丰富的(资料形态)操作
* Hash、Lists、Sets、Sorted Sets、HyperLogLog等
* 内建replication及cluster
* 就地更新(in-place update)形态
* 支持持久化(磁盘)
* 避免雪崩效应
* 自动故障转移
* lua脚本
* 事物机制
* in-memory

> Redis3.0新特性是集群(Redis Cluster)提供Redis功能子集(比如不支持多数据库)的分布式、容错的实现(最多支持1000节点).

##二、安装前环境准备：

```
	1.确保可以访问互联网并且解析正常 
	2.配置好Gentoo的Portage源 
	3.根据需要选择USE标记和MongoDB版本
```

###1.1 配置网络环境

```
~$ echo “config_eno1="10.0.0.50/23"” >> /etc/conf.d/net
~$ echo "routes_eno1="default via 10.0.0.1"" >> /etc/conf.d/net
~$ echo "nameserver=8.8.8.8" >> /etc/resolv.conf
```	
验证网络环境：

	~$ ping www.baidu.com
	
###1.2 配置Portage源

	~$ echo "GENTOO_MIRRORS="http://mirrors.ustc.edu.cn/gentoo/"" >> /etc/portage/make.conf
	~$ mdir /etc/portage/repos.conf
	~$ vim /etc/portage/repos.conf/gentoo.conf
		[DEFAULT]
		main-repo = gentoo
		
		[gentoo]
		location = /usr/portage
		sync-type = rsync
		sync-uri = rsync://mirrors.163.com/gentoo-portage/
		auto-sync = yes
		
###1.3 选择版本和USE标记

查看可用版本需要先安装eix命令

	~$ emerge -av eix

使用eix查看dev-db/redis可用版本：

![](https://img1.doubanio.com/view/photo/photo/public/p2325719309.jpg)


## 三、安装redis

安装redis：

```
~$ emerge -av dev-db/redis-3.0.4
```

启动redis服务:

```
~$ redis-server
```
会显示如下提示，根据提示是说没有指明配置文件：

![](https://img1.doubanio.com/view/photo/photo/public/p2325718154.jpg)


指定配置文件再次启动：

```
~$ redis-server /etc/redis.conf
```
此次没在有任何信息提示，会占据命令行终端


查看服务是否启动成功：

```
~$ ps aux | grep redis
root      7800  0.0  0.0 144720  4168 pts/2    Sl+  14:39   0:00 redis-server 127.0.0.1:6379

或

~$ redis-cli
127.0.0.1:6379>set name "xiangming"
OK
127.0.0.1:6379> get name
“xiangming”
```

关闭客户端

```
127.0.0.1:6379> redis-cli shutdown

```


添加开机启动服务：

```
~$ rc-update add redis default
```

##四、配置redis

###1.配置文件说明

redis.conf 配置项说明如下:

daemonize no

	Redis默认不是以守护进程的方式运行，可以通过该配置项修改，使用yes启用守护进程
    
pidfile /var/run/redis.pid

	当Redis以守护进程方式运行时，Redis默认会把pid写入/var/run/redis.pid文件，可以通过pidfile指定
    
port 6379
	
	指定Redis监听端口，默认端口为6379，作者在自己的一篇博文中解释了为什么选用6379作为默认端口，因为6379在手机按键上MERZ对应的号码，而MERZ取自意大利歌女Alessia Merz的名字

bind 127.0.0.1
	
	绑定的主机地址
    
timeout 300
	
	当客户端闲置多长时间后关闭连接，如果指定为0，表示关闭该功能

loglevel verbose
	
	指定日志记录级别，Redis总共支持四个级别：debug、verbose、notice、warning，默认为verbose
    
logfile stdout
	
	日志记录方式，默认为标准输出，如果配置Redis为守护进程方式运行，而这里又配置为日志记录方式为标准输出，则日志将会发送给/dev/null
    
databases 16

	设置数据库的数量，默认数据库为0，可以使用SELECT <dbid>命令在连接上指定数据库id


 save (seconds) (changes)

	指定在多长时间内，有多少次更新操作
	就将数据同步到数据文件，可以多个条件配合
    
    Redis默认配置文件中提供了三个条件：
    save 900 1  # 900秒（15分钟）内有1个更改
    save 300 10 # 300秒（5分钟）内有10个更改
    save 60 10000 # 60秒内有10000个更改
 
rdbcompression yes

	指定存储至本地数据库时是否压缩数据，默认为yes，Redis采用LZF压缩，如果为了节省CPU时间，可以关闭该选项，但会导致数据库文件变的巨大
    
dbfilename dump.rdb
	
	指定本地数据库文件名，默认值为dump.rdb
    
dir ./
	
	指定本地数据库存放目录
    
slaveof <masterip> <masterport>

	设置当本机为slav服务时，设置master服务的IP地址及端口，在Redis启动时，它会自动从master进行数据同步
    
masterauth <master-password>
 	
 	当master服务设置了密码保护时，slav服务连接master的密码
   
requirepass foobared
	
	设置Redis连接密码，如果配置了连接密码，客户端在连接Redis时需要通过AUTH <password>命令提供密码，默认关闭
    
maxclients 128

	设置同一时间最大客户端连接数，默认无限制，Redis可以同时打开的客户端连接数为Redis进程可以打开的最大文件描述符数，如果设置 maxclients 0，表示不作限制。当客户端连接数到达限制时，Redis会关闭新的连接并向客户端返回max number of clients reached错误信息
    
maxmemory (bytes)

	指定Redis最大内存限制，Redis在启动时会把数据加载到内存中，达到最大内存后，Redis会先尝试清除已到期或即将到期的Key，当此方法处理 后，仍然到达最大内存设置，将无法再进行写入操作，但仍然可以进行读取操作。Redis新的vm机制，会把Key存放内存，Value会存放在swap区
    
appendonly no

	指定是否在每次更新操作后进行日志记录，Redis在默认情况下是异步的把数据写入磁盘，如果不开启，可能会在断电时导致一段时间内的数据丢失。因为 redis本身同步数据文件是按上面save条件来同步的，所以有的数据会在一段时间内只存在于内存中。默认为no
    
appendfilename appendonly.aof
	
	指定更新日志文件名，默认为appendonly.aof
     
appendfsync everysec

	指定更新日志条件，共有3个可选值： 
    no：表示等操作系统进行数据缓存同步到磁盘（快） 
    always：表示每次更新操作后手动调用fsync()将数据写到磁盘（慢，安全） 
    everysec：表示每秒同步一次（折衷，默认值）
    
 
vm-enabled no
	
	指定是否启用虚拟内存机制，默认值为no，简单的介绍一下，VM机制将数据分页存放，由Redis将访问量较少的页即冷数据swap到磁盘上，访问多的页面由磁盘自动换出到内存中（在后面的文章我会仔细分析Redis的VM机制）

vm-swap-file /tmp/redis.swap
	
	虚拟内存文件路径，默认值为/tmp/redis.swap，不可多个Redis实例共享
     
vm-max-memory 0
	
	将所有大于vm-max-memory的数据存入虚拟内存,无论vm-max-memory设置多小,所有索引数据都是内存存储的(Redis的索引数据 就是keys),也就是说,当vm-max-memory设置为0的时候,其实是所有value都存在于磁盘。默认值为0
     
vm-page-size 32Redis

	swap文件分成了很多的page，一个对象可以保存在多个page上面，但一个page上不能被多个对象共享，vm-page-size是要根据存储的 数据大小来设定的，作者建议如果存储很多小对象，page大小最好设置为32或者64bytes；如果存储很大大对象，则可以使用更大的page，如果不 确定，就使用默认值
    
vm-pages 134217728

	设置swap文件中的page数量，由于页表（一种表示页面空闲或使用的bitmap）是在放在内存中的，，在磁盘上每8个pages将消耗1byte的内存。
     
vm-max-threads 4
	
	设置访问swap文件的线程数,最好不要超过机器的核数,如果设置为0,那么所有对swap文件的操作都是串行的，可能会造成比较长时间的延迟。默认值为4
     
glueoutputbuf yes

	设置在向客户端应答时，是否把较小的包合并为一个包发送，默认为开启
    
hash-max-zipmap-entries 64
hash-max-zipmap-value 512
	
	指定在超过一定的数量或者最大的元素超过某一临界值时，采用一种特殊的哈希算法
    
activerehashing yes

	指定是否激活重置哈希，默认为开启（后面在介绍Redis的哈希算法时具体介绍）
    
include /path/to/local.conf
	
	指定包含其它的配置文件，可以在同一主机上多个Redis实例之间使用同一份配置文件，而同时各个实例又拥有自己的特定配置文件
    


###2. CONFIG命令查看或设置配置项

语法格式：

```
127.0.0.1:6379>CONFIG GET confg_setting_name 
```

示例：

```
127.0.0.1:6379> config get logfile
1) "logfile"
2) "/var/log/redis/redis.log"
```

使用*号获取所有配置

```
127.0.0.1:6379> config get *
....
....
127) "notify-keyspace-events"
128) ""
129) "bind"
130) "127.0.0.1"
```

##五、数据类型

五种数据类型：

* string(字符串)
* hash(哈希)
* list(列表)
* set(集合)
* zset(sorted set：有序集合)

###1.字符串
　　字符串是Redis最基本的数据类型。Redis字符串是二进制安全的,也就是说，一个Redis字符串可以包含任意类型的数据，例如一张JPEG图像，或者一个序列化的Ruby对象。也可以理解成与Memcached一模一样的类型，一个key对应一个value。

> 一个字符串最大为 512M 字节

示例：name为键,对应的值为“moxiu”

```
127.0.0.1:6379>  set group "moxiu"
OK
127.0.0.1:6379>  get group
"moxiu"

```

###2.哈希

　　哈希是string类型的field与value之间的映射表,所以是表示对象的理想数据类型(例如:一个用户对象有多个字段,像用户名,姓氏,年龄等等),使用与存储对象。

* HMSET 命令为哈希设置多个字段
* HGET 检索一个单独的字段
* HMGET 类似于 HGET

示例：user为键 username xiangming group moxiu等为值

```
127.0.0.1:6379> HMSET user username xiangming group moxiu site www.moxiu.com
OK
127.0.0.1:6379> HGETALL user
1) "username"
2) "xiangming"
3) "group"
4) "moxiu"
5) "site"
6) "www.moxiu.com"

```
> 每个hash可以存储键值对40多亿

###3.列表
	
　　列表是简单的字符串列表，按照插入顺序排序。你可以添加一个元素导列表的头部（左边）或者尾部（右边）


* LPUSH 命令从左边 (头部) 添加一个元素到列表
* RPUSH 命令从右边(尾部)添加一个元素的列表。
* LRANGE 命令从列表中提取一个范围内的元素

示例：www.moxiu.com为键 hello world xiangming为值

```
127.0.0.1:6379> lpush www.moxiu.com hello
(integer) 1
127.0.0.1:6379> lpush www.moxiu.com world
(integer) 2
127.0.0.1:6379> lpush www.moxiu.com xiangming
(integer) 3
127.0.0.1:6379> lrange www.moxiu.com 0 10
1) "xiangming"
2) "world"
3) "hello"　　
```
访问列表两端的元素非常的快速，但是访问一个非常大的列表的中间却非常的慢，因为这是一个 O(N)时间复杂度的操作。

> 列表最多可存储40多亿的元素


###4.集合
　　
　　Set是string类型的无序集合,集合是通过哈希表实现的,可以在O(1)的时间复杂度添加、删除和测试元素存在与否(不管集合中有多少元素都是常量时间)。

* SADD 命令添加元素到集合
* SMEMBERS 获取指定对象集合的元素
　　
　　
示例：

> key对应的set集合中，成功返回1,反之失败返回0


```
127.0.0.1:6379> sadd moxiu xiangming
(integer) 1
127.0.0.1:6379> sadd moxiu user1
(integer) 1
127.0.0.1:6379> sadd moxiu xiangming
(integer) 0
127.0.0.1:6379> sadd moxiu user5
(integer) 1
127.0.0.1:6379> sadd moxiu user2
(integer) 1
127.0.0.1:6379> smembers moxiu
1) "xiangming"
2) "user5"
3) "user1"
4) "user2"

```

> 集合内元素的唯一性，第二次插入的元素将被忽略

###5.有序集合

　　非重复字符串集合(collection)。不同的是,每一个有序集合的成员都有一个关联的分数(score)用于按照分数高低排序。尽管成员是唯一的,但是分数是可以重复的
　　

* ZADD 命令和分数添加元素到集合
* ZRANGEBYSCORE 获取分数和集合内的元素
　　

####5.1 语法

```
zadd key score member 
```

示例：

```
127.0.0.1:6379> zadd moxiu.com 0 xiangming
(integer) 1
127.0.0.1:6379> zadd moxiu.com 0 user2
(integer) 1
127.0.0.1:6379> zadd moxiu.com 0 user3
(integer) 1
127.0.0.1:6379> zadd moxiu.com 0 user2
(integer) 0
127.0.0.1:6379> zadd moxiu.com 0 user9
(integer) 1
127.0.0.1:6379> ZRANGEBYSCORE moxiu.com 0 10
1) "user2"
2) "user3"
3) "user9"
4) "xiangming"

```

##六、基本用法

设置键

```
设置单一键
127.0.0.1:6379> set name "xiangming"

批量设置键
127.0.0.1:6379> mset name user1 user2 user3
```

获取键

```
查询单一键
127.0.0.1:6379> get name

批量查询键
127.0.0.1:6379> mget name 
```

删除键

```
127.0.0.1:6379> del name
```

查询键是否存在 1真，0假：

```
127.0.0.1:6379> exists name
```

原子性增长:

```
127.0.0.1:6379> set num 100
OK
127.0.0.1:6379> incr num
(integer) 101
127.0.0.1:6379> incr num
(integer) 102
127.0.0.1:6379> incr num
(integer) 103
```

incr命令将字符串值解析为整数，并增加一，最后赋值后作为新值.


键的类型:

```
127.0.0.1:6379> type name
```

给键设定过期时间:设定超时时间为5秒，ex为expire缩写

```
127.0.0.1:6379> set moxiu 100 ex 5
OK
127.0.0.1:6379> ttl moxiu
(integer) 2
127.0.0.1:6379> ttl moxiu
(integer) 1
127.0.0.1:6379> ttl moxiu
(integer) -2
127.0.0.1:6379> get moxiu
(nil)
```

##七、复制
Redis的复制(replication)是一种使用和配置起来非常简单的主从(master-slave)复制，允许Redis从服务器成为主服务器的精确副本.

> 一次完整的重同步需要在磁盘上创建一个 RDB 文件

Redis复制的一些重要方面：

* 采用异步复制。从Redis2.8开始，从服务器会周期性地报告从复制流中处理的数据量
* 从服务器可以接受其他从服务器的连接。除了连接多个从服务器到同一个主服务器，从服务器也可以连接到 其他的从服务器，形成图状结构。
* 复制在主服务器上是非阻塞的。这意味着，当一个或多个从服务器执行初始化同步(initial synchro nization)时，主服务器能继续处理请求。
* Redis 的复制在从服务器上也是非阻塞的
* 复制可以用来支持可伸缩性，用多个从服务器处理只读查询,也可以仅仅作为数据冗余
* 可以使用复制来避免主服务器将全部数据集写到磁盘的开销

* Redis的复制时，强烈建议在主服务器上开启持久化,避免自动重启。

关于复制的持久化：

> 为了更好的理解为什么关闭了持久化的主服务器被配置为自动重启是很危险的，查看下面的失败模型，数据从主 服务器以及其所有从服务器上被清除：
> 
> 我们设置节点 A 作为主服务器，关闭了持久化，节点 B 和节点 C 从节点 A 复制。 • A 崩溃了，但是它拥有某个自动重启系统，重启了这个进程。但是，由于持久化是被关闭的，这个节点以空 的数据集重启。 • 节点 B 和节点 C 从空的 A 复制，于是它们完全销毁了他们的数据拷贝。


###1.复制如何工作的？

![](http://s3.51cto.com/wyfs02/M02/38/6A/wKiom1Ozz5OThc6NAAGUIzDDlQs366.jpg)

当启动一个Slave进程后，它会向Master发送一个SYNC Command，请求同步连接。无论是第一次连接还是重新连接，Master都会启动一个后台进程，将数据快照保存到数据文件中，同时Master会记录所有修改数据的命令并缓存在数据文件中。后台进程完成缓存操作后，Master就发送数据文件给Slave，Slave端将数据文件保存到硬盘上，然后将其在加载到内存中，接着Master就会所有修改数据的操作，将其发送给Slave端。若Slave出现故障导致宕机，恢复正常后会自动重新连接，Master收到Slave的连接后，将其完整的数据文件发送给Slave，如果Mater同时收到多个Slave发来的同步请求，Master只会在后台启动一个进程保存数据文件，然后将其发送给所有的Slave，确保Slave正常。

需要注意以下几点：

* 当主从链路由于某些原因断开时，从服务器可以自动重连。
* 当主服务器和从服务器断开后重连上，总是执行一次完整重同步。
* Redis2.8以后，可以选择执行增(部分)重同步。
* 复制同步阶段贯穿整个主从同步过程的始终，直到主从关系终止为止。
* 在复制过程中，即使关闭了RDB方式的持久化(删除所有save参数)，依旧会执行快照操作。

关于部分重新复制：

　　是通过在主服务器上创建一个复制流的内存缓冲区(in-memory backlog)实现的。主服务器和所有从服务器都记录一个复制偏移量(offset)和一个主服务器运行ID,当链接断掉时,从服务器会重连接，并且请求主服务器继续复制。假设主服务器的运行ID还是一样的,并且指定的偏移量在复制缓冲区中可用,复制会从中断的点继续。


需要注意以下几点：

* 部分重同步特性使用的是内部PSYNC命令,老的实现采用的是SYNC命令。
* Redis2.8的从服务器可以检测主服务器是否不支持PSYNC,然后使用 SYNC代替。

###2.配置复制

配置复制只需要添加下面一行到从服务器配置文件：

```
slaveof Master_IP 6379
```

或直接在命令行指定master

```
redis-server --port 6380 --slaveof Master_IP Master_Port

```

在默认情况下，从库是只读的，如果在从库中写数据将会报错,
但是可以在从库的配置文件中加上如下的配置项允许从库写数据：

```
slave-read-only no
```
但是，因为从库中修改的数据不会被同步到任何其他数据库，并且一旦主库修改了数据，从库的数据就会因为自动同步被覆盖，所以一般情况下，不建议将从库设置为可写。


###3.乐观复制

Redis采用了复制的策略。容忍在一定时间内主从数据库的内容是不同的，但是两者的数据最终会保持一致。具体来说，Redis主从数据库之间的复制数据的过程本身是异步的，这意味着，主数据库执行完客户端的写请求后会立即将命令在主数据库的执行结果返回给客户端，而不会等待从数据库收到该命令后再返回给客户端。这一特性保证了复制后主从数据库的性能不会受到影响，但另一方面也会产生一个主从数据库数据不一致的时间窗口，当主数据库执行一条写命令之后，主数据库的数据已经发生变动，然而在主数据库将该命令传送给从数据库之前，如果两个数据库之间的连接断开了，此时二者间的数据就不一致了。从这个角度看，主数据库无法得知命令最终同步给了几个从数据库，不过Redis提供了两个配置选项来限制只有至少同步给指定数量的数据库时，主数据库才是可写的：

```
min-slaves-to-write 3
min-slave2-max-lag 10
```

第一个参数表示只有当3个或3个以上的从数据库连接到主库时，主数据库才是可写的，否则返回错误。

第二个参数表示允许从数据库失去连接的最长时间，该选项默认是关闭的，在分布式系统中，打开并合理配置该选项可以降低主从架构因为网络分区导致的数据不一致问题。


###八、架构总结


 ![](https://img1.doubanio.com/view/photo/photo/public/p2325973399.jpg)

####架构细节

1. 所有的redis节点彼此互联(PING-PONG机制),内部使用二进制协议优化传输速度和带宽.

2. 节点的fail是通过集群中超过半数的节点检测失效时才生效.

3. 客户端与redis节点直连,不需要中间proxy层.客户端不需要连接集群所有节点,连接集群中任何一个可用节点即可

5. redis-cluster把所有的物理节点映射到[0-16383]slot上,cluster 负责维护node<->slot<->value


####redis-cluster选举:容错
![](https://img1.doubanio.com/view/photo/photo/public/p2325973397.jpg)
 
1. 领着选举过程是集群中所有master参与,如果半数以上master节点与master节点通信超过(cluster-node-timeout),认为当前master节点挂掉.

2. 什么时候整个集群不可用(cluster_state:fail),当集群不可用时,所有对集群的操作做都不可用，收到((error) CLUSTERDOWN The cluster is down)错误

    * 如果集群任意master挂掉,且当前master没有slave.集群进入fail状态,也可以理解成进群的slot映射[0-16383]不完成时进入fail状态.
    
	* 如果进群超过半数以上master挂掉，无论是否有slave集群进入fail状态.

