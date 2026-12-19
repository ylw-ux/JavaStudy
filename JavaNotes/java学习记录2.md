# 网络编程

先说人话：**网络编程就是让两个程序（可以在不同电脑上）通过网络互相发数据、收数据**。

听起来高大上，其实拆开就三件事：

1. **找到哪台电脑** —— IP 地址
2. **找到电脑上的哪个程序** —— 端口
3. **按什么规矩说话** —— 协议

这三样叫网络通信的**三要素**，后面所有内容（UDP、TCP、HTTP……）都是围着它转。

| 要素 | 教科书式定义 | 人话版 |
| --- | --- | --- |
| **IP 地址** | 设备在网络中的地址，是唯一的标识 | 找到哪台电脑 |
| **端口** | 应用程序在设备中唯一的标识 | 找到电脑上的哪个软件 |
| **协议** | 数据在网络中传输的规则，常见的有 UDP、TCP | 按什么规矩说话 |

![[Pasted image 20261206011643.png]]
  

**当A给B发信息时，A的数据包里就已经带上了自己的源IP和源端口。所以B回复A时，不需要重新去“查”A的地址，而是直接按照数据包里带有的源IP和源端口原路返回即可。**

- 实际的数据传输过程，还需要经过路由器、交换机等网络设备，并不是直接物理相连的，但在这就不过多扩展。

平时我们说的「网络编程」，在 Java 里主要就是两套 API：

- `java.net` 包里的 **Socket / ServerSocket**（TCP）
- **DatagramSocket / DatagramPacket**（UDP）

至于 HTTP、HTTPS、SSH 这些，是**应用层协议**，Java 里通常不用自己写 Socket，而是用 `HttpClient`、`URLConnection` 之类的现成工具，但底层还是 TCP。

---

## 一、IP 地址

### 1. 是什么

**IP 地址就是网络世界里每台电脑（更准确地说是每块网卡）的门牌号**。数据要在网上跑，第一件事就是知道往哪儿送。

格式我们最熟的是 IPv4：`192.168.1.100`，四段数字，每段 0~255。

### 2. IPv4 和 IPv6

| 版本 | 位数 | 样子 | 数量级 |
| --- | --- | --- | --- |
| IPv4 | 32 位 | `192.168.1.100`（4 段十进制） | 约 43 亿个，早就不够分了 |
| IPv6 | 128 位 | `2001:0db8:85a3::8a2e:0370:7334`（8 组十六进制） | 多到可以给每粒沙子编号 |

IPv4 不够用，所以才有了 NAT（家里路由器一个公网 IP，内部一堆设备共用）。

### 3. 公网 IP 和局域网 IP

- **公网 IP**：全世界唯一，运营商分给你的；别人能直接访问到。
- **局域网（内网）IP**：只在局域网内有效，常见的样子：
  - `192.168.x.x`
  - `10.x.x.x`
  - `172.16.x.x` ~ `172.31.x.x`

所以你在家 `ipconfig` 看到的 `192.168.1.5`，别人是访问不到的，中间要经过路由器 NAT 转换。

### 4. 本机地址：127.0.0.1 和 localhost

- `127.0.0.1` 是**回环地址（loopback）**，永远指向"我自己这台电脑"，数据根本不经过网卡，不走网络。
- `localhost` 是一个**域名**，只是习惯上被解析成 `127.0.0.1`（也可能解析成 IPv6 的 `::1`）。

```
127.0.0.1  《--------》  localhost
```

写代码测试时用它最安全 —— 不用联网、不依赖别人的服务器，自己跟自己的程序通信。

> 我这里实测（`InetAddress` 那一段代码）：
> - `127.0.0.1` 反查主机名，出来的是一个**被本地 hosts 改写过的名字**（我机器上装过 VPN 客户端，它把自己的域名写进了 hosts，形如 `localhost.xxx.com`）
> - `localhost` 同时解析出两个地址：`127.0.0.1` 和 `0:0:0:0:0:0:0:1`（IPv6 的回环地址）
>
> 这说明：**localhost 不一定只对应一个 IP**，而且 hosts 文件可以随意改这个对应关系（本地开发常用这招"劫持域名"）。

### 5. 常用命令

```bash
ipconfig                 # Windows 看本机 IP（Linux/macOS 用 ifconfig 或 ip addr）
ipconfig /all            # 连 MAC 地址、DNS 服务器一起看
ping 192.168.1.1         # 测试通不通（发 ICMP 包）
ping www.baidu.com       # 测试域名能不能解析 + 网络通不通
nslookup www.baidu.com   # 专门查 DNS 解析结果
netstat -ano             # 看本机端口被哪些进程占用
```

`ping` 通的判断标准：看有没有 `来自 x.x.x.x 的回复`，以及**延迟**（时间=xx ms）。通不过就是"请求超时"。

> 坑：`ping` 不通 ≠ 网络一定断。很多服务器/防火墙默认**禁 ping**，但网站照样能访问。要测端口是否开放，得用 `telnet ip 端口` 或者 `Test-NetConnection ip -Port 端口`。

### 6. Java 里表示 IP：InetAddress

```java
import java.net.InetAddress;

public class InetDemo {
    public static void main(String[] args) throws Exception {
        InetAddress local = InetAddress.getLocalHost();
        System.out.println("本机名：" + local.getHostName());
        System.out.println("本机 IP：" + local.getHostAddress());

        InetAddress loop = InetAddress.getByName("127.0.0.1");
        System.out.println("127.0.0.1 → 主机名：" + loop.getHostName());

        InetAddress[] all = InetAddress.getAllByName("localhost");
        System.out.println("localhost 解析出 " + all.length + " 个地址：");
        for (InetAddress a : all) {
            System.out.println("   " + a.getHostAddress());
        }
    }
}
```

我这里的运行结果（主机名和 IP 做了脱敏）：

```
本机名：my-pc
本机 IP：192.168.1.100
127.0.0.1 → 主机名：localhost（或被 hosts 改写过的名字）
localhost 解析出 2 个地址：
   127.0.0.1
   0:0:0:0:0:0:0:1
```

