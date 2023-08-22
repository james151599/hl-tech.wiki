# 网络相关
1. [http](#http)
2. [https](#https)

### http
TCP的三个特点：面向连接，可靠，基于字节流<br>
TCP是传输层的协议，基于TCP造出来的HTTP和各类RPC协议定义了不同消息格式的应用层协议<br>
RPC本质上不算是协议而是一种调用方式，用于内部集群的微服务之间通讯，比HTTP出现更早且比HTTP1.1性能更好

### https
TLS：Transport Layer Security<br>
链路层(MAC)传输的单位是帧(frame)，IP层传输的单位是包(packet)，TCP层传输的单位是段(segment)，HTTP层传输单位是消息或者说报文也可以说是数据包<br>
密钥长度是位bit，如长度128就是16字节的二进制串<br>
对称加密：AES(Advanced Encryption Standard)，分组加密：将要加密的报文处理为 K 比特的分组，每个分组通过一对一的映射表进行加密<br>
非对称加密：RSA 公钥和私钥都可以用来加密解密，公钥加密的密文只能用私钥解密，反之亦然<br>
<img src="https://user-images.githubusercontent.com/46298170/247023322-5bd38ccf-776b-4074-bec5-60cbc769897d.jpg" width="80%" height="80%"/><br>
<img src="https://user-images.githubusercontent.com/46298170/247035517-cf684b23-00ca-407f-8142-cc9942e62fd7.jpg" width="80%" height="80%"/>