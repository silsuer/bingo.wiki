
 Bingo使用 `gorilla/sessions` 管理session，具体用法如下：
 
 ```go
    func Index(c *bingo.Context) {
    	// 设置一个session
    	c.Session.Set("name","silsuer")
    	// 读取一个session
    	fmt.Fprintln(c.Writer,c.Session.Get("name"))
    }
 ```