> 注意：`getLocalHost()` 在多网卡的机器上（虚拟机、VPN、Wi-Fi）拿到哪个 IP 是不一定的，别把它当成"真实 IP"用。
> `getByName()` 只要名字解析不出来就抛 `UnknownHostException`，记得 try/catch。

---

## 二、端口（Port）

### 1. 为什么要有端口

一个 IP 只能说"送到这台电脑"，但一台电脑上同时开着微信、浏览器、游戏、MySQL……数据到底给哪个程序？

**端口就是程序在电脑上的"门牌号"**，范围 `0 ~ 65535`，一个端口同一时刻只能被一个程序占着。

```
IP 地址  →  找到哪台电脑
端口号   →  找到电脑上的哪个程序
IP + 端口 = 网络上唯一确定的一个程序
```

### 2. 端口的分类

| 范围 | 名称 | 说明 |
| --- | --- | --- |
| 0 ~ 1023 | 知名端口（系统端口） | 一般给系统级服务用，普通程序要管理员权限才能绑 |
| 1024 ~ 49151 | 注册端口 | 一般应用随便用，比如 3306、8080 |
| 49152 ~ 65535 | 动态/私有端口 | 客户端临时用，系统随机分配 |

### 3. 常见端口表（背几个常用的就够）

| 端口 | 协议/服务 |
| --- | --- |
| 20 / 21 | FTP（数据/控制） |
| 22 | SSH |
| 25 | SMTP（发邮件） |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 6379 | Redis |
| 8080 | Tomcat 默认 |

### 4. 端口的坑

- **`Address already in use`**：端口被占了。要么换端口，要么把占用它的程序关掉。
  ```bash
  netstat -ano | findstr 10086     # 找到占用端口的 PID
  taskkill /PID 12345 /F           # 杀掉它（Windows）
  ```
- **客户端不用指定端口**：`new DatagramSocket()` / `new Socket(...)` 不写端口时，系统随机给一个，这样多个客户端才能同时连同一个服务器。
- **服务端必须指定端口**：`new ServerSocket(10010)`、`new DatagramSocket(10086)`，否则客户端不知道往哪儿连。

---

## 三、协议（Protocol）

### 1. 协议是什么

**协议就是双方约定好的"说话规矩"**：先说什么、后说什么、数据怎么排、出错怎么办。

比如打电话：先"喂"，再报名字，再说话，最后"再见"。如果一方按这个来，另一方上来就说再见，那就乱套了。

### 2. 网络分层

网络通信不可能一个协议全包了，所以是**分层**的，每层干自己的事，下层给上层提供服务。

| OSI 七层 | TCP/IP 四层 | 干什么 | 常见协议 |
| --- | --- | --- | --- |
| 应用层 / 表示层 / 会话层 | **应用层** | 面向具体业务：网页、邮件、远程登录 | HTTP、HTTPS、FTP、SSH、DNS、SMTP |
| 传输层 | **传输层** | 端到端传输，负责可靠/不可靠、端口 | **TCP、UDP** |
| 网络层 | **网络层** | 寻址和路由：数据从哪台机器到哪台机器 | IP、ICMP |
| 数据链路层 / 物理层 | **网络接口层** | 真正在网线/无线里发比特 | 以太网、Wi-Fi、ARP |

> 面试常问"OSI 七层"，实际开发按 TCP/IP 四层理解就够了。

### 3. 数据是怎么一层层封装下去的

```
应用层：      [ 你的数据 "你好" ]
传输层：      [ TCP头 | 你的数据 ]            ← 加上端口、序号
网络层：      [ IP头 | TCP头 | 你的数据 ]      ← 加上源/目标 IP
接口层：      [ 帧头 | IP头 | TCP头 | 数据 | 帧尾 ]  ← 真正发出去
```

收数据就是反过来一层层拆包。**每层只关心自己那层的"头"**，这就是分层的意义。

### 4. 我们这里要重点学的协议

```
应用层：  HTTP、HTTPS、SSH、DNS、FTP
传输层：  TCP（可靠）、UDP（不可靠但快）
```

- **TCP / UDP**：传输层，决定"数据怎么送"，是网络编程的核心。
- **HTTP / HTTPS**：应用层，网页用的，基于 TCP。
- **SSH**：应用层，加密的远程登录，端口 22。

---

## 四、域名和 DNS

IP 一堆数字太难记，所以有了域名：`www.baidu.com`。

**DNS（Domain Name System）就是"域名 → IP"的电话簿**。

解析过程大概是这样（你记住一个顺序就行）：

```
浏览器/系统缓存
   ↓ 没有
本机 hosts 文件（C:\Windows\System32\drivers\etc\hosts）
   ↓ 没有
本地 DNS 服务器（运营商/公司给的）
   ↓ 没有
根域名服务器 → 顶级域名服务器(.com) → 权威域名服务器
   ↓
拿到 IP，返回给你，顺便缓存起来
```

```
计算机发送域名给 DNS 服务器 --》 拿到 IP 地址 --》 再去访问那台计算机
```

### hosts 文件

```
C:\Windows\System32\drivers\etc\hosts
```

格式：

```
127.0.0.1   localhost
127.0.0.1   www.mysite.com     ← 本地开发常用：把域名强行指到自己电脑
```

这就是我上面 `127.0.0.1 -> localhost.xxx.com` 的原因：VPN 软件往 hosts 里写了映射（各家 VPN/安全客户端常干这事）。

> 坑：改了 hosts 不生效？可能是 DNS 缓存。`ipconfig /flushdns` 清一下。

---

## 五、客户端 / 服务端模型（C/S）

网络编程里永远有两个角色：

| 角色 | 干什么 | Java 里的类 |
| --- | --- | --- |
| 服务端（Server） | 先启动、占端口、等别人连进来 | `ServerSocket`（TCP）、`DatagramSocket`（UDP） |
| 客户端（Client） | 主动去连服务端 | `Socket`（TCP）、`DatagramSocket`（UDP） |

