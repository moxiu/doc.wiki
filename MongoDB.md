## 一、关于MongoDB

　　MongoDB是一个基于分布式文件存储的数据库。由C++语言编写。旨在为WEB应用提供可扩展的高性能数据存储解决方案。 MongoDB是一个介于关系数据库和非关系数据库之间的产品，是非关系数据库当中功能最丰富，最像关系数据库的。他支持的数据结构非常松散，是类似json的bjson格式，因此可以存储比较复杂的数据类型。Mongo最大的特点是他支持的查询语言非常强大，其语法有点类似于面向对象的查询语言，几乎可以实现类似关系数据库单表查询的绝大部分功能，而且还支持对数据建立索引。

>  JSON：JavaScript Object Natations

        
###1.MongoDB特点
MongoDB
	
* 所用语言：C++
* 特点：保留了SQL一些友好的特性（查询，索引）。
* 使用许可： AGPL（发起者： Apache）
* 协议： Custom, binary（ BSON）
* Master/slave复制（支持自动错误恢复，使用 sets 复制）
* 内建分片机制
* 支持 javascript表达式查询
* 可在服务器端执行任意的 javascript函数
* update-in-place支持比CouchDB更好
* 在数据存储时采用内存到文件映射
* 对性能的关注超过对功能的要求
* 建议最好打开日志功能（参数 –journal）
* 在32位操作系统上，数据库大小限制在约2.5Gb
* 空数据库大约占 192Mb
* 采用 GridFS存储大数据或元数据（不是真正的文件系统）

###2.MongoDB基本概念
数据库：

```
数据库是一个物理容器集合。每个数据库都有自己的一套文件系统上的文件。一个单一的MongoDB服务器通常有多个数据库。
```
 
集合:

```
集合是一组MongoDB的文档。它相当于一个RDBMS表。收集存在于一个单一的数据库。集合不执行模式。集合内的文档可以有不同的领域。通常情况下，一个集合中的所有文件是相同或相关的目的。 
```

文档:

```
文档是一组键 - 值对.文件动态模式。动态模式是指，在相同集合中的文档不需要具有相同的字段或结构组的公共字段的集合的文档，可以容纳不同类型的数据。
```


RDBMS术语使用和MongoDB术语的关系:

