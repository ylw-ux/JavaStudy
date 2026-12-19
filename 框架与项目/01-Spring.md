# 依赖
首先就是写入spring依赖在pom文件里
```java
<dependency>  
    <groupId>org.springframework</groupId>  
    <artifactId>spring-context</artifactId>  
    <version>6.1.14</version>  
</dependency>
```

然后在主项目包下创建几个标准文件夹，以后在config里面配置好了主包目录了，Bean创建，也就只会扫描这里面的类
# 常用包管理

| 包名         | 层级/职责         | 常用注解/技术                                           | 示例                              |
| ---------- | ------------- | ------------------------------------------------- | ------------------------------- |
| utils      | 工具类，放通用方法     | 静态方法，必要时 `@Component`                             | `JwtUtils`、`DateUtils`          |
| pojo       | 实体类/DTO/VO    | `@Data`、`@Entity`、`@TableName`                    | `User`、`UserDTO`                |
| config     | 全局配置类         | `@Configuration`、`@Bean`                          | `WebMvcConfig`、`MybatisConfig`  |
| controller | 控制层，接收请求、返回响应 | `@RestController`、`@RequestMapping`、`@GetMapping` | `UserController`                |
| service    | 业务层，处理业务逻辑、事务 | `@Service`、`@Transactional`                       | `UserService`、`UserServiceImpl` |
| dao        | 数据访问层，操作数据库   | `@Repository`、`@Mapper`                           | `UserMapper`、`UserDao`          |



# 常用注解

| 注解                                       | 作用                                                                                                                               | 位置              |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| @Component ( )                           | 表示为被Spring管理的类,<br>("自定义别名 ")，在getBean（）时被使用                                                                                     | Class外面，要实现的类   |
| @Configuration                           | 当前类为配置类                                                                                                                          | class外，coonfig类 |
| @ComponentScan（“项目包路径”）比如（"com.example"） | 包为被spring管理，让 Spring 扫描 `com.example` 包及其子包。<br>扫描到 `@Repository`、`@Service`、`@Component`、`@Controller` 后，Spring 会注册 Bean 并创建对象。 | class外,config类  |
| @Scope（“非单/单例”）                          | 默认singleton，prototype非单例                                                                                                         | Class外面，要实现的类   |
| @Lazy                                    | 当前实现类采用懒汉式创建                                                                                                                     | Class外面，要实现的类   |
| @Repository                              | @Component注解的扩展，在类上实例化bean，并把当前类对象的实现类交给spring容器进行管理                                                                             | Class外面，要实现的类   |
| @Service                                 | @Component注解的扩展，在类上实例化bean，并把当前类对象的实现类交给spring容器进行管理；主要用于service层：<br>==原理上这些都是component的延伸，但是实际使用还是区分使用。不仅为了清晰标记，还有特殊功能的实现==    | Class外面，要实现的类   |
|                                          |                                                                                                                                  |                 |
# Bean创建区别
**只要一个类被 Spring 扫描到，并且加了 `@Component` 或它的衍生注解，Spring 就会把它创建成 Bean，放进 IOC 容器。**
单例（饿汉/懒汉）/非单例：

默认单例：容器启动就创建，多次 getBean 同一个对象。
@Lazy 懒汉：第一次 getBean 才创建，之后还是同一个对象。

非单例：prototype：每次 getBean 都创建新对象，容器不负责销毁。

```java
@Component  
public class UserDaoimpl implements UserDao {  
  
    @Override  
    public void show() {  
        System.out.println("这是要创建的Bash类，0000");  
    }  
}

public class Test {  
    public static void main(String[] args) {  
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(SpringConfig.class);  
        Object bean = context.getBean(UserDao.class);    //通过类调取
        Object bean = context.getBean("userDaoimpl");  //具体名调取
        Object bean = context.getBean("userDaoimpl", UserDao.class);  //这个类以及它下面的具体名,主要用这个
        context.close();  
    }  
}
```
 

# Bean生命周期控制：
一定要先加入依赖
```java
<dependency>
	<groupId>jakarta.annotation</groupId>
	<artifactId>jakarta.annotation-api</artifactId>
	<version>2.0.0</version>
</dependency>

```
有创建 调用 销毁 。。。
2个注解：作用对象为实现类的具体方法，在方法名上标注，使这个方法在当前Bean类处于什么阶段时被调用
@PostConstruct  Bean在容器里创建时
@PreDestory   Bean在被销毁时  context . close( )

# DI注入依赖(简单但是最重要)