顺序很重要：**先开服务端，再开客户端**。反了就连不上（`Connection refused`）。

---

# UDP

UDP 是最简单的：**把数据打成包，直接扔出去，不确认、不重发、不排队**。
事我干了，干没干成，我不知道。

## 一、UDP 的特点（先背下来）

| 特点 | 说明 |
| --- | --- |
| 面向无连接 | 发之前不用先"打电话"建立连接，直接发 |
| 不可靠 | 包丢了就丢了，不会重发，也不保证顺序 |
| 速度快 | 没有握手、确认、重传这些开销 |
| 有大小限制 | 一个 UDP 包最大约 64KB（数据部分约 65507 字节） |
| 支持广播/组播 | 可以一次发给多台机器 |

类比：**寄明信片**。写上地址扔进邮筒，你不知道对方收没收到，也没法补寄。

## 二、代码：发送端 + 接收端

UDP 只有两个类：

- `DatagramSocket`：相当于"邮局"，负责发/收
- `DatagramPacket`：相当于"信封"，装着数据和地址

**接收端**（先启动，占住端口）：

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.nio.charset.StandardCharsets;

public class UdpReceive {
    public static void main(String[] args) throws Exception {
        DatagramSocket socket = new DatagramSocket(10086);      // 绑定端口
        byte[] buf = new byte[1024];
        DatagramPacket packet = new DatagramPacket(buf, buf.length);
        System.out.println("接收端已启动，占住 10086，等待数据……");

        socket.receive(packet);                                  // 阻塞，直到收到一个包

        String msg = new String(packet.getData(), 0, packet.getLength(), StandardCharsets.UTF_8);
        System.out.println("收到来自 " + packet.getAddress().getHostAddress()
                + ":" + packet.getPort() + " 的消息：" + msg);
        socket.close();
    }
}
```

**发送端**：

```java
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;
import java.nio.charset.StandardCharsets;

public class UdpSend {
    public static void main(String[] args) throws Exception {
        DatagramSocket socket = new DatagramSocket();            // 不指定端口，系统随机给
        byte[] data = "你好，UDP！".getBytes(StandardCharsets.UTF_8);

        DatagramPacket packet = new DatagramPacket(
                data, data.length,
                InetAddress.getByName("127.0.0.1"),              // 目标 IP
                10086);                                          // 目标端口

        socket.send(packet);
        System.out.println("发送完毕，2 秒后关闭（UDP 不等待回执）");
        Thread.sleep(2000);
        socket.close();
    }
}
```

实测结果（先跑接收端，再跑发送端）：

```
接收端：
接收端已启动，占住 10086，等待数据……
收到来自 127.0.0.1:63028 的消息：你好，UDP！

发送端：
发送完毕，2 秒后关闭（UDP 不等待回执）
```

注意几点：

1. **接收端 `receive()` 是阻塞的**：没数据就一直卡在那儿等，所以代码里它看起来"停住了"，这是正常的。
2. `packet.getData()` 拿到的是整个 byte 数组，必须用 `getLength()` 截取有效长度，否则后面全是 0。
3. 发送端打印的 `127.0.0.1:63028` 里，`63028` 是**发送端**随机分配的端口。
4. 两端字符集要一致，否则中文乱码（这里都用了 UTF-8）。

## 三、UDP 用在哪

- 视频/语音通话、直播（丢几个包人眼看不出来，但卡顿会很明显）
- 在线游戏（位置、操作，实时性 > 可靠性）
- DNS 查询（一问一答，包很小，TCP 三次握手太浪费）
- 广播、组播（一次发给一片机器）

> 什么时候不用 UDP？转账、下单、下载文件 —— 这些丢一个字节都不行，必须上 TCP。

## 四、UDP 的坑

- **先开接收端**。UDP 没有连接，接收端没启动时发出去的包就直接丢了，发送端还以为发成功了。
- 端口被占：`Address already in use`。
- 一个包太大（接近 64KB）会被 IP 层分片，容易丢，实际项目一般控制在 1500 字节以内（一个 MTU）更稳。

---

# TCP

TCP 是网络编程的另一半，也是最常用的一半。**HTTP、SSH、MySQL、Redis全是在 TCP 上跑的**。

## 一、TCP 的特点

| 特点 | 说明 |
| --- | --- |
| 面向连接 | 通信前必须"三次握手"建立连接，结束要"四次挥手" |
| 可靠传输 | 有确认、重传、排序、去重，保证数据完整有序 |
| 面向字节流 | 没有"包"的边界，像水管一样连续不断地流（**这就是粘包问题的根源**） |
| 全双工 | 双方可以同时发、同时收 |
| 有流量/拥塞控制 | 对方处理不过来会自动降速 |

类比：**打电话**。先拨号接通（三次握手），说话对方会"嗯"（确认），挂电话要双方都说再见（四次挥手）。

## 二、三次握手（建立连接）

```
客户端                                服务端   第几次握手：
   | ------------ SYN(seq=x) ----------> |   1. 我能连你吗？
   | <------ SYN(seq=y) + ACK(x+1) ----  |   2. 可以，你能连我吗？
   | ------------ ACK(y+1) ------------> |   3. 可以
   |                                     |
   | =========== 连接建立 =============== |   3次握手成功！
```

为什么是三次，不是两次、四次？

- **两次不够**：如果客户端有个"过期"的旧连接请求在网络里飘了很久，突然又到了服务端，服务端两次握手就认为连上了，白白占着资源等一个根本不会来的客户端。
- **三次刚好**：第三次能让**双方都确认**"我发的对方能收到，对方发的我也能收到"，同时交换并确认双方的序列号（起始序号）。
- 四次是浪费，第三次已经能确认完毕，没必要再加一次。

当然有人会想，要是第3次握手之后。客户端对服务端的请求连接成功了，但是第一次握手时，服务端对客户端的连接反而断掉了。这种情况会发生怎么办？那我岂不是还要再确认一次？这就是著名的2将军问题了，这里先不做展开，可以自行了解，问问ai也行。我后续会出一期吗，不知道呢：）

## 三、四次挥手（断开连接）

```
客户端                                服务端  第几次握手：
   | ----------- FIN ---------------->  |  1. 我没数据要发了（我要关）
   | <---------- ACK -----------------  |  2. 收到
   |                                    |     （服务端可能还有数据要发，继续发）
   | <---------- FIN -----------------  |  3. 我也没数据了（我也关）
   | ----------- ACK ---------------->  |  4. 收到  ---> over
