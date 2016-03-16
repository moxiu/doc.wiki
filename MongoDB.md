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
	~$ echo "GENTOO_MIRRORS="http://mirrors.ustc.edu.cn/gentoo/""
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

登录[官网](packages.gentoo.org)查看dev-db/mongodb可用USE标记：

![enter image description here](https://img3.doubanio.com/view/photo/photo/public/p2325332451.jpg)

```
~$ echo "=dev-db/mongodb-3.0.8 mms-agent" > /etc/portage/package.use/mongodb
```
> USE标记：	
> 　　mms-agent: Install the MongoDB Monitoring Service agent/安装MongoDB的监视服务代理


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
	> db.createCollection("mxcol")
	{ "ok" : 1 }
	
查看创建的集合:

	> show collections
	Moxiu
	boy
	mxcol
	system.indexes
	


**插入文档**：

insert() 命令的基本语法如下：

	db.COLLECTION_NAME.insert(document)
	
文档插入示例:

	> db.mycol.insert({title:"MongiDBOverview",by:"Moxiu",website:"www.moxiu.com"})
	WriteResult({ "nInserted" : 1 })
	
> 如果集合在数据库中不存在，那么MongoDB 将创建此集合，然后把它插入文档。


插入文档中，如果我们不指定_id参数，然后MongoDB 本文档分配一个独特的ObjectId。

_id 是12个字节的十六进制数，唯一一个集合中的每个文档。 12个字节被划分如下：

	_id: ObjectId(4 bytes timestamp, 3 bytes machine id, 2 bytes process id, 3 bytes incrementer)
**查看状态**：

* 查看集合状态:
	
		> db.mycol.stats()
		{
        "ns" : "Moxiu.mxcol",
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


* 示例1:显示第一个匹配条件

		> db.mxcol.findOne()
		{
        "_id" : ObjectId("56e96ed4a70cf45374075b40"),
        "title" : "MongiDB Overview",
        "by" : "Moxiu",
        "website" : "www.moxiu.com"
		}

		> db.mxcol.find()
		{ "_id" : ObjectId("56e96ed4a70cf45374075b40"), "title" : "MongiDB Overview", "by" : "Moxiu", "website" : "www.moxiu.com" }
	

* 示例2:显示所有的匹配条件
		
		> db.mxcol.find()
		{ "_id" : ObjectId("56e96ed4a70cf45374075b40"), "title" : "MongiDB Overview", "by" : "Moxiu", "website" : "www.moxiu.com" }
		
* 示例3:
		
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
	
	> db.mycol.remove({'title':'Moxiu MongoDB Cluster'})
	
	
	
## 四、MongoDB集群
　　高可用性H.A(High Availability)指的是通过尽量缩短因日常维护操作（计划）和突发的系统崩溃(非计划)所导致的停机时间，以提高系统和应用的可用性。它与被认为是不间断操作的容错技术有所不同。HA系统是目前企业防止核心计算机系统因故障停机的最有效手段。


####1 HA的三种工作方式:

* 主从方式 （非对称方式）
* 副本级方式（互备互援）
* 数据分片方式（多服务器互备方式）

#### 1.1 主从模式

 　　　　　　　　　　　　　　　　　  　　 **架构图**

![   ](https://img3.doubanio.com/view/photo/photo/public/p2325464231.jpg)

主从架构一般用于备份或者做读写分离。由两种角色构成：


主(Master)
可读可写，当数据有修改的时候，会将oplog同步到所有连接的salve上去。


从(Slave)
只读不可写，自动从Master同步数据。


mongoDB官方已经不建议使用主从模式了，替代方案是采用副本集的模式

	

		

		
		





	