
# Spring MVC 简介

**Spring MVC** 是基于 Servlet API 的原始 Web 框架，自 Spring Framework 初始版本起便已包含其中。其正式名称为 **Spring Web MVC**，来源于其模块名称  _spring-webmvc_ ，但通常简称为 **Spring MVC**。

Spring MVC 提供了一个强大的 **Model-View-Controller (MVC)** 架构，用于构建灵活且可扩展的 Web 应用程序。它通过将请求处理逻辑、视图渲染和模型数据分离，简化了 Web 应用的开发和维护。

## 核心组件

**DispatcherServlet** ：
 Spring MVC 的核心，它充当前端控制器，负责将 HTTP 请求分发到适当的处理器（如控制器）。它还支持拦截器、视图解析器和异常处理等功能。
**控制器** ：
处理用户请求的核心部分。Spring MVC 支持基于注解的控制器（如 _@Controller_ 和 _@RequestMapping_），使开发更加直观和简洁。
**视图技术** ：
提供了多种视图解析器支持（如 JSP、Thymeleaf、FreeMarker），以便将模型数据渲染为用户界面。
**HTTP 消息转换** ：
是 Spring MVC 的一大亮点，它通过 _HttpMessageConverter_ 自动将请求和响应数据转换为 JSON、XML 等格式。

## 特性与功能

Spring MVC 支持异步请求处理、跨域资源共享（CORS）、HTTP 缓存、错误响应处理等现代 Web 应用的关键功能。
它还提供了与安全框架（如 Spring Security）的无缝集成，确保 Web 应用的安全性。

# 服务器

**什么是Web服务器**
Web服务器是一个应用程序（软件），对 HTTP协议的操作进行封装，使得程序员不必直接对协议进行操作，让Web开发更加便捷。主要功能是“提供网上信息浏览服务”
- Web服务器:负责解析 HTTP 协议，解析请求数据，并发送响应数据
- 浏览器按照HTTP协议发送请求和数据，后台就需要一个Web服务器软件来根据HTTP协议解析请求和数据，然后把处理结果再按照HTTP协议发送给浏览器
- Web服务器软件有很多，我们将学习的是目前最为常用的==Tomcat==服务器

本文做的事情就是，客户端发送请求，服务器接收请求，做处理，得到回复结果，封装结果，结果转换为json格式，返回给客户端

# 1 初步创建连接
1. 创建web工程（Maven结构）
2. 导入坐标（boot整合SpringMVC） 
3. 在springboot中 只需要引入依赖
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
设置一下端口号`server:  port: 8081`

4. 定义处理请求的功能类（Controller）
```java
@Controller  
//指定当前类是springmvc的控制器bean  
public class TestController {  
//    public  String test(){  
//        return "test.html";  
//        //有@ResponseBody默认返回是String，不是网页，就可能404  
//    }  

    //设置映射路径为/save，即外部访问路径  
    @RequestMapping("/save")  
    @ResponseBody  
    //设置当前操作返回结果为指定json数据（本质上是一个字符串信息）  
    //位置：类上/方法上作用：当前方法的响应内容就是返回值，无需解析  
    public String save(){  
        System.out.println("user save ...");  
        return "{'info':'springmvc'}";  
    }  
}
```
然后我们运行Application启动类
在浏览器输入`http://localhost:8081/save`
就可以就看到结果页面了
如果在public class TestController 上面加了@RequestMapping("/test") 
那就相当于嵌套了 我们就不能直接访问save了，要写`http://localhost:8081/test/save`

5. 设置请求映射（配置映射关系）
6. 将SpringMVC加载到Tomcat容器中

# 重要注解

| 注解                      | 作用                                                      | 位置                                        | 例                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| @Controller             | 注册Bean                                                  | 类上                                        | @Controller<br>public class UserController {<br>}                                                                                                         |
| @RequestMapping（“映射路径”） | 设置映射路径为，即外部访问路径                                         | 方法上/其实@RequestMapping注解还可以写到类上面，笔记后面会介绍到。 | @RequestMapping("/save")<br>public void save(){<br>    System.out.println("user save ...");<br>}                                                          |
| @ResponseBody           | **该方法的返回值将直接作为 HTTP 响应体（Body）返回给浏览器**，而不是作为“视图名称”去查找页面。 | 当前（类下所有）方法的响应内容就是返回值，无需解析                 | @RequestMapping("/save")<br>@ResponseBody<br>public String save(){<br>    System.out.println("user save ...");<br>    return "{'info':'springmvc'}";<br>} |


