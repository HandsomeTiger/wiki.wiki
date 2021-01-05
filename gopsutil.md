## gopsutil

project：github.com/shirou/gopsutil

documentation：<http://godoc.org/github.com/shirou/gopsutil> 

[go 系统监控 cpu、内存等指标](https://www.cnblogs.com/zhzhlong/p/12511650.html)

### cpu

import "github.com/shirou/gopsutil/cpu"

1. 获取CPU核心数

```
// 获取cpu的逻辑核心数
logicalCount, _ := cpu.Counts(true)
// 获取cpu的物理核心数
physicalCount, _ := cpu.Counts(false)
```

逻辑核心数的获取方式： 逐行读取/proc/cpuinfo，统计以processor为前缀的字符串的数量就是CPU的逻辑核心数。如果/proc/cpuinfo没有读取到，再去/proc/stat读取以cpu开头的字符串的数量就是CPU的逻辑核心数。

2. 获取cpu的times信息

```
type TimesStat struct {
	CPU       string  `json:"cpu"` // 名称 cpu0
	User      float64 `json:"user"` // 用户态的CPU时间
	System    float64 `json:"system"` // 系统态CPU时间
	Idle      float64 `json:"idle"`  // CPU空闲时间（不含IO等待）
	Nice      float64 `json:"nice"`
	Iowait    float64 `json:"iowait"`
	Irq       float64 `json:"irq"`
	Softirq   float64 `json:"softirq"`
	Steal     float64 `json:"steal"`
	Guest     float64 `json:"guest"`
	GuestNice float64 `json:"guestNice"`
}
```

```
// 返回cpu每个cpu的timeStat信息
cpu.Times(true)
// 返回cpu的汇总timeStat信息
cpu.Times(false)
```

cpu的timeStat信息的获取方式： /proc/stat包含了所有CPU活动的信息，该文件中的所有值都是从系统启动开始累计到当前时刻。

*[linux /proc/stat 文件说明](https://blog.csdn.net/u011641885/article/details/46841837 )*

3. 获取CPU使用率

```
// 获取每个CPU的使用率
cpu.Percent(0, true)
// 获取汇总的CPU的使用率
cpu.Percent(0, false)
```

CPU使用率的获取方式：读取两个时间点的/proc/stat的timeStat信息，计算该时间段内busyTimes/totalTimes的值。

*[Linux平台Cpu使用率的计算](https://blog.csdn.net/yeyuwuhen1203/article/details/76649691/)*

4. 获取CPU info

```
cpu.Info()
```

同样是读取/proc/cpuinfo。可以获取cpu的vendor_id,model,family等信息。



### mem

import "github.com/shirou/gopsutil/mem"

1. 获取内存信息

```
v, _ := mem.VirtualMemory() // 获取内存信息
fmt.Println(v.Total)       // 总内存
fmt.Println(v.Used)        // 已使用内存
fmt.Println(v.Free)        // 空闲内存
fmt.Println(v.UsedPercent) // 使用率
```

从/proc/meminfo读取内存信息。

2. 获取交换区内存信息

```golang
w, _ := mem.SwapMemory()
```



### host

```
// 虚拟化
system, role, _ := host.Virtualization()
fmt.Printf("Virtualization system = %v , role = %v \n", system, role)

// BootTime 开机时间
t, _ := host.BootTime()
fmt.Printf("boot at %v \n", time.Unix(int64(t), 0))

// 1. 先查看 /sys/class/dmi/id/product_uuid 文件，如果该文件存在则返回该文件的第一行
// 2. 如果1不存在，查看 /etc/machine-id 文件
// 3. 如果1,2不存在，查看/proc/sys/kernel/random/boot_id 返回文件第一行
// 4. 都不存在，返回""
// HostID 可以作为一个主机的唯一标识使用
hid, _ := host.HostID()
fmt.Printf("HostID = %v \n", hid)

// 获取主机名
hostName, _ := os.Hostname()
fmt.Printf("HostName =%v", hostName)

// 返回主机的内核信息
ka, _ := host.KernelArch()
kv, _ := host.KernelVersion()
fmt.Printf("kenel = %v \n", ka+":"+kv)

// 主机运行时间 linux命令为 uptime
upt, _ := host.Uptime()
fmt.Printf("uptime = %v \n", time.Duration(int64(upt))*time.Second)

// 查看当前登录用户及终端信息，linux 命令为users
users, _ := host.Users()
fmt.Printf("users %v \n", users)

// 查看平台信息
platform, family, version, _ := host.PlatformInformation()
fmt.Printf("platform = %v ,family = %v , version = %v \n", platform, family, version)

// 传感器温度(监控系统温度)
ts, _ := host.SensorsTemperatures()
fmt.Println(ts)

// host.Info() 获取主机所有信息
info, _ := host.Info()
fmt.Println(info.HostID, info.Hostname, info.KernelArch, info.KernelVersion, info.BootTime, info.Uptime, info.OS, info.Procs)
```



### disk

```
disk.Usage("/")        // 指定路径的硬盘使用情况
d, _ := disk.Usage("D:/") // 指定路径的硬盘使用情况
fmt.Printf("path = %v\n totol = %v\n free = %v\n used = %v \n usedPercent = %v \n inodesTotal = %v \n", d.Path, d.Total, d.Free, d.Used, d.UsedPercent, d.InodesTotal)
	
parts, _ := disk.Partitions(true) // 获取分区信息
fmt.Println(parts)
	
ioCounters, _ := disk.IOCounters() // 获取磁盘io信息
fmt.Println(ioCounters)
```

*[理解inode]( http://www.ruanyifeng.com/blog/2011/12/inode.html)*

todo : golang原生获取磁盘信息的方法：



### load

1. 获取系统负载信息

```
loadStat, _ := load.Avg()
fmt.Printf("avg:1min = %v ,5min = %v,15min = %v",loadStat.Load1,loadStat.Load5,loadStat.Load15)
```

先从/proc/loadavg读取1min、5min、15min负载信息,如果从文件读取负载信息错误，则通过syscall获取系统负载信息

2. 获取系统其他杂项信息

```
// 从/proc/stat读取系统信息
misc, _ := load.Misc()
fmt.Println(misc)
// 系统从启动创建的进程数
fmt.Println(misc.ProcsTotal)
// 处于runnable状态的进程个数
fmt.Println(misc.ProcsRunning)
// 处于等待i/o完成的进程个数
fmt.Println(misc.ProcsBlocked)
// 系统上下文切换次数
fmt.Println(misc.Ctxt)
```



### net

```
// 获取PID的网络连接
// kind支持 all,tcp,tcp4,tcp6,udp,udp4,udp6,unix,inet,inet4,inet6
// pid为0，查看所有进程的网络连接
// max指定返回的网路连接的最大条数
// 1. 打开/proc/$(pid)/fd 目录
// 2. 调用f.Readdir(max)，读取目录，max指定最多读取的文件数量
// 3. 使用os.ReadLink读取文件的link信息
// 4. 如果读取到的数据是以 socket:[ 开头，则记录连接信息
// 5. 如果PID为0，则读取所有进程的连接信息
net.ConnectionsPidMaxWithoutUids("all", 1000, 10)

// 获取pid的所有连接信息
net.ConnectionsPid("all", 0)

// 获取全部进程的连接信息
net.Connections("all")

//
net.ConntrackStats(true)
net.FilterCounters()
net.Interfaces()
net.NewConntrackStatList()
```



### process

```
// 获取所有的pids
pids, _ := process.Pids()
fmt.Println(pids)

// 返回pid是否存在
isExist, _ := process.PidExists(4)
fmt.Println(isExist)

// 获取所有进程，返回进程的数组
ps, _ := process.Processes()
fmt.Println(ps)

// 获取pid进程
p, _ := process.NewProcess(1008)
fmt.Println(p.Pid)

// 返回进程的cpu使用率(统计一段时间内cpu的使用率)
fmt.Println(p.Percent(1 * time.Second))
// /proc/pid/stat字段说明 https://blog.csdn.net/zyboy2000/article/details/50456764
// CPU使用率(计算公式 当前进程总CPU运行时间(utime+stime)/(当前时间-进程创建时间))
fmt.Println(p.CPUPercent())
// 返回进程状态
fmt.Println(p.Status())
// 返回进程连接
fmt.Println(p.Connections())
// 返回进程的timeStat信息
fmt.Println(p.Times())
// 进程名称
fmt.Println(p.Name())
// 进程创建时间
fmt.Println(p.CreateTime())
// 获取进程的子进程
fmt.Println(p.Children())
// 获取进程的命令行
fmt.Println(p.Cmdline())
```



### docker 



## go获取系统信息

```
// 操作系统名称 windows 
runtime.GOOS 
// 操作系统架构 amd64
runtime.GOARCH
// 主机名称
os.HostName()
// CPU核心数
runtime.GOMAXPROCS(0)
// 网卡信息
net.Interfaces()
```