```

为什么是四次：**TCP 是全双工的**，两个方向要各自关闭。客户端说"我不发了"（FIN），只是关了一个方向，服务端可能还有话没说完，所以先 ACK 表示收到，等自己也不发了再单独发 FIN。

**TIME_WAIT**：主动关闭的一方最后会等 `2MSL`（约 1~4 分钟）才真正关闭，目的是：
- 保证最后的 ACK 能到（万一对方没收到会重发 FIN，还能再回一次）
- 让这条连接里残余的报文在网络里消失，不污染下一个同端口的连接

> 服务器上 `TIME_WAIT` 太多，通常就是短连接开太多；解决办法是复用连接（长连接）或调整内核参数。

## 四、代码：服务端 + 客户端

TCP 有两个关键类：

- `ServerSocket`：服务端用，**只负责接客**（accept）
- `Socket`：真正的连接，客户端用 + 服务端 accept 出来的那个

**服务端**：

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.ServerSocket;
import java.net.Socket;

public class TcpServer {
    public static void main(String[] args) throws Exception {
        ServerSocket server = new ServerSocket(10010);           // 占住 10010
        System.out.println("服务端已启动，等待客户端连接……");

	        Socket socket = server.accept();                         // 阻塞，直到有人连进来
	        System.out.println("有客户端连上了：" + socket.getInetAddress().getHostAddress());
	
	        BufferedReader in = new BufferedReader(
	                new InputStreamReader(socket.getInputStream(), "UTF-8"));
	        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
	
	        String line = in.readLine();                             // 先读客户端发来的
	        System.out.println("收到客户端：" + line);
	
	        out.println("服务端收到了：" + line);                     // 再回一句
	
	        socket.close();
        server.close();
        System.out.println("服务端关闭"); //结束，别忘了关闭服务
    }
}
```

**客户端**：

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.net.Socket;

public class TcpClient {
    public static void main(String[] args) throws Exception {
        Socket socket = new Socket("127.0.0.1", 10010);          
        //这一行内部就在三次握手
        //配置好IP和端口，你要向哪建立连接

        BufferedReader in = new BufferedReader(
                new InputStreamReader(socket.getInputStream(), "UTF-8"));
                //数据缓冲流接收数据，更安全
        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

        out.println("你好，我是客户端");                           // 发
        String reply = in.readLine();                            // 收（阻塞等对方回）
        System.out.println("客户端收到：" + reply);

        socket.close(); //结束关闭
    }
}
```

实测结果：

```
服务端：

1 服务端已启动，等待客户端连接……
2 有客户端连上了：127.0.0.1
3 收到客户端：你好，我是客户端
5 服务端关闭

客户端：

4 客户端收到：服务端收到了：你好，我是客户端
```

### 为什么服务端有两个 Socket？

这个点容易把人绕晕，记住一句话：

- `ServerSocket` 是**大堂经理**，只干一件事：在门口等（`accept()`），等到客人就安排一个"专属服务员"。我在代码也用Tab进行了区分了
- `accept()` 返回的 `Socket` 才是**真正和这个客户端对话的通道**。

```
ServerSocket(10010)  ──accept()──▶  Socket A（和客户端 1 通话）
                     ──accept()──▶  Socket B（和客户端 2 通话）
                     ...
```

所以想同时服务多个客户端，就要多线程：
`while(true) { Socket s = server.accept(); new Thread(() -> handle(s)).start(); }`。

### 用流来读写

Socket 本身不管数据格式，只给你两个流：

```java
socket.getInputStream()    // 读对方发来的字节
socket.getOutputStream()   // 写字节给对方
```

实际都会包一层：
- `BufferedReader` + `readLine()` 按行读（简单，但要有换行符）
- `PrintWriter` + `println()` 按行写（记得第二个参数 `true` 表示自动 flush）
- 传对象/文件就用 `ObjectInputStream` / `BufferedInputStream`

> 坑：`readLine()` 会一直阻塞到"读到换行符或者对方关闭连接"。如果对方发了数据但没换行，你这边就一直等。

## 五、粘包 / 拆包（TCP 的经典坑）

TCP 是**字节流**，没有消息边界。你连着发三条消息，对方可能一次读到两条半，也可能一条拆成两次读。

```
发送方： [AAAA][BBBB][CCCC]
接收方第一次 read： [AAAABBBB]
接收方第二次 read： [CCCC]
```

解决思路都是**自己给消息加边界**：

| 方案 | 做法 |
| --- | --- |
| 固定长度 | 每条消息固定 N 字节，不够补齐 |
| 分隔符 | 每条消息末尾加 `\n` 或特殊字符，读到分隔符才算一条（`BufferedReader.readLine` 就是这个思路） |
| 长度前缀 | 消息头 4 个字节存长度，先读长度再读内容（最通用，Netty 的 `LengthFieldBasedFrameDecoder`） |

## 六、TCP vs UDP

| 对比项 | TCP | UDP |
| --- | --- | --- |
| 连接 | 面向连接（三次握手） | 无连接 |
| 可靠性 | 可靠（确认、重传、排序） | 不可靠（丢了就丢了） |
| 速度 | 慢一些 | 快 |
| 数据形式 | 字节流（无边界） | 数据报（有边界，整包收发） |
| 大小限制 | 没有（可以一直流） | 单包约 64KB |
| 适用场景 | 网页、文件、数据库、支付 | 视频、语音、游戏、DNS、广播 |

> 记忆：**要可靠选 TCP，要快选 UDP**。

---

# HTTP / HTTPS / SSH

这三个是**应用层**协议，平时写业务不怎么直接碰 Socket，但必须知道它们在干嘛、跑在哪个端口上。

## 一、HTTP

**HTTP（超文本传输协议）**：浏览器和服务器之间"要东西、给东西"的约定，**基于 TCP**，默认 80 端口。
**你在浏览器F12点击网络之类的界面也可以看到类似**
### 1. 报文长什么样

请求报文：

```
GET /index.html HTTP/1.1          ← 请求行：方法 + 路径 + 版本
Host: www.baidu.com               ← 请求头（一行一个键值对）
User-Agent: Mozilla/5.0
Cookie: name=xxx
                                  ← 空行（必须有，表示头结束）
