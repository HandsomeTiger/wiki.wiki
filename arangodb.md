## ArangoDB

#### 特点

* NoSQL数据库
* 原生多模型数据库，兼有**key/value**、**graph图**和**document文档**数据模型
* 支持**AQL**和API来查询数据
* 高性能，速度极快
* 空间利用率高，占用的存储空间少
* 支持垂直和水平**扩展**
* 秒级启动
* 支持多种操作系统
* 开源免费
* 支持主从**集群**



**与关系型数据库相比的优势：** 

1、关系表达直接、直观，易于建模；

 2、插入数据高效，因为只需要插入顶点，然后通过边来维系点与点之间的关系；

 3、高效的查询关联数据，尤其是上述的多层关联关系时，传统的关系型数据库，一般来说都是需要做表连接的，对资源的消耗极大。图数据库在这点上做了针对性的优化，防止局部数据的查询引发全部数据的读取。 

<http://3ms.huawei.com/km/blogs/details/9699959> 



#### ArangoDB程序及其作用

1. arangod ，数据库的守护进程
2. arangosh ，数据库的shell环境
3. arangoimp, 导入工具
4. arangodump 备份工具
5. arangorestore 恢复工具
6. foxx-manager 管理Foxx应用程序
7. aranggo-dfdb 数据文件调试器
8. arangob 主要用于ArangoDB的开发和测试



#### 关键概念

AQL：arangodb query language，arangodb的查询语言，可与类似于SQL。

Database：下有多个Collection

Collections：有Docunment和Edge两种类型，这个可以类似于Oracle上的表，AQL不能操作Collections

Document：可以类似于Oracle上表中的一条记录，

Edge：可以类似于Oracle上表中的一条记录，跟Document不同的是，这个存储的是Document之间的关系。



#### 部署安装

1. 上传3.6.9的rpm文件

2. 执行 rpm -ivh arangodb3-3.6.9-1.0.x86_64.rpm

   效果：![1620704089490](C:\Users\ZWX986~1\AppData\Local\Temp\1620704089490.png)

   1. getting-started:www.arangodb.com/docs/stable/getting-started.html 
   2. congiguring-storage-engine:https://www.arangodb.com/docs/stable/programs-arangod-server.html#storage-engine
   3. configuration file: /etc/arangodb3/arangod.conf
   4. start arangodb sheel client: /usr/bin/arangosh
   5. start service: systemctl start arangodb3.service
   6. enable service :systemctl enable arangodb3.service

3. 设置root密码：arango-secure-installation   Huawei12#$

4. 修改arangod配置文件：

   1. vi /etc/arangodb3/arangod.conf
   2. 将 endpoint = tcp://127.0.0.1:8529 修改为：endpoint = tcp://本机IP:8529
   3. 修改 authentication = false 

5. 修改arangosh配置文件

   1. vi /etc/arangodb3/arangosh.conf
   2. 将 endpoint = tcp://127.0.0.1:8529 修改为：endpoint = tcp://本机IP:8529
   3. 修改 authentication = false 

6. 查看arangodb状态：systemctl status arangodb3

7. 启动：systemctl start arangodb3 或service arangodb3 status 

8. 重启：systemctl restart arangodb3 




#### AQL

1. 创建Document集合
2. 添加一条记录 insert_row
3. 添加多条记录 insert_rows
4. 查询记录 return_id
5. 查询所有记录 return_all
6. 关联查询 merge
7. 创建Edge集合
8. 插入关系 insert_childof
9. 图遍历 return_parent

图遍历的解释

```
FOR v IN 1..1 OUTBOUND "Characters/1741" ChildOf

    RETURN v.name

```

以Characters/1741为起点，查询它的outbound方向（child->parent），查找一个深度的距离。

1..1表示是第一层到第一层，表示查找parents

1..2表示第一层到第二层，表示查找parents和groundparents

以此类推；

对于inbound，可以理解为对起点来说是in，也就是指向起点，也就是起点的**上游**；

对于outbound，同样理解为对起点来说out，也就是起点指向的节点，也就是起点的**下游。**





https://blog.csdn.net/xugc2015/article/details/100041238?spm=1001.2014.3001.5501

