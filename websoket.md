# golang websocket

## WebSocket

1. 什么是WebSocket

《菜鸟教程HTML5 WebSocket》

《阮一峰》

《简书 看完让你彻底搞懂WebSocket原理》



<https://network.51cto.com/art/201903/593190.htm> 

其实，网络上的传输是没有连接的，包括TCP也是一样的。而TCP所谓的“连接”，其实只不过是在通讯的双方维护一个“连接状态”，让它看上去好像有连接一样。所以，TCP的状态变换是非常重要的 



1. WebSocket产生的背景
2. WebSocket建立连接的过程
3. WebSocket的优缺点
4. WebSocket是有序的吗？
5. 连接保持和心跳检测
6. golang WebSocket服务器
7. golang WebSocket客户端

参考菜鸟教程HTML5 WebSocket

WebSocket是一种网络通信协议，属于四层协议中的应用层协议。

WebSocket是一种双向传输协议，基于TCP/IP进行连接，他也是一种可靠的协议。

WebSocket支持两种统一资源标识符ws和wss，类似于http和https。



http协议的缺陷：

1. http是一种请求-应答模式，只能由客户端向服务器发起请求，服务器响应。
2. http使用轮询的方式来实现即时通信，这种方式的效率比较低，如果http是短连接，每次请求都需要重新建立连接，比较浪费资源。

而websocket是一种全双工的协议，只要建立起连接，客户端和服务器都可以主动发送数据，实现推模式。



WebSocket建立连接，主要有两个过程，握手和连接。

握手由客户端发起http请求，在请求头中携带Connection:Upgrade 和Upgrade:WebSocket表示希望将http升级到WebSocket，服务器在收到握手请求之后，如果支持WebSocket，就给客户端返回一个101的状态码。详细的连接过程中还有相互认证等

优点和缺点



### golang websocket

golang



TCP的状态流转

tcp打开keepalive:

会进行保活探测

可能会因为网络波动，断开健康的连接

tcp不打开keepalive：

如果一方断电或故障，另一方感知不到



http keep-alive:

1.0 客户端添加header connection:keep-alive，服务器接收到keep-alive 不关闭连接。connection:keep-alive，不关闭连接

1.1 客户端发送请求，服务器返回keep-alive，不关闭连接



golang里的tcp keepalive通过con.setkeepalive()设置

http的keep-alive通过

客户端的keep-alive

服务端的keep-alive



websocket <http://www.ruanyifeng.com/blog/2017/05/websocket.html> 



超时控制：

客户端：

```
// 客户端
// 1. http.Get
// 2. newRequestWithContext
newRequest.withcontext
// 3. client.Transport.timeout
```



```
// http客户端发起请求的三种方式
// 1. http.Get()
// 2. newRequest & client.DO
// 3. client.Get
// 首先先看http.Get()
res, err := http.Get("http://www.google.cn")
if err != nil {
   fmt.Println(err)
   return
}
defer res.Body.Close()
ret, err := ioutil.ReadAll(res.Body)
if err != nil {
   fmt.Println(err)
   return
}
fmt.Println(ret)
```

http.Get

```
func Get(url string) (resp *Response, err error) {
	return DefaultClient.Get(url)
}
```

调用了默认的client.Get()

```
var DefaultClient = &Client{}
```

```
type Client struct {
   //传输策略，不设置就采用默认值
   Transport RoundTripper
   // 检查重定向
   CheckRedirect func(req *Request, via []*Request) error
	// cookie相关
   Jar CookieJar
   // 总超时时间
   Timeout time.Duration
}
```

client的Get方法

```
func (c *Client) Get(url string) (resp *Response, err error) {
   req, err := NewRequest("GET", url, nil)
   if err != nil {
      return nil, err
   }
   return c.Do(req)
}
```

先NewRequest然后再Do

```
// NewRequest wraps NewRequestWithContext using the background context.
func NewRequest(method, url string, body io.Reader) (*Request, error) {
   return NewRequestWithContext(context.Background(), method, url, body)
}
```

NewRequest 调用了NewRequestWithContext 方法，这里可以传入一个ctx



