mysql分页优化：

数据表超过100w条记录，性能会很差。

主要原因是offset limit的分页方式是从头开始查询，然后舍弃前offset个记录，所以offset偏移量越大，查询速度越慢。


通常使用：SELECT * FROM table WHERE id >= (SELECT id FROM table order by id 1000000, 1) LIMIT 10;  

order by id的作用是使用了主键索引，

todo ：但是这种方式使用了 子查询，会不会出现外层的索引失效的问题呢，有待测试，查阅下mysql索引失效的情况（wx）,暂时感觉是没有影响。



通过上面的问题引出的优化方案：

id：select id from table order by id limit 100000,10 

select * from table where id >= {id} and id < {id}+10。

但是这种方式再主键id不连续或者主键为uuid的时候就会出现问题。


为了解决上面的问题，可以使用 where in 进行优化：

ids: select id from table order by id limit 100000,10

select * from table where id in {ids}


还会存在一个问题：

当id使用uuid，作为主键时，我们想按插入顺序获取ids，但是在使用select id from table limit 10000,10 查询id数据时，默认是对id进行排序，返回的是排序后的id结果，这与我们的需求不一致，会导致出现问题。

todo :如何解决呢？？



如果在分页查询中添加了where条件例如 type = 'a'这样的条件，sql变成 ：select * from table where id in (select id from table where type='a' order by id limit 10000,1) limit 100。这种情况因为type没有使用索引也会导致查询速度变慢。但是只添加type为索引查询速度还是很慢,是因为查询的数据量太多了。这个时候考虑添加组合索引，组合索引的顺序要where条件字段在前，id在后，如 (type,id)，因为组合索引查询时用到了type索引，而type跟id是组合索引的关系，如果只select id ，那么直接就可以返回索引，而不需要再进行一次查询。



聚集索引跟非聚集索引：聚集索引类似与新华字典的拼音，根据拼音搜索到的信息都是连续的，可以很快获取到它前后的信息。非聚集索引类似于部首查询，信息存放的位置可能不在一个区域。对经常使用范围查询的字段考虑使用聚集索引



记一次生产事故及分析MySQL为什么不推荐使用UUID或雪花id作为主键：https://blog.csdn.net/zt980995264/article/details/110822564

mysql默认排序是什么：https://www.cnblogs.com/liran123/p/13084632.html
不要再使用uuid作为主键了：https://blog.csdn.net/chenssy/article/details/108413941
uuid和自增id作为主键的优劣对比：https://www.cnblogs.com/barrywxx/p/7723122.html
mysql查询默认是按什么排序的：https://blog.csdn.net/lili40342/article/details/107217733/
mysql分页查询优化：https://www.cnblogs.com/youyoui/p/7851007.html
mysql主备部署：https://www.cnblogs.com/chenglee/p/7866382.html
mysql主备、主从、读写分离详解：https://blog.csdn.net/qq_40378034/article/details/91125768
mysql读写分离原理及配置：https://www.cnblogs.com/codehome/p/9356496.html
MySQL 百万级/千万级数据存储解决方案:http://
count(*)、count(1)、count(id)查询效率：https://blog.csdn.net/moni_mm/article/details/82056021
MySQL索引——分类、何时使用、何时不使用、何时失效 https://blog.csdn.net/weixin_39420024/article/details/80040549
mysql全面（聚集索引和非聚集索引&设计原则）https://www.cnblogs.com/starcrm/p/12971702.html
B+树
聚集索引与非聚集索引，sql优化方法,mysql存储引擎 https://www.cnblogs.com/adspark/p/11289497.html
深入理解MySql子查询IN的执行和优化 https://www.cnblogs.com/wxw16/p/6105624.html
SELECT COUNT语句三种用法 https://blog.csdn.net/asz321/article/details/102723845
select count原理 https://blog.csdn.net/u012997470/article/details/109977621

结论：
mysql数据表记录数超过几十万时，使用limit进行分页，性能会比较差
mysql官方推荐不要使用uuid作为主键，而使用自增id作为主键。分布式情况下推荐使用带时间属性的自增长id（分布式自增长id算法）
mysql表的索引会影响查询的默认排序，并不绝对是按主键排序。

在查询时要加上order by id

性能：count(*)≈count(1)>count(id)>count(field)，因为mysql(*)做过优化，会自动选择成本最小的方式查询,前提是只有在Mysql5.6之后的版本才有优化https://blog.csdn.net/bocai_xiaodaidai/article/details/103238818

InnoDB中索引分为聚簇索引（主键索引）和非聚簇索引（非主键索引），聚簇索引的叶子节点中保存的是整行记录，而非聚簇索引的叶子节点中保存的是该行记录的主键的值。

如果您的表上定义有主键，该主键索引是聚集索引。
如果你不定义为您的表的主键时，MySQL取第一个唯一索引（unique）而且只含非空列（NOT NULL）作为主键，InnoDB使用它作为聚集索引。
如果没有这样的列，InnoDB就自己产生一个这样的ID值，
优先选index key_len小的索引进行count(*),尽量不使用聚簇索引

在没有where条件的情况下，count(*)和count(常量)，如果有非聚簇索引，mysql会自动选择非聚簇索引，因为非聚簇索引所占的空间小，如果没有非聚簇索引会使用聚集索引。count(primary key)主键id为聚集索引，使用聚集索引。有where条件的情况下，是否使用索引会根据where条件判断。

mysql官方关于count(1)和count(*)的说明：InnoDB handles SELECT COUNT(*) and SELECT COUNT(1) operations in the same way. There is no performance difference.

主备切换策略 ：可靠性优先策略，可用性优先策略。通常使用可靠性优先策略

在对数据库建索引，尽量选择区分度高的列建索引，使用组合索引代替多个单列索引，遵循左前缀原则等，建组合做因可以避免非聚簇索引二次查询（先查到索引，再根据索引关联的聚集索引也就是主键再查询另一个字段）https://www.cnblogs.com/starcrm/p/12971702.html

mysql in在查询的时候，如果查询的数据比较多，mysql会认为全部扫描速度更快会进行全表查询，在数据少的情况下会走索引。

最后mysql需要专业的dba。。。。


但是又会引出一个问题，如果加上 where 条件判断 比如where type=1 这样type作为索引，查询id变慢

http://

这种情况可以用到组合索引+where in，将id和where字段组成组合索引，需要注意组合索引的顺序，将id放在组合索引的最前面，where 字段依次放在id后面

https://blog.csdn.net/miraclestar/article/details/6400660

mysql 分库分表





mysql索引原理及查询优化：https://www.cnblogs.com/bypp/p/7755307.html