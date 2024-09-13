



2023年4月20日
23:06

### 客户端输入 一个SQL 字符串 

### SQL被解析 

怎么做预处理（预处理的思想）
首先 他要在实际操作数据库之前，
服务接收到这个命令后，
把SQL 语句


### 数据库 服务以启动起来
此处取 h2  来说明
Server 启动起来 ，然后通过io ，监听9092端口，
服务端 启动只会创建一个database 对象，构造几个最原始的表，role 表，维护用户的权限，里面有个right 类，user 表 ，存取用户信息，里面的schema 会和用户建立联系。起一个应用只会有一个database 

Table  前缀的public  代表着什么。 没指定schma  的 都放到 public中
（数据库的层级 ： database  schema  tables  ）
元数据 ，

验证通过后，会把信息，存到session （他有两个session 实现类 ，一个是localsession ,和
remotesession---autoReconnect自动重连方法的实现，，此类包含了很多连服务器的逻辑，connectServer （）
）
会话是使用长链接。


传输体是 Transfer  ，连接建立的时候会初始化他
构造Transfer ，此时开始写 int ,string  的最大最小范围，，，为什么要写？

Tcpserver

Server 类里面的runTool 方法开始构建服务器应用。开启tcp 交给service接口的实现类 tcpserver. 里面的start方法又会调用



Jdbcconnection  的initManagementDb方法


### 此时 客户端 携带 地址，端口号，账户密码 。
有一个奇怪的问题，同时起两个shell端，但是是只有一个会触发debug

这一步都差不多 ，有两种方式操作数据库 
### 一种是通过本地的shell 端，自接输入命令
Shell 启动，会通过参数args 传入 URL，和用户信息和密码。通过一个shell对象执行runtool ，该方法会把参数依次按规则解析出来，如果URL参数非空，就建立connection，并创建statement对象，该对象可以SQL注入 。如果SQL 非空，就执行方法promptloop(); 该方法叫提示循环 while true 实现（就是你在终端看到的 >sql 这些）
这里会有一个历史列表来存储命令，上限20条。（貌似按队列在删除）。并且system.in 接收键盘输入流，

SQL 写好，确定 ，被执行器excute接收处理，



### 另一种是客户端直连 ，这个信息通过tcp 传输 ，是否定义了协议，只要客户端实现协议，就能解析出接收的数据 ，并发送 编码后的数据。




### Page 数据结构，数据存储的地方。有root ，node ，leaf  节点。关键是怎么测 数据怎么存到叶子节点的。
，数据超过叶子的容量如何分裂。

Page 属于chunk 块。

这个数据库设计，底层貌似很了解物理存储的特性，比如page 页大小4k


### 对比  MySQL 数据库的innodb  引擎，page 是他的最基本的结构，也是磁盘最小的单位。Linux 默认的page就是4K,当要把数据写入文件的时候，会现在内存里，然后将对应的pagecache 整个刷到磁盘。
InnoDB 逻辑存储单元主要分为表空间、段、区和页。层级关系为 tablespace -> segment -> extent (64 个 page，1M) -> page。（非常经典的图）

来自 <https://zhuanlan.zhihu.com/p/334684710> 













