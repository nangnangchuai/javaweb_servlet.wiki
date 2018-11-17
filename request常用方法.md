* request获得行的内容
```
        request.getMethod()
	request.getRequestURI()
	request.getRequestURL()  //范围比uri小
	request.getContextPath() //地址的转发的时候常用
	request.getRemoteAddr() //获得的往往是ip地址
```
* request获得头的内容
```
	request.getHeader(name)
```
* request获得体（请求参数）
```
        String request.getParameter(name) //获得input中的一个name
        Map<String,String[]> request.getParameterMap();//获得input中的name -value
       String[] request.getParameterValues(name); //获得input中的name的集合
```
       注意：客户端发送的参数 到服务器端都是字符串

* 获得中文乱码的解决：
```
        post:request.setCharacterEncoding(“UTF-8”);`
       get:
            parameter = new String(parameter.getBytes(“iso8859-1”),”UTF-8”);
```

* request转发和域
```
         request.getRequestDispatcher(转发的地址).forward(req,resp); //转发的地址可以也相当地址
	 request.setAttribute(name,value) //设置转发的时候传递的参数
	 request.getAttribute(name)       //获取转发的值
```