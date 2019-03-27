转自：https://segmentfault.com/q/1010000002687684

参考 https://www.jb51.net/article/130180.htm
Go 语言里面只有类型嵌入，没有类型继承，请题主要以Java等OOP语言的方式去思考Go的问题，在Go里面，第一等类型是函数类型…… 你这里所说的是嵌入类型：

结构体类型可以包含匿名或者嵌入字段。也叫做嵌入一个类型。当我们嵌入一个类型到结构体中时，该类型的名字充当了嵌入字段的字段名。

package main

import (
    "fmt"
)

type User struct {
    Name   string
    Gender string
}

func (user *User) Login() {
    fmt.Println("Login to the system")
}

type Manager struct {
    User
    Position string
}

func main() {
    manager := Manager{
        User: User{
            Name:   "某某某",
            Gender: "男",
        },
        Position: "超级管理员",
    }

    manager.Login()
}

上面代码中，我们定义了一个新类型 Manager 然后把 User 类型嵌入进去，注意这个不叫继承而叫组合。 User 类型跟 Manager 类型没有关系。

当我们嵌入一个类型，这个类型的方法就变成了外部类型的方法，但是当它被调用时，方法的接受者是内部类型(嵌入类型)，而非外部类型。— Effective Go

因此嵌入类型的名字充当着字段名，同时嵌入类型作为内部类型存在，我们可以使用下面的调用方法：

manager.User.Login()
这儿我们通过类型名称来访问内部类型的字段和方法。然而，这些字段和方法也同样被提升到了外部类型：

manager.Login()
下面是 Go 语言中内部类型方法集提升的规则：

给定一个结构体类型 S 和一个命名为 T 的类型，方法提升像下面规定的这样被包含在结构体方法集中：

如果 S 包含一个匿名字段 T，S 和 *S 的方法集都包含接受者为 T 的方法提升。
对于 *S 类型的方法集包含接受者为 *T 的方法提升
如果 S 包含一个匿名字段 *T，S 和 *S 的方法集都包含接受者为 T 或者 *T 的方法提升