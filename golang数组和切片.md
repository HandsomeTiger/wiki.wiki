## golang 数组和切片

### 数组

数组是一组有序的元素序列，数组在声明时必须指定数组的长度。

数组是值类型，数组内的元素在内存中的地址是连续的。

#### 声明与赋值

```
// 数组声明时需要指定长度
var arr [4]int

// 数组元素赋值
arr[1] = 1

// 打印数组地址
fmt.Println(unsafe.Pointer(&arr)) 	//0xc0000103a0

// 打印各元素的地址，元素在内存中是连续的
fmt.Println(unsafe.Pointer(&arr[0]))	//0xc0000103a0
fmt.Println(unsafe.Pointer(&arr[1]))	//0xc0000103a8
fmt.Println(unsafe.Pointer(&arr[2]))	//0xc0000103b0
fmt.Println(unsafe.Pointer(&arr[3]))	//0xc0000103b8
```

### 切片

#### 声明

```
// 使用make进行初始化,make第一个参数指定切片的长度，第二个参数指定容量，容量参数可以省略，默认和长度一样。
s := make([]int, 4, 4)

// 从数组进行切片
arr :=[...]int{0,1,2,3,4}
s = arr[:5]
	
```

#### 数据结构

【slice】src/runtime/slice.go （版本go1.14）

```
type slice struct {
	array unsafe.Pointer	// 指向引用的数组的指针
	len   int	// 切片的长度
	cap   int	// 切片的容量
}
```

自己创建一个slice的结构体，来获取切片的信息。在reflect/value.go中的SliceHeader与这个是类似的。

```
type slice struct {
	ptr unsafe.Pointer
	len int
	cap int
}

func main() {
	s := make([]int, 4)
	
	s1 := *(*slice)(unsafe.Pointer(&s))
	fmt.Println(s1.ptr)	//0xc0000103a0 数组指针
	fmt.Println(s1.len)	//4 长度
	fmt.Println(s1.cap)	//4 容量
	fmt.Println(unsafe.Sizeof(s)) // 24 
}
```



1. 切片是由三个属性组成：指向数组的指针、长度、容量

#### 切片的内置方法

【make】

```
var a []int = make([]int,0,0)
```

```
func makeslice(et *_type, len, cap int) unsafe.Pointer {
	// 根据容量计算出所需要的内存大小
	mem, overflow := math.MulUintptr(et.size, uintptr(cap))
	if overflow || mem > maxAlloc || len < 0 || len > cap {
		mem, overflow := math.MulUintptr(et.size, uintptr(len))
		if overflow || mem > maxAlloc || len < 0 {
			panicmakeslicelen()
		}
		panicmakeslicecap()
	}
	// 分配内存，返回内存的地址
	return mallocgc(mem, et, true)
}
```

1. make方法接收三个参数，第一个参数是type，第二个参数是len，第三个参数是cap，前两个参数是必选，参数三可省略

2. make调用runtime.makeslice方法

3. makeslice主要为切片分配内存空间

   

【copy】深拷贝

```
func slicecopy(to, fm slice, width uintptr) int {
   ...
   size := uintptr(n) * width
   if size == 1 { // common case worth about 2x to do here
      // TODO: is this still worth it with new memmove impl?
      *(*byte)(to.array) = *(*byte)(fm.array) // known to be a byte pointer
   } else {
   	 // 将fm.array的复制到to.array，size为复制的长度
      memmove(to.array, fm.array, size)
   }
   return n
}
```

1. copy方法调用runtime.slicecopy方法
2. slicecopy主要使用memmove将切片的数组复制一份到新切片



#### 切片扩容

切片扩容是切片中比较**重要**的部分，先看下示例：

【1】

```
fun main(){

	// @1 初始化一个切片，len=0,cap=4
    var s []int = make([]int, 0, 4)
	fmt.Println(s)							  // []
	fmt.Println(*(*slice)(unsafe.Pointer(&s)))	// {0xc0000103a0 0 4}
	
	// @2
	s2 := append(s, 1, 2, 3, 4)
	fmt.Println(s)							  // []
	fmt.Println(s2)							  // [1 2 3 4]
	fmt.Println(*(*slice)(unsafe.Pointer(&s2))) // {0xc0000103a0 4 4}
	
	// @3
	s3 := append(s, 5)
	fmt.Println(s)							  // []
	fmt.Println(s3)							  // [5]
	fmt.Println(*(*slice)(unsafe.Pointer(&s3)))	// {0xc0000103a0 1 4}
	fmt.Println(s2)							  // [5 2 3 4]
	fmt.Println(*(*slice)(unsafe.Pointer(&s2))) // {0xc0000103a0 4 4}
	
	// @4
	s4 := s2[1:3]
	fmt.Println(s)							  // []
	fmt.Println(s2)							  // [5 2 3 4]
	fmt.Println(s4)							  // [2 3 4]
	fmt.Println(*(*slice)(unsafe.Pointer(&s4)))	// {0xc0000103a8 2 3}
	
	// @5
	s4[0] = 6
	fmt.Println(s)							  // []
	fmt.Println(s2)							  // [5 6 3 4]
	fmt.Println(s3)							  // [5]
	fmt.Println(s4)							  // [6 3]
}
```

