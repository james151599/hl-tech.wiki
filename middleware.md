# 中间件相关
1. [Redis](#Redis)
2. [RabbitMQ](#RabbitMQ)
3. [MySQL](#MySQL)

### Redis
RDB采用二进制 + 数据压缩的方式写磁盘，AOF记录的是每一次写命令<br>
<img src="https://user-images.githubusercontent.com/46298170/241866213-fe7f5d10-f9d4-43c8-8a38-dd3634cbccec.png" width="70%" height="70%"/><br>
客户端分片：<br>
<img src="https://user-images.githubusercontent.com/46298170/241872452-1488434a-2d6d-4d57-b64d-4ef8f9762714.jpg" width="70%" height="70%"/><br>
服务端分片：<br>
<img src="https://user-images.githubusercontent.com/46298170/241872488-56a57e80-9639-4619-b1d4-8d7c546d6d0c.jpg" width="70%" height="70%"/>