```
func NewRequestWithContext(ctx context.Context, method, url string, body io.Reader) (*Request, error) {
   if method == "" {
      // We document that "" means "GET" for Request.Method, and people have
      // relied on that from NewRequest, so keep that working.
      // We still enforce validMethod for non-empty methods.
      method = "GET"
   }
   if !validMethod(method) {
      return nil, fmt.Errorf("net/http: invalid method %q", method)
   }
   if ctx == nil {
      return nil, errors.New("net/http: nil Context")
   }
   u, err := urlpkg.Parse(url)
   if err != nil {
      return nil, err
   }
   rc, ok := body.(io.ReadCloser)
   if !ok && body != nil {
      rc = ioutil.NopCloser(body)
   }
   // The host's colon:port should be normalized. See Issue 14836.
   u.Host = removeEmptyPort(u.Host)
   req := &Request{
      ctx:        ctx,
      Method:     method,
      URL:        u,
      Proto:      "HTTP/1.1",
      ProtoMajor: 1,
      ProtoMinor: 1,
      Header:     make(Header),
      Body:       rc,
      Host:       u.Host,
   }
   if body != nil {
      switch v := body.(type) {
      case *bytes.Buffer:
         req.ContentLength = int64(v.Len())
         buf := v.Bytes()
         req.GetBody = func() (io.ReadCloser, error) {
            r := bytes.NewReader(buf)
            return ioutil.NopCloser(r), nil
         }
      case *bytes.Reader:
         req.ContentLength = int64(v.Len())
         snapshot := *v
         req.GetBody = func() (io.ReadCloser, error) {
            r := snapshot
            return ioutil.NopCloser(&r), nil
         }
      case *strings.Reader:
         req.ContentLength = int64(v.Len())
         snapshot := *v
         req.GetBody = func() (io.ReadCloser, error) {
            r := snapshot
            return ioutil.NopCloser(&r), nil
         }
      default:
         // This is where we'd set it to -1 (at least
         // if body != NoBody) to mean unknown, but
         // that broke people during the Go 1.8 testing
         // period. People depend on it being 0 I
         // guess. Maybe retry later. See Issue 18117.
      }
      // For client requests, Request.ContentLength of 0
      // means either actually 0, or unknown. The only way
      // to explicitly say that the ContentLength is zero is
      // to set the Body to nil. But turns out too much code
      // depends on NewRequest returning a non-nil Body,
      // so we use a well-known ReadCloser variable instead
      // and have the http package also treat that sentinel
      // variable to mean explicitly zero.
      if req.GetBody != nil && req.ContentLength == 0 {
         req.Body = NoBody
         req.GetBody = func() (io.ReadCloser, error) { return NoBody, nil }
      }
   }

   return req, nil
}
```

client的Timeout和request的cancel有两条建议



需要注意这几个字段或方法：

client.Timeout

req.GetBody()返回副本

req.Close 表示是否在之后关闭连接 跟设置了Transport.DisableKeepAlives一样

req.Cancel

req.WithContext



do：

```
var (
   deadline      = c.deadline()
   reqs          []*Request
   resp          *Response
   copyHeaders   = c.makeHeadersCopier(req)
   reqBodyClosed = false // have we closed the current req.Body?

   // Redirect behavior:
   redirectMethod string
   includeBody    bool
)
```

## 基准测试

先写test代码：

```
package bench

import (
	"math/rand"
	"sort"
	"testing"
	"time"
)

var ints = []int{}

func TestMain(m *testing.M) {
	rand.Seed(time.Now().Unix())
	ints = make([]int, 10000)

	for i := 0; i < 10000; i++ {
		ints[i] = rand.Int()
	}
	m.Run()
}

func BenchmarkSort(b *testing.B) {
	testInts := make([]int, len(ints))
	copy(testInts, ints)

	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		sort.Ints(testInts)
	}
}
```

* TestMain(m *testing.M) 用来进行初始化的，类似于init方法
* b.ResetTimer() 
* b.N

go test默认是不启动bench测试的，几个与bench相关的参数

* -bench 参数为正则表达式，表示对哪些进行基准测试， -bench=.表示对所有bench进行测试。
* -benchtime 执行时间，默认为1s，也支持Nx格式，表示执行的次数，对应的是b.N。
* -count 表示测试几次
* -cpu 表示使用的cpu数
* -benchmem 表示显示内存分配信息
* -cover 显示测试覆盖率
* -coverpkg 指定要统计覆盖率的包 ./… 表示当前目录下的包
* -coverprofile 指定输出的文件
* -v 显示详细信息

go tool cover -func cover.out 查看测试覆盖率

并发基准测试



## pprof

* 引入pprof `_ "net/http/pprof"`
* 监听端口



## trace

https://www.cnblogs.com/bergus/articles/go-benchmark-xing-neng-ce-shi.html