（请求体，GET 一般没有）             ← POST 的数据放这里
```

响应报文：

```
HTTP/1.1 200 OK                   ← 状态行：版本 + 状态码 + 短语
Content-Type: text/html; charset=utf-8
Content-Length: 1024
                                  ← 空行
<html>...</html>                  ← 响应体
```

记忆，怎么看：**都是"行 → 头 → 空行 → 体"这个结构**。

### 2. 常见请求方法

| 方法     | 用途           | 有没有请求体        |
| ------ | ------------ | ------------- |
| GET    | 查，参数拼在 URL 上 | 一般没有          |
| POST   | 提交数据（新增）     | 有             |
| PUT    | 修改（全量覆盖）     | 有             |
| DELETE | 删除           | 一般没有，路径带个id最多 |


### 3. 常见状态码（正常这些就够）

| 状态码       | 含义        | 可能什么时候见到         |
| --------- | --------- | ---------------- |
| 200       | OK        | 成功               |
| 301 / 302 | 永久/临时重定向  | 换域名、登录后跳转        |
| 304       | 没修改       | 走缓存了             |
| 400       | 请求参数错     | 前端传错参数           |
| 401       | 未认证       | 没登录/Token 过期     |
| 403       | 没权限       | 登录了但不让看          |
| 404       | 找不到       | 路径写错             |
| 405       | 方法不允许     | 该用 POST 你用了 GET  |
| 500       | 服务器内部错误   | 后端代码抛异常          |
| 502 / 504 | 网关错误 / 超时 | Nginx 后面的服务挂了或太慢 |

### 4. HTTP 是无状态的

一次请求结束，服务器就"忘了"你是谁。所以要靠：

- **Cookie**：存在浏览器里，每次请求自动带上
- **Session**：存在服务器里，靠 Cookie 里的 `JSESSIONID` 找
- **Token / JWT**：存在客户端，服务器只验签名，天生适合分布式

## 二、HTTPS

**HTTPS = HTTP + TLS 加密**，默认 443 端口。

数据要是明文发，路上任何一个路由器都能看到你的密码。HTTPS 解决三件事：

1. **加密**：别人截获了也看不懂
2. **完整性**：改了一个字节能发现
3. **身份认证**：确认对面真是"银行"，不是假冒的

### 握手过程（简化版，理解思路就行）

```
客户端                                       服务器
  | --------  ClientHello ---------------->   |  我支持这些加密算法，这是我的随机数
  | <-------  ServerHello + 证书 ----------    |  选一个算法，这是我的随机数 + 证书(含公钥)
  | --------  用公钥加密"预主密钥" -------->     |  服务器用私钥解开
  |                                           |
  |   双方用 客户端随机数 + 服务端随机数 + 预主密钥 算出同一把对称密钥
  | ==========  之后全部用对称密钥加密 ========= |
```

**为什么这么设计：**

- 非对称加密（RSA）**安全但慢**，只用来"换密钥"
- 对称加密（AES）**快但需要双方共享密钥**，所以真正传数据用它
- 证书由 CA 签名，用来防止**中间人**：你拿到的公钥确实是银行的，不是黑客的

所以 HTTPS 是"**非对称换密钥 + 对称传数据 + 证书验身份**"的组合。

## 三、SSH

**SSH（Secure Shell）**：加密的远程登录，默认 22 端口。
>你如果push过GitHub，应该见过这个，https太卡了~

```bash
ssh user@192.168.1.100          # 登录远程机器
scp file.txt user@ip:/home/     # 加密传文件
ssh-keygen -t rsa               # 生成密钥对（公钥给服务器，私钥自己留）
```

登录时用**公钥认证**：本地拿私钥签个名，服务器用 authorized_keys 里的公钥验签，验过了就放行 —— 不用输密码，也比密码安全。

## 四、这几个协议的小结

| 协议    | 端口  | 底层        | 特点          |
| ----- | --- | --------- | ----------- |
| HTTP  | 80  | TCP       | 明文，无状态      |
| HTTPS | 443 | TCP + TLS | 加密、防篡改、验身份  |
| SSH   | 22  | TCP       | 加密远程登录/文件传输 |
| DNS   | 53  | 主要 UDP    | 域名 → IP     |

---

# 类加载器


```
java 文件 ──编译──▶ class 文件 ──运行──▶ 虚拟机
                       │
                       └──── 类加载器 ────▶ 内存
```

也就是说：**`.class` 文件本身躺在硬盘上，是"类加载器"把它搬进内存、变成 JVM 能用的类**。

这一块是 **JVM 的入门**，面试爱问、框架源码里常见。

## 一、先搞清楚：类是怎么被"请"进内存的

`.java` 文件编译成 `.class` 字节码，JVM 要把它读进内存、校验、准备、初始化，最后才能 new 对象。整个过程叫**类的生命周期**：

```
  .class 文件（硬盘/网络/jar 包里）
     │
  ① 加载（Loading）
     │   把字节流读进来，在堆里生成一个 java.lang.Class 对象（反射的入口）
     │
  ② 链接（Linking）
     ├─ 验证（Verification）：class 文件格式对不对、字节码合不合法、会不会搞坏 JVM
     ├─ 准备（Preparation）：给静态变量分配内存，赋"零值"（0 / false / null）
     └─ 解析（Resolution）：把符号引用换成直接引用（"java/lang/String" 这种字符串 → 内存地址）
     │
  ③ 初始化（Initialization）
     │   执行 <clinit>()：静态变量赋真值 + 静态代码块，父类先于子类
     │
  ④ 使用
     │
  ⑤ 卸载（只有对应的 ClassLoader 被回收，类才会被卸载）