![enter image description here](https://img3.doubanio.com/view/photo/photo/public/p2325328690.jpg)

## 二、安装MongoDB

###1.安装前环境准备：

```
	1.确保可以访问互联网并且解析正常 
	2.配置好Gentoo的Portage源 
	3.根据需要选择USE标记和MongoDB版本
```

####1.1 配置网络环境

```
~$ echo “config_eno1="10.0.0.50/23"” >> /etc/conf.d/net
~$ echo "routes_eno1="default via 10.0.0.1"" >> /etc/conf.d/net
~$ echo "nameserver=8.8.8.8" >> /etc/resolv.conf
```	
验证网络环境：

	~$ ping www.baidu.com
	
####1.2 配置Portage源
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
		
####1.3 选择版本和USE标记
查看可用版本需要先安装eix命令

	~$ emerge -av eix

使用eix查看MongoDB可用版本：

![enter image description here](https://img3.doubanio.com/view/photo/photo/public/p2325332305.jpg)


###2.安装MongoDB
	~$ emerge -av =dev-db/mongodb-3.0.8
	
> 如果要指定安装包的版本 需要 =PACKAGE_NAME-VERSION

####2.1 查看安装后生成的文件
需要使用命令equery或qlist命令去查看生成的文件：

	~$ emerge -av gentoolkit       # equery
	~$ emerge -av portage-utils    # qlist

####2.2 mongodb.conf配置文件
MongoDB数据库的mongod.conf配置文件从2.6这个版本后就没有再使用key=value这种模式了，而是转而使用YAML这种格式。
关于YAML这种模式的配置格式，可以参考以下网址：[http://www.yaml.org/](http://www.yaml.org/)
	

	storage:
   	 dbPath: "/var/lib/mongodb"　　　　　　　　　# 数据目录路径
 
	systemLog:
   		 destination: file
   	 	 path: "/var/log/mongodb/mongodb.log"  #日志文件路径
	net:
   	 	port: 27017                            # 监听的端口
   	 	bindIp: 127.0.0.1                      # 监听的地址
   	 
> 更多内容请看官方文档：[**传送门**](https://docs.mongodb.org/manual/reference/configuration-options/)
   

####2.3 启动服务及添加开启启动
	~$ rc-service mongodb status		    # 当前mongodb服务状态
		 * status: stopped
	~$ rc-service mongodb start          # 启动mongodb服务
		 * /run/mongodb: creating directory
		 * /run/mongodb: correcting owner
		 * Starting mongodb ...                                                                                                                                                                               			[ ok ]
	~$ rc-update add mongodb default     # 添加开机启动
		 * service mongodb added to runlevel default
> /etc/init.d/mongo   为mongodb客户端命令　　　　　　　　　　　　　　　　　　　　　
> /etc/init.d/mongd   为mongodb服务端命令

## 三、MongoDB基本使用

###1.介绍
　　在文件的形式MongoDB的存储数据，这是类JSON字段和值对。文件是类似于编程语言，与值关联键（例如词典，散列，地图，和关联数组）的结构。在形式上，MongoDB的文档文件BSON。 BSON是JSON的额外的类型信息的二进制表示。

JSON文档格式：
	
	{ "item": "pencil", "qty": 500, "type": "no.2" }
	
![enter image description here](https://img1.doubanio.com/view/photo/photo/public/p2325346758.jpg)

####1.1 文档使用注意项

* 　文档都使用{}括起来
* 　字串需要加引号
* 　使用键值对，之间使用逗号分隔
* 　文档中的键/值对是有序的。
* 　文档中的值不仅可以是在双引号里面的字符串，还可以是其他几种数据类型(甚至可以是整个嵌入的文档)。
* 　MongoDB区分类型和大小写。
* 　MongoDB的文档不能有重复的键。
* 　文档的键是字符串。除了少数例外情况，键可以使用任意UTF-8字符。

####1.2 文档键命名规范

* 　键不能含有\0 (空字符)。这个字符用来表示键的结尾。
* 　.和$有特别的意义，只有在特定环境下才能使用。
* 　以下划线"_"开头的键是保留的(不是严格要求的)。


####1.3 文档应用范围
MongoDB很多用到数据结构的地方都用的文档，包括：

* 所有数据库记录。
* 查询条件, 用于选定读，更新和删除操作的记录。
* 更新操作, 指定需要修改的字段以及如何修改。
* 索引定义, 用来指定索引所用到的字段.
* 一些MongoDB命令的输出结果.

####1.4 数据类型

MongoDB支持许多数据类型的列表：

* String : 这是最常用的数据类型来存储数据。在MongoDB中的字符串必须是有效的UTF-8。

* Integer : 这种类型是用来存储一个数值。整数可以是32位或64位，这取决于您的服务器。

* Boolean : 此类型用于存储一个布尔值 (true/ false) 。

* Double : 这种类型是用来存储浮点值。

* Min/ Max keys : 这种类型被用来对BSON元素的最低和最高值比较。

* Arrays : 使用此类型的数组或列表或多个值存储到一个键。

* Timestamp : 时间戳。这可以方便记录时的文件已被修改或添加。

* Object : 此数据类型用于嵌入式的文件。

* Null : 这种类型是用来存储一个Null值。

* Symbol : 此数据类型用于字符串相同，但它通常是保留给特定符号类型的语言使用。

* Date : 此数据类型用于存储当前日期或时间的UNIX时间格式。可以指定自己的日期和时间，日期和年，月，日到创建对象。

* Object ID : 此数据类型用于存储文档的ID。

* Binary data : 此数据类型用于存储二进制数据。

* Code : 此数据类型用于存储到文档中的JavaScript代码。

* Regular expression : 此数据类型用于存储正则表达式


###2.基础命令

####2.1 小试牛刀
启动mongodb客户端:

	~$ mongo
	
创建一个新的数据库，如果它不存在，否则将返回现有的数据库:

	> use Moxiu
	switched to db Moxiu
检查当前选择的数据库:

	> db
	Moxiu
检查数据库列表:

	> show dbs
	local  0.078GB
	test   0.078GB
	
创建的数据库Moxiu 列表中是不存在的。要显示的数据库，需要把它插入至少一个文件。

	> db.boy.insert({name:"xiangming"})
	WriteResult({ "nInserted" : 1 })
	
再次检查数据库列表:

	> show dbs
	Moxiu  0.078GB
	local  0.078GB
	test   0.078GB

查看数据库状态:
	
	> db.stats()
	{
        "db" : "Moxiu",
        "collections" : 4,
        "objects" : 9,
        "avgObjSize" : 62.22222222222222,
        "dataSize" : 560,
        "storageSize" : 28672,
        "numExtents" : 4,
        "indexes" : 2,
        "indexSize" : 16352,
        "fileSize" : 67108864,
        "nsSizeMB" : 16,
        "extentFreeList" : {
                "num" : 0,
                "totalSize" : 0
        },
        "dataFileVersion" : {
                "major" : 4,
                "minor" : 22
        },
        "ok" : 1
	
删除一个现有的数据库
> 将删除选定(use使用)的数据库,如果还没有选择任何数据库，然后它会删除默认的'test'数据库
	
	> db.dropDatabase()
	{ "dropped" : "Moxiu", "ok" : 1 }
	


####2.2 一展身手
	
**创建集合**：

基本的 createCollection() 命令语法如下：
	
	db.createCollection(name, options)

在命令中, name 是要创建的集合的名称. Options 是一个文件，用于指定配置的集合

![enter image description here](https://img3.doubanio.com/view/photo/photo/public/p2325366390.jpg)	 

选项​​参数是可选的，所以只需要到指定的集合名称。以下是可以使用的选项列表：

![enter image description here](https://img1.doubanio.com/view/photo/photo/public/p2325366389.jpg)	

创建集合示例：

	> use Moxiu
	switched to db Moxiu
	> db.createCollection("xiangming")
	{ "ok" : 1 }
	
查看创建的集合:

	> show collections
	Moxiu
	boy
	xiangming
	system.indexes
	


**插入文档**：

insert() 命令的基本语法如下：

	db.COLLECTION_NAME.insert(document)
	
文档插入示例:

	> db.xiangming.insert({title:"MongiDBOverview",by:"xiangming",website:"www.moxiu.com"})
	WriteResult({ "nInserted" : 1 })
	
> 如果集合在数据库中不存在，那么MongoDB 将创建此集合，然后把它插入文档。


插入文档中，如果我们不指定_id参数，然后MongoDB 本文档分配一个独特的ObjectId。

_id 是12个字节的十六进制数，唯一一个集合中的每个文档。 12个字节被划分如下：

	_id: ObjectId(4 bytes timestamp, 3 bytes machine id, 2 bytes process id, 3 bytes incrementer)
**查看状态**：

* 查看集合状态:
	
		> db.mycol.stats()
		{
        "ns" : "Moxiu.xiangming",
        "count" : 0,
        "size" : 0,
        "numExtents" : 1,
        "storageSize" : 8192,
        "lastExtentSize" : 8192,
        "paddingFactor" : 1,
        "paddingFactorNote" : "paddingFactor is unused and unmaintained in 3.0. It remains hard coded to 1.0 for compatibility only.",
        "userFlags" : 1,
        "capped" : false,
        "nindexes" : 1,
        "totalIndexSize" : 8176,
        "indexSizes" : {
                "_id_" : 8176
        },
        "ok" : 1
		}

* 查看数据库状态:

		> db.stats()
		{
	        "db" : "Moxiu",
	        "collections" : 5,
	        "objects" : 13,
	        "avgObjSize" : 67.6923076923077,
	        "dataSize" : 880,
	        "storageSize" : 36864,
	        "numExtents" : 5,
	        "indexes" : 3,
	        "indexSize" : 24528,
	        "fileSize" : 67108864,
	        "nsSizeMB" : 16,
	        "extentFreeList" : {
	                "num" : 0,
	                "totalSize" : 0
	        },
	        "dataFileVersion" : {
	                "major" : 4,
	                "minor" : 22
	        },
	        "ok" : 1
		}
	
* 查看数据库服务器状态:

		> db.serverStatus()
		
**查询集合**:

基本的find()方法语法如下

	db.COLLECTION_NAME.find()
find() 方法将在非结构化的方式显示所有的文件。	

* 示例:显示所有的匹配条件
		
		> db.xiangming.find()
		{ "_id" : ObjectId("56e96ed4a70cf45374075b40"), "title" : "MongiDB Overview", "by" : "xiangming", "website" : "www.moxiu.com" }
		
**更新集合**:

update() 方法的基本语法如下:

	db.COLLECTION_NAME.update(SELECTIOIN_CRITERIA, UPDATED_DATA)
		
示例：
	
	> db.mxcol.update({'title':'MongoDB Overview'},{$set:{'title':'Moxiu MongDB Cluster'}})

**删除文档**:

remove() 方法用于从集合中删除文档。remove() 方法接受两个参数。

* deletion criteria :（可选）删除标准，根据文件将被删除。

* justOne : （可选）如果设置为true或1，然后只删除一个文件。

基本语法remove()方法如下

	db.COLLECTION_NAME.remove(DELLETION_CRITTERIA)

删除文档示例：
	
	> db.xiangming.remove({'title':'Moxiu MongoDB Cluster'})
	
	
	
## 四、MongoDB集群
　　高可用性H.A(High Availability)指的是通过尽量缩短因日常维护操作（计划）和突发的系统崩溃(非计划)所导致的停机时间，以提高系统和应用的可用性。它与被认为是不间断操作的容错技术有所不同。HA系统是目前企业防止核心计算机系统因故障停机的最有效手段。

MongoDB集群的三种工作方式:

* 主从方式(Master-Slaver)
* 副本集方式(Replica Set)
* 数据分片方式(Sharding)

###1.主从(Master-Slaver)

主从架构:

![   ](https://img3.doubanio.com/view/photo/photo/public/p2325464231.jpg)


主从架构一般用于备份或者做读写分离。由两种角色构成：

* 主(Master): 可读可写，当数据有修改的时候，会将oplog同步到所有连接的salve上去。
* 从(Slave): 只读不可写，自动从Master同步数据。


> mongoDB官方已经不建议使用主从模式了，替代方案是采用副本集的模式。


### 2.副本集(Replica Set)
　　为了防止单点故障就需要引副本,当发生硬件故障或者其它原因造成的宕机时,可以使用副本进行恢复,最好能够自动的故障转移。有时引入副本是为了读写分离,将读的请求分流到副本上,减轻主的读压力。而Mongodb的Replica Set都能满足这些要求。

####2.1 介绍

副本集是一堆实例的集合有着同样的数据内容。包含三类角色:


主节点(Primary)

```
接收所有的写请求，然后把修改同步到所有Secondary。一个Replica Set只能有一个Primary节点，当Primar挂掉后，其他Secondary或者Arbiter节点会重新选举出来一个主节点。默认读请求也是发到Primary节点处理的，需要转发到Secondary需要客户端修改一下连接配置。
```

副本节点(Secondary)

```
与主节点保持同样的数据集。当主节点挂掉的时候，参与选主。
```

仲裁者(Arbiter)

```
不保有数据，不参与选主，只进行选主投票。使用Arbiter可以减轻数据存储的硬件需求，Arbiter跑起来几乎没什么大的硬件资源需求，但重要的一点是，在生产环境下它和其他数据节点不要部署在同一台机器上。
```

> 注意:一个自动故障转移的Replica Set节点数必须为奇数，目的是选主投票的时候要有一个大多数才能进行选主决策。

####2.2 架构

副本级架构:

![](https://img1.doubanio.com/view/photo/photo/public/p2325472144.jpg)


主服务器负责整个副本集的读写,副本集定期同步数据备份,一但主节点挂掉,副本节点就会选举一个新的主服务器,这一切对于应用服务器不需要关心。副本集中的副本节点在主节点挂掉后通过心跳机制检测到后,就会在集群内发起主节点的选举机制,自动选举一位新的主服务器

![](https://img1.doubanio.com/view/photo/photo/public/p2325464224.jpg)


####2.3 故障转移机制
　　MongDB副本集故障转移功能得益于它的选举机制。选举机制采用了Bully算法,可以很方便从分布式节点中选出主节点。

获取到每个服务器节点的最后操作时间戳。每个MongDB都有oplog机制记录本机操作,方便和主服务器进行对比数据是否同步还可以用于错误恢复。

	1.集群中大部分服务器down机了，保留活着的节点都为secondary状态并停止，不选举了。
	2.集群中选举出来的主节点或者所有从节点最后一次同步时间看起来很旧，停止选举等待人来操作。
	3.上面都没有问题就选择最后操作时间戳最新(保证数据是最新的)的服务器节点作为主节点。
	
> oplog保存了数据的操作记录，secondary复制oplog并把里面的操作在secondary执行一遍
	
#####2.3.1 选举机制

所有从节点的最后操作时间都是一样就是谁先成为主节点的时间最快就选谁。

选举触发条件:

* 初始化一个副本集时。

* 副本集和主节点断开连接，可能是网络问题。

> 注意: 参与选举的节点数量必须大于副本集总节点数量的一半，如果已经小于一半了所有节点保持只读状态。日志将会出现：
> **can't see a majority of the set, relinquishing primary**
> 

#####2.3.2 手动干预
登录主节点使用replSetStepDown下架主节点:
	
	> db.adminCommand({replSetStepDown : 1})
强制下架主节点：

	> db.adminCommand({replSetStepDown : 1, force : true})
在指定秒数内不能为主节点:
	
	> rs.stepDown(120)			# 120秒内不能为主节点
	
在指定冻结描述内节点不能参加选举:
	
	> rs.freeze(120)
	
####2.4 心跳信息
　　MongoDB节点会向副本集中的其他节点每两秒就会发送一次ping包，如果其他节点在10秒钟之内没有返回就标示为不能访问。每个节点内部都会维护一个状态映射表，表明当前每个节点是什么角色、日志时间戳等关键信息。如果是主节点，除了维护映射表外还需要检查自己能否和集群中内大部分节点通讯，如果不能则把自己降级为secondary只读节点。


####2.5 同步方式

```
当Primary节点完成数据操作后，Secondary会做出一系列的动作保证数据的同步：
1：检查自己local库的oplog.rs集合找出最近的时间戳。
2：检查Primary节点local库oplog.rs集合，找出大于此时间戳的记录。
3：将找到的记录插入到自己的oplog.rs集合中，并执行这些操作。
```

* 初始化同步指全量从主节点同步数据，如果主节点数据量比较大同步时间会比较长。
	
	触发条件:
	
	* secondary首次加入
	* secondary落后的数据量超过了oplog的大小，这样也会被全量复制。
	
	关于oplog大小：
	
	```
	oplog也是mongodb的一个集合，保存在local.oplog.rs里.
	固定大小的集合，新数据加入超过集合的大小会覆盖.
	oplogSize 可以通过–oplogSize设置大小.
	Linux64位，oplog size默认为剩余磁盘空间的5%。
	```	

* 保持复制指初始化同步过后，节点之间的实时同步一般是增量同步。
	
	
		并非只能从主节点同步，假设集群中3个节点，节点1是主节点在IDC1，节点2、节点3在IDC2，初始化节点2、节点3会从节点1同步数据。后面节点2、节点3会使用就近原则从当前IDC的副本集中进行复制，只要有一个节点从IDC1的节点1复制数据。
		
**同步注意点**：
	
* secondary不会从delayed和hidden成员上复制数据。
* 只要是需要同步，两个成员的buildindexes必须要相同无论是否是true和false。buildindexes主要用来设置是否这个节点的数据用于查询，默认为true。
* 如果同步操作30秒都没有反应，则会重新选择一个节点进行同步。

> 
> Secondary-Only:不能成为primary节点，只能作为secondary副本节点，防止一些性能不高的节点成为主节点。
> 
> Hidden:这类节点是不能够被客户端制定IP引用，也不能被设置为主节点，但是可以投票，一般用于备份数据。
> 
> Delayed：可以指定一个时间延迟从primary节点同步数据。主要用于备份数据，如果实时同步，误删除数据马上同步到从节点，恢复又恢复不了。

> Non-Voting：没有选举权的secondary节点，纯粹的备份数据节点。

####2.5 读写机制

1. **write concern**

    默认情况下，write concern为只会在primary上提交write操作，我们可以重写这种设置将write操作提交到指定个数的secondaires上：

![](https://docs.mongodb.org/manual/_images/crud-write-concern-w2.png)
	
	write concern提供了mongodb在replication模式中的数据写入保证机制，write concern强度决定了保障级别，当insert、update、delete操作持有较弱的write concern，那么write操作将会立即返回，不过在当发生异常时，较弱的concern将无法保证写入操作被持久化；较强的concern，意味着write操作需要在更多的secondaries上执行（有图可见，依次在secondaries上提交write），客户端需要更多的等待时间.
	
mongod提供了多种级别的write concern，它们有几个重要的选项：
   
   * w: 表示write操作在多少个members上提交成功才会向客户端返回确认信息，默认为1
   
   * j: 即journal，值可以为true或者false，表示客户端是否需要等待write操作被写入journal日志的磁盘文件（flush到磁盘），写入journal日志可以保证当mongod异常退出后数据不会丢失，可以在启动时自动恢复
   * wtimeout: 指定write操作超时时间，即primary需要等待确认信息的最长时间，单位毫秒
2. **read preference**

```
    “read preference”用来描述mongodb client如何路由read请求。默认情况下，read请求发送给primary，不过如果系统的read请求量很大，primary可能无法承载，此时需要将部分请求分散在其他secondaries上，不过从secondaries上read数据，有可能读取不到最新的数据，因为primary到secondaries的数据同步，是有延迟的。
    1）primary ： 默认模式，所有的read操作均在primary上。
    2）primaryPreferred：read操作在primary上，如果primary失效，则从secondaries上读取数据。
    3）secondary：read操作在secondary上。
    4）secondaryPreferred：read操作在secondary上，如果所有的secondary失效，则从priamry上。
    5）nearest：客户端会间歇性的评估它与所有members之间的网络延迟，read操作发给延迟最小的member。

```

####2.6 三个数据节点搭建

三台主机：

```
10.0.0.50
10.0.0.148
10.0.0.149
```


启动3个数据节点，--replSet 必须指定同一副本级名称

```
~$ mongod --port 2001 --dbpath /data/mongodb --replSet moxiu  
~$ mongod --port 2002 --dbpath /data/mongodb --replSet moxiu
~$ mongod --port 2003 --dbpath /data/mongodb --replSet moxiu

```
> /data/mongodb 需要手动创建

连接其中一个数据库:

```
~$ mongo --port 2001
```

切换数据库:

```
> use admin  #使用admin数据库
```

定义副本集配置变量:

```
> config = { _id:"moxiu", members:[
{_id:0,host:"10.0.0.50:2001"},
{_id:1,host:"10.0.0.148:2002"},
{_id:2,host:"10.0.0.149:2003"}]
}
```

初始化副本集配置:

```
> rs.initiate(config)
{ "ok" : 1 }     #有此提示表示成功
```

首次使用需要初始化数据库空间需要几分钟,会在数据库目录下(/data/mongodb)下生成local.xx文件,文件大小为磁盘空间的5%。

```
~$ du -sh  /data/mongodb/
54G     
```
查看副本集各节点状态:

```
> rs.status()
{
        "set" : "moxiu",
        "date" : ISODate("2016-03-17T07:46:08.450Z"),
        "myState" : 1,
        "members" : [
                {
                        "_id" : 0,
                        "name" : "10.0.0.50:2001",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "uptime" : 2586,
                        "optime" : Timestamp(1458199519, 1),
                        "optimeDate" : ISODate("2016-03-17T07:25:19Z"),
                        "electionTime" : Timestamp(1458199523, 1),
                        "electionDate" : ISODate("2016-03-17T07:25:23Z"),
                        "configVersion" : 1,
                        "self" : true
                },
                {
                        "_id" : 1,
                        "name" : "10.0.0.148:2002",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 653,
                        "optime" : Timestamp(1458199519, 1),
                        "optimeDate" : ISODate("2016-03-17T07:25:19Z"),
                        "lastHeartbeat" : ISODate("2016-03-17T07:46:07.786Z"),
                        "lastHeartbeatRecv" : ISODate("2016-03-17T07:46:06.489Z"),
                        "pingMs" : 0,
                        "configVersion" : 1
                },
                {
                        "_id" : 2,
                        "name" : "10.0.0.149:2003",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 1813,
                        "optime" : Timestamp(1458199519, 1),
                        "optimeDate" : ISODate("2016-03-17T07:25:19Z"),
                        "lastHeartbeat" : ISODate("2016-03-17T07:46:07.730Z"),
                        "lastHeartbeatRecv" : ISODate("2016-03-17T07:46:07.729Z"),
                        "pingMs" : 0,
                        "configVersion" : 1
                }
        ],
        "ok" : 1
}

```

副本集搭建成功,通过状态信息可以查看到10.0.0.50为PRIMARY节点,10.0.0.148,10.0.0.149为SECONDARY节点

#####2.6.1 测试集群

登录PRIMARY节点插入数据:

```
> use moxiu
> db.test.insert({group:"moxiu"})
```

登录SECONDARY节点:

```
> use test
> db.test.find()   #　查看数据提示报错
Error: error: { "$err" : "not master and slaveOk=false", "code" : 13435 }

```

mongodb默认是从主节点读写数据的，副本节点上不允许读，需要设置副本节点可以读。

```
> db.getMongo().setSlaveOk()
> db.test.find()　　# 查看数据正常
{ "_id" : ObjectId("56ea6207474a7e858e8c35f5"), "name" : "moxiu" }

```

#####2.5.2 模拟故障转移

模拟PRIMARY节点(10.0.0.50)服务故障

经过一系列的投票选择操作，10.0.0.148 当选主节点，10.0.0.149从10.0.0.148同步数据过来。

登录10.0.0.148查看集群节点状态:

```
> rs.status()
{
        "set" : "moxiu",
        "date" : ISODate("2016-03-17T16:01:40.402Z"),
        "myState" : 1,
        "members" : [
                {
                        "_id" : 0,
                        "name" : "10.0.0.50:2001",
                        "health" : 0,
                        "state" : 8,
                        "stateStr" : "(not reachable/healthy)",
                        "uptime" : 0,
                        "optime" : Timestamp(0, 0),
                        "optimeDate" : ISODate("1970-01-01T00:00:00Z"),
                        "lastHeartbeat" : ISODate("2016-03-17T16:01:40.038Z"),
                        "lastHeartbeatRecv" : ISODate("2016-03-17T16:00:28.853Z"),
                        "pingMs" : 1,
                        "lastHeartbeatMessage" : "Failed attempt to connect to 10.0.0.50:2001; couldn't connect to server 10.0.0.50:2001 (10.0.0.50), connection attempt failed",
                        "configVersion" : -1
                },
                {
                        "_id" : 1,
                        "name" : "10.0.0.148:2002",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "uptime" : 1579,
                        "optime" : Timestamp(1458201095, 2),
                        "optimeDate" : ISODate("2016-03-17T07:51:35Z"),
                        "electionTime" : Timestamp(1458230431, 1),
                        "electionDate" : ISODate("2016-03-17T16:00:31Z"),
                        "configVersion" : 1,
                        "self" : true
                },
                {
                        "_id" : 2,
                        "name" : "10.0.0.149:2003",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 1578,
                        "optime" : Timestamp(1458201095, 2),
                        "optimeDate" : ISODate("2016-03-17T07:51:35Z"),
                        "lastHeartbeat" : ISODate("2016-03-17T16:01:39.926Z"),
                        "lastHeartbeatRecv" : ISODate("2016-03-17T16:01:39.773Z"),
                        "pingMs" : 1,
                        "syncingTo" : "10.0.0.148:2002",
                        "configVersion" : 1
                }
        ],
        "ok" : 1
}

```

####2.7 两个数据节点一个仲裁节点搭建

使用Arbiter搭建Replica Set
![](http://upload-images.jianshu.io/upload_images/701806-fc20fafa3dea412e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
偶数个数据节点，加一个Arbiter构成的Replica Set，下面演示精典的2个数据节点加一个仲裁者的搭建过程。

启动两个数据节点和一个仲裁节点：

```
~$ mongod --port 3001 --dbpath /data/mongodb1 --replSet xiangming
~$ mongod --port 3002 --dbpath /data/mongodb2 --replSet xiangming
~$ mongod --port 3003 --dbpath /data/arb --replSet xiangming
```

连接其中一个数据库:

```
~$ mongo --port 3001
```

切换数据库:

```
> use admin  #使用admin数据库
```

定义副本集配置变量:

```
> config = {_id: 'xiangming', members: [
{_id:0, host:'10.0.0.50:3001'},
{_id:1, host:'10.0.0.148:3002'},
{_id:2, host:'10.0.0.149:3003', arbiterOnly:true}]
}

> rs.initiate(config)
```


查看副本集各节点状态:

```
> rs.status()

{
        "set" : "xiangming",
        "date" : ISODate("2012-08-27T08:02:40Z"),
        "myState" : 1,
        "members" : [
                {
                        "_id" : 0,
                        "name" : "10.0.0.50:3001",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "optime" : {
                                "t" : 1346054127000,
                                "i" : 1
                        },
                        "optimeDate" : ISODate("2012-08-27T07:55:27Z"),
                        "self" : true
                },
                {
                        "_id" : 1,
                        "name" : "10.0.0.148:3002",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 425,
                        "optime" : {
                                "t" : 1346054127000,
                                "i" : 1
                        },
                        "optimeDate" : ISODate("2012-08-27T07:55:27Z"),
                        "lastHeartbeat" : ISODate("2012-08-27T08:02:39Z"),
                        "pingMs" : 0
                },
                {
                        "_id" : 2,
                        "name" : "10.0.0.149:3003",
                        "health" : 1,
                        "state" : 7,
                        "stateStr" : "ARBITER",
                        "uptime" : 425,
                        "optime" : {
                                "t" : 0,
                                "i" : 0
                        },
                        "optimeDate" : ISODate("1970-01-01T00:00:00Z"),
                        "lastHeartbeat" : ISODate("2012-08-27T08:02:39Z"),
                        "pingMs" : 0
                }
        ],
        "ok" : 1
}

```



###3. 数据分片(Shrading)


　　当数据量比较大的时候,我们需要把数据分片运行在不同的机器中,以降低CPU、内存和IO的压力，Sharding就是这样的技术。数据库主要由两种方式做Sharding：纵向,横向,纵向的方式就是添加更多的CPU，内存，磁盘空间等.

* 横向方式，如图所示：

	![](https://img3.doubanio.com/view/photo/photo/public/p2325464220.jpg)

* MongoDB的Sharding架构,如图所示:

	![](http://upload-images.jianshu.io/upload_images/701806-8106208ac44c1a0c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

		
		
####3.1 Sharding架构中的角色


* mongdos: 


```			
数据库集群请求的入口，所有的请求都通过mongos调，mongos自己就是一个请求分发中心，可以看做一个路由和协调进程，它负责把对应的数据请求请求转发到对应的shard服务器上。mongos第一次启动或者关掉重启就会从配置服务器同步加载配置信息,将数据缓存至内存中，当收到客户端的请求时，mongos通过查找映射表为请求寻找合适的片服务器，并将聚合后的结果传送给客户端。
```

* config server:

```
存储所有数据库元信息（路由、分片）的配置,也包括每个shard服务器上的块列表以及每个数据块所对应的片键取值范围，每个配置服务器都有一份包括所有块信息的完全副本，系统使用一个两阶段锁提交协议来保证config server中配置的快速一致性和高可靠性。在生产环境通常有多个config server配置服务器,因为它存储了分片路由的元数据,这个可不能丢失！就算挂掉其中一台,只要还有存货,mongodb集群就不会挂掉。
```

* shard:

```
存储数据，保证数据的高可用性和一致性。可以是一个单独的mongod实例，也可以是一个副本集。在生产环境下Shard是一个Replica Set，以防止该数据片的单点故障。
```

####3.2 Sharding工作工程
　　为了维护数据的均衡分布，MongoDB使用了两个后台进程：一个是分割器(Splitting),一个是平衡器(Balancer)。
　　

* 分割器（Splitting)

```
分割器的作用是防止数据块变大， 当一个数据块中的数据“长大”到指定大小时，分割器会将其一分为二。插入和更新操作都有可能触发分割。 分割的对象不是具体的数据，而是元数据，也就是说分割的过程只是修改元数据，可以认为是一种逻辑上的块划分，不会影响到分片上数据的分布，其过程是非常高效的。
```

![](http://img.blog.csdn.net/20131127135842218?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvQ3JhenlfX1Byb2dyYW1tZXI=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center) 


> 数据块默认大小是60MB，也可以增大和减小.
> 
> 减小当前数据块大小的时候，系统需要花费时间来将原来大的数据块进行分割.
> 
> 如果增大当前数据块的话，原来小的数据块会继续“长大”直到超出新的设定值。



**关于块设置**:

* 块设置的太小:

　　少量的数据会产生大量的块，很容易使集群进入不平衡的状态，会引起频繁的块移动，影响集群的性能，除此之数据块的个数的增加，也会导致元数据的文件大小的增加，影响查询效率。

* 块设置的太大:
	
　　会减少数据块移动的频率，有利于数据的查询，但是一旦需要移动数据块的时候会花费很长的时间，影响集群的整体性能。




* 平衡器（Balancer）

```
平衡器的作用是管理数据数据块的移动,当一个集合的数据块在集群中分布达到移动阈值(Migration Thresholds)的时候,平衡器就将数目最多的分片上的数据块移动到数目比较少的分片上。比如说users集合在分片1上有100个数据块,分片2上有50个数据块,平衡器就会将分片1上的数据块移动到分配2上,直至uers集合在两个分片上的数据块个数相同。
```

![](http://img.blog.csdn.net/20131127135903765?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvQ3JhenlfX1Byb2dyYW1tZXI=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)


数据移动的过程:

      1.平衡器向源分片发送moveChunk的命令
      2.源分片收到命令后，会启动自己内部的一个moveChunk命令，如果在数据移动过程中有客户端发来读写请求的话，都会发送到源分片。（因为配置服务器上的元数据还没有改变）
      3.目标片开始向源分片请求将要移动的数据块的文档，准备拷贝文档数据。
      4.当目标分片接收到据块的最后一个文档后，目标分片会启动一个同步进程来检查,是否已经拷贝完全部的文档。
      5.当同步完成后，目标分片会连接配置服务器，更新元数据列表中数据块的地址。
      6.当目标分片完成元数据更新后，源分片就会删除原来的数据块.如果有新的数据块需要移动的话，可以继续进行移动。
      7.配置服务器会通知monogs进程更新自己的映射表。
      
> 默认数据块的大小是64MB


####3.3 Sharding集群搭建

物理部署图:

![](http://www.chinacloud.cn/upload/2014-04/1404251357390610.png)

各组件：mongos3个,config server3个,数据分3片shard server3个,每个shard有一个副本一个仲裁也就是3*2=6个,总共需要部署15个实例

三台主机:

```
10.0.0.50
10.0.0.148
10.0.0.149
```

创建数据目录:

```
mkdir -pv /data/testdb/{mongos/log,config/{log,data}}
mkdir -pv /data/testdb/{shard1/{log,data},shard2/{log,data},shard3/{log,data}}
```

端口规划:

```
mongos 20000
config server 21000
shard1 22001
shard2 22002
shard3 22003
```

> 注意:集群时间一定要同步！！！

每一台服务器分别启动配置服务器:

```
> mongod --configsvr --dbpath /data/testdb/config/data --port 21000 --logpath /data/testdb/config/log/config.log --fork
	......
	......
child process started successfully, parent exiting
```
>  --configsvr: 声明此的mongod实例用作一个配置数据库 分片集群

>  --fork: 以守护进程的方式运行MongoDB，创建服务器进程

>  --dbpath: 指定数据库路径

>  --port: 指定服务端口号

>  --logpath: 指定MongoDB日志文件，注意是指定文件不是目录


每一台服务器分别启动mongos服务器:

```
> mongos --configdb 10.0.0.50:21000,10.0.0.148:21000,10.0.0.149:21000 --port 20000 --logpath /data/testdb/mongos/log/mongos.log --fork
	......
	......
child process started successfully, parent exiting
```

> --configdb:指定分片群集配置数据库


#####3.3.1 配置各分片的副本集

每一台服务器分别设置shard1,2,3:

```
~$ mongod --shardsvr --replSet shard1 --port 22001 --dbpath /data/testdb/shard1/data --logpath /data/testdb/shard1/log/shard1.log --fork --nojournal --oplogSize 10
```

```
~$ mongod --shardsvr --replSet shard2 --port 22002 --dbpath /data/testdb/shard2/data --logpath /data/testdb/shard2/log/shard2.log --fork --nojournal --oplogSize 10
```

```
~$ mongod --shardsvr --replSet shard3 --port 22003 --dbpath /data/testdb/shard3/data --logpath /data/testdb/shard3/log/shard3.log --fork --nojournal --oplogSize 10
```

> --oplogSize:设置oplog的大小(MB)

> --shardsvr: 声明这是一个集群的分片

> --nojournal: 不启用日志

#####3.3.2 分别对每个分片配置副本集

登录任意一台主机，连接mongodb客户端


连接第一个分片副本集: 

```
~$ mongo --port 22001
```

使用admin数据库

```
> use admin
```

定义副本集配置

```
> config = { _id:"shard1", members:[
{_id:0,host:"10.0.0.50:22001"},
{_id:1,host:"10.0.0.148:22001"},
{_id:2,host:"10.0.0.149:22001",arbiterOnly:true}]
}

```

初始化副本集配置

```
> rs.initiate(config);
```

连接第二个分片副本集: 

```
~$ mongo --port 22002
```

使用admin数据库

```
> use admin
```

定义副本集配置

```
> config = { _id:"shard2", members:[
{_id:0,host:"10.0.0.50:22002"},
{_id:1,host:"10.0.0.148:22002"},
{_id:2,host:"10.0.0.149:22002",arbiterOnly:true}]
}

```

初始化副本集配置

```
> rs.initiate(config);
```

连接第三个分片副本集: 

```
~$ mongo --port 22003
```

使用admin数据库

```
> use admin
```

定义副本集配置

```
> config = { _id:"shard3", members:[
{_id:0,host:"10.0.0.50:22003"},
{_id:1,host:"10.0.0.148:22003"},
{_id:2,host:"10.0.0.149:22003",arbiterOnly:true}]
}

```

初始化副本集配置

```
> rs.initiate(config);
```

##### 3.3.3 配置分片让其生效

登录mongos

```
~$ mongo --port 20000
```

使用admin数据库

```
> use admin
```

串联路由服务器和分配副本集

```
> db.runCommand( { addshard : "shard1/10.0.0.50:22001,10.0.0.148:22001,10.0.0.149:22001"});
> db.runCommand( { addshard : "shard2/10.0.0.50:22002,10.0.0.148:22002,10.0.0.149:22002"});
> db.runCommand( { addshard : "shard3/10.0.0.50:22003,10.0.0.148:22003,10.0.0.149:22003"});
```

查看分片服务器配置

```
> db.runCommand( { listshards : 1 } );
  {
         "shards" : [
                {
                        "_id" : "shard1",
                        "host" : "shard1/10.0.0.50:22001,10.0.0.148:22001,10.0.0.149:22001"
                },
                {
                        "_id" : "shard2",
                        "host" : "shard2/10.0.0.50:22001,10.0.0.148:22001,10.0.0.149:22001"
                },
                {
                        "_id" : "shard3",
                        "host" : "shard3/10.0.0.50:22001,10.0.0.148:22001,10.0.0.149:22001"
                }
        ],
        "ok" : 1
}
```

指定数据库、指定集合让分片生效

指定testdb分片让其生效

```
> db.runCommand( { enablesharding :"testdb"});
```

指定数据库分片的集合的片键

```
> db.runCommand( { shardcollection : "testdb.table1",key : {id: 1} } )
```

设置testdb的table1表需要分片,根据id自动分片到shard1,shard2,shard3上面去。到这里我们的sharding分片就全部配置完成了！