# 静态资源调用
![[Pasted image 20261008184201.png]]
Tip-- 一定是static文件夹下放静态资源，否则spring不会自动解析
**直接访问静态资源**

其实对于 `resources/static` 目录下的静态 HTML，Spring Boot 默认已经把它们映射为根路径了。  
你完全不需要通过 `/save` 接口来展示页面，直接访问 `http://localhost:8081/test.html` 就能看到表单了。

```java
  
@Controller  
//指定当前类是springmvc的控制器bean  
public class TestController {  
    @RequestMapping("/get")  
    public String  save(@RequestParam("req1")String reequest1,
					     HttpServletRequest req){  
	    //获取请求行里的信息   数据是由发起者（浏览器）  
	    //1.获取请求方式  
	    String method = req.getMethod();  
	    System.out.println("获取请求方式："+method);  
	    System.out.println("request="+ reequest1);
        //3.获取URL(统一资源定位符):请求的网址，不是发起的页面。  
        //http://localhost:81/webservlet/requestdemo1  
        StringBuffer requestURL = req.getRequestURL();  
        System.out.println("获取URL(统一资源定位符):"+requestURL);  
        //4. 获取URI(统一资源标识符)(更常用):/webservlet/requestdemo1  
        String requestURI = req.getRequestURI();  
        System.out.println("获取URI(统一资源标识符):"+requestURI);  
        //获取请求头  
        String header = req.getHeader("Accept-Encoding");  
        System.out.println("请求头Accept-Encoding="+header);  
        //获取请求头: user-agent: 浏览器的版本信息  
        String agent = req.getHeader("user-agent");  
        System.out.println(agent);  
        return "test.html";  //这就没有设置responsebody 会根据这个去查找对应的静态资源
    }  
    //接受响应参数
    @RequestMapping("/post")  
    @ResponseBody  
    public String postTest(String username,String password){    
    //String username,String password和表单的name="username"name="password"或者url?带的key要对应
    //这里也可以重命名了，只不过RequestParam里面要和前端的表单或json数据对应
        System.out.println("username = " + username);  
        System.out.println("password = " + password);  
        System.out.println("xxxx");  
        return "success";  //Success会返回给前端
    }
```



- @RequestParam("req1")String reequest1,对请求的数据进行重命名，
	这里req1为请求的携带参数名对应，request1为局部变量
- @RequestParam(values="请求参数名称"
	,required = false（可以请求不传这个参数）,
	defaultValue="当前参数的默认值")


```
运行：http://localhost:8081/save?req1=114514

后端结果：
获取请求方式：GET
request=114514
获取URL(统一资源定位符):http://localhost:8081/save
获取URI(统一资源标识符):/save
请求头Accept-Encoding=gzip, deflate, br, zstd
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/154.0.0.0 Safari/537.36
```


test.html
```html
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <title>Title</title>  
</head>  
<body>  
<form action="/post" method="post">  我的表单提交绝对路径/post
    <input type="text" name="username"><br>  
    <input type="text" name="password"><br>  
    <input type="submit" value="发送">  
</form>  
</body>  
</html>
```

# 前端发送请求
##  先搞清楚：浏览器发请求的三种方式
1. 地址栏输入 URL
- 浏览器发 GET 请求
- 整页刷新，响应是 HTML
- 页面完全被替换
2. 表单提交 `<form>`
- 默认发 GET 或 POST
- 整页刷新或跳转
- 响应由浏览器直接展示
3. AJAX（JavaScript 发请求）
- JS 代码控制发请求
- **不刷新页面**
- 拿到响应数据后，由 JS 决定怎么更新页面

前两种是“浏览器默认行为”，第三种才是“前端主动控制”。AJAX 的本质是：

> **用 JavaScript 在后台发 HTTP 请求，拿到响应后局部更新页面。**