```

### 准备阶段的坑

```java
public static int a = 10;              // 准备阶段 a = 0，到了初始化阶段才变成 10
public static final int B = 20;        // 编译期常量，直接进常量池，准备阶段就是 20
public static final Integer C = 30;    // 不是编译期常量（要 new），准备阶段是 null
```

### 什么时候会触发"初始化"（主动使用）

1. `new` 对象、调用静态方法、访问静态字段（`final` 编译期常量除外）
2. **反射**：`Class.forName("...")`
3. **子类初始化前，先初始化父类**
4. 启动类：`main` 方法所在的类
5. `MethodHandle`、动态语言支持

**不会触发初始化的情况**（也是考点）：

- 通过子类访问父类的静态字段 → 只初始化父类
- `Bean[] arr = new Bean[10];` → 只创建数组对象，不初始化 Bean 类
- 访问 `final` 编译期常量 → 编译时已经内联了，连类都不加载

## 二、有哪几种类加载器

JDK 9 之后（模块化以后）是这三层：

| 加载器 | 加载什么 | Java 里怎么表示 |
| --- | --- | --- |
| **Bootstrap**（启动类加载器） | `JAVA_HOME/lib` 下的核心类，如 `String`、`Object`、`ArrayList` | **C++ 实现，Java 里拿到的是 `null`** |
| **Platform**（平台类加载器） | `JAVA_HOME/lib` 下的扩展模块（JDK 9 前叫 Extension） | `jdk.internal.loader.ClassLoaders$PlatformClassLoader` |
| **App**（应用/系统类加载器） | classpath 下我们自己写的类、第三方 jar | `jdk.internal.loader.ClassLoaders$AppClassLoader` |
| 自定义加载器 | 自己决定从哪加载（网络、加密文件、热部署） | 继承 `ClassLoader`，重写 `findClass` |

用代码把链条打印出来：

```java
public class LoaderDemo {
    static {
        System.out.println("[LoaderDemo 静态代码块执行] 类初始化了");
    }

    public static void main(String[] args) throws Exception {
        ClassLoader cl = LoaderDemo.class.getClassLoader();
        int i = 0;
        while (cl != null) {
            System.out.println("第" + (++i) + "层：" + cl);
            cl = cl.getParent();
        }
        System.out.println("String 的加载器：" + String.class.getClassLoader());
    }
}
```

实测输出：

```
[LoaderDemo 静态代码块执行] 类初始化了
第1层：jdk.internal.loader.ClassLoaders$AppClassLoader@105be200
第2层：jdk.internal.loader.ClassLoaders$PlatformClassLoader@14dad5dc
String 的加载器：null
```

到 `null` 就是到顶了 —— Bootstrap 是 C++ 写的，Java 里没有对象能代表它，所以返回 `null`。

## 三、双亲委派（重点）

### 1. 流程

```
来一个"加载 X 类"的请求
   │
   ├─ 缓存里已经有了？→ 直接返回
   ├─ 有父加载器？→ 先让父加载器去加载（一路往上委派到 Bootstrap）
   └─ 父加载器都加载不了（抛 ClassNotFoundException）→ 才轮到自己 findClass
```

一句话：**先往上问，父亲不行才自己上**。

### 2. 为什么要这样

1. **安全**：你自己写个 `java.lang.String` 想替换核心类？Bootstrap 会先生效，直接用真的 String，你的假类根本加载不进来。
2. **避免重复加载**：同一个类在父子链路里只会被加载一次，节省内存、保证 Class 对象唯一。

### 3. 代码验证

```java
ClassLoader myLoader = new ClassLoader(LoaderDemo.class.getClassLoader()) { };
Class<?> c = myLoader.loadClass("InitDemo");
System.out.println("自定义加载器的父：" + myLoader.getParent());
System.out.println("InitDemo 最终由谁加载：" + c.getClassLoader());
```

实测输出：

```
自定义加载器的父：jdk.internal.loader.ClassLoaders$AppClassLoader@105be200
InitDemo 最终由谁加载：jdk.internal.loader.ClassLoaders$AppClassLoader@105be200
```

看，虽然是用"自定义加载器"调的 `loadClass`，但最后还是父加载器 App 加载的 —— 这就是双亲委派。

### 4. 什么时候"打破"双亲委派

也不是绝对不能用，有些场景非打破不可：

| 场景 | 为什么要打破 |
| --- | --- |
| **SPI（如 JDBC 驱动）** | 核心类 `DriverManager` 在 Bootstrap 里，它要加载我们 classpath 里的 `com.mysql.cj.jdbc.Driver`，父加载器根本看不见，所以用**线程上下文类加载器**反向找 |
| **Tomcat** | 一个 Tomcat 部署多个 web 应用，每个应用一个 `WebappClassLoader`，**自己先加载**，保证应用之间不串类 |
| 热部署 / OSGi | 想让同一个类能被重新加载、多版本共存 |

> 记住：打破双亲委派的核心手段是**自定义加载器里重写 `loadClass`**（不往上委派），或者用**线程上下文类加载器**。

## 四、Class.forName 和 loadClass 的区别

这是最常被问的一个点，区别就在**要不要初始化**：

```java
Class.forName("InitDemo");                                  // 加载 + 链接 + 初始化（静态块会执行）
Class.forName("InitDemo", false, cl);                       // false = 不初始化
cl.loadClass("InitDemo");                                   // 只加载，不初始化
```

上面用到的 `InitDemo` 是个专门看初始化的类：

```java
public class InitDemo {
    static {
        System.out.println("   [InitDemo 静态代码块执行] → 说明这个类被初始化了");
    }

