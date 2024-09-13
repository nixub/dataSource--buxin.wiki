



2023年4月20日
23:06

客户端输入 一个SQL 字符串 

SQL被解析 

怎么做预处理（预处理的思想）
首先 他要在实际操作数据库之前，
服务接收到这个命令后，
把SQL 语句


数据库 要先启动起来


此处取 h2 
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


此时 客户端 携带 地址，端口号，账户密码 。
有一个奇怪的问题，同时起两个shell端，但是是只有一个会触发debug

这一步都差不多 ，有两种方式操作数据库 
一种是通过本地的shell 端，自接输入命令
Shell 启动，会通过参数args 传入 URL，和用户信息和密码。通过一个shell对象执行runtool ，该方法会把参数依次按规则解析出来，如果URL参数非空，就建立connection，并创建statement对象，该对象可以SQL注入 。如果SQL 非空，就执行方法promptloop(); 该方法叫提示循环 while true 实现（就是你在终端看到的 >sql 这些）
这里会有一个历史列表来存储命令，上限20条。（貌似按队列在删除）。并且system.in 接收键盘输入流，

SQL 写好，确定 ，被执行器excute接收处理，



另一种是客户端直连 ，这个信息通过tcp 传输 ，是否定义了协议，只要客户端实现协议，就能解析出接收的数据 ，并发送 编码后的数据。




Page 数据结构，数据存储的地方。有root ，node ，leaf  节点。关键是怎么测 数据怎么存到叶子节点的。
，数据超过叶子的容量如何分裂。

Page 属于chunk 块。

这个数据库设计，底层貌似很了解物理存储的特性，比如page 页大小4k


对比  MySQL 数据库的innodb  引擎，page 是他的最基本的结构，也是磁盘最小的单位。Linux 默认的page就是4K,当要把数据写入文件的时候，会现在内存里，然后将对应的pagecache 整个刷到磁盘。
InnoDB 逻辑存储单元主要分为表空间、段、区和页。层级关系为 tablespace -> segment -> extent (64 个 page，1M) -> page。（非常经典的图）

来自 <https://zhuanlan.zhihu.com/p/334684710> 













文件的结构
H   “H：2”代表 H2 数据库
块（block）    最新（不必是最新的）数据块(chunks)的起始块（block）号
块大小（blockSize）  文件块的块大小；当前始终为十六进制1000，即十进制4096，以匹配现代硬盘的磁盘扇区长度。
数据块（chunk）  数据块id，通常与版本号相同；但是，数据块id可能会回滚到0，而版本不会。
created 创建文件时距1970年以来的毫秒数
format  文件格式版本（当前为1）
version 文件版本
fletcher    校验和

来自 <https://zhuanlan.zhihu.com/p/613762268> 


File
[ file header 1 ] [ file header 2 ] [ chunk ] [ chunk ] ... [ chunk ]

来自 <https://zhuanlan.zhihu.com/p/613762268> 


2个 Storehead 
H:2,block:2,blockSize:1000,chunk:7,created:1441235ef73,format:1,version:7,fletcher:3044e6cc

来自 <https://zhuanlan.zhihu.com/p/613762268> 


若干 chunk 数据块 
数据块由 block组成机构如
[ header ] [ page ] [ page ] ... [ page ] [ footer ]

来自 <https://zhuanlan.zhihu.com/p/613762268> 
chunk header
chunk:1,block:2,len:1,map:6,max:1c0,next:3,pages:2,root:4000004f8c,time:1fc,version:1
chunk footer
chunk:1,block:2,version:1,fletcher:aed9a4f6

来自 <https://zhuanlan.zhihu.com/p/613762268> 

chunk   chunk的ID
block   chunk的第一个block的编号（乘以block大小可以得到文件中的位置）
len chunk包含的页面 (page)数
map 最新map的ID，每次创建新map时递增
max chunk中页面(page)的最大数量
pages   chunk中页面(page)的数量
next    下一个chunk的ID
root    元数据根页面(page)的位置
time    chunk被写入的时间，从文件创建后的毫秒数开始计算
version chunk的版本号


来自 <https://zhuanlan.zhihu.com/p/613762268> 

页面格式(Page Format)
每个Map都是一棵B树，Map数据存储在（B树）页面中。页面(page)分为叶子页面和内部节点页面。叶子页面包含Map的键值对，而内部节点只包含键和指向叶子页面的指针。树的根节点可以是叶子页面或内部节点。不同于文件头，数据块 header和 foot 的数据，页面数据是存储为字节数组的，其中包含长整型（8个字节）、整型（4个字节）、短整型（2个字节）和可变大小的整型和长整型（1到5/10个字节）。
页面格式的参数


length  页面的字节数
checksum    计算方法为 chunk id 异或 page 在 chunk 中的偏移量 offset 异或 page 大小。
mapId   该页面所属 map 的 ID
len 该页面中 key 的数量。
type (byte) 页面的类型。叶节点：0。内部节点：1。
children    子节点位置 (long 类型数组；仅仅是内部节点)
childCounts Child 页面的数量
keys    （字节数组）数组存储了该节点的所有键，类型取决于数据类型
values  （字节数组）（仅适用于叶子节点）存储了该节点的所有值，类型取决于数据类型

