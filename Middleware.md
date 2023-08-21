# 中间件相关
1. [Redis](#Redis)
2. [RabbitMQ](#RabbitMQ)

### Redis
五种基本数据类型：
string：字符串类型，常被用来存储计数器，粉丝数等，简单的分布式锁也会用到该类型<br>
hashmap：key-value形式的，value是一个map<br>
list：列表，用作栈，队列，阻塞队列<br>
set：不重复集合，可用作点赞，收藏等<br>
zset：不重复有序集合，其中的每个元素都需要指定一个分数，根据分数对元素进行升序排序，可用作排行榜

单线程模型来处理客户端的请求执行命令，IO多路复用。持久化、异步删除、集群数据同步等是多线程提升IO读写效率<br>
AOF是在文件末尾写入每一次执行成功的写命令(同步写回，每秒写回，操作系统控制的写回)，由主线程处理，瘦身[AOF rewrite]<br>
AOF每条指令都会写入文件大，数据恢复比较慢不适合做冷备<br>
RDB采用二进制 + 数据压缩的方式写磁盘，异步bgsave方式，数据恢复速度快<br>
RDB可能会产生长时间的数据丢失，同步时如数据量很大可能影响性能<br>
Redis 4.0 以上版本才支持混合持久化
fork的作用是复制一个与当前进程一样的子进程，所有数据(变量，环境变量，程序计数器等)数值都和原进程一致

定时过期：每个设置过期时间的key都需要创建一个定时器，会占用大量CPU资源<br>
惰性过期：访问一个key时才判断该key是否已过期，可能出现大量的过期key没有再次被访问造成占内存<br>
定期过期：定期扫描一定数量的数据库的expires字典中一定数量的key，通过调整定时扫描的时间间隔和每次扫描的限定耗时来调优

缓存穿透是指在缓存中不存在每次请求都直接访问数据库(布隆过滤器，返回空对象)<br>
缓存击穿是指热点key失效时大量并发直接访问数据库(永不过期，互斥锁)<br>
缓存雪崩是指大量的key失效时请求都直接访问数据库(均匀过期，互斥锁，双层缓存)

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

### RabbitMQ
发布一条消息到交换机上时，RabbitMQ会先把消息写入持久化日志，然后才向生产者发送响应<br>
一旦从队列中消费了一条消息并做了确认，RabbitMQ会在持久化日志中移除这条消息<br>
在消费消息前如果RabbitMQ重启，服务器会自动重建交换机和队列，加载持久化日志中的消息到相应的队列或者交换机上，保证消息不会丢失

生产者发送消息给RabbitMQ，在确认的时候出现了网络波动生产者没有收到确认，生产者就会重新发送这条消息，导致RabbitMQ接收到重复消息<br>
消费者消费消息成功后，在确认的时候出现了网络波动RabbitMQ没有收到确认，RabbitMQ就会继续给消费者投递之前的消息，导致消费者接收到重复消息<br>
发送消息时让每个消息携带一个全局的唯一ID，在消费消息时先判断是否已经被消费过，保证消息消费逻辑的幂等性