    public static int value = 42;
}
```

实测（先 `forName` 再 `forName(false)`）：

```
调用 Class.forName("InitDemo")：
   [InitDemo 静态代码块执行] → 说明这个类被初始化了
调用 Class.forName(名字, false, 加载器)：
   （没有输出，说明没初始化）
两次拿到的是不是同一个 Class 对象：true
```

那么老代码里 `Class.forName("com.mysql.cj.jdbc.Driver")` 为什么要这么写？因为驱动类里有静态代码块，**初始化时把自己注册进 DriverManager**：

```java
public class Driver extends NonRegisteringDriver {
    static {
        DriverManager.registerDriver(new Driver());   // 就是这一句
    }
}
```

## 五、类加载相关的坑

| 现象 | 原因 |
| --- | --- |
| `ClassNotFoundException` | **显式**加载（`forName` / `loadClass`）时找不到 class 文件：jar 没引入、路径写错、类名拼错 |
| `NoClassDefFoundError` | **隐式**加载失败：编译时有、运行时没了；或者静态初始化块抛异常导致类初始化失败（版本冲突最常见） |
| `ClassCastException: cannot be cast` | 同一个类被**两个不同的 ClassLoader** 加载了，产生两个 Class 对象，互相不认 |
| 静态变量值"不对" | 类被不同加载器加载了两次，各有一份静态变量 |

> 一句话总结：**类加载器 + 类全限定名 = 唯一确定一个类**。加载器不同，同一个类也是"两个类"。

---

# 反射

## 一、反射是什么

正常写代码是"**编译时**就知道要 new 哪个类、调哪个方法"：

```java
Bean b = new Bean();
b.say();
```

反射反过来：**编译时不知道，运行时才去查**。程序跑起来之后，还能动态地拿到一个类的构造器、字段、方法、注解，并且创建对象、赋值、调用。

可以理解为：**运行时给类"照镜子"**，把类的结构信息（`Class` 对象）拿出来看。

为了方便后面演示，先准备一个测试用的类：

```java
public class Bean {
    private String name = "默认名字";
    private int age = 18;

    public Bean() {
        System.out.println("  [Bean 无参构造执行]");
    }

    public Bean(String name, int age) {
        System.out.println("  [Bean 有参构造执行]");
        this.name = name;
        this.age = age;
    }

    public void say() {
        System.out.println("  我是 " + name + "，今年 " + age);
    }

    private void secret(String word) {
        System.out.println("  [私有方法被调用] 参数：" + word + "，name=" + name);
    }
}
```

## 二、拿 Class 对象的三种方式

```java
Class<?> c1 = Bean.class;              // ① 类名.class
Bean bean = new Bean();
Class<?> c2 = bean.getClass();         // ② 对象.getClass()
Class<?> c3 = Class.forName("Bean");   // ③ Class.forName("全类名")，最常用
System.out.println(c1 == c2 && c2 == c3);   // true：同一个类只有一个 Class 对象
```

实测结果：`三种方式拿到的是同一个对象：true`

> 第三种最灵活（类名可以是配置文件/注解里读出来的字符串），框架基本都用它。

## 三、反射造对象

```java
Constructor<?> ctor = Bean.class.getDeclaredConstructor(String.class, int.class);
Bean b = (Bean) ctor.newInstance("小明", 20);
b.say();
```

实测输出：

```
[Bean 有参构造执行]
我是 小明，今年 20
```

几个方法要分清：

| 方法 | 拿到什么 |
| --- | --- |
| `getConstructor(...)` | **public** 构造器 |
| `getDeclaredConstructor(...)` | **本类声明的**构造器（包括 private） |
| `getConstructors()` | 所有 public 构造器 |
| `getDeclaredConstructors()` | 本类所有构造器（含 private） |

## 四、反射读写字段、调用方法

```java
// 改私有字段
Field nameField = Bean.class.getDeclaredField("name");
nameField.setAccessible(true);          // 关键：关掉访问检查，私有也能碰
System.out.println(nameField.get(b));   // 读
nameField.set(b, "被反射改过的名字");      // 改

// 调私有方法
Method secret = Bean.class.getDeclaredMethod("secret", String.class);
secret.setAccessible(true);
secret.invoke(b, "偷偷执行");
```

实测输出：

```
原来 name = 小明
我是 被反射改过的名字，今年 20
[私有方法被调用] 参数：偷偷执行，name=被反射改过的名字
```

`setAccessible(true)` 是反射的"万能钥匙"：跳过 private/protected 检查。JDK 9+ 模块化之后，**跨模块**反射别人的私有成员会被拦，需要启动参数 `--add-opens` 才放行。

## 五、反射能干什么（框架的地基）

你现在写的每行 `new`，框架里基本都是反射做的：

| 框架/技术 | 用反射干什么 |
| --- | --- |
| **Spring IOC** | 扫描注解 → 反射创建 Bean → 反射注入字段 |
| **MyBatis** | 接口没有实现类，用**动态代理** + 反射调 Mapper 方法、给对象赋值 |
| **JUnit** | 反射扫描 `@Test` 方法并调用 |
| **注解解析** | 注解只是"标记"，必须靠反射在运行时读出来才有用 |
| **JSON 序列化**（Jackson） | 反射读字段名和值，拼成 JSON |
| **JDBC** | `Class.forName` 加载驱动 + 反射创建连接 |

## 六、反射的代价

### 1. 性能

我写了个简单基准（JDK 25，循环 500 万次空方法调用）：

```java
public void target() { }   // 空方法

Method m = ReflectBench.class.getMethod("target");
m.invoke(obj);             // 对比 obj.target()
```

实测数据（跑几次会有波动，看数量级）：

| 调用方式 | 耗时 | 相对直接调用 |
| --- | --- | --- |
| 直接 `obj.target()` | 3.5 ms | 1 倍 |
| `m.invoke(obj)` | 35.0 ms | **约 10 倍** |
| `m.setAccessible(true)` 后 `invoke` | 24.2 ms | 约 7 倍 |
| 每次重新 `getMethod` 再调用（20 万次） | 23.9 ms | 单次约 120 ns，比缓存还慢十几倍 |

慢在哪：

- 每次调用都要**检查访问权限**
- 参数要**装箱成 Object[]**
- JVM **很难内联**，JIT 优化不了
- `getMethod` 本身要遍历方法表（所以一定要缓存）

**优化建议**：

```java
// ① Method/Constructor 缓存起来，别在循环里反复 getMethod
private static final Method TARGET = Bean.class.getMethod("target");

