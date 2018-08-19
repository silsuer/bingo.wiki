# 安装Bingo

## 安装

-----题外话开始-------------

`Bingo`使用`glide`来管理依赖，但是`glide`在windows10 x64中存在bug，安装依赖时会报错，
网上对于这个bug的解决有好多不同的...我把这个bug改掉后也传到了项目里，如果需要的话，请把
`$GOPATH/src/github/silsuer/bingo`下的`glide.exe` 拷贝到你的项目工程目录下，在终端中即可
使用`glide get` 等命令


-----题外话结束---------

 1. 如果你像我一样正在使用`glide`作为包管理工具，在你的项目目录下，使用
 
    ```go
      glide init   // 初始化一个glide工程
      glide get github.com/silsuer/bingo  // 下载并安装bingo的源代码
      bingo init   // 初始化一个bingo项目
    ```
    
    此时你的项目中应该有`.env.yaml`,`start.go`这两个文件以及一些文件夹
    现在执行
    `bingo run dev`, 在浏览器中输入：`localhost:12345`,看到欢迎界面，安装成功！
    （默认使用`12345`端口，如需更改，在`start.go`中指定）
    
 2. 正常（我为什么要用这个词...）安装
 
    ```markdown
       go get github.com/silsuer/bingo  // 获取并安装bingo
     
       bingo init  // 初始化项目
   
       bingo run dev // 运行初始化后的项目
     
     // 此时浏览器输入 localhost:12345 会出现Welcome to bingo字样。安装成功
    ```
