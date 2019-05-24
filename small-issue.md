### 1. dual table.(对常量进行操作)
```sql
select 3, 7, 'yaninadual' where not exists (select * from student where id= 7); -- 14:18:16	select 3, 7, 'yaninadual' where not exists (select * from student where id= 7)	Error Code: 1064. You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'where not exists (select * from student where id= 7)' at line 1	0.016 sec
```
Change to 
```sql
select 3, 7, 'yaninadual' from dual where not exists (select * from student where id= 7);
```
### 2. coalesce() function(对操作中的可能为null的值赋值)
`null和任何值操作都是null，不会识别，所以要避免为null的情况`
```sql
insert into Apple (id, kinds, price) select (:id, :kinds, :price) from dual where (select :price + coalesce(sum(price), 0) < select money from farmer)
```
sum()函数返回的值可能是null，如果是null将变成空操作<br/>
### 3. 聚合函数
**1.** 在mysql 5.6环境下**除了count(*)为特例**（不忽略null值）外，其余聚集函数确实是忽略null值<br/>
```sql
select avg(field_name) from apple -- 10 null 20 -> result 15.0000
```
count(*) don't ignore null
```sql
select count(*) from apple -- 10 null 20 -> result 3
```
count(field_name) ignore null
```sql
select count(field_name) from apple -- 10 null 20 -> result 2
```
**2.** Return value<br/>
```sql
count() --0
AVG() --null
MAX() --null
MIN() --null
SUM() --null
```
### 5. GROUP_CONCAT
默认长度1024
```sql
mysql> select @@group_concat_max_len;
+------------------------+
| @@group_concat_max_len |
+------------------------+
|                   1024 |
+------------------------+
1 row in set (0.00 sec)

```
解决方法：在DB里面改设置,但是需要重启Mysql服务, SET GLOBAL group_concat_max_len = -1不设置限制长度<br/>
`如果是生产环境下，不能擅自重启MySQL服务，则可以通过语句设置group_concat的作用范围，只在一个session下面起作用，如：`
```sql
SET GLOBAL group_concat_max_len = 102400;
SET SESSION group_concat_max_len = 102400;
```
`利用@row_number的方法解决这个问题`
```mysql
select *from (
    SELECT @row_number:=CASE WHEN @db_names=app_id THEN @row_number+1 ELSE 1 END AS row_number,@db_names:=app_id AS db_names
    FROM master_order 
    CROSS JOIN (SELECT @row_number := 0, @db_names := '') var_init
    ORDER BY app_id 
) as temp
where row_number = 1;
```
https://stackoverflow.com/questions/25912548/mysql-select-statement-from-multiple-statement#
### 6. explan / show warnings <br/>
https://dev.mysql.com/doc/refman/5.7/en/explain-extended.html
### 7. Performance issue.
**1. limit 1**: <br/>
If you can make sure selete * from where fk_id = ? will return one column you will add limit 1 will promote your sql's performance, because if found the first data will return and stop query. <br/>

**2. DDL** 语句.
```sql
If exist (SELECT * FROM information_schema.columns WHERE table_schema=schema() AND table_name='stud' AND column_name='location' )
alter table stud drop column location;
end if

If exist (SELECT * FROM information_schema.columns WHERE table_schema=schema() AND table_name='stud' AND column_name='website' )
alter table stud drop column website;
end if
```
如果表比较大，分开修改表结构时间加倍，同时改表结构花费时间少
```sql
If exist (SELECT * FROM information_schema.columns WHERE table_schema=schema() AND table_name='stud' AND (column_name='location' and column_name='website'))
alter table stud drop column location, drop column website;
end if
```
`DDL语句不能实现回滚，DDL 语句是默认提交的，无法再回滚了，所以没必要开事物`<br/>
1、脏读：一个事务可以读取另一个尚未提交事务的修改数据。<br/>
2、不可重复读：在同一个事务中,不同时间查询到的数据不一样. 数据可能被update/delete <br/>
3、幻读：在同一事务中，同一查询多次进行时候，由于其他插入操作（insert）的事务提交，导致每次返回不同的结果集。<br/>
小结：不可重复读的和幻读很容易混淆，不可重复读侧重于修改，幻读侧重于新增<br/>
https://blog.csdn.net/zhongyangjian/article/details/51968675?utm_source=blogxgwz9<br/>
读操作可以分成两类：快照读 (snapshot read)与当前读 (current read)

快照读：普通的select语句<br/>
当前读：
```mysql
select * from table where ? lock in share mode; 
select * from table where ? for update; 
insert into table values (…); 
update table set ? where ?; 
delete from table where ?;
``` 
对于当前读，只有第一条是加共享锁 其他都是排他锁。<br/>
https://blog.csdn.net/zhongyangjian/article/details/51968675?utm_source=blogxgwz9<br/>
### 8. 分页优化
数据量大的时候进行表的copy.
. 建trigger，用repeatable(主要用到的是锁表，如果不锁表会造成？)，如果发生变化的数据还没有插入，正好不是锁表的语句里面的，这时候不做任何操作之后会整体的copy最新数据，如果正在copy锁表里面的这时候等待copy完成之后trigger
. copy数据，一般copy数据
```mysql
INSERT INTO student1(ID,NAME) ( SELECT ID,NAME FROM student ORDER BY ID LIMIT i,2000);
SET i = i + 2000;
```
但是这样会出现两个问题
1.copy过程进行的越久速度越慢<br/>
2.如果删除了前面的数据就会丢数据(用主键进行排序，不要用整行数据进行排序，如果这个id是自增长的，如果是uuid也可以)<br/>
```mysql
INSERT INTO student1(ID,NAME) (select * from student where id>= 
(select id from student order by id limit 2000000,1) order by id limit 2000);
```
`问题：如果正在插入数据，trigger怎么知道你是在插入数据，自增长的好判断，如果是uuid怎么判断，可不可以等待本次锁表结束之后进行trigger，看一下trigger的实现原理，看一下等待的原理`<br/>
### 9. index status<br/>
`rename inde的时候实际上的index会重新指向新name，但是实际上 mysql.`innodb_index_stats`并不会变这时候当Awakening up的时候Awakening的是以前的index，这时候就会报Awakening up的index不存在，所以改name要analytis一下`
### 10. 建表<br/>
有经验的DBA建表的时候，觉得哪张表会很大，会提前加上多个不用的字段，并且类型是多样的，这样以后就不用加列只需要rename.<br/>
还有一种就是将列变成行的形式<br/>

### 11.delete语句有别名<br/>
```sql
delect t1 from table t1 where
delect from t1 using table as t1 where 
```
如果有两张表只删除一张表就只用一张表的别名<br/>