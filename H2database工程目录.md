H2database工程目录

2023年4月17日
21:52

只要是涉及到存储，就一定会有索引

而索引的策略算法用的好不好，就决定了软件性能，也就是上下限，everything  的索引策略不错


基于Java做的数据库 h2database

研究他的索引
算法

H2database  和Es  里面都使用了Lucene 的jar 包，此jar 包用来做索引与搜索，内置许多算法。Lucene 只是一个库，这些内置Lucene 的数据库 隐藏了他的复杂性。

研究一下他的Lucene 的jar 包

启发 ，提供api  接口 就可以跨语言使用，只要应用能接收到传过来的命令，通过应用去执行逻辑，把得到的数据 解析为二进制， 二进制的数据只要其它语言的使用的解析协议一致，就都可以接收到并使用。
实现一套接口，并适配其它语言

基于lucene，隐藏复杂性，提供简单易用的restful api接口、java api接口（还有其他语言的api接口）

来自 <https://juejin.cn/post/6898666415834791944> 





研究h2的触发器的策略

H2的全文索引实现  src/main/org/h2/fulltext

里面一些数据结构使用的是java jdk  的hashmap 数据结构 ，如果是专门为数据库设计的keyvalue 数据结构
会性能高一点 ，再就是他说java语言开发的，比起更贴近机器语言的c++，性能也差一点

先弄懂目录结构，观察执行流程 ，选择自己感兴趣的功能去研究实现；
src/main/org/h2/api         包含用于用户定义扩展的接口，例如触发器和用户定义的聚合函数
    
    
    
    
    
    
    

                                  
src/main/org/h2/bnf                                       BNF（Backus-Naur 形式）解析器和工具的实现。

src/main/org/h2/constraint                        数据库约束，例如检查约束、唯一约束和引用约束
src/main/org/h2/engine   包含数据库的高级类和不适合另一个子包的类。

src/main/org/h2/command  ，                该包包含准备好的 SQL 语句的解析器和基类。
src/main/org/h2/expression                          表达式包括数学运算、简单值等。
src/main/org/h2/fulltext                       本机全文搜索实现，以及 Lucene 全文搜索实现的包装器

src/main/org/h2/index  各种表索引实现，以及在索引中导航的游标。

src/main/org/h2/jdbc/meta    JDBC 数据库元数据 API 的实现（包 java.sql）。

src/main/org/h2/jdbc    JDBC 数据库 API 的实现（包 java.sql）。
src/main/org/h2/jdbc x扩展的 JDBC API（包 javax.sql）的实现。
src/main/org/h2/message  跟踪（日志记录工具）和错误消息工具。
src/main/org/h2/mode  用于与其他数据库（例如 MySQL）兼容的实用程序类。
src/main/org/h2/mvstore  树图的持久存储。
src/main/org/h2/result 行和内部结果集的实现。
src/main/org/h2/schema 模式实现和存储在模式中的对象（例如，序列和常量）
src/main/org/h2/security 安全类，例如加密和加密安全哈希算法。
src/main/org/h2/server  远程服务器的实现

src/main/org/h2/store 存储抽象，例如带有缓存的文件，或将值转换为字节数组的类，反之亦然。所有文件的数据怎么存储的

src/main/org/h2/store/fs/async  该文件系统将文件存储在磁盘上并使用
src/main/org/h2/store/fs/mem 该文件系统将文件完全保存在内存中。有一个选项可以压缩文件块以节省内存。

src/main/org/h2/store/fs/niomapped 该文件系统将文件存储在磁盘上并使用 java.nio 访问这些文件。此类使用内存映射文件。

src/main/org/h2/store/fs/niomem 该文件系统将文件完全保存在 off-java-heap 内存中。有一个选项可以压缩文件块以节省内存。

src/main/org/h2/store/fs/rec 记录所有写操作并可以重新播放它们的文件系统
src/main/org/h2/store/fs/split 可以将文件拆分为多个较小文件的文件系统（对于 FAT32 是必需的，因为它只支持最大 2 GB 的文件）。

src/main/org/h2/table 与表和表元数据相关的类。

src/main/org/h2/tools 各种工具。 大多数工具都是命令行驱动的，但不是全部（例如 CSV 工具）。

src/main/org/h2/value  数据类型和值实现。












Es 是什么语言编写的
他的索引设计是什么样的