观察现象可以看出:

1. @1,@2中s1,s2的array指向同一个内存地址，表明他们引用的是同一个底层数组
2. @3中s3的底层数组地址跟s1、s2是一样的，不同的是s3的len是1，s2的len是4，append后，s2的第一个元素发生了变化。表明在append时，当所需要的容量没有超出原切片的容量时，将使用同一个底层数组，在这种情况下，append会修改底层数组的值，而引用同一个底层数组的切片的值也会随之发生变化。
3. @4中，s4切片截取了s2切片，发现s4的array地址较s2偏移了8位，容量较s2减少了1。表明通过切片截取的时候，将使用跟原切片一样的底层数组，只是起始指针会随着截取开始的元素进行偏移，而容量取决于原切片的最大容量减去向右偏移数。
4. @5证实了s1、s2、s3、s4引用的同一个数组。

【2】

```
func main(){
	// @1
    var s []int = make([]int, 3, 3)
	fmt.Println(s)							  // [0 0 0]
	fmt.Println(*(*slice)(unsafe.Pointer(&s)))	// {0xc00000a0f0 3 3}

	// @2
	s1 := append(s, 1)
	fmt.Println(s)							  // [0 0 0]
	fmt.Println(s1)							  // [0 0 0 1]
	fmt.Println(*(*slice)(unsafe.Pointer(&s1)))	// {0xc0000103c0 4 6}

	// @3
	s2 := append(s, 1, 2, 3, 4)
	fmt.Println(s)							  // [0 0 0]
	fmt.Println(s2)							  // [0 0 0 1 2 3 4]
	fmt.Println(*(*slice)(unsafe.Pointer(&s2)))	// {0xc00000e240 7 8}
}
```

观察现象可以看出：

1. @2中，append后新切片所需要的容量为4，大于s的原容量3，s2 append后容量变成6，说明进行了扩容，指向的底层数组发生了变化，说明扩容后给新切片重新分配了新的底层数组。
2. @3中，append后新切片所需要的容量为7，大于原容量的2倍，扩容后，容量变为8，现象表明，如果扩容后的容量大于原容量的2倍，扩容后的容量为满足容量的最小的偶数。



【growslice】

说明：append只有在原容量不能满足的时候才会调growslice进行扩容。

以 `s:=append(make([]int,3,3),4,5,6,7)`为例