| 注解           | 作用                                                                   | 位置                   |
| ------------ | -------------------------------------------------------------------- | -------------------- |
| @Autowired   | 注入依赖，告诉Spring 我要调用这个Bean类了                                           | class里面 方法外面 区分开其他方法 |
| @Qualifier（） | 要用具体的接口大类下的有多个实现类。要用哪些实现类，括号里面通过具体Bean类名写清楚，如果在标注创建Bean的时候用了别名，就要用别名 | 同                    |


使不同实现Bean类之间可以互相调用对方的方法
一般情况为一个接口有多个实现方法：
比如有UserDao接口，有UserDaoimpl1  UserDaoimpl2 两个实现类
我要在UserService里也调用UserDaoimpl1的Bean以及里面的方法
 ```java
 @Service
public class UserService {
    @Autowired
    private UserDao userDao;
    @Qualifier("UserDaoimpl1")  // 不加这句就报错，因为有两个实现
    
    public static void main(String[] args){
	    UserDaoimpl1.show();
    }
}
 ```


## **先用正常的思路写一遍：不用 DI，全靠getBean**
假设 UserService 要调用UserDao:
```java
public class UserService {
	public void save() {
		// 手动从容器里拿UserDao
		AnnotationConfigApplicationContext ctx =
		new AnnotationConfigApplicationContext(SpringConfig.class);
		UserDao userDao = ctx.getBean(UserDao.class);
		userDao.save();
	}
}
```
问题来了：
1. UserService必须知道Spring 容器的存在，要手动创建ApplicationContext。
2. 每次调用都要getBean，容器启动一次，代码里到处传ctx。
3. UserService和UserDao硬绑死，换一个实现类，要改代码。
4. 单元测试时，你没法单独测UserService，因为它非要启动Spring 容器。
这就是“getBean几个不就好了“的思路，能跑，但很脏。


## **DI的做法：我不找容器，容器把依赖送上门**

```java
@Component
public class UserService {

	@Autowired
	private UserDao userDao;// 我不 new,也不 getBean,Spring 自动塞进来
	
	public void save() {
		userDao.save();
	}
}
```

UserService完全不知道Spring 的存在，它只知道“我需要一个UserDao"。谁给它？Spring 容器给。
**这就是控制反转（IoC）：**
- 以前：我自己new UserDao()，主动权在我。
- 现在：我不创建，容器创建好，然后注入给我，主动权在容器。
DI（依赖注入）就是实现IoC的手段。

## 坑

1. 注入，一般是注入的 Bean 的名字后面加上局部变量名。所以你调用时，要使用的是局部变量的名字，而不是注入的 Bean 的名字。否则会出现无法调用方法的情况。
2. 并注入多产生重复的时候会发生报错。如果你注入了一个合法的 Bean 对象，但是却出现报错，往往是重复注入了。
3. 只有被 Spring 管理的 Bean 对象才可以被注入，没有被 Spring 管理则无法注入，需要写注解，创建对应bean对象。
## 总结：

1. `@Autowired` 让 Spring 把 Bean 塞进来，不管注入点是字段、构造器还是 setter，最终目的都一样的。
遇到接口有多个实现类时，` @Qualifier` 而是多实现场景下的必需品。为了解决这种继承接口的多实现的手段，
2. `@Autowired` 会分不清用哪个，必须加 `@Qualifier("bean名称")` 指定。  
这等同于 `context.getBean("bean名称", 接口.class)`，只是前者是**被动注入**，后者是**主动获取**。
`Eg :  UserDao userDaoimpl = context.getBean("userDaoimpl", UserDao.class);`

**真实场景中,面对更多需要被注入的 Bean 对象，我们可以创建静态工厂来进行管理，实际 IDEA 中如图所示**
![[Pasted image 20260913102406.png|961]]

# AOP（练习时用的少，也很重要）

**作用**：在**不惊动原始设计**的基础上为其进行功能增强。简单的说就是在不改变方法源代码的基础上对方法进行功能增强。

说白了就是：save() 里本来只有存数据，现在我在外面"包一层"，执行前自动打日志、执行后自动算耗时，而 save() 本身的代码一个字都不改。——我理解为**给方法套个壳/加个外挂**，这个壳是 Spring 用一个**代理对象**偷偷帮你套上的。

## 为什么需要 AOP

假设没有 AOP，给所有业务方法加日志：

