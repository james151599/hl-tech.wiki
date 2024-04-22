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
<img src="https://user-images.githubusercontent.com/46298170/247035517-cf684b23-00ca-407f-8142-cc9942e62fd7.jpg" width="80%" height="80%"/><br>
数据和鉴别密钥级联后经过摘要算法所生成的摘要有个专用名字，称为报文鉴别码MAC<br>
摘要算法的主要目的就是实现完整性，通过常见的散列函数、哈希函数实现(特殊的压缩算法，将任意长度的明文数据处理成固定长度，<br>
是独一无二的"摘要"字符串也就是该数据的指纹)单向加密算法，不能从"摘要"推导出明文<br>
数字签名：使用非对称加密的私钥加密原文的"摘要"，对方则使用非对称加密的公钥解密出"摘要"，比对解密出的"摘要"和原文"摘要"是否一致<br>
<br>
混合加密解决了对称密钥分配问题，还是会被中间人攻击<br>
A发送公钥public_A被C截获<br>
C发送公钥public_C给B用来加密对称密钥secret_B<br>
C收到B发回的对称密钥用私钥private_C解密后再用公钥public_A加密发送回A<br>
<br>
证书：证书认证机构对公钥的签名认证，确保公钥非伪造是可信的<br>
OpenSSL是著名的开源密码学工具包，是 SSL/TLS 的具体实现<br>
certmgr.msc<br>
每一个使用 HTTPS 的服务器都必须去专门的证书机构注册一个证书，证书中存储了用权威机构私钥加密的公钥。这样客户端用权威机构的公钥解密就可以得到服务器的公钥<br>