<http://3ms.huawei.com/km/blogs/details/9338517>



#### 集群

集群特点：

1. 满足CP的master-master模型，优先保证数据的一致性。
2. 可扩展
3. 故障恢复，自动选举leader，快速恢复数据服务
4. 分布式存储，每个Collect都切割分布式存储到各个DB Server上
5. 同步备份，每份数据都保持多个副本

集群角色：

集群中有4种节点：Agent，Coordinator，Primary（DBServer） 和 Secondary。前三者必选，Secondary可选。 

Agent：集群的配置中心，负责leader的选举和数据同步服务。

Coordinator：负责集群与外界交互。coordinator指导数据存储在哪里，对查询可以做优化

Primary（DBServer）：存储仓库。管理数据的分片和分片的主从复制工作



集群分布式工作原理：

1. 怎样保证一致性？由Agent选举出leader，将数据存储到leader
2. 如果一个DBServer宕机，如何保证数据一致性？



<http://3ms.huawei.com/km/blogs/details/6049499> 

<http://3ms.huawei.com/km/blogs/details/5934437> 

  

#####  arangodb-master集群部署方式 及其特点：

特点：

- ArangoDB安装包自带，无需额外安装
- 可以单机，也可以多台机器
- 创建集群时有Master，集群创建好了则无此概念
- 启动和运行至少需要3个节点，少于3个节点无法正常工作
- 节点数 > 3，无单点故障
- 节点会启动agent，dbserver，coordinator这3个角色
- 默认AgencySize为3，即前3个节点会启动agent，第4个开始，只启动dbserver 和 coordinator

部署方式：

```
# 启动Master
arangodb --starter.data-dir=/root/arangodb/db1 --server.storage-engine=rocksdb start

# 启动其他节点
arangodb --starter.data-dir=/root/arangodb/db2 --server.storage-engine=rocksdb --starter.join 10.199.132.222 start
arangodb --starter.data-dir=/root/arangodb/db3 --server.storage-engine=rocksdb --starter.join 10.199.132.222 start
```

**重申：** Master 概念只是创建集群时的叫法，创建好之后，无Master节点，所有节点地位是一样的。



#### 存储引擎

版本3.2之后支持两种存储引擎 ：MMFiles和RocksDB

3.4之前默认为MMFiles，3.4及之后默认采用RocksDB

切换引擎：

在服务器启动的时候指定引擎

```
arangod --server.storage-engine [auto|mmfiles|rocksdb]
```

　　如果已经在mmfiles引擎下工作，想把现有的数据导入新的rocksdb中，那么需要先备份

```
arangodump
```

　　第二步，找个空的文件从新启动服务器，并使用rocksdb,可能需要修改C:\ProgramData\ArangoDB文件中ENGINE的内容

```
arangod --server.storage-engine rocksdb
```

　　

第三步：将在备份的文件夹中的数据导入新的引擎下

```
arangorestore --input-directory "dump"
```



<https://www.cnblogs.com/litufu/articles/9656946.html> 

<https://blog.csdn.net/a499477783/article/details/79202272> 





#### Graphs

* 图由顶点和边组成

对于怎样更好的使用Graphs，使它应用到我们的场景中，还需要查一些资料。



* RocksDB
* 边添加属性
* 图创建



1. 准备数据：
   1. arangodump --server.endpoint tcp://<ip>:<port> --server.username <username> --server.password <passwd> --server.database <database> --output-di rectory /<arangodb-bak-path>/dump-$(date "+%Y%m%d-%H:%M:%S")
   2. arangoimp --file /home/junhu/airports.csv --collection airports --create-collection true --type csv --server.endpoint "http+tcp://71.44.100.212:8529"
   3. arangoimp --file /home/junhu/flights.csv --collection flights --create-collection true --type csv --create-collection-type edge --server.endpoint "http+tcp://71.44.100.212:8529"

<https://blog.csdn.net/w690333243/article/details/103497010> 

<https://www.cnblogs.com/litufu/articles/9651149.html> 

#### 知识图谱

实体-概念-属性-关系

#### reference