```java
public void save() {
    System.out.println("开始执行 save");              // 日志
    long start = System.currentTimeMillis();
    // ...... 真正的业务
    System.out.println("save 结束，耗时 " + (System.currentTimeMillis() - start));  // 日志
}
public void delete() { /* 同样两行 */ }
public void update() { /* 同样两行 */ }
```

20 个方法就要抄 20 遍；哪天日志格式改了，改 20 处；真正的业务代码还被日志淹没。

**日志、事务、权限校验、接口耗时、限流** 这些东西有个共同点：**它们贴着每个方法，但跟业务本身没关系**，行话叫**横切关注点**。AOP 就是把这些横切的东西抽出去，统一在方法执行前后插进去。

> 一句话：**AOP 是给一批方法统一"套壳"，而不是一个个去改方法。**
## 使用前准备

**1）加 aspectjweaver 依赖**（`@Aspect`、`@Around` 这些注解在它里面，只加 spring-context 是找不到的）

```xml
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
    <version>1.9.25.1</version>
</dependency>
```

**2）配置类上开开关**

| 注解 | 作用 | 位置 |
| --- | --- | --- |
| `@EnableAspectJAutoProxy` | 告诉 Spring：开启 AOP 自动代理，让 `@Aspect` 类生效，为目标 Bean 生成代理对象 | 配置类上（`@Configuration` 那个类） |
| `@Aspect` | 告诉 Spring：这个类是一个切面类，里面装着切点和通知，<br>哎，我理解为对原本类（方法）的增加修补，好理解 | 切面类上，通常还要再加 `@Component` 交给 Spring 管理 |

> Spring Boot 里不用写 `@EnableAspectJAutoProxy`（它自动配了）；纯 Spring / SSM 才要手动加。

**3）切面类要 `@Aspect` + `@Component`** —— 少了 `@Component`，Spring 连这个类都不认识，自然不生效。


## 常见术语
可以先有一个模糊的认识，后面看具体代码，跑一遍就更容易理解

| 术语    | 英文        | 我的人话理解                               |
| ----- | --------- | ------------------------------------ |
| 切面    | Aspect    | 一个类，里面写着"切哪些方法（切点）+ 切了干什么（通知）"       |
| 连接点   | JoinPoint | 所有可能被切的地方（方法调用、方法执行时）                |
| 切点    | Pointcut  | 真正选中的那些连接点（用表达式筛出来的，是连接点的子集）         |
| 通知/增强 | Advice    | 切进去之后具体干什么：前置、后置、环绕……                |
| 目标对象  | Target    | 原来那个业务类本身（UserService）               |
| 代理对象  | Proxy     | Spring 生成的"壳"，方法调用先到它，它再去调目标对象       |
| 织入    | Weaving   | 把切面逻辑"缝"到目标方法上的动作（Spring 靠运行时生成代理完成） |

串起来一句：**切面 = 切点 + 通知；代理负责把切面织入目标对象。**

## 切点表达式 execution 怎么写

语法：

```
execution(修饰符  返回值  包.类.方法名(参数)  throws 异常)
```

- `*` = 任意（任意返回值、任意方法名）
- `..` 放在包名里 = 当前包及其子包；放在参数里 = 任意个参数

| 写法                                                          | 含义                                     |
| ----------------------------------------------------------- | -------------------------------------- |
| `execution(* com.aopdemo.service..*.*(..))`                 | service 包**及子包**下所有类的所有方法（最常用）         |
| `execution(* com.aopdemo.service.UserService.*(..))`        | 只切 UserService 这个类                     |
| `execution(* com.aopdemo.service.*.save(..))`               | 切 service 包下所有类的 save 方法               |
| `execution(public String com.aopdemo.service..*.*(String))` | 返回值是 String、且只有一个 String 参数的方法         |
| `@annotation(com.aopdemo.anno.Log)`                         | 切**带 @Log 注解**的方法（自定义注解 + AOP 的经典组合）   |
| `within(com.aopdemo.service..*)`                            | 按包/类匹配，不关心具体方法                         |
| `bean(userService)`                                         | 按 bean 名字匹配（Spring 特有，不是 AspectJ 标准语法） |

> 下面统一用 `com.aopdemo` 当示例包名，换成你自己项目的包就行。

> 坑：表达式写错**不会报错**，只会"一条日志都不打"。排查第一步先确认 `getBean()` 拿到的是不是代理对象。

## 重要注解

