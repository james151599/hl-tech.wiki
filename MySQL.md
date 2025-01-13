# MySQL相关
1. [基础要点](#基础要点)
2. [树结构](#树结构)
3. [存储引擎InnoDB](#存储引擎InnoDB)
4. [索引相关](#索引相关)
5. [锁相关](#锁相关)
6. [事务](#事务)
7. [好用语句](#好用语句)
8. [脚本语句](#脚本语句)
9. [配置项](#配置项)
10. [调优总结](#调优总结)

### 基础要点
UNION ALL不会合并重复的记录行<br>
DATETIME和TIMESTAMP的表现格式都是YYYY-MM-DD HH:MM:SS还可以存储秒后6位小数秒，DATETIME的日期范围更大且存储时间与时区无关<br>
DECIMAL和NUMERIC值作为字符串存储确保精度<br>
null值不参与in和not in，是先进行子查询再与外表的数据进行循环遍历，适用里表比外表小的情况(大表驱动小表)<br>
exists和not exists，是先查外表再与内表的数据进行循环遍历，适用外表比里表小的情况(小表驱动大表)<br>
<img src="https://user-images.githubusercontent.com/46298170/286454520-1b4c0929-5812-4a5f-bc77-f82635a51891.jpg" width="75%" height="75%"/><br>
left join左边用小表驱动右边大表<br>
left join on后面用and和where的区别
![image](https://github.com/james151599/hl-tech/assets/46298170/7923cf65-b060-4cbe-a8c7-6e01926405f2)<br>
对于更新或删除需要手工重写成JOIN<br>
![image](https://github.com/james151599/hl-tech/assets/46298170/3af91d12-68e3-4251-a9f1-2cec7a392f15)<br>
提前where缩小范围后再连表查询<br>
count(1)会统计值为null的行，count(列名)不会统计此列为null的行<br>
在前端数据浏览翻页，或者大数据分批导出等场景下，是可以将上一页的最大值当成参数作为查询条件的<br>
![image](https://github.com/james151599/hl-tech/assets/46298170/795a3ecd-1f22-4b34-8e79-6fb2aad80c18)<br>
查询语句执行顺序：<br>
<img src="https://user-images.githubusercontent.com/46298170/259968220-2e5482ba-d739-4bd8-ae45-c9ef25dbeb06.jpg" width="90%" height="90%"/><br>
在mysql中distinct的执行顺序高于order by，distinct产生的虚拟临时表中没有order by的字段再执行order by不起作用，order by的字段必须要在select中

binlog记录关于一个事务的具体操作内容(如执行的SQL语句)是逻辑日志，redo log记录关于每个页(Page)的更改的物理情况(如执行后的数据结果)<br>
binlog仅在事务提交前写入，在事务进行的过程中不断有redo ertry被写入到redo log<br>
binlog是追加写入，redo log是循环写入和擦除<br>
<img src="https://user-images.githubusercontent.com/46298170/260650160-6a5fb1ca-dc60-4dcf-a5b8-ba07537308a4.jpg" width="75%" height="75%"/><br>
两阶段提交就是让redo log和binlog表示事务的提交状态保持逻辑上的一致

explain ...&nbsp;&nbsp;&nbsp;查看执行计划<br>
执行计划字段：<br>
type：表示关联类型或访问类型，如ref range ALL<br>
possible_keys：显示查询可能使用哪些索引来查找，使用索引优化sql的时候比较重要<br>
key：显示实际采用哪个索引来优化对该表的访问，判断索引是否失效的时候常用<br>
rows：估算查到结果集需要扫描读取的数据行数，这个值越少越好<br>
Extra：<br>
&ensp;&ensp;&ensp;&ensp;Using index：表示使用覆盖索引不回表<br>
&ensp;&ensp;&ensp;&ensp;Using where：表示会在存储引擎检索之后再进行过滤<br>
&ensp;&ensp;&ensp;&ensp;Using temporary：表示对查询结果排序时会使用一个临时表<br>
&ensp;&ensp;&ensp;&ensp;Using intersect：表示对多个索引同时检索的结果再求并集

### 树结构
二叉树可能是链表形态，平衡二叉树调整树上的节点平衡左右子树的高度<br>
二叉树每个节点只存储一个键值(key)和数据(data)，当数据量太大二叉树的节点将会非常多，高度也会极其高，查找数据时进行多次磁盘IO效率低<br>
B树每个节点存储了更多的键值(key)和数据(data)，每个节点拥有更多的子节点，高度也会很低<br>
B+树非叶子节点不存储数据就能存储更多的键值(key)，树就会更矮更胖

### 存储引擎InnoDB
<img src="https://user-images.githubusercontent.com/46298170/243625108-9c36754a-95ae-4472-9b76-9185b8fd1946.png" width="70%" height="70%"/><br>

与磁盘交互的最小单位是页默认16K，通过上下页指针串联成双向链表，通过类型判断是数据页还是索引页<br>
行记录之间通过next_record串联成单向链表，在页中按id排序并分组，通过record_type表示该记录是数据还是索引<br>
按主键ID值从小到大构建稀疏页号目录，页内用二分法查找到组再遍历组内的每个记录<br>
前一个数据页存储记录id的最大值小于后一个数据页存储记录id的最小值<br>
将每个数据页中最小的id和页号拿出来，单独放到另一个数据页中，就像是一个多级目录一样，大目录里嵌套小目录，小目录里才是实际的数据

### 索引相关
如果索引不能覆盖查询所需列，需要扫描一条记录就回表查询一次，这个读操作是随机IO，通常会比顺序全表扫描还慢<br>
只有当索引的列顺序和ORDER BY子句的顺序完全一致，并且所有列的排序方向都一样时，才能够使用索引来对结果做排序<br>
> 创建索引注意点：<br>
> 索引应该建在查询频繁的字段<br>
> 索引的个数应该适量，每个索引都对应一颗B+树<br>
> 区分度低的字段不创建索引，如性别<br>
> 频繁更新的值不创建索引，会频繁挪动索引列在索引页中的位置<br>
> 组合索引把散列性高(区分度高)的值放在前面，满足最左前缀匹配原则<br>
> 经常使用多个条件查询时适合使用组合索引<br>
> 过长的字段使用前缀索引，通过截取字段的前面一部分内容建立索引<br>
> 多表连接的字段上建立索引提高表连接的效率<br>
> 不建议用无序的值(例如身份证、UUID )作为主键<br>
* 查询条件包含or，虽有索引合并还是可能导致索引失效<br>
* 如果字段类型是字符串，where时一定用引号括起来，否则会因为隐式类型转换，索引失效<br>
* like通配符可能导致索引失效<br>
* 组合索引，查询时的条件列不是组合索引中的第一个列，索引失效<br>
* 在索引列上使用mysql的内置函数，索引失效<br>
* 对索引列运算(如 + - * /)，索引失效<br>
* 索引字段上使用(!= <> not in)时，可能会导致索引失效<br>
* 索引字段上使用is null，is not null，可能导致索引失效<br>
* 左连接查询或者右连接查询查询关联的字段编码格式不一样，可能导致索引失效<br>
* MySQL优化器估计使用全表扫描要比使用索引快，则不使用索引<br>

聚簇索引的叶子节点存的是所有列的值，非聚簇索引的叶子节点存的是索引列的值和主键id<br>
聚簇索引的数据是按照主键id排序，非聚簇索引的数据是按照索引列的值排序<br>
聚簇索引的非叶子节点存的是主键id和页号，非聚簇索引的非叶子节点存的是索引列的值和页号<br>
覆盖索引是指直接查到了需要的列不用再回表

```sql
select * from user where id>=18 and id <40
```
<img src="https://user-images.githubusercontent.com/46298170/243626402-208d9cdc-58f8-4686-bf03-7820310253c7.jpg" width="75%" height="75%"/><br>
```sql
select * from user where luckNum=33
```
<img src="https://user-images.githubusercontent.com/46298170/260882684-a3c0d777-b845-483e-b6e6-bfa5d70cdb6c.jpg" width="75%" height="75%"/><br>
**如果是非唯一索引会顺着链表遍历到多个记录**

最左匹配原则：查询的时候只有匹配了前一个/左边的值之后才能匹配下一个<br>
创建组合索引(a1,a2,a3)相当于创建了(a1)，(a1, a2)，(a1, a2, a3)<br>
<img src="https://user-images.githubusercontent.com/46298170/260885009-12984f68-6555-4965-afa3-63aa1ad0d46b.jpg" width="70%" height="70%"/><br>
* name是有序的age是无序的，当name相等的时候age才是有序的

索引跳跃扫描：支持不符合组合索引最左前缀匹配条件下的SQL依然能够使用组合索引<br>
<img src="https://user-images.githubusercontent.com/46298170/262269561-8bc81e62-192f-48b7-bc31-fd64e865d83c.jpg" width="70%" height="70%"/><br>
<img src="https://user-images.githubusercontent.com/46298170/243627847-100a6699-b3c7-4d49-98f6-5b06eb7c4e5c.png" width="65%" height="65%"/><br>

索引条件下推优化：
```sql
select * from t_user where name like '张%' and age=10;
```
<img src="https://user-images.githubusercontent.com/46298170/262271986-e8752713-b4fb-4156-be19-413940f29725.jpg" width="75%" height="75%"/><br>

### 锁相关
按操作划分，可分为DML锁、DDL锁<br>
按锁的粒度划分，可分为表级锁、行级锁、页级锁(mysql)<br>
按锁级别划分，可分为共享锁、排他锁<br>
按加锁方式划分，可分为自动锁、显示锁<br>
按使用方式划分，可分为乐观锁、悲观锁

共享锁又称读锁，其它事务可再加共享锁读取数据但不能加排他锁修改数据，直到释放掉所有的共享锁<br>
SELECT ... LOCK IN SHARE MODE; # Mysql会对查询结果中的每行都加共享锁<br>
排他锁又称写锁，其它事务不能再加任何锁<br>
SELECT ... FOR UPDATE; # Mysql会对查询结果中的每行都加排他锁<br>
MySQL InnoDB默认行级锁，行级锁都是基于索引的，如果一条SQL语句用不到索引是不会使用行级锁的，会使用表级锁把整张表锁住<br>
意向锁是一个表级锁，判断一次就知道表中是否有数据行被锁定

### 事务
事务要满足ACID：原子性，一致性，隔离性，持久性<br>
脏读：一个事务读到另一个事务未提交的数据<br>
不可重复读：一个事务的多次相同查询返回了不同的结果，由于另一个事务在其中间修改提交了查询的数据<br>
幻读：一个事务的多次相同范围查询返回的结果集不一样，由于另一个事务在其中间插入或删除了行记录

事务在读取数据时加共享锁，事务在修改数据时加排他锁<br>
通过在写的时候加锁，可以解决脏读<br>
【事务1对数据加排他锁做修改，此时事务2不能对数据加任何锁直到事务1写完后释放】<br>
通过在读的时候加锁，可以解决不可重复读<br>
【事务1在读取瞬间对数据加共享锁读完后释放，整个过程事务2都不能对数据加排他锁做修改】<br>
通过串行化，可以解决幻读<br>
事务的隔离级别越高，并发能力也就越低

在默认的事务隔离级别下：insert into table1 select ... table2表示直接锁table1表，table2表是逐条加锁，where后面的条件要做索引避免全表扫描
select...for update加锁的情况：
主键字段：加行锁<br>
唯一索引字段：加行锁<br>
普通索引字段：加间隙锁<br>
主键范围：加多个行锁<br>
唯一索引范围，加多个行锁<br>
普通字段：加间隙锁，看着像表锁<br>
查询空数据：加间隙锁<br>
间隙锁的锁定范围是大于等于条件字段：select * from user where age=22 for update;【22~∞】

### 好用语句
![9A491B77-95DB-433d-A6F8-DD4C15D792A4](https://github.com/james151599/hl-tech/assets/46298170/e16d87b5-96f2-4464-a93f-76a1bf8d30e8)
按两列内容取交集：
```sql
select bill_sign_id,count(id) from bus_sign where airport_code='YBP' and invalid=1
and ((item_name= '服务理由' and item_value in ('机组用车', '旅客用车')) or (item_name= '服务车型' and item_value in ('商务车')))
group by bill_sign_id having count(id)>=2
```
按倒序组合三字码：
```sql
select group_concat(airport_three_code order by flight_sequence desc SEPARATOR '-') from
        shipping_information where order_id = 123456
```
查出一列不包含另一列内容：
```sql
select concat(two_code, substring(flight_number, length(flight_number) - 3, 4)) from shipping_information where flight_number not like concat('%',two_code,'%')
```
查出包含指定货物名称的订单：
```sql
select my_order.id, tmp.cn1, tmp.cn2, tmp.cargo_name, find_in_set('李子', tmp.cargo_name), locate('李子', tmp.cargo_name) from my_order inner join
(select order_id, group_concat(distinct cargo_name) cargo_name, sum(case when cargo_name ='李子' then 1 else 0 end) cn1, sum(if(cargo_name ='李子',1,0)) cn2
from my_cargo group by order_id) tmp on my_order.id = tmp.order_id
where tmp.cn1 > 0 or tmp.cn2 > 0 or find_in_set('李子', tmp.cargo_name) > 0 or locate('李子', tmp.cargo_name) > 0 or tmp.cargo_name like '%李子%'
```
查询一个表更新另一个表：
```sql
update order_additional_information oai inner join
(select sum(if(ticket_type = 2, cit.amount, 0)) airline, sum(if(ticket_type = 1, cit.amount, 0)) airport, order_id from cost_information_ticket cit group by order_id) tmp
on oai.order_id = tmp.order_id set airline_tickets_total_amount = tmp.airline, airport_tickets_total_amount = tmp.airport
where oai.airline_tickets_total_amount != tmp.airline or oai.airport_tickets_total_amount !=  tmp.airport
```
You can't specify target table 'order_association_table' for update in FROM clause<br>
不能更新和查询同一张表：
```sql
update order_association_table set waybill_number = '123456',batch_no = (select tmp.val + 1 from
(select max(batch_no) val from order_association_table where waybill_number = '123456' and deleted = 0) tmp)
where id = 777 and not exists(select tmp2.id from (select id from order_association_table
where id = 777 and waybill_number = '123456' and deleted = 0) tmp2)
```
查询重复数据：
```sql
select distinct t1.* from order_association t1, order_association t2
where t1.id != t2.id and
t1.order_id = t2.order_id and t1.order_no =t2.order_no and t1.airline_waybill_number = t2.airline_waybill_number and t1.airport_waybill_number = t2.airport_waybill_number

select type_name, count(id) from goods_type group by type_name having count(id) > 1
```
把查询条件转移到索引树减少回表次数：
```sql
select * from test_table where id >= (select t.id from test_table t where t.created_time > '2024-07-08 17:08:20' limit 10000000, 1) limit 10
select * from test_table t1 inner join (select t.id from test_table t where t.created_time > '2024-07-08 17:17:20' limit 10000000, 10) t2 on t1.id = t2.id
```
取差集：<br>
![image](https://github.com/user-attachments/assets/d06dc30c-05a6-44ad-9e71-256de6ea8eca)

select SUBSTRING('479-4701058', 5, length('479-4701058') - 5),LENGTH('479-4701058') from dual;&nbsp;&nbsp;&nbsp;获取字符的长度<br>
select LOCATE('苏三',name) from mytable&nbsp;&nbsp;&nbsp;查找某个关键字的位置，类似instr和position<br>
update mytable set name=REPLACE(name,'A','B')&nbsp;&nbsp;&nbsp;将name中的字符A替换成B<br>
select ... for update&nbsp;&nbsp;&nbsp;锁住一行记录，需注意for update前的id条件必须是表的主键或者唯一索引，不然行锁**可能**会失效变成表锁<br>
on duplicate key update name='苏三'&nbsp;&nbsp;&nbsp;主键或唯一索引不存在就插入数据，否则更新数据，高并发的场景下可能会死锁<br>
show create table mytable&nbsp;&nbsp;&nbsp;查看表信息<br>
show processlist&nbsp;&nbsp;&nbsp;查看当前线程执行情况

### 脚本语句
```sql
CREATE PROCEDURE InsertOutLog()
BEGIN

  DECLARE done INT DEFAULT FALSE;
  DECLARE rowId BIGINT;
  DECLARE waybillSn VARCHAR(32);
  DECLARE orderId BIGINT;
  DECLARE orderSn VARCHAR(32);
  DECLARE cargoQuantity INT;
  DECLARE cargoWeight DECIMAL(13,2);
  DECLARE cargoVolume DECIMAL(13,2);

  DECLARE cur CURSOR FOR select waybill_sn, order_id, order_sn, cargo_quantity, cargo_weight, cargo_volume from warehouse_goods_info where waybill_sn not in ('123-10595922','456-61319392');
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;

  SELECT IFNULL(MAX(id),1) + 1 INTO rowId FROM warehouse_records;

  OPEN cur;

  read_loop: LOOP
		FETCH cur INTO waybillSn, orderId, orderSn, cargoQuantity, cargoWeight, cargoVolume;

		IF done THEN
				LEAVE read_loop;
		END IF;

  insert into warehouse_records(id, waybill_sn, order_id, order_sn, cargo_quantity, cargo_weight, cargo_volume, created_by, created_time, updated_by, updated_time) 
  values(rowId, waybillSn, orderId, orderSn, cargoQuantity, cargoWeight, cargoVolume, 'admin', now(), 'admin', now());

  set rowId = rowId + 1;

  END LOOP;

  CLOSE cur;

END
```
### 配置项
```sql
-- 临时修改全局模式去掉ONLY_FULL_GROUP_BY
SELECT @@GLOBAL.sql_mode;
SET GLOBAL sql_mode = 'STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';
-- 临时修改用户的密码和加密方式
ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'pwd123';
```
### 调优总结
1. 列类型尽量定义成数值类型，且长度尽可能短，如主键和外键，类型字段等等
2. 建立单列索引
3. 根据需要建立多列联合索引(当单个列的区分度较低)
4. 根据业务场景建立覆盖索引(只查询业务需要的字段并被索引覆盖)
5. 多表连接的字段上需要建立索引提高表连接的效率
6. where条件字段上需要建立索引
7. 排序字段上需要建立索引
8. 分组字段上需要建立索引
9. Where条件上不要使用运算函数，以免索引失效