* <http://3ms.huawei.com/km/blogs/details/9880447> 
* <http://3ms.huawei.com/km/blogs/details/6721507> 
* <http://3ms.huawei.com/hi/group/2955821/thread_8574938.html?mapId=10397290> 

* <http://3ms.huawei.com/km/blogs/details/6049499> 
* <http://fangniude.github.io/ArangoDB%E9%9B%86%E7%BE%A4/> 
* <http://3ms.huawei.com/km/blogs/details/5940175> 
* <http://3ms.huawei.com/km/blogs/details/9699959> 
* [图数据库](https://www.cnblogs.com/mantoudev/p/10414495.html )



#### AQL

* 插入单条

```
INSERT {
    "name": "Ned",
    "surname": "Stark",
    "alive": true,
    "age": 41,
    "traits": ["A","H","C","N","P"]
} INTO Characters
```

* 插入多条

```
for d in [
{ "name": "Jaqen", "surname": "H'ghar", "alive": true, "traits": ["H","F","K"] },
{ "name": "Roose", "surname": "Bolton", "alive": true, "traits": ["H","E","F","A"] }]
	insert d into Characters
```

* 根据id查询

```
RETURN DOCUMENT("Characters/1221")
```

* 遍历查询+filter+limit+sort

```
for i in Characters
	filter i.name="jone"
	sort i.name desc
	limit 10,2
	return i
```

* 更新单个属性

```
UPDATE "2861650" WITH { alive: false } IN Characters
```

* 替换文档

```
REPLACE "2861650" WITH {
    name: "Ned",
    surname: "Stark",
    alive: false,
    age: 41,
    traits: ["A","H","C","N","P"]
} IN Characters
```

* 删除

```
REMOVE "1221" in Characters
```

* Count

```
for i in airports
Collect 
WITH COUNT into number
return {"number":number}
```

* Collect（group by）

```
for i in airports
Collect id=i._id
WITH COUNT into number
return {"id":id,number":number}
```

* Join

```
For user in Users
	for friend in friends
		Filter user._key==friend.user
		return user
```



* 图遍历

```
FOR c IN Characters
    FILTER c.name == "Bran"
    FOR v IN 1..1 OUTBOUND c ChildOf
        RETURN v.name
```

* 模式匹配

```
for val,edge,path in 1..1 inbound "Character/1221" ChildOf
	Return val
```

Options {}

bfs:宽度优先 {true,false}

dfs:深度优先（默认true）

uniqueVertices:{none,path,global},顶点唯一性，path：同一条路径上端点不重复；global:所有路径上端点不重复;none:允许端点重复，默认none

uniqueEdges:边唯一性，同上,默认path

* 最短路径：

```
For v in outbound shortest_path startVertex to targetVertex Graph graphname [options ...]
```

或

```
For v in outbound shortest_path startVertex to targetVertex edges1,edges2... [options ...]
```



* CONCAT

```
for i in airports 
    return concat(i._key,"->",i._id)
```

* DISTINCT 返回唯一值
* CONCAT_separator

```
FOR v,e,p in 1..6 OUTBOUND id edges Options {uniqueVertices:'path',uniqueEdges:'none'} Filter v.name="111" return CONCAT_SEPARATOR('->',p.vertices[*].name)
```



<https://blog.csdn.net/yuzongtao/article/details/76061897> 

<https://www.cnblogs.com/geektcp/p/12916287.html> 

<https://www.cnblogs.com/xuwc/p/14077238.html> 



## ArangoDB测试

测试环境：3节点集群，4Cpu，8g内存

#### 数据加载测试

1. 加载耗时和速度
2. 加载后数据占用的磁盘容量

加载方法：arangoimp工具

测试指标：

1. 顶点文件准备时间
2. 边文件准备时间
3. 顶点加载时间
4. 边的加载时间
5. 总时间

实现：使用python脚本按顺序统计 生成顶点文件时间、生成边文件时间、加载顶点时间，加载边时间，总时间。

加载后数据占用磁盘容量：统计database-dir的目录大小

#### 性能测试

1. K度查询

查询从一个顶点开始，并找到所有位于长度为K 路径末端的顶点。

```
with male 
return length(for v in female
    filter v._key=="alice"
    for i in 2..2 any v relation 
    OPtions {
        uniqueVertices:'path',
        uniqueEdges:'none'
    }
    
    return Distinct i)
```

2. pagerange

```
var pregel = require('@arangodb/pregel');
var params = {
  maxGSS: 20,
  threshold: 10e-7,
  seed: {
    'node_key_1': 3,
    'node_key_2': 7,
    'node_key_3': 2
  }
};
var calc = pregel.start('pagerank', 'exampleGraph', params);

```



示例：

```
var pregel = require('@arangodb/pregel');
var params = {
  maxGSS: 20,
  threshold: 0.00000001,
  store:false
};
var handle = pregel.start('pagerank', 'social', params);

var status = pregel.status(handle);
pregel.cancel(handle);
```



3. Connected Components

```
var pregel = require("@arangodb/pregel");

// connected components
pregel.start("connectedcomponents", "graphname", {resultField: "component"});

// strongly connected components
pregel.start("scc", "graphname", {resultField: "component_strong"});

```

示例：

```
var pregel = require("@arangodb/pregel")
var handle = pregel.start("connectedcomponents", "social", {maxGSS: 250, resultField: "component"})
var status = pregel.status(handle);
pregel.cancel(handle);
```

status结果：

```

{
  "state" : "running",
  "gss" : 12,
  "totalRuntime" : 123.23,
  "aggregators" : {
    "converged" : false,
    "max" : true,
    "phase" : 2
  },
  "sendCount" : 3240364978,
  "receivedCount" : 3240364975
}
```

查询算法结果：

```
FOR v IN PREGEL_RESULT(<handle>, true)
  FILTER v.result >= 0.01
  RETURN v._id
```



参数：

* store(bool):是否写回数据库，默认true
* maxGSS(number):最大迭代次数
* parallelism(number):并行数
* async(boll)异步模式
* resultFiled(string):结果的名称
* useMemoryMaps(bool)：使用基于磁盘的文件存储临时结果，用于较大数据集
* shardKeyAttribute（string）:默认"vertex"



#### SmartGraph

1. create

var graph_module = require("@arangodb/smart-graph");

 var graph = graph_module.\_create("myGraph", [], [], {smartGraphAttribute: "\_key", numberOfShards: 1});

graph._addVertexCollection("shop");

graph_module._graph("myGraph"); 

graph_module._drop("myGraph", true);  





https://blog.csdn.net/zryowen123/article/details/77386992> 

<https://blog.csdn.net/u010154380/article/details/95993463> 

<https://github.com/arangodb/docs/blob/main/3.6/graphs-pregel.md#prerequisites> 



### wcc

1. pregel.start("connectedcomponents", "social", {maxGSS:10, resultField: "component",shardKeyAttribute:"vertex",store:false})
2.  pregel.status(8796126133655)
3.  pregel.cancel(8796126133655)

### pagerank

1. pregel.start("pagerank", "social", {maxGSS:10, threshold: 0.00000001,resultField: "rank",shardKeyAttribute:"vertex",store:false})



集群下创建smartGraph


#### 启动

单节点启动方式：systemctl arangodb3 start

> --database.directory = /var/lib/arangodb3

集群启动方式：

```
# 启动Master
arangodb --starter.data-dir=/root/arangodb/db1 --server.storage-engine=rocksdb start

# 启动其他节点
arangodb --starter.data-dir=/root/arangodb/db2 --server.storage-engine=rocksdb --starter.join 71.44.100.212 start
arangodb --starter.data-dir=/root/arangodb/db3 --server.storage-engine=rocksdb --starter.join 71.44.100.212 start
```

>  --database.directory = /root/arangodb/db1/dbserver8530/data

##### 获取随机顶点

```
for v in airports
	sort rand()
	limit 1
	return v
```



#### 测试项

##### 数据加载测试

```
1. 加载顶点
arangoimp --file /home/junhu/airports.csv --collection airports --create-collection true --type csv --server.endpoint "http+tcp://71.44.100.212:8529"

2. 加载边
arangoimp --file /home/junhu/flights.csv --collection flights --create-collection true --type csv --create-collection-type edge --server.endpoint "http+tcp://71.44.100.212:8529"
```

1. 加载耗时 `time arangoimp`
2. 加载后磁盘容量 `su -sb /var/lib/arangodb3`

##### K度查询测试

> 从顶点开始，找到所有位于长度为K的路径的末端顶点的总计数
>
> 随机选取3个节点，进行K度查询测试，取平均值
>
> inbound outbound

```
1. 一度查询测试
return length(for v in airports
    filter v._id=="airports/LAX"
    for i in 1..1 any v flights 
    OPtions {
        uniqueVertices:'path',
        uniqueEdges:'none'
    }
    return Distinct i)
    
2. 二度查询测试
3. 三度查询测试
```

#### 图算法性能测试

```
1. 创建Graph
2. 加载顶点
arangoimp --file /home/junhu/airports.csv --collection airports --type csv --server.endpoint "http+tcp://71.44.100.212:8529"

3. 加载边
arangoimp --file /home/junhu/flights.csv --collection flights --type csv --create-collection-type edge --server.endpoint "http+tcp://71.44.100.212:8529"
```

##### connected components 联通子图

> 在无向图中，若任意两个顶点vivi与vjvj都有路径相通，则称该无向图为连通图。
>
> 弱联通子图（WCC）是所有可以互相连通的顶点、以及顶点之间的边的集合，如果是有向边则忽略其方向。WCC 查询在图中找到并标记所有的弱联通子图。这个查询要求遍历每个顶点和每条边。

arangosh

```
var pregel = require('@arangodb/pregel');
var handle = pregel.start("connectedcomponents", "GraphName", {maxGSS:10, resultField: "compend",shardKeyAttribute:"_key",store:false})
pregel.status(handle)

pregel.cancel(handle)
```


##### PageRank

```
PageRank的核心思想是，一个网站靠不靠谱，让整个互联网来投票，通过投票结果选出最相关的网页权重
PageRank 是一种迭代算法，它在每次迭代中遍历每条边，并为每个顶点计算一个得分值。经过多次
迭代后，这些分值将收敛于稳定状态的分值。我们的测试是运行 10 次迭代。
```

arangosh

```
var pregel = require('@arangodb/pregel');
var handle = pregel.start("pagerank", "GraphName", {maxGSS:10, resultField: "rank",shardKeyAttribute:"_key",store:false,"gss":10})
pregel.status(handle)

pregel.cancel(handle)
```

##### Single-Source Shortest Path 单源最短路径

> 给定一个顶点，计算从这个顶点到其他任意顶点的最短路径距离

```
var pregel = require("@arangodb/pregel");
pregel.start("sssp", "graphname", {maxGSS:10, source: "vertices/1337", _resultField: "distance"});
```

##### Community Detection 社团发现

>内部连接比较紧密的节点子集合对应的子图叫做社区（community），各社区节点集合彼此没有交集的称为非重叠型（disjoint）社区，有交集的称为重叠型（overlapping）社区。网络图中包含一个个社区的现象称为社区结构，社区结构是网络中的一个普遍特征。给定一个网络图，找出其社区结构的过程叫做社区发现（community detection）。


```
const pregel = require("@arangodb/pregel");
const handle = pregel.start("labelpropagation", "yourgraph", {maxGSS: 100, resultField: "community"});
```

##### Vertex Centrality 顶点中心度

> 中心性（Centrality）是图（网络）分析（graph/network analysis）中常用的一个概念，用以表达图（网络）中一个顶点在整个网络中所在中心的程度，也称之为中心度。根据测定中心性方法的不同，可分为度中心性（Degree centrality，根据方向的不同，又分为入度中心性（InDegree），出度中心性（OutDegree）等），接近中心性（或紧密中心性，Closeness centrality），中介中心性（或介数中性线，Betweenness centrality）等 

Closeness centrality：

```
const pregel = require("@arangodb/pregel");
const handle = pregel.start("effectivecloseness", "yourgraph", {resultField: "closeness"});
```
Betweenness centrality：
```
const pregel = require("@arangodb/pregel");
const handle = pregel.start("linerank", "yourgraph", {resultField: "linerank"});
```
