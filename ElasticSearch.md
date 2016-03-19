
#一、介绍
　Elasticsearch是一个基于Lucene实现的开源、分布式、Restful的全文本搜索引擎；此外，它还是一个分布式实时文档存储，其中每个文档的每个filed均是被索引的数据，切可被搜索；也是一个带实时分析功能的分布式搜索引擎，能够扩展至数以百计的节点实时处理PB级的数据。


**主要功能**:

* 分布式实时文件存储，并将每一个字段都编入索引，使其可以被搜索。
* 实时分析的分布式搜索引擎。
* 可以扩展到上百台服务器，处理PB级别的结构化或非结构化数据。


**基本组件**:
		
* 索引(index): 文档容器，所以你是具有类似属性的文档的集合。类似于表；索引名必须使用全小写字符；ES可以创建任意个索引。

* 类型(type):类型是索引内部的逻辑分区，其意义完全取决于用户需求，一个索引内部可定义一个或多个类型。一般来说吗，类型就是拥有相同的域的文档的预定义。（建议一个索引定义一个类型）

* 文档(document): 文档时Lucene索引和搜索的原子单位，它包含了一个或多个域。是域的容器；基于JSON格式表示。每个域的组成部分：一个名字，一个或多个值；拥有多个值的域，通常称为多值域；

* 映射(mapping): 原始内存存储为文档之前需要实现进行分析，例如切词、过滤掉某些词等；映射用于定义此分析机制该如何实现；初次之外，ES还未映射提供了诸如将域中的内容排序等功能。


**集群组件**：

* Cluster： ES的集群表示为集群名称；默认为”elasticsearch“ ，节点就是靠此名字来决定加入到哪个集群中，一个节点只能属于一个集群。
	
* Node：运行了单个ES实例的主机即为节点，用于存储数据、参与集群索引及搜索操作。节点的标识靠节点名。

* Shard：将索引切割成为的物理存储组件；但每一个Shard都是一个独立且完整的索引；创建索引时，ES默认将其分割为5个shard，当然用户也可以按需自定义。创建完成之后不可修改。
	
	shard有两种类型：
	
	* primary shard(用于文档存储)和replica(每一个主shard都应该提供一个副本)。
	* shard和relica，relica用于数据冗余及查询时负载均衡，每个主shard的副本数量可自定义，且可动态修改。

	
##二、安装


直接emerge即可

```
~$ emerge -av elsrtcsearch
```
> elasticsearch由java语言实现，运行环境依赖java.