| 通知 | 注解 | 什么时候执行 | 能不能拿返回值 |
| --- | --- | --- | --- |
| 前置 | `@Before` | 目标方法**之前** | 不能 |
| 后置返回 | `@AfterReturning` | 目标方法**正常返回后** | 能，配合 `returning = "result"` |
| 异常 | `@AfterThrowing` | 目标方法**抛异常后** | 能拿到异常对象 |
| 最终 | `@After` | 目标方法**结束后**（有没有异常都执行，类似 finally） | 不能 |
| 环绕 | `@Around` | **前后都包住**，最强，能改返回值、甚至阻止执行 | 能，必须 `return pjp.proceed()` |

环绕用得最多（日志、耗时、事务本质都是它），完整切面类：

```java
@Aspect
@Component
public class LogAspect {

    // 切点：com.aopdemo.service 包及其子包下、所有类的所有方法
    @Pointcut("execution(* com.aopdemo.service..*.*(..))")
    public void pt() {
    }

    @Before("pt()")
    public void before(JoinPoint jp) {
        System.out.println("[Before] 准备执行：" + jp.getSignature().toShortString());
    }

    @AfterReturning(value = "pt()", returning = "result")
    public void afterReturning(JoinPoint jp, Object result) {
        System.out.println("[AfterReturning] 正常返回，返回值 = " + result);
    }

    @AfterThrowing(value = "pt()", throwing = "e")
    public void afterThrowing(JoinPoint jp, Exception e) {
        System.out.println("[AfterThrowing] 出异常了：" + e.getMessage());
    }

    @After("pt()")
    public void after(JoinPoint jp) {
        System.out.println("[After] 方法结束（不管有没有异常）");
    }

    @Around("pt()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        System.out.println("[Around] 前：" + pjp.getSignature().getName());
        Object result = pjp.proceed();     // 必须调用，不调用目标方法就不执行
        System.out.println("[Around] 后：耗时 " + (System.currentTimeMillis() - start) + "ms");
        return result;
    }
}
```

## 完整跑一遍（以下输出是我本地 Spring 6.1.12 实跑出来的）

业务类（注意最后的 register，故意自己调自己）：

```java
@Service
public class UserService {

    public void save(String name) {
        System.out.println("  业务：保存用户 " + name);
    }

    public String find(String name) {
        System.out.println("  业务：查询用户 " + name);
        return name + "-OK";
    }

    public void delete(int id) {
        System.out.println("  业务：删除用户 " + id);
        if (id < 0) {
            throw new IllegalArgumentException("id 不能为负数");
        }
    }

    public void register(String name) {
        System.out.println("  业务：register 里内部调用 save");
        this.save(name);      // 自己调自己，不经过代理，AOP 不生效
    }
}
```

配置类和启动类：

```java
// SpringConfig.java（单独一个文件）
@Configuration
@ComponentScan("com.aopdemo")
@EnableAspectJAutoProxy
public class SpringConfig {
}

// App.java（单独一个文件）
public class App {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext ctx =
                new AnnotationConfigApplicationContext(SpringConfig.class);

        UserService userService = ctx.getBean(UserService.class);
        System.out.println("容器里拿到的其实是个代理对象：" + userService.getClass().getName());

        System.out.println("===== 1. 正常调用 save =====");
        userService.save("张三");

        System.out.println("\n===== 2. 有返回值的方法 find =====");
        System.out.println("main 拿到：" + userService.find("张三"));

        System.out.println("\n===== 3. 抛异常 delete(-1) =====");
        try {
            userService.delete(-1);
        } catch (Exception e) {
            System.out.println("main 捕获到：" + e.getMessage());
        }

        System.out.println("\n===== 4. 同类内部调用 register（AOP 不生效）=====");
        userService.register("李四");

        ctx.close();
    }
}
```

运行结果（耗时每次不一样,看自己电脑）：

```
容器里拿到的其实是个代理对象：com.aopdemo.service.UserService$$SpringCGLIB$$0
===== 1. 正常调用 save =====
[Around] 前：save
[Before] 准备执行：UserService.save(..)
  业务：保存用户 张三
[AfterReturning] 正常返回，返回值 = null
[After] 方法结束（不管有没有异常）
[Around] 后：耗时 2ms

===== 2. 有返回值的方法 find =====
[Around] 前：find
[Before] 准备执行：UserService.find(..)
  业务：查询用户 张三
[AfterReturning] 正常返回，返回值 = 张三-OK
[After] 方法结束（不管有没有异常）
[Around] 后：耗时 0ms
main 拿到：张三-OK

===== 3. 抛异常 delete(-1) =====
[Around] 前：delete
[Before] 准备执行：UserService.delete(..)
  业务：删除用户 -1
[AfterThrowing] 出异常了：id 不能为负数
[After] 方法结束（不管有没有异常）
main 捕获到：id 不能为负数

===== 4. 同类内部调用 register（AOP 不生效）=====
[Around] 前：register
[Before] 准备执行：UserService.register(..)
  业务：register 里内部调用 save
  业务：保存用户 李四
[AfterReturning] 正常返回，返回值 = null
[After] 方法结束（不管有没有异常）
[Around] 后：耗时 0ms
```

