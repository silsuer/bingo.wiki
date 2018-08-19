# 介绍

env文件是项目环境文件，我们一般将不常更改的，与项目环境有关的配置项写在这里，比如目录结构、数据库信息等

# env

Bingo使用yaml格式作为环境配置文件，文件路径为项目根目录下的 `env.yaml`,默认的文件内容为

```
# Bingo Config File .......
# 静态文件夹路径
STATIC_FILE_DIR : public
# session驱动配置 map是以map的形式存储在内存中 db 存储在数据库中 redis存储在redis中 bolt，存储在bolt中
SESSION_DRIVER : kvstorage
# 用数据库存，会生成sessions表，用KVStorage存储，会生成sessions bucket
SESSION_DRIVER_NAME : sessions

# 配置文件夹根目录
CONFIG_ROOT : config
# 脚手架命令根目录
CONSOLE_KERNEL_PATH : app/Console

# 控制器目录
CONTROLLERS_PATH : app/Http/Controllers
# 中间件目录
MIDDLEWARES_PATH : app/Http/Middlewares

# 数据库配置
DB_DRIVER : MYSQL
DB_HOST : localhost
DB_NAME : bingo
DB_PORT : 3306
DB_USERNAME : root
DB_PASSWORD : root
DB_CHARSET: utf8

# 程序平滑重启的时候记录pid的文件
PID_FILE: start.pid



# bolt设置
# 数据库文件名
KVSTORAGE_DB_NAME : bingo.db
# kv存储时的默认bucket的名字
KVSTORAGE_BUCKET : bingo
           
```

我们可以根据需要去变更里面的配置项，但是请注意，不要滥用env文件，与项目环境无关的配置请写在 `config/` 目录下的其他配置文件中，遵守项目规范.

## 读取: Get()方法
使用`bingo.Env.Get("CONFIG_ROOT")`即可获取到`env.yaml`中的`CONFIG_ROOT`配置项的值

## 设置: Set() 方法
使用 `bingo.Env.Set("key","value")` 设置`env`变量

> 注意：只是在内存中添加或者修改了全局 `Env` 变量，并不会影响 `env.yaml`中的配置，当重启服务后该改动会失效.
