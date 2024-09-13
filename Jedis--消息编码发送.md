
实现 接收和发送字节消息之前 ，都要进行编码和解码

```
publicstaticvoidsendCommand(finalRedisOutputStreamos,CommandArgumentsargs){
try{
//消息字节流的前缀分割后接参数个数
os.write(ASTERISK_BYTE);
//该消息的参数个数
os.writeIntCrLf(args.size());
//遍历参数
for(Rawablearg:args){
//批量回复的字符分割后接该参数的字节个数
os.write(DOLLAR_BYTE);
finalbyte[]bin=arg.getRaw();
os.writeIntCrLf(bin.length);
//将字节消息通过\r\nbin方式拼接起来
os.write(bin);
//\r\n追加到字节消息末尾
os.writeCrLf();
}
}catch(IOExceptione){
thrownewJedisConnectionException(e);
}
}
```