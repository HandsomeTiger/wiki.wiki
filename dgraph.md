

# dgraph

## 安装和启动

1. 下载安装包解压，会有三个文件 badger 、dgraph、dgraph-ratel
2. 启动zero `./dgraph zero`
3. 启动alpha`./dgraph alpha --lru_mb 2048 --zero localhost:5080 `
4. 启动ratel`./dgraph-ratel`
5. 访问可视化页面 localhost:8000

提示 您需要设置Dgraph服务器可以通过 `lru_mb` 标志的估计内存。这只是Dgraph服务器的一个提示，实际使用率会高于此值。建议将lru_mb设置为可用RAM的三分之一。 

## 单节点部署

```
./dgraph zero --my=71.44.100.212:5080 --wal ./single/zw &
./dgraph alpha --my=71.44.100.212:7080 --lru_mb=2048 --zero=71.44.100.212:5080 --wal=./single/w --postings ./single/p --tmp ./single/t &
./dgraph-ratel &
```



## 集群部署

1. 212节点：

```
./dgraph zero --my=71.44.100.212:5080 --replicas 3  --wal ./cluster/zw &
./dgraph alpha --my=71.44.100.212:7080 --lru_mb=2048 --zero=71.44.100.212:5080 --wal=./cluster/w --postings ./cluster/p --tmp ./cluster/t &
./dgraph-ratel &
```

2. 233节点

```
./dgraph alpha --my=71.44.100.233:7080 --lru_mb=2048 --zero=71.44.100.212:5080 --wal=./cluster/w --postings ./cluster/p &
```

3. 239节点

```
./dgraph alpha --my=71.44.100.239:7080 --lru_mb=2048 --zero=71.44.100.212:5080 --wal=./cluster/w --postings ./cluster/p &
```

**注意**

如果replica的数量是2K+1，至多K个server宕机的情况下，读写可以不受任何影响

避免把replica设置为2K(偶数)，这样如果K个服务器宕机，将会导致阻塞读写



##  RDF写法

`<subject> <predicate> <object> . `

自己命名的节点格式为：`_:nodeName`

例如：

```
_:bob <name> "Bob" .
_:bob <friend> _:bill (rating=2) .
_:bill <name> "Bill" .
```
给边添加属性：
```
{
  set {
    _:ui1 <name> "ui1" (attr1="abc",attr2="def") .
    _:ui2 <name> "ui2" (attr1="hjk") .
    _:ui1 <ui_friend> _:ui2 (attr1="0.1",attr2="0.2",attr3="0.3") .
  }
}
```

查询边属性：

```
{
  a(func : uid(0x13d6293)){
    uid
    name
  
    ui_friend @facets(<attr1>){
      name
    }
  }
}
```

遍历查询

```
{
  data(func : has(ui_friend))@filter(eq(name,"ui1")){
    uid
    name
    ui_friend{
      uid 
      name
    }
  }
}
```

添加索引

```
curl "localhost:8080/alter" -XPOST -d $'tag_name: string @index(term) .'
curl "localhost:8080/alter" -XPOST -d $'to: [uid] @reserve .'
```

## 数据导入

在线导入live：

```
 ./dgraph live -f ./21.rdf -z 71.44.100.212:5080 -s ./21.schema
```

离线导入bulk：

```
 dgraph bulk -f data.rdf -s data.schema  --zero=localhost:5080
```



## graph-500-attribute.schema

添加20条属性和原始id

```
<vertex>: string @index(hash) .
<to>: [uid] @reverse .
<attribute1>: string .
<attribute2>: string .
<attribute3>: string .
<attribute4>: string .
<attribute5>: string .
<attribute6>: string .
<attribute7>: string .
<attribute8>: string .
<attribute9>: string .
<attribute10>: string .
<attribute11>: string .
<attribute12>: string .
<attribute13>: string .
<attribute14>: string .
<attribute15>: string .
<attribute16>: string .
<attribute17>: string .
<attribute18>: string .
<attribute19>: string .
<attribute20>: string .
```

## graph-500-attribute.rdf

```
_:1 <vertex_id> "1" .
_:1 <attribute1> "abcdefghijklmn..." .
...
_:1 <attribute20> "abcdefghijklmn..." .
_:2 <vertex_id> "2" .
_:2 <attribute1> "abcdefghijklmn..." .
...
_:2 <attribute20> "abcdefghijklmn..." .

... 

_:1 <to> _:2 (attribute1="abc..",...attribute5="abc...") .
...
```

## k 度查询：

```
{
    q(func:eq(vertex,"12")){
        to{
            uid
        }
    }
}
```