来自 <https://zhuanlan.zhihu.com/p/613762268> 






数据库的几个元素

客户端 和服务端 ，负责双方建立连接 ，协议体的编解码 ，接收发消息 。涉及io模型（bio，nio,aio） ，内存（进制转换，压缩数据在内存中占用的字节），协议（保证接收信息的双方，不会拆包粘包）

实现jdbc 规范 ，用户通过jdbc接口规范 就可以连所有类型的数据库

实现SQL 规范 ，这样符合SQl规范的语句都能被执行。 这里要在服务端做好解析器，

mvcc：因为数据源只有一个，当有多个连接操作数据库是，保证数据的一致性就要对锁进行优化设计

索引：数据多 ，为了快速找到 数据所在的页 ，就有各种索引优化。索引也是数据，不过存的是位置和元数据的关系。(此处要对算法结构很了解)

事务的实现：关系型数据库，要保证ciad 。 失败回滚，定义事务的隔离级别。

面向对象的思想： 将数据库的层级用对象描绘出来 ，database ,schema,table,row








privatelonginsertRows(){
session.getUser().checkTableRight(table,Right.INSERT);
setCurrentRowNumber(0);
table.fire(session,Trigger.INSERT,true);
rowNumber=0;
intlistSize=valuesExpressionList.size();
if(listSize>0){
intcolumnLen=columns.length;
for(intx=0;x<listSize;x++){
RownewRow=table.getTemplateRow();//newRow的长度是全表字段的个数，会>=columns的长度
//expr就是传来的数据数组---表达式是查询中的操作、值或函数。
Expression[]expr=valuesExpressionList.get(x);
setCurrentRowNumber(x+1);
for(inti=0;i<columnLen;i++){
Columnc=columns[i];
intindex=c.getColumnId();//从0开始
Expressione=expr[i];
if(e!=ValueExpression.DEFAULT){
try{
newRow.setValue(index,e.getValue(session));
}catch(DbExceptionex){
throwsetRow(ex,x,getSimpleSQL(expr));
}
}
}
rowNumber++;
table.convertInsertRow(session,newRow,overridingSystem);
if(deltaChangeCollectionMode==ResultOption.NEW){
deltaChangeCollector.addRow(newRow.getValueList().clone());
}
if(!table.fireBeforeRow(session,null,newRow)){//INSTEADOF触发器会返回true
//直到事务commit或rollback时才解琐，见org.h2.engine.Session.unlockAll()
table.lock(session,true,false);
try{
table.addRow(session,newRow);
}catch(DbExceptionde){
if(handleOnDuplicate(de,null)){
//MySQLreturns2forupdatedrow
//TODO:detectno-opchange
rowNumber++;
}else{
//INSERTIGNOREcase
rowNumber--;
}
continue;
}
DataChangeDeltaTable.collectInsertedFinalRow(session,table,deltaChangeCollector,
deltaChangeCollectionMode,newRow);
table.fireAfterRow(session,null,newRow,false);
}else{
DataChangeDeltaTable.collectInsertedFinalRow(session,table,deltaChangeCollector,
deltaChangeCollectionMode,newRow);
}
}
}else{
table.lock(session,true,false);
//这种方式主要是避免循环两次，因为query内部己循环一次了，得到记录后像else中的非insertFromSelect一样，还要循环一次
if(insertFromSelect){
query.query(0,this);//每遍历一行会回调下面的addRow方法
}else{
ResultInterfacerows=query.query(0);
while(rows.next()){
Value[]r=rows.currentRow();
try{
addRow(r);
}catch(DbExceptionde){
if(handleOnDuplicate(de,r)){
//MySQLreturns2forupdatedrow
//TODO:detectno-opchange
rowNumber++;
}else{
//INSERTIGNOREcase
rowNumber--;
}
}
}
rows.close();
}
}
table.fire(session,Trigger.INSERT,false);
returnrowNumber;
}

为什么要close
因为 加载建立连接时，创建了socket，服务器建立一个线程来监听他。
并且这个是基于tcp 的长链接，3次握手 ，4次挥手。

Pageleaf  节点对象

id: 646529135
pos: e000001d692
chunk: 38
chunk.35:chunk:35,block:4,len:1,liveMax:0,livePages:0,map:1e,max:c00,pages:2,root:d400000f6d8,time:8af3ef6c,unused:8afa68d8,unusedAtVersion:36,version:35,toc:a9b,occupancy:03 chunk.36:chunk:36,block:2,len:1,liveMax:0,livePages:0,map:1e,max:920,next:3,pages:4,root:d800001d690,time:8af45695,unused:8d05a095,unusedAtVersion:37,version:36,toc:91c,occupancy:0f chunk.37:chunk:37,block:3,len:1,liveMax:400,livePages:1,map:20,max:700,next:4,pages:2,root:dc00000f6d2,time:8afa68d8,unusedAtVersion:37,version:37,toc:654,occupancy:02 meta.id:1 root.1:dc000002c94 root.2:e0000002c94 root.5:e0000011912 root.d:e000001d2c0