对应之前学的 HTTP 报文，
AJAX 一样有：
请求行、请求头、请求体、
响应行、响应头、响应体。AJAX 只是换了“谁来发”。
## ajax
现在的 AJAX 更准确叫法是：**用 JS 异步发 HTTP 请求，用 JSON 传数据。** x原本是xml
![[Pasted image 20261008222124.png|720]]

## axios：对 AJAX 的封装
[中文文档](https://www.axios-http.cn/)

有基础写法，但为了方便起见， Axios 已经为所有支持的请求方法提供了别名。如下：
- `get` 请求 ： `axios.get(url[,config])`
- `delete` 请求 ： `axios.delete(url[,config])`
- `head` 请求 ： `axios.head(url[,config])`
- `options` 请求 ： `axios.option(url[,config])`
- `post` 请求：`axios.post(url[,data[,config])`
- `put` 请求：`axios.put(url[,data[,config])`
- `patch` 请求：`axios.patch(url[,data[,config])`
### get和post
```html
<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <title>Title</title>  
    <script src="js/axios-0.18.0.js"></script>  
</head>  
<body>  
  
<script> 
    // 基础写法  
    // get  
    axios({  
        method:"get",  
        url:"http://localhost:8081/save?req1=hello"  
    }).then(res=>{  
        console.log(res.data) //控制台打印日志 
    }) 
    //post  
    axios({  
        method:"post",  
        url:"http://localhost:8081/post",  
        data:"username=admin"  
    }).then(res=>{  
        console.log(res.data)  
    })
    //简略写法 
    axios.post("http://localhost:8081/post","username=hello&password=123456").then(resq=>{console.log(resq.data)})  
    axios.get("http://localhost:8081/save?req1=hello").then(resq=>{console.log(resq.data)})
    //resq是请求结果的包装，这里resq和res写法都可以  
</script>  
  
</body>  
</html>
```

对于get和post请求，前端可以发送许多类型的数据，后端对应也有各种数据结构来接收（java为例）
- 8基本数据和1引用数据（String）类型
- pojo实体类
- 嵌套pojo
- 数组
- 集合
代码：
```java 
@Data  
@AllArgsConstructor  
@NoArgsConstructor  
public class User {  
    private Integer id;  
    private String username;  
    private String password;  
    private String gender;  
    private String addr;  
}
@Data  
@AllArgsConstructor  
@NoArgsConstructor  
public class Userpra1 {  
    private Integer id;  
    private String username;  
    private String password;  
    private String phone;  
    private Integer age;  
    private Integer status;  
    private Date createTime;  
    public UserCardpra userCardpra;  
}
```


# @ResponseBody在Java中的的多种接收类型
**@ResponseBody** 是一个用于 Spring MVC 框架中的注解，主要用于将控制器方法的返回值直接写入 HTTP 响应体中，而不是将其解析为视图路径。这个注解通常用于异步获取数据的场景，例如通过 AJAX 请求获取 JSON 或 XML 数据。

主要作用
1. **直接返回数据**：当方法上使用 @ResponseBody 注解时，返回值会直接写入到 HTTP 响应体中，而不会被解析为跳转路径。例如，当返回一个字符串时，这个字符串会直接作为响应体返回给客户端。
2. **支持多种数据格式**：@ResponseBody 可以将 Java 对象转换为 JSON 或 XML 格式的数据，并写入到响应体中。这是通过适当的 HttpMessageConverter 实现的。
3. **避免视图解析**：使用 @ResponseBody 注解后，返回结果不会再经过视图解析器，而是直接写入到输入流中，相当于通过 response 对象输出指定格式的数据。

```java
@ResponseBody  
public class TestController {
	//数组接  
    @RequestMapping("/list")  
    public String mylist(int [] list){  
        for(int a:list){  
            System.out.println("a = " + a);  
        }  
        return "list";  
    }  
    //pojo接  
    @RequestMapping("/pojo")  
    public String pojo(User user){  
        System.out.println("user = " + user);  
        return "pojouser"+user;  
    }  
    //pojo嵌套接  
    @RequestMapping("/pojos")  
    public String pojos(Userpra1 user){  
        System.out.println("user = " + user);  
        return "pojos"+user;  
    }  
  
    //json数组 ["1","2","3"] ====> list集合 一般Post请求  
    //@RequestBody 表示接收的是前端的json相关请求
    @RequestMapping("/jsonArray")  
    public String jsonArray(@RequestBody List<String> list){  
        for (String s:list){  
            System.out.println("s = " + s);  
        }  
        return "jsonArray";  
    }  
    //json对象{ id:1,name:"lihua"  }  ====> pojo  
    @RequestMapping("/jsonpojo")  
    public String jsonpojo(@RequestBody User user){  
        System.out.println("user = " + user);  
        return ""+user;  
    }  
	//json对象的数组   ====> 集合  
	//    [{  
	//        id:1,  
	//        name:"hello"  
	//    },  
	//    {  
	//        id:2,  
	//        name:"world"  
	//    }]  
    @RequestMapping("/jsonarr")  
    public String jsonarr(@RequestBody List<String> list1){  
        for (String s:list1){  
            System.out.println("s = " + s);  
        }  
        return "jsonarr";  
    }  
  
    //Date类型  
    @RequestMapping("/Date")  
    public String MYDate(@DateTimeFormat(pattern = "yyyy-MM-dd HH:mm:ss" )@RequestParam(value = "time1") LocalDateTime t1,  
                            @DateTimeFormat(pattern = "yyyy/MM/dd" )LocalDate t2){  
        System.out.println("t1 = " + t1);  
        System.out.println("t2 = " + t2);  
        return "datetime";  
    }
```
Tips：前端请求参数名要和后端的形参对应，不然出错
# 重要辨别：再谈@RequestBody和@RequestParam
@RequestBody和@RequestParam不是和post和get对应，而是和前端发送的数据类型对应
[[03b-@RequestParam@RequestBody]]

# REST风格编程
之前学的普通 Controller 写法，一个功能一个 URL，比如 `/user/save`、`/user/delete`、`/user/getById`。RESTful 的核心思想是：**用 URL 定位资源，用 HTTP 方法表达操作。**
使用 `路径变量`、`@PathVariable` 来设计请求路径和区分，而不是？挂在url后面，比较安全，设计清晰。

@RestController = @ResponseBody + @Controller
区分3者区别
- **`@Controller`**：默认返回视图（页面）。
- **`@ResponseBody`**：强制返回数据（JSON）。
- **`@RestController`**：**组合拳**。用于**专门写纯 API 接口**的类（前后端分离），省去在每个方法上写 `@ResponseBody` 的麻烦。

RestController
  ```java
@RestController  
@RequestMapping("/order")  
public class REESTcontroller2 {  
    //    具体分get还是post  
    @GetMapping("/{id}")//http://localhost/order/1查询指定用户信息GET（查询）  
    //@PathVariable绑定路径参数和方法形参的关系  
    public String getById(@PathVariable int id) {  
        System.out.println("id = " + id);  
        return "根据id查询";  
    }  
    //@PostMapping  
    //@DeleteMapping    //添加  
    @PostMapping  
    public String add(){  
        System.out.println("user add....");  
        return "{'modules':'user add'}";  
    }  
    //删除  
    @DeleteMapping("/{id}")  
    public String delete(@PathVariable Integer id){  
        System.out.println("user delete..." + id);  
        return "{'modules':'user delete'}";  
    }  
    //修改  
    @PutMapping  
    public String update(@RequestBody User user){  
        System.out.println(user);  
        return "{'modules':'user update'}";  
    }  
    //查询所有  
    @GetMapping  
    public String selectAll(){  
        System.out.println("users selectAll");  
        return "{'modules':'users selectAll'}";  
    }  
    //根据id查询  
    @GetMapping("/{id}")  
    public String selectById(@PathVariable Integer id){  
        System.out.println("user:" + id);  
        return "{'modules':'user getById'}";  
    }  
  
}
  ```


# Springboot实现热部署
```xml
<dependency><!--热部署 ctrl++f9-->    
	<groupId>org.springframework.boot</groupId>  
    <artifactId>spring-boot-devtools</artifactId>  
</dependency>
```
大约每8秒扫描编译一次项目，改代码记得暂停编译，不然页面会一直跳到报错的地方。