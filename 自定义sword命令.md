# 介绍

我们提供的内置命令有限，当有额外需求的时候，（比如我就经常要变更表结构，并根据实际需求洗数据），就必须要自己去写脚本来做了，go本身就可以使用 `go run` 来执行脚本，但是为了规范化，我还是提供了自定义命令的实现

# 创建一个命令打印 指定字符串

在项目根目录下执行 `bingo sword make:command --name=HelloWorldCommand`

会在 `app/Console/Commands/`目录下生成一个 `HelloWorldCommand.go` 文件,内容是：

```
package Commands

import (
	"github.com/silsuer/bingo/cli"
)

type HelloWorldCommand struct {
	cli.Command
	Name        string
	Description string
	Args        map[string]string
}

// 设置命令名
func (c *HelloWorldCommand) SetName() {
	c.Name = "command:name"
}

// 设置命令所需参数
func (c *HelloWorldCommand) SetArgs() {
	c.Args = make(map[string]string)
	c.Args["name"] = ""
}

// 设置命令描述
func (c *HelloWorldCommand) SetDescription() {
	c.Description = "the command description."
}

// 设置命令实现的方法
func (c *HelloWorldCommand) Handle(input cli.Input, output cli.Output) {
	
}

```

### 修改代码

1. 设置命令名：

```
// 设置命令名
func (c *HelloWorldCommand) SetName() {
	c.Name = "hello:world"
}
```

2. 设置描述

```
// 设置命令描述
func (c *HelloWorldCommand) SetDescription() {
	c.Description = "打印指定字符串."
}
```

3. 设置命令参数
```
// 设置命令所需参数
func (c *HelloWorldCommand) SetArgs() {
	c.Args = make(map[string]string)
	c.Args["str"] = "hello world" // 需要一个名为str的参数，默认值是 hello world
}
```

4. 写业务逻辑

```
// 设置命令实现的方法
func (c *HelloWorldCommand) Handle(input cli.Input, output cli.Output) {
	str := input.Args["str"]  // 获取参数
	output.Info(str)          // 输出得到的参数
}
```

5. 注册命令

  在 `app/Console/Kernel.go`文件的 `Commands`变量里添加一行

```
var Commands = []interface{}{
       // ...
	&Command.HelloWorldCommand{},
       // ...
}
```

6. 执行命令
   
   - 在控制台中，进入项目根目录，运行命令 `bingo sword hello:world`,将在控制台打印出： `hello world`

   - 在控制台中，进入项目根目录，运行命令 `bingo sword hello:world --str=hello,bingo`,将在控制台打印出 `hello,bingo`

> `output.Info()` 会以绿字黑底打印内容，`output.Error()` 会以红字黑底打印内容