// ② 能 setAccessible(true) 就设，少一次权限检查
TARGET.setAccessible(true);

// ③ 追求极致性能用 MethodHandle 或 LambdaMetafactory（Spring 就这么干）
```

### 2. 破坏封装

反射能绕过 private，所以能**打破单例**：

```java
public class SingletonBreakDemo {
    private static final SingletonBreakDemo INSTANCE = new SingletonBreakDemo();
    private SingletonBreakDemo() { System.out.println("私有构造器被调用了"); }
    public static SingletonBreakDemo getInstance() { return INSTANCE; }

    public static void main(String[] args) throws Exception {
        SingletonBreakDemo s1 = SingletonBreakDemo.getInstance();
        Constructor<SingletonBreakDemo> ctor =
                SingletonBreakDemo.class.getDeclaredConstructor();
        ctor.setAccessible(true);
        SingletonBreakDemo s2 = ctor.newInstance();
        System.out.println("  s1 == s2 ? " + (s1 == s2));
    }
}
```

实测输出：

```
私有构造器被调用了
私有构造器被调用了
s1 == s2 ? false   ← 单例被破了
```

所以真正的单例要加**枚举**或者构造器里判断（第二次 new 就抛异常）。

### 3. 反射 + 泛型擦除

```java
System.out.println(new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass());  // true
```

泛型在运行时被擦除了，`List<String>` 和 `List<Integer>` 运行时就是同一个 `ArrayList` 类。所以反射能往 `List<String>` 里塞 `Integer` —— 知道有这回事就行，正常别这么干。

---

# 本章小结

## 一、一张表回顾

| 主题 | 一句话记住 | 关键点 |
| --- | --- | --- |
| 网络三要素 | IP 找电脑、端口找程序、协议定规矩 | 127.0.0.1 = 本机；端口 0~65535 |
| 网络分层 | OSI 七层 / TCP-IP 四层 | 应用层协议基于 TCP/UDP |
| DNS | 域名换 IP 的电话簿 | hosts 可本地劫持；`ipconfig /flushdns` |
| UDP | 像寄明信片：快、不保证到 | 64KB 上限；先开接收端 |
| TCP | 像打电话：三次握手、可靠、字节流 | 四次挥手；粘包要自己划边界 |
| HTTP/HTTPS | 明文 80 / 加密 443 | 报文 = 行+头+空行+体；无状态靠 Cookie |
| 类加载 | 加载→链接→初始化 | 准备阶段赋零值；`forName` 会初始化 |
| 双亲委派 | 先问爸爸，不行自己上 | 防篡改核心类；SPI/Tomcat 会打破 |
| 反射 | 运行时照镜子，动态操作类 | 三种拿 Class；`setAccessible` 破封装；慢，要缓存 |

## 二、自测题（先自己回答，再点开对答案）

> [!question]- 1. TCP 为什么是三次握手，两次不行吗？
> 两次不够。网络里可能飘着"过期的旧连接请求"，服务端收到就以为连上了，白白等一个不会来的客户端。三次能让双方都确认"收发都正常"并同步序列号。

> [!question]- 2. 为什么断开要四次挥手？
> TCP 是全双工的，两个方向要各自关闭。一方发 FIN 只是说"我不发了"，另一方可能还有数据要发，所以先 ACK，等自己发完了再补一个 FIN。

> [!question]- 3. UDP 和 TCP 分别适合什么场景？
> 要可靠、不能丢的用 TCP（网页、支付、文件）；要快、能容忍丢包用 UDP（视频、语音、游戏、DNS）。

> [!question]- 4. 什么是粘包，怎么解决？
> TCP 是字节流没有边界，接收方可能一次读到多条消息或半条消息。解决：固定长度、分隔符、长度前缀。

> [!question]- 5. HTTP 和 HTTPS 的区别？
> HTTPS 在 HTTP 和 TCP 之间加了 TLS：非对称加密换密钥、对称加密传数据、证书验证身份，防窃听、防篡改、防冒充。

> [!question]- 6. 类加载的过程分几步？准备阶段做了什么？
> 加载 → 链接（验证、准备、解析）→ 初始化。准备阶段给静态变量分配内存并赋**零值**，真正的赋值在初始化阶段。

> [!question]- 7. 双亲委派是什么？好处？
> 加载类时先交给父加载器，父加载不了才自己加载。好处：防止核心类被篡改（安全）、避免重复加载。

> [!question]- 8. Class.forName 和 ClassLoader.loadClass 的区别？
> `forName` 默认会初始化（执行静态代码块），`loadClass` 只加载不初始化。JDBC 驱动就是靠 `forName` 触发静态块注册自己。

> [!question]- 9. 为什么反射慢？怎么优化？
> 访问检查、参数装箱、JIT 难以内联。优化：缓存 `Method`、`setAccessible(true)`、用 `MethodHandle`，或者干脆别用反射。

> [!question]- 10. 反射有哪些应用场景？
> Spring IOC 创建/注入 Bean、MyBatis 动态代理、JUnit 跑测试方法、注解解析、JSON 序列化、JDBC 加载驱动。

---

## 三、下一步可以往哪深挖

- **Netty**：把 NIO、粘包、编解码、心跳都封装好了，写高性能网络服务用它
- **NIO / Selector**：一个线程处理多个连接（阻塞 IO 一个连接一个线程太浪费）
- **JVM 内存模型 + GC**：类加载之后就是对象在堆里怎么活怎么死
- **动态代理**：反射的进阶用法，Spring AOP 的核心

