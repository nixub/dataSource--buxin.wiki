MySQL 解包协议
```
/*eventType*/1+/*hostName*/(4+hostNameAsBytes.length)++/*db*/(4+dbAsBytes.length)+/*connectionId*/8
+/*statementId*/4+/*resultSetId*/4+/*eventCreationTime*/8+/*eventDuration*/8
+/*durationUnits*/(4+durationUnitsAsBytes.length)+/*eventCreationPointDesc*/(4+eventCreationAsBytes.length)
+/*message*/(4+messageAsBytes.length);
 MySQL 协议的格式

publicstaticProfilerEvent unpack(byte[]buf){
intpos=0;

byteeventType=buf[pos++];

byte[]host=readBytes(buf,pos);
pos+=4+host.length;

byte[]db=readBytes(buf,pos);
pos+=4+db.length;

longconnectionId=readLong(buf,pos);
pos+=8;
intstatementId=readInt(buf,pos);
pos+=4;
intresultSetId=readInt(buf,pos);
pos+=4;
longeventCreationTime=readLong(buf,pos);
pos+=8;
longeventDuration=readLong(buf,pos);
pos+=8;

byte[]eventDurationUnits=readBytes(buf,pos);
pos+=4+eventDurationUnits.length;

byte[]eventCreationAsBytes=readBytes(buf,pos);
pos+=4+eventCreationAsBytes.length;

byte[]message=readBytes(buf,pos);
pos+=4+message.length;

//TODOcharset?
returnnewProfilerEventImpl(eventType,StringUtils.toString(host,"ISO8859_1"),StringUtils.toString(db,"ISO8859_1"),connectionId,statementId,
resultSetId,eventCreationTime,eventDuration,StringUtils.toString(eventDurationUnits,"ISO8859_1"),
StringUtils.toString(eventCreationAsBytes,"ISO8859_1"),StringUtils.toString(message,"ISO8859_1"));
}
```
MySQL 装包协议，协议是编解码是编解码规范 ，双方都按这个规则解析收到的字节码消息
```
publicbyte[]pack(){

//TODOcharset(Bug#41172?)
byte[]hostNameAsBytes=StringUtils.getBytes(this.hostName,"ISO8859_1");
byte[]dbAsBytes=StringUtils.getBytes(this.database,"ISO8859_1");
byte[]durationUnitsAsBytes=StringUtils.getBytes(this.durationUnits,"ISO8859_1");
byte[]eventCreationAsBytes=StringUtils.getBytes(this.eventCreationPointDesc,"ISO8859_1");
byte[]messageAsBytes=StringUtils.getBytes(this.message,"ISO8859_1");

intlen=/*eventType*/1+/*hostName*/(4+hostNameAsBytes.length)++/*db*/(4+dbAsBytes.length)+/*connectionId*/8
+/*statementId*/4+/*resultSetId*/4+/*eventCreationTime*/8+/*eventDuration*/8
+/*durationUnits*/(4+durationUnitsAsBytes.length)+/*eventCreationPointDesc*/(4+eventCreationAsBytes.length)
+/*message*/(4+messageAsBytes.length);

byte[]buf=newbyte[len];
intpos=0;
buf[pos++]=this.eventType;
pos=writeBytes(hostNameAsBytes,buf,pos);
pos=writeBytes(dbAsBytes,buf,pos);
pos=writeLong(this.connectionId,buf,pos);
pos=writeInt(this.statementId,buf,pos);
pos=writeInt(this.resultSetId,buf,pos);
pos=writeLong(this.eventCreationTime,buf,pos);
pos=writeLong(this.eventDuration,buf,pos);
pos=writeBytes(durationUnitsAsBytes,buf,pos);
pos=writeBytes(eventCreationAsBytes,buf,pos);
pos=writeBytes(messageAsBytes,buf,pos);

returnbuf;
}
```
