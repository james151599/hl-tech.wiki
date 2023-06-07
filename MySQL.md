# MySQL相关
1. [InnerDb存储引擎](#InnerDb存储引擎)
2. [索引相关](#索引相关)

### InnerDb存储引擎
<img src="https://user-images.githubusercontent.com/46298170/243625108-9c36754a-95ae-4472-9b76-9185b8fd1946.png" width="70%" height="70%"/>

与磁盘交互的最小单位是页默认16K，通过上下页指针串联成双向链表，通过类型判断是数据页还是索引页<br>
行记录之间通过next_record串联成单向链表，在页中按id排序并分组，通过record_type表示该记录是数据还是索引<br>
取出每组中最大的id存储到页目录，用二分法查找到组再遍历组内的每个记录<br>
前一个数据页存储记录id的最大值小于后一个数据页存储记录id的最小值<br>
将每个数据页中最小的id和页号拿出来，单独放到另一个数据页中

### 索引相关
聚簇索引的叶子节点存的是所有列的值，非聚簇索引的叶子节点只存了索引列的值和主键id<br>
聚簇索引的数据是按照id排序，非聚簇索引的数据是按照索引列排序<br>
聚簇索引的非叶子节点存的是主键id和页号，非聚簇索引的非叶子节点存的是索引列、主键id和页号<br>
覆盖索引是指直接查到了需要的列不用再回表
<img src="https://user-images.githubusercontent.com/46298170/243626402-208d9cdc-58f8-4686-bf03-7820310253c7.jpg" width="75%" height="75%"/><br>
<img src="https://user-images.githubusercontent.com/46298170/243626438-d03a4cbf-9666-47c9-ada6-d343c6c8b4e4.jpg" width="75%" height="75%"/>

如果是非唯一索引会顺着链表遍历到多个记录<br>
最左前缀匹配：先按照左边的key进行排序，左边的key相同时再依次按照右边的key排序。要求查询语句的where条件中包含最左边的索引的值<br>
索引跳跃扫描：支持不符合组合索引最左前缀匹配条件下的SQL依然能够使用组合索引

<img src="https://user-images.githubusercontent.com/46298170/243627847-100a6699-b3c7-4d49-98f6-5b06eb7c4e5c.png" width="70%" height="70%"/>

索引建立原则：
单个表索引数量不宜过多，每个索引都对应一颗B+树
经常出现在where后的字段应该建立索引
选择区分度高的字段做索引
order by、group by后字段可建立索引，最左前缀匹配规则
频繁更新的字段不宜建索引，会频繁挪动索引列在索引页中的位置
