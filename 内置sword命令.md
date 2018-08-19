# 介绍

除了`bingo run`命令外，还有`sword`系列用来辅助开发，`sword`系列使用方法几乎与 `laravel artisan`相同。

我提供了一些常用的内置命令，并且支持自定义命令

## 原理概览...

内置命令的目录在 `$GOPATH/github.com/silsuer/bingo/cli/`，以`inner_`作为前缀，

自定义命令的目录在 `project_root/app/Console/Commands/`,可在`env.yaml`中修改这个路径

对于内置命令，在`command.go`的`InnerCommands`变量中注册

对于自定义命令，在 `app/Console/Kernel.go`文件中进行注册

注册后，使用 `bingo sword command:name` 将会在所有注册过的命令中查找命令名和 `command:name`匹配的命令，然后执行这个命令的`Handle()`方法

## 目前实现的内置命令

- `bingo sword make:command --name=CommandName` 创建一个自定义命令

   该命令将会在 `app/Console/Commands`目录下创建一个`CommandName.go`文件，该文件中已经写好了注册一个命令所必须的内容，开发者只需在`Handle`方法中书写业务逻辑即可.

   完成后在 `app/Console/Kernel.go`中注册该命令:

   ```
     var Commands = []interface{}{
	&Command.ExampleCommand{}, // 这里请务必传入命令的地址
      }
   ```

- `bingo sword make:origin:command --name=inner_command_name` 创建一个内置命令

  如果有朋友愿意提PR，帮助我一起补充命令的话，可以使用这个方法，这个方法将会在 `$GOPATH/github.com/silsuer/bingo/cli` 目录下创建一个 `inner_command_name.go` 文件，和自定义文件的使用方法相同，写完业务逻辑后，在 `$GOPATH/github.com/silsuer/bingo/cli/command.go`文件的 `InnerCommands`变量中注册命令，然后使用 `go install` 打包即可

> 建议命令名以 `inner_`作为前缀，最好遵守开发规范

- `bingo sword make:controller --name=User/ExampleController` 创建一个控制器

   使用该命令后，将会在 `app/Http/Controllers/User/`下创建一个 `ExampleController.go`文件，并写入默认的控制器信息
  
   该文件的详细使用方式，将会在控制器介绍中详细说明.

- `bingo sword make:middleware --name=ExampleMiddleware` 创建一个中间件

   使用该命令后，将会在 `app/Http/Middlewares`目录下创建一个 `ExampleMiddleware.go` 文件，并写入默认的中间件信息

   该文件的详细使用方式，将会在中间件介绍中详细说明

> 更多命令待开发.....

   

