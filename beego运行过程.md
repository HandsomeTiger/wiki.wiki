## beego 运行过程

#### 1. 入口文件main.go

```golang
package main

import (
	_ "source/routers"
	"github.com/astaxie/beego"
)

func main() {
	beego.Run()
}

```

 	1. 加载了 source/routers
		2. 加载了 github.com/astaxie/beego 

#### 2.routes/router.go路由 

```golang
package routers

import (
	"source/controllers"
	"github.com/astaxie/beego"
)

func init() {
    beego.Router("/", &controllers.MainController{})
}
```

1. 先加载的 source/controller
2. 然后加载的github.com/astaxie/beego
3. 执行了init()

#### 3. controllers/default.go

```golang
package controllers

import (
   "github.com/astaxie/beego"
)

type MainController struct {
   beego.Controller
}

func (c *MainController) Get() {
   c.Data["Website"] = "beego.me"
   c.Data["Email"] = "astaxie@gmail.com"
   c.TplName = "index.tpl"
}
```

controllers包里定义了一个MainController的结构体和一个Get()方法，没有什么特别的。

#### 4.看一下router.go 的init()

```golang
func init() {
    beego.Router("/", &controllers.MainController{})
}
```

看一下beego.Router()

```
// Router adds a patterned controller handler to BeeApp.
// it's an alias method of App.Router.
// usage:
//  simple router
//  beego.Router("/admin", &admin.UserController{})
//  beego.Router("/admin/index", &admin.ArticleController{})
//
//  regex router
//
//  beego.Router("/api/:id([0-9]+)", &controllers.RController{})
//
//  custom rules
//  beego.Router("/api/list",&RestController{},"*:ListFood")
//  beego.Router("/api/create",&RestController{},"post:CreateFood")
//  beego.Router("/api/update",&RestController{},"put:UpdateFood")
//  beego.Router("/api/delete",&RestController{},"delete:DeleteFood")
func Router(rootpath string, c ControllerInterface, mappingMethods ...string) *App {
   BeeApp.Handlers.Add(rootpath, c, mappingMethods...)
   return BeeApp
}
```

Router是往BeeApp 添加一个 pattern controller

跟着去看一下BeeApp是什么：

```golang

var (
	// BeeApp is an application instance
	BeeApp *App
)

func init() {
	// create beego application
	BeeApp = NewApp()
}

// App defines beego application with a new PatternServeMux.
type App struct {
	Handlers *ControllerRegister
	Server   *http.Server
}

// NewApp returns a new beego application.
func NewApp() *App {
	cr := NewControllerRegister()
	app := &App{Handlers: cr, Server: &http.Server{}}
	return app
}


// ControllerRegister containers registered router rules, controller handlers and filters.
type ControllerRegister struct {
	routers      map[string]*Tree
	enablePolicy bool
	policies     map[string]*Tree
	enableFilter bool
	filters      [FinishRouter + 1][]*FilterRouter
	pool         sync.Pool
}

// NewControllerRegister returns a new ControllerRegister.
func NewControllerRegister() *ControllerRegister {
	return &ControllerRegister{
		routers:  make(map[string]*Tree),
		policies: make(map[string]*Tree),
		pool: sync.Pool{
			New: func() interface{} {
				return beecontext.NewContext()
			},
		},
	}
}
```

1. 可以看到BeeApp是一个beego应用实例，由http.Server和ControllerRegister组成，在init()调用NewApp()进行了一个初始化.

2. ControllerRegister 是一个包含注册的 路由规则，执行的方法，还有过滤条件等信息的结构体，NewControllerRegister是初始化了一个这个实例

3. 知道了BeeApp和BeeApp.Handler再回头看一下Router方法，调了BeeApp.Handler的Add方法。

4. Add方法 会把Router传进来的第三个参数进行拆解，获取到请求方式和对应的方法名称；

   再通过反射获取到Controller的反射Type，验证一下Controller的方法是否有效；

   然后把请求方式作为键，方法名作为值存到一个map里；

   生成ControllerInfo的实例，存储了pattern,methods,Controller的reflect.Type,initialize方法。Controller必须实现ControllerInterface;

   然后把它添加到BeeApp.Handler



