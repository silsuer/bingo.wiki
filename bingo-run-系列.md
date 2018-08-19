# 介绍

脚手架可以帮助我们自动化一些常用的开发操作，比如创建控制器文件、查看所有路由等操作，一个好用的脚手架工具，可以大大加速我们的开发效率，
一个没有脚手架的框架，又怎么能称得上优雅呢～～～

作为一个重度 `laravel` 患者，我的开发生涯中已经离不开 `artisan` 这个工具了，日常开发功能，用它来创建各种文件，维护项目时，经常使用它来创建命令洗数据～ 所以我模仿 `artisan`的使用方法，创造了 `sword` 工具，协助开发，`laravel`用户几乎可以平滑迁移到`bingo`上。（由于代码中使用了 `os.Getwd()`，所以请在项目根目录下使用`bingo`命令，在其他地方使用，又可能会报错）

## bingo run 系列

`PHP` 和 `Golang` 不同，`php-fpm` 是一种同步阻塞机制，短生命周期既是优点也是缺点，它让开发者无需顾虑多线程的安全情况，但是也影响了响应速度，每一次请求就是一个完整的生命周期，请求结束，将彻底回收资源。 

`Golang`和 `java`等其他语言则不同，服务需要启动，并且会一直在内存中运行。 所以我们需要一些命令来协助服务的操作:

- 使用 `bingo run dev` 运行开发环境程序

  这个命令相当于在根目录下执行`go run start.go dev`，会开启一个开发环境的服务，在生产环境中，建议使用 `nginx`等专业服务器软件对项目监听的端口进行反向代理，二者配合，可以让性能显著提升

- 使用 `bingo run daemon`或 `bingo run daemon start` 以守护进程运行程序

  这个命令相当于在根目录下执行 `go run start.go daemon` 或 `go run start.go daemon start` 将会以守护程序运行`bingo`项目，在生产环境中配合 `nohup`命令即可，运行该命令产生的进程的`pid`默认会存在 `project_root/start.pid`文件中，这个路径可以在 `env.yaml`文件中修改

- 使用 `bingo run daemon restart` 平滑重启守护进程

  这个命令相当于在根目录下执行 `go run start.go daemon restart`，这个命令仅可以在使用 `bingo run daemon`的运行过程中使用，否则会提示`daemon not running`， 使用该命令后，将会开启一个新的进程接管当前正在以守护状态运行的`bingo`程序，然后杀掉原进程，达到平滑重启的作用.

- 使用 `bingo run daemon stop` 平滑关闭守护进程

  这个命令相当于在根目录下执行 `go run start.go daemon stop`，这个命令仅可以在使用 `bingo run daemon`的运行过程中使用，否则会提示`daemon not running`， 使用该命令后,将会关闭正在运行的守护进程

- 使用 `bingo run watch` 在开发时监听工程目录下文件变更，当发现文件变更时，自动重启服务

   这个命令相当于在根目录下执行 `go run start.go watch`，使用该命令后，将会开启一个进程运行`bingo`程序，相当于 `bingo run daemon`，不同的是，此时会监听工程目录下的所有文件，例如现在正在开发过程中，我们新建了一个路由，并打印了一些数据，当保存代码文件后，系统监听到有代码改动，将会重启服务，相当于自动执行了`bingo run daemon restart`，此时通过浏览器访问新建的路由，可以发现，路由生效了，无需手动重启服务，减少开发时间