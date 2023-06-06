# 中间件相关
1. [Redis](#Redis)
2. [RabbitMQ](#RabbitMQ)
3. [MySQL](#MySQL)

### Redis
I/O多路复用和键值对读写是单线程，持久化、异步删除、集群数据同步等是多线程<br>
AOF是写后日志由主线程处理<br>
AOF记录的是每一次执行成功的写命令(同步写回，每秒写回，操作系统控制的写回)<br>
RDB采用二进制 + 数据压缩的方式写磁盘，异步bgsave方式<br>
fork的作用是复制一个与当前进程一样的子进程，所有数据(变量，环境变量，程序计数器等)数值都和原进程一致

<img src="https://user-images.githubusercontent.com/46298170/241866213-fe7f5d10-f9d4-43c8-8a38-dd3634cbccec.png" width="70%" height="70%"/><br>
客户端分片：<br>
<img src="https://user-images.githubusercontent.com/46298170/241872452-1488434a-2d6d-4d57-b64d-4ef8f9762714.jpg" width="70%" height="70%"/><br>
服务端分片：<br>
<img src="https://user-images.githubusercontent.com/46298170/241872488-56a57e80-9639-4619-b1d4-8d7c546d6d0c.jpg" width="70%" height="70%"/>

key名设计 业务名:表名:id<br>
value设计 string类型控制在10KB以内，hash、list、set、zset元素个数不要超过5000<br>
控制key的生命周期设置过期时间，不过期的数据重点关注idletime<br>
hgetall，lrange，smembers，zrange，sinter不要过多地使用要明确N的值，遍历可以使用hscan、sscan、zscan代替<br>
禁止线上使用keys，flushall，flushdb等<br>
使用批量操作提高效率如mget、mset
