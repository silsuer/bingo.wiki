## 我就是要做一个go语言的`laravel` 不接受反驳～

### 20180408更新
   
   - 添加glide包管理工具，并且修复glide在win10上报错的bug
   
     重新编译glide.exe ,可直接使用
     
   - 把env文件使用yaml格式重写
   
### 20180409更新
    
   - 初步完成仿照Laravel的ORM（可查询全部，可建表）
   
   - 初步完成命令行（bingo run -port=12345 [默认是8088端口] ; bingo init）
   
### 20180415更新

   - 重写路由结构体，使用httprouter代替原来自己写的多路路由器
   
   - 使用方式：
       
       1. bingo init   // 创建env glide的yaml文件，以及其他的文件夹，并且初始化一个简易路由
       2. go run start.go // 执行自动生成的start.go，即可跑通localhost:12345,看到欢迎界面，证明安装完成
       
### 20180416更新

   - 单纯使用httprouter在其他项目中会出现不可预知的错误，所以把httprouter的代码拷贝到项目中去，成为bingo.router
   
   - ORM可以进行插入、批量插入、忽略多余值插入、缓存表结构信息
   
      
### 20180417 更新

   - ORM新增更新功能，可批量更新数据（目前只能使用Casual进行批量更新，即执行多条语句并忽略多余字段，比较耗时，性能低下）
   
   - ORM新增Where功能，可Where，可OrWhere
   
       ```go
        // 更新数据
        a := make(map[string]interface{})
        //a["id"] = 1
        a["name"] = "ddd"
        a["age"] = 11
        // 更新一行
        rr:= bingo.DB().(*mysql.Mysql).Table("test").Where("id",1).OrWhere("id",6).UpdateOneCasual(a)
        rr:= bingo.DB().(*mysql.Mysql).Table("test").Where("id",1).OrWhere("id",6).UpdateOne(a)
        fmt.Fprint(w,rr)
       ```
       
    - ORM增删改查全部完成，还差关联查询和分页查询~se
    
    
### 20180724 更新

    - 程序开发时优雅重启（未完成）
    
    
### 20180810 更新

    - bingo sword 命令简易实现
    
     主要使用 `go shell` 编程来实现，使用 bingo sword make:controller 
     
     可以执行Console/Commands文件中的脚本
     
     接下来将实现一些内置命令
     
### 20180811 更新

    - bingo sword 内置命令实现
    
    - bingo sword make:command --name=CommandName 创建一个外部命令
    
    - bingo sword make:origin:command --name=CommandName 创建一个内置命令
    
### 20180812 更新

    - 更新readme文件
    
    - 更新init方法
    
    - 将dev并入master并发布新版
    
### 20180813 更新

    - 程序的平滑重启与关闭(关闭时将会自动关闭所有相关进程，重启时首先开启另一个进程接管当前进程，实现热更新)
    
      弃用 `bingo run` 方法
    
      使用 `bingo run dev` 运行开发环境程序
      
      使用 `bingo run daemon` 以守护进程运行程序
      
      使用 `bingo run daemon start` 以守护进程运行程序
      
      使用 `bingo run daemon restart` 平滑重启守护进程
      
      使用 `bingo run daemon stop` 平滑关闭重启
      
      （平滑关闭与重启: 由于使用了syscall包，所以不支持windows系统）
      
### 20180814 更新

    - bingo run watch 监听当前工程目录下所有文件内容，当发现有修改时，平滑重启程序，加速开发
         
### 20180819 更新

    - 添加配置文件解析
        
    - 修改了路由规则
    
    - 路由支持中间件、中间件组、路由组、别名路由
    
    - github上添加wiki页面，重新组织文档
    
### 20180820 更新

    - 完成整个wiki文档,精简readme
    
    - 支持异步执行中间件

    - 路由组支持公共前缀

### 20180827 更新

    - 初步完成模版引擎的设计 [bingo_tpl](https://github.com/silsuer/bingo_tpl)

    - 构建模版引擎环境变量，将解析文本流为词法链

### 20180829 更新

    - 模版引擎所有标签、操作符全部解耦，单独添加配置，单独解析，接下来需要将词法链解析成token流