#### 5. 回头再看一下main.go的main方法：

​	main方法执行了 beego.Run()

```
// Run beego application.
// beego.Run() default run on HttpPort
// beego.Run("localhost")
// beego.Run(":8089")
// beego.Run("127.0.0.1:8089")
func Run(params ...string) {
	// 初始化
   initBeforeHTTPRun()
	
	// 获取到参数Params 并解析成 addr和port，赋值给BConfig.Listen
   if len(params) > 0 && params[0] != "" {
      strs := strings.Split(params[0], ":")
      if len(strs) > 0 && strs[0] != "" {
         BConfig.Listen.HTTPAddr = strs[0]
      }
      if len(strs) > 1 && strs[1] != "" {
         BConfig.Listen.HTTPPort, _ = strconv.Atoi(strs[1])
      }

      BConfig.Listen.Domains = params
   }
	
	// 
   BeeApp.Run()
}
```

1. 执行了 initBeforeHttpRun()
2. 如果传了参数，那么把参数解析成 HTTP地址和端口，赋值给BConfig.Listen 。BConfig在初始化的时候默认端口是8080.
3. BConfig初始化的时候除了一些默认的配置以外，还把我们自定义的配置文件也 加载到BConfig。
4. 执行了BeeApp.Run()

#### 6. initBeforeHttpRun()

```
// Hook function to run
type hookfunc func() error

var (
	// 定义了hooks
	hooks = make([]hookfunc, 0) //hook function slice to store the hookfunc
)

// AddAPPStartHook is used to register the hookfunc
// The hookfuncs will run in beego.Run()
// such as initiating session , starting middleware , building template, starting admin control and so on.
func AddAPPStartHook(hf ...hookfunc) {
	// 往hooks里添加hookFunc
	hooks = append(hooks, hf...)
}

func initBeforeHTTPRun() {
	// 把下面的hookFunc方法添加到hooks
	//init hooks
	AddAPPStartHook(
		registerMime,
		registerDefaultErrorHandler,
		registerSession,
		registerTemplate,
		registerAdmin,
		registerGzip,
	)

	// 遍历执行一下hookFunc()
	for _, hk := range hooks {
		if err := hk(); err != nil {
			panic(err)
		}
	}
}

```

可以看到hooks是一个hookFunc的切片,并且在这个方法里便利执行了hooks。

#### 7. BeeApp.Run()

首先看一下BeeApp包的初始化init()方法：

```

var (
	// BeeApp is an application instance
	BeeApp *App
)

func init() {
	// 创建了一个App实例
	// create beego application
	BeeApp = NewApp()
}

// App 包含ControllerRegister 和一个http.Server
// App defines beego application with a new PatternServeMux.
type App struct {
	Handlers *ControllerRegister
	Server   *http.Server
}

// NewApp returns a new beego application.
// 默认的App实例
func NewApp() *App {
	cr := NewControllerRegister()
	// Handlers 是默认的ControllerRegister ，Server 是一个http.Server
	app := &App{Handlers: cr, Server: &http.Server{}}
	return app
}
```

ControllerRegister:

```
// ControllerRegister containers registered router rules, controller handlers and filters.
type ControllerRegister struct {
	routers      map[string]*Tree
	enablePolicy bool
	policies     map[string]*Tree
	enableFilter bool
	filters      [FinishRouter + 1][]*FilterRouter
	pool         sync.Pool
}

// NewControllerRegister returns a new ControllerRegister.
func NewControllerRegister() *ControllerRegister {
	return &ControllerRegister{
		routers:  make(map[string]*Tree),
		policies: make(map[string]*Tree),
		pool: sync.Pool{
			New: func() interface{} {
				return beecontext.NewContext()
			},
		},
	}
}
```

需要注意的是 BeeApp.Handler 也就是ContollerRegister 实现了http.Handler,关于Handler的实现，稍后再看，先继续往下看BeeApp.Run()

