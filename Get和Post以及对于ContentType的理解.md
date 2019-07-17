需要研读的资料：
* HTTP权威指南
* [GET和POST两种基本请求方法的区别](https://www.cnblogs.com/logsharing/p/8448446.html)
* [*[原][经典面试题]带你深入理解HTTP中GET和POST的区别](https://www.jianshu.com/p/22aad0481886)
首先，HTTP是基于`TCP/IP`的关于数据如何在万维网中如何通信的协议。  
GET,POST是HTTP协议最常用的两种请求方法，底层实现都是基于TCP/IP协议。类似的方法还有 HEAD、PUT、DELETE、OPTIONS、PATCH、CONNECT、TRACE,他们都可以实现客户端和服务端的通信。  
公共认知里GET和POST的区别主要是： 
* GET用于获取数据，POST用于提交数据 
* GET传值用url后面加?传值，而POST传值的内容则是放在请求报文中  
* GET使用application/x-www-form-urlencoded编码方式，POST使用 application/x-www-form-urlencoded 或 multipart/form-data等多种编码方式
* GET请求的URL传参有长度限制，而POST请求没有长度限制；
* 与 POST 相比，GET 的安全性较差，因为所发送的数据是 URL 的一部分。
* 从RESTful API的角度来说，GET，POST代表不同的action（动作），GET用于获取资源，幂等且安全的，POST代表创建资源，不幂等且不安全，详细参见RESTful API相关内容

深入理解GET，POST的不同：  
* GET是用来向获取服务器信息的，请求报文传输的信息只是用于描述所需资源的参数，返回的信息才是数据本身；POST是用来向服务器传递数据的，其请求报文传递的信息就是数据本身，返回的报文只是操作的结果。这是GET和POST最重要的区别，没有之一。
* HTTP的安全(Safe)指的是是否改变服务器资源的状态，因为提交数据的目的往往是为了改变服务器状态，所以POST不是安全的(Safe)；而GET是为了获取数据，所以他不应该改变服务器的状态，是安全的(Safe)。
* 幂等的含义是多次请求，效果一致。安全(Safe)方法包括GET都是幂等的,POST不是幂等的。

关于ContentType的理解：
首先什么是ContentType,ContentType是一种告诉服务器或客户端，约定使用的编码方式，用于服务器根据不同的编码做不同的解析。  
三种常见的ContentType分别是application/x-www-form-urlencoded，multipart/form-data，application/json。
* application/x-www-form-urlencoded 表示是以key=&value=的方式进行编码
* application/json 表示是已json格式进行编码
* multipart/form-data 多用于文件上传,表单数据都保存在http的正文部分，各个表单项之间用boundary分开。类似于：
```
------WebKitFormBoundaryuiAC6JP9csHtJhG0
Content-Disposition: form-data; name="image"; filename="f52d1575ff083ee6ff2a2426e660781e.jpeg"
Content-Type: image/jpeg


------WebKitFormBoundaryuiAC6JP9csHtJhG0--
```