```
// cap是新切片需要的容量，计算方法为原切片的长度+append的元素数 ,例子cap=3+4=7
func growslice(et *_type, old slice, cap int) slice {
	...
	// 计算新切片的容量
	newcap := old.cap						// 3
	doublecap := newcap + newcap			 // 6
	if cap > doublecap {
		// 如果需要的容量比原容量的2倍还大，newcap就等于需要的容量
		newcap = cap						// 7
	} else {
		// 当需要的容量小于原容量的2倍时
		// 判断原切片的长度
		if old.len < 1024 {
			// 如果原切片的长度小于1024，newcap就等于2倍的原容量（2倍扩容）
			newcap = doublecap
		} else {
			// 原容量大于0并且小于需要的容量时，新切片的容量+=原切片容量的四分之一（扩容1/4），循环直到满足容量需求
			for 0 < newcap && newcap < cap {
				newcap += newcap / 4
			}
			// 当原容量<=0时，newcap等于需要的容量
			if newcap <= 0 {
				newcap = cap
			}
		}
	}

	var overflow bool
	var lenmem, newlenmem, capmem uintptr
	// lenmem 原切片长度len*切片元素size 
	// newlenmem 新切片所需容量cap*切片元素size
	// capmem 计算出新切片所需要的容量，使用了roundupsize方法
	// newcap 新切片容量=capmem/切片元素size
	switch {
	case et.size == 1:
		lenmem = uintptr(old.len)
		newlenmem = uintptr(cap)
		capmem = roundupsize(uintptr(newcap))
		overflow = uintptr(newcap) > maxAlloc
		newcap = int(capmem)
	case et.size == sys.PtrSize:
		lenmem = uintptr(old.len) * sys.PtrSize				// 3*8
		newlenmem = uintptr(cap) * sys.PtrSize				// 7*8
		capmem = roundupsize(uintptr(newcap) * sys.PtrSize)	 // roundupsize(7*8)=64
		overflow = uintptr(newcap) > maxAlloc/sys.PtrSize	
		newcap = int(capmem / sys.PtrSize)					// 64/8	
	case isPowerOfTwo(et.size):
		var shift uintptr
		if sys.PtrSize == 8 {
			// Mask shift for better code generation.
			shift = uintptr(sys.Ctz64(uint64(et.size))) & 63
		} else {
			shift = uintptr(sys.Ctz32(uint32(et.size))) & 31
		}
		lenmem = uintptr(old.len) << shift
		newlenmem = uintptr(cap) << shift
		capmem = roundupsize(uintptr(newcap) << shift)
		overflow = uintptr(newcap) > (maxAlloc >> shift)
		newcap = int(capmem >> shift)
	default:
		lenmem = uintptr(old.len) * et.size
		newlenmem = uintptr(cap) * et.size
		capmem, overflow = math.MulUintptr(et.size, uintptr(newcap))
		capmem = roundupsize(capmem)
		newcap = int(capmem / et.size)
	}

	if overflow || capmem > maxAlloc {
		panic(errorString("growslice: cap out of range"))
	}
	
	// 新分配一个切片
	var p unsafe.Pointer
	if et.ptrdata == 0 {
		p = mallocgc(capmem, nil, false)
		// The append() that calls growslice is going to overwrite from old.len to cap (which will be the new length).
		// Only clear the part that will not be overwritten.
		memclrNoHeapPointers(add(p, newlenmem), capmem-newlenmem)
	} else {
		// Note: can't use rawmem (which avoids zeroing of memory), because then GC can scan uninitialized memory.
		p = mallocgc(capmem, et, true)
		if lenmem > 0 && writeBarrier.enabled {
			// Only shade the pointers in old.array since we know the destination slice p
			// only contains nil pointers because it has been cleared during alloc.
			bulkBarrierPreWriteSrcOnly(uintptr(p), uintptr(old.array), lenmem)
		}
	}
	// 将原切片的数组复制lenmem到新切片
	memmove(p, old.array, lenmem)
	// 返回新切片，长度等于原切片的len，容量等于newcap
	return slice{p, old.len, newcap}	// slice{p,3,8}
}
```

growslice方法会新生成一个切片，把原切片的数组复制到新切片，然后返回，可以看到，append切片扩容是分两部分进行的，新调用growslice进行扩容，再把新添加的数组添加到新切片中。

需要注意的是roundupsize方法，进行了**内存对齐** ，比如传入56，会返回64，详情看roundupsize的实现。

扩容规则：

1. 如果新切片所需容量大于原切片容量的2倍，按新切片所需容量进行扩容
2. 如果新切片所需容量小于原切片容量的2倍且原切片长度小于1024，按原切片容量的2倍进行扩容
3. 如果新切片所需容量小于原切片容量的2倍且原切片长度大于1024，按原切片容量的1.25倍进行扩容



#### 空切片和nil切片

空切片和 nil 切片的区别在于，空切片指向的地址不是nil，指向的是一个内存地址，但是它没有分配任何内存空间，即底层元素包含0个元素。
最后需要说明的一点是。不管是使用 nil 切片还是空切片，对其调用内置函数 append，len 和 cap 的效果都是一样的。

#### 并发安全问题

```
func main() {
	var s []int
	var wg sync.WaitGroup
	wg.Add(10000)
	for i := 0; i < 10000; i++ {
		go func() {
			s = append(s, i)
			wg.Done()
		}()
	}
	wg.Wait()

	fmt.Println(len(s))				// 9030
}
```

打印的结果不是10000，原因是切片是并发不安全的。可以使用加锁或channel的方式解决。



### 结论

1. 数组是值类型，切片是引用类型。
2. 在函数中传递切片，实际上传递的是slice结构体，包含array,len,cap三个属性，避免在调用的函数中对传递的切片参数进行append
3. 切片是对数组中一段数据的引用。
4. 切片是引用类型，需要使用make进行初始化。
5. 使用make初始化时，指定适当的容量，避免频繁扩容。
6. nil切片可以使用append,cap,len函数。
7. append时要注意切片的扩容规则。
8. 使用copy对切片进行深拷贝。