输出怎么看

1. **顺序是固定的**：Around 前 → Before → 业务 → AfterReturning → After → Around 后。环绕在最外面，把其他通知包在中间。
2. **异常**：AfterThrowing 和 After 都执行了，但 **Around 的"后"没打印** —— 异常从 `pjp.proceed()` 直接抛出去了，后面的代码走不到，最后被 main 兜住。
3. **Tips**：register 自己有日志，但它内部 `this.save()` 那一步**没有** Before/AfterReturning —— 内部调用没经过代理，AOP 失效。

## 代理：AOP 是怎么"偷偷"加功能的

`getBean()` 拿到的根本不是 new 出来的 UserService，而是 Spring 生成的**代理对象**。调方法时先到代理，代理再调目标对象，中间插通知。

两种代理方式：

| | JDK 动态代理 | CGLIB |
| --- | --- | --- |
| 原理 | 基于**接口**生成实现类 | 生成目标类的**子类** |
| 前提 | 目标类必须有接口 | 不需要接口，但代理不了 **final 类 / final 方法 / private 方法** |
| 类名特征 | `$Proxy0` 之类 | `XXX$$SpringCGLIB$$0`（我上面跑出来的就是这个） |

- Spring Framework 默认：**有接口用 JDK，没接口用 CGLIB**；
- Spring Boot 默认：`spring.aop.proxy-target-class=true`，**一律 CGLIB**；
- 想强制 CGLIB：`@EnableAspectJAutoProxy(proxyTargetClass = true)`。

所以注入的时候，用**接口**接收最稳（代理对象一定是接口的实现，不一定是类）。

## 坑

1. **同类内部调用不走代理**：`this.save()` 直接调本类方法，不经过代理 → 通知不生效。解决：挪到另一个 Bean、注入自己（`@Autowired private UserService self;`）、或用 `AopContext.currentProxy()`（要开 `exposeProxy = true`）。**`@Transactional` 失效也是这个原因。**
2. **private 方法切不到**：CGLIB 靠继承重写，private 没法重写。
3. **final 类 / final 方法代理不了**：CGLIB 要生成子类，final 不让继承。
4. **`@Around` 忘了 `return pjp.proceed()`**：目标方法不执行；或者执行了没 return，调用方拿到 `null`。
5. **切点表达式写错不报错**：一条日志都不打。排查顺序：打印 `getBean().getClass()` 看是不是代理 → 包名对不对 → 切面类有没有 `@Component`。
6. **多个切面谁先谁后**：用 `@Order(数字)`，数字越小越先执行（越在外层）。
7. **Spring Boot 里不用写 `@EnableAspectJAutoProxy`**：自动配了，别以为没写就不生效。

## 和事务（@Transactional）的关系

`@Transactional`注解也是后面会学到的一个很重要的注解,如果你学过MySQL，应该了解过事务,常常用于保证方法执行的一致性和安全性，比如金额转账的场景。

而`@Transactional` 本身的原理就是 AOP：方法前开事务、正常结束提交、抛异常回滚。所以第 1 条"内部调用失效"对事务同样成立 —— **同一个类里自己调自己，事务不会回滚**，这是最常见的线上事故之一。

## 总结

| 要记住的 | 内容                                                                      |
| ---- | ----------------------------------------------------------------------- |
| 是什么  | 不改原代码，给一批方法统一加功能（横切逻辑）                                                  |
| 三件套  | `aspectjweaver` 依赖 + `@EnableAspectJAutoProxy` + `@Aspect`/`@Component` |
| 切点   | `execution(* 包..*.*(..))`，`..` 表示包层级 / 任意参数                             |
| 通知顺序 | Around 前 → Before → 方法 → AfterReturning → After → Around 后              |
| 出异常时 | AfterThrowing → After；Around 后半段不执行                                     |
| 原理   | 生成代理对象，调用先到代理，再到目标方法                                                    |
| 最大坑  | 同类内部调用不生效（含 `@Transactional`）                                           |