```
// Run beego application.
// Run方法可以传MiddleWare
func (app *App) Run(mws ...MiddleWare) {
	// 获取到 地址addr
	addr := BConfig.Listen.HTTPAddr

	if BConfig.Listen.HTTPPort != 0 {
		addr = fmt.Sprintf("%s:%d", BConfig.Listen.HTTPAddr, BConfig.Listen.HTTPPort)
	}

	var (
		err        error
		l          net.Listener
		endRunning = make(chan bool, 1)
	)

	// run cgi server 先跳过
	if BConfig.Listen.EnableFcgi {
		if BConfig.Listen.EnableStdIo {
			if err = fcgi.Serve(nil, app.Handlers); err == nil { // standard I/O
				logs.Info("Use FCGI via standard I/O")
			} else {
				logs.Critical("Cannot use FCGI via standard I/O", err)
			}
			return
		}
		if BConfig.Listen.HTTPPort == 0 {
			// remove the Socket file before start
			if utils.FileExists(addr) {
				os.Remove(addr)
			}
			l, err = net.Listen("unix", addr)
		} else {
			l, err = net.Listen("tcp", addr)
		}
		if err != nil {
			logs.Critical("Listen: ", err)
		}
		if err = fcgi.Serve(l, app.Handlers); err != nil {
			logs.Critical("fcgi.Serve: ", err)
		}
		return
	}

	// 设置http.Server 的Handler为app.Handler,也就是beego的ControllerRegister，用它来处理请求
	app.Server.Handler = app.Handlers
	for i := len(mws) - 1; i >= 0; i-- {
		if mws[i] == nil {
			continue
		}
		app.Server.Handler = mws[i](app.Server.Handler)
	}
	
	// 设置了Server超时时间
	app.Server.ReadTimeout = time.Duration(BConfig.Listen.ServerTimeOut) * time.Second
	app.Server.WriteTimeout = time.Duration(BConfig.Listen.ServerTimeOut) * time.Second
	app.Server.ErrorLog = logs.GetLogger("HTTP")

	// run graceful mode 
	if BConfig.Listen.Graceful {
		httpsAddr := BConfig.Listen.HTTPSAddr
		app.Server.Addr = httpsAddr
		if BConfig.Listen.EnableHTTPS || BConfig.Listen.EnableMutualHTTPS {
			go func() {
				time.Sleep(1000 * time.Microsecond)
				if BConfig.Listen.HTTPSPort != 0 {
					httpsAddr = fmt.Sprintf("%s:%d", BConfig.Listen.HTTPSAddr, BConfig.Listen.HTTPSPort)
					app.Server.Addr = httpsAddr
				}
				server := grace.NewServer(httpsAddr, app.Handlers)
				server.Server.ReadTimeout = app.Server.ReadTimeout
				server.Server.WriteTimeout = app.Server.WriteTimeout
				if BConfig.Listen.EnableMutualHTTPS {
					if err := server.ListenAndServeMutualTLS(BConfig.Listen.HTTPSCertFile, BConfig.Listen.HTTPSKeyFile, BConfig.Listen.TrustCaFile); err != nil {
						logs.Critical("ListenAndServeTLS: ", err, fmt.Sprintf("%d", os.Getpid()))
						time.Sleep(100 * time.Microsecond)
						endRunning <- true
					}
				} else {
					if BConfig.Listen.AutoTLS {
						m := autocert.Manager{
							Prompt:     autocert.AcceptTOS,
							HostPolicy: autocert.HostWhitelist(BConfig.Listen.Domains...),
							Cache:      autocert.DirCache(BConfig.Listen.TLSCacheDir),
						}
						app.Server.TLSConfig = &tls.Config{GetCertificate: m.GetCertificate}
						BConfig.Listen.HTTPSCertFile, BConfig.Listen.HTTPSKeyFile = "", ""
					}
					if err := server.ListenAndServeTLS(BConfig.Listen.HTTPSCertFile, BConfig.Listen.HTTPSKeyFile); err != nil {
						logs.Critical("ListenAndServeTLS: ", err, fmt.Sprintf("%d", os.Getpid()))
						time.Sleep(100 * time.Microsecond)
						endRunning <- true
					}
				}
			}()
		}
		if BConfig.Listen.EnableHTTP {
			go func() {
				server := grace.NewServer(addr, app.Handlers)
				server.Server.ReadTimeout = app.Server.ReadTimeout
				server.Server.WriteTimeout = app.Server.WriteTimeout
				if BConfig.Listen.ListenTCP4 {
					server.Network = "tcp4"
				}
				if err := server.ListenAndServe(); err != nil {
					logs.Critical("ListenAndServe: ", err, fmt.Sprintf("%d", os.Getpid()))
					time.Sleep(100 * time.Microsecond)
					endRunning <- true
				}
			}()
		}
		<-endRunning
		return
	}

	// run normal mode
	if BConfig.Listen.EnableHTTPS || BConfig.Listen.EnableMutualHTTPS {
		go func() {
			time.Sleep(1000 * time.Microsecond)
			if BConfig.Listen.HTTPSPort != 0 {
				app.Server.Addr = fmt.Sprintf("%s:%d", BConfig.Listen.HTTPSAddr, BConfig.Listen.HTTPSPort)
			} else if BConfig.Listen.EnableHTTP {
				logs.Info("Start https server error, conflict with http. Please reset https port")
				return
			}
			logs.Info("https server Running on https://%s", app.Server.Addr)
			if BConfig.Listen.AutoTLS {
				m := autocert.Manager{
					Prompt:     autocert.AcceptTOS,
					HostPolicy: autocert.HostWhitelist(BConfig.Listen.Domains...),
					Cache:      autocert.DirCache(BConfig.Listen.TLSCacheDir),
				}
				app.Server.TLSConfig = &tls.Config{GetCertificate: m.GetCertificate}
				BConfig.Listen.HTTPSCertFile, BConfig.Listen.HTTPSKeyFile = "", ""
			} else if BConfig.Listen.EnableMutualHTTPS {
				pool := x509.NewCertPool()
				data, err := ioutil.ReadFile(BConfig.Listen.TrustCaFile)
				if err != nil {
					logs.Info("MutualHTTPS should provide TrustCaFile")
					return
				}
				pool.AppendCertsFromPEM(data)
				app.Server.TLSConfig = &tls.Config{
					ClientCAs:  pool,
					ClientAuth: tls.RequireAndVerifyClientCert,
				}
			}
			if err := app.Server.ListenAndServeTLS(BConfig.Listen.HTTPSCertFile, BConfig.Listen.HTTPSKeyFile); err != nil {
				logs.Critical("ListenAndServeTLS: ", err)
				time.Sleep(100 * time.Microsecond)
				endRunning <- true
			}
		}()

	}
	
	// http请求处理
	if BConfig.Listen.EnableHTTP {
		go func() {
			app.Server.Addr = addr
			logs.Info("http server Running on http://%s", app.Server.Addr)
			if BConfig.Listen.ListenTCP4 {
				ln, err := net.Listen("tcp4", app.Server.Addr)
				if err != nil {
					logs.Critical("ListenAndServe: ", err)
					time.Sleep(100 * time.Microsecond)
					endRunning <- true
					return
				}
				if err = app.Server.Serve(ln); err != nil {
					logs.Critical("ListenAndServe: ", err)
					time.Sleep(100 * time.Microsecond)
					endRunning <- true
					return
				}
			} else {
				// 监听
				if err := app.Server.ListenAndServe(); err != nil {
					logs.Critical("ListenAndServe: ", err)
					time.Sleep(100 * time.Microsecond)
					endRunning <- true
				}
			}
		}()
	}
	<-endRunning
}

```

到此可以看出BeeApp.Run()主要就是开启了一个http.Server服务，使用ControllerRegister处理请求

接下来看下ControllerRegister是如何处理请求的。

#### 8.(p *ControllerRegister) ServeHTTP 

至此，beego的运行过程分析就结束了。