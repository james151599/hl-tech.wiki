# MySQL相关
1. [InnerDb存储引擎](#InnerDb存储引擎)
2. [索引相关](#索引相关)

### InnerDb存储引擎
<img src="https://user-images.githubusercontent.com/46298170/243625108-9c36754a-95ae-4472-9b76-9185b8fd1946.png" width="70%" height="70%"/>

与磁盘交互的最小单位是页默认16K，通过上下页指针串联成双向链表，通过类型判断是索引页还是数据页<br>
行记录之间通过next_record串联成单向链表，在页中按分组方式分布在此页的最小记录和最大记录之间，通过record_type表示该记录是数据还是索引<br>
页内用二分法查询记录

### 索引相关
<img src="https://user-images.githubusercontent.com/46298170/243625108-9c36754a-95ae-4472-9b76-9185b8fd1946.png" width="70%" height="70%"/><br>
<img src="https://user-images.githubusercontent.com/46298170/243625108-9c36754a-95ae-4472-9b76-9185b8fd1946.png" width="70%" height="70%"/>

最左前缀匹配：先按照左边的key进行排序，左边的key相同时再依次按照右边的key排序。要求查询语句的where条件中包含最左边的索引的值<br>
索引跳跃扫描：支持不符合组合索引最左前缀匹配条件下的SQL依然能够使用组合索引
![MySQL聚集索引(查找id between 18 and 40)](https://github.com/james151599/hl-tech/assets/46298170/208d9cdc-58f8-4686-bf03-7820310253c7)
![MySQL非聚集索引](https://github.com/james151599/hl-tech/assets/46298170/d03a4cbf-9666-47c9-ada6-d343c6c8b4e4)
