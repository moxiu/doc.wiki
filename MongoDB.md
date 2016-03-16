![## 一、关于MongoDB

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

###1.文档介绍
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

###2.基础命令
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
	
删除一个现有的数据库
> 将删除选定(use使用)的数据库,如果还没有选择任何数据库，然后它会删除默认的'test'数据库
	
	> db.dropDatabase()
	{ "dropped" : "Moxiu", "ok" : 1 }
	 




	