会提示相关依赖关系，如下图：
![](https://img3.doubanio.com/view/photo/photo/public/p2325861816.jpg)


将上图中绿色提示部分的内容写入package.use目录下即可，再次重新emerge就不会再提示依赖报错信息了：
 
```
~$ vim /etc/portage/package.use/elasticsearch

=app-misc/elasticsearch-2.2.0 
>=app-text/ghostscript-gpl-9.15-r1 cups
>=x11-libs/gdk-pixbuf-2.32.3 X
>=x11-libs/cairo-1.14.2 X

```


尝试启动elsticsearch服务

```
~$ /etc/init.d/elsticsearch start
 * /etc/elasticsearch/elasticsearch.yml must be copied into place
 * ERROR: elasticsearch failed to start
```
提示报错信息,大概意思就是没有找到elsticsearch配置文件

　　　

使用equery查看生成的配置文件,查找到程序安装时候提供的示例配置文件：

```
~$ equery f elsticsearch 

....
....
/usr/share/doc/elasticsearch-2.1.2/examples/elasticsearch.yml.bz2
/usr/share/doc/elasticsearch-2.1.2/examples/logging.yml.bz2
....
....
```
　


将示例文件和日志文件解压:

```
~$ cd /usr/share/doc/elasticsearch-2.1.2
~$ bzip2 -dk elasticsearch.yml.bz2
~$ bzip2 -dk logging.yml.bz2
```

移动配置和日志文件:

```
~$ mv elasticsearch.yml logging.yml /etc/elsticsearch/
```

关于配置文件:

	elasticsearch有两个配置文件：elasticsearch.yml和logging.yml，第一个是es的基本配置文件，第二个是日志配置文件
	
关于配置文件主要参数

```
#cluster.name: elasticsearch             配置集群名称  
#node.name: "Franz Kafka"                配置节点名称  
#node.master: true                       配置当前节点是否具有可选为master节点的资格、  
#node.data: true                         配置当前节点是否允许存储数据  
#node.max_local_storage_nodes: 1         配置每个几点可以启动的Elasticsearch最大实例个数  
#index.number_of_shards: 5               配置索引的默认分片数  
#index.number_of_replicas: 1             配置索引的默认副本数  
#path.conf: /path/to/conf                配置文件存放目录  
#path.data: /path/to/data                配置该节点索引数据的存放目录，多个用都好分割  
#path.logs: /path/to/logs                配置日志的存放目录  
#path.plugins: /path/to/plugins          配置插件安装目录  
#network.host: 192.168.0.1               配置节点绑定的IP和与其他几点交互的IP  
#transport.tcp.port: 9300                配置节点之间交互的端口  
#http.port: 9200                         配置Http访问的端口  
#http.max_content_length: 100mb          配置可允许的文本最大长度  

```


编辑配置文件监本本地地址更改集群名称：

```
~$ sed -i 's/network.host:.*/&\nnetwork.host: 10.0.0.50/' /etc/elasticsearch/elasticsearch.yml

sed -i 's/cluster.name:.*/&\ncluster.name: es_moxiu_cluster/' /etc/elasticsearch/elasticsearch.yml

sed -i 's/node.name:.*/&\nnode.name: xiangming_node1/' /etc/elasticsearch/elasticsearch.yml

```

再次尝试启动elsticsearch服务

```
~$ /etc/init.d/elsticsearch start
* Starting elasticsearch ...                                                                                                                                                                         [ ok ]

```

查看及elasticsearch服务是否启动：

```
~$ netsetat -tnlp | grep 9200
tcp6       0      0 10.0.0.50:9200          :::*                    LISTEN      25198/java
```

登录web查看：

![](https://img1.doubanio.com/view/photo/photo/public/p2325870683.jpg)


##三、集群

至少需要准备2台主机搭建ElasticSearch集群


ES集群主机规划：

	10.0.0.50    xiangming_node1  # IP/节点名称 
	10.0.0.148   xiangming_node2  # IP/节点名称
	
两台主机都安装ES：

```
~$ emerge -av app-misc/elasticsearch
```

确保两台主机的时间同步

```
~$ date
```


###1.1 安装插件
elasticsearch-head是ElasticSearch浏览集群信息并与之交互的web应用程序；通过该插件可以查看集群中节点分布拓扑图，提供基于Json方式的查询界面入口等功能

```
http://ip:9200/_plugin/head/  # web界面
```

安装head插件:

```
~$  /usr/share/elasticsearch/bin/plugin -install mobz/elasticsearch-head
```

> /usr/share为ES_HOME目录，根据生成的配置文件确认。


bigdesk是集群监控插件，通过该插件可以查看整个集群的资源消耗情况，cpu、内存、http链接等等

```
http://ip:9200/_plugin/bigdesk # web界面
```
安装bigdesk插件：

```
~$ /usr/share/elasticsearch/bin/plugin install lukas-vlcek/bigdesk
.....................................................................................................................................................................
ERROR: Could not find plugin descriptor 'plugin-descriptor.properties' in plugin zip
```
提示报错信息，无法安装成功。


bigdesk插件报错解决方式，执行如下脚本即可：

```
cd /usr/share/elasticsearch/plugins
git clone https://github.com/lukas-vlcek/bigdesk
mkdir _site
mv bigdesk/* _site
mv _site bigdesk
echo "description=bigdesk" >> bigdesk/plugin-descriptor.properties
echo "version=master" >> bigdesk/plugin-descriptor.properties
echo "site=true" >> bigdesk/plugin-descriptor.properties
echo "name=bigdesk" >> bigdesk/plugin-descriptor.properties
sed -i"" 's/major == 1/major >= 1/' bigdesk/_site/js/store/BigdeskStore.js
```

### 1.2 配置集群
ElasticSearch 有自动发现功能，需要将2台主机配置为一个cluster进群名称内即可！node.name是唯一的 所以不要相同。
	
	为了避免脑裂：
		10.0.0.50 为slave
		10.0.0.148 为master


配置10.0.0.50主机 --> node1

```
~$ sed -i 's/network.host:.*/&\nnetwork.host: 0.0.0.0/' /etc/elasticsearch/elasticsearch.yml

~$ sed -i 's/cluster.name:.*/&\ncluster.name: my/' /etc/elasticsearch/elasticsearch.yml

~$ sed -i 's/node.name:.*/&\nnode.name: xiangming_node1\nnode.master: false/' /etc/elasticsearch/elasticsearch.yml

```

配置10.0.0.148主机 --> node2

```
~$ sed -i 's/network.host:.*/&\nnetwork.host: 0.0.0.0/' /etc/elasticsearch/elasticsearch.yml

sed -i 's/cluster.name:.*/&\ncluster.name: my/' /etc/elasticsearch/elasticsearch.yml

sed -i 's/node.name:.*/&\nnode.name: xiangming_node2\nnode.master: true/' /etc/elasticsearch/elasticsearch.yml
```

启动服务测试

```
发现node1和node2 都可以正常服务，但是都是自己选举自己为master，没有工作在一个集群内部。
```

更改自动发现的超时时常测试,默认为10s,更改超时时间为30s

```
sed -i 's/discovery.zen.ping.*/&\ndiscovery.zen.ping_timeout: 30s/' /etc/elasticsearch/elasticsearch.yml
```
查看还是无法选举成功,都工作在自己的集群内部。


再次更改配置，在node1(slave)上指定node2(master)的ip地址！

```
sed -i 's/discovery.zen.minimum.*/&\ndiscovery.zen.ping.unicast.hosts: ["10.0.0.148"]/' /etc/elasticsearch/elasticsearch.yml
```

登录测试

```
http://10.0.0.148:9200/_plugin/head/
```

![](https://img1.doubanio.com/view/photo/photo/public/p2325923068.jpg)

集群搭建陈宫，node1和node2工作在my集群

bigdesk插件my集群效果图：

![](https://img1.doubanio.com/view/photo/photo/public/p2325923328.jpg)