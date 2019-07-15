https://github.com/camille0912/mysql/wiki/create-procedure<br/>
[一：配置文件](#%E4%B8%80%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)<br/>
[二：索引优化](#%E4%BA%8C%E7%B4%A2%E5%BC%95%E4%BC%98%E5%8C%96)<br/>

### 一：配置文件
**1. 如何配置** <br/>
windows: my.ini文件<br/>
Linux: /etc/my.cnf文件<br/>
**2. 配置内容** <br/>
* 二进制日志log-bin<br/>
`log-bin=D:/schoolProjrct/document/mysql-5.7.21-winx64/data/mysqlbin`<br/>
主要作用：主从复制<br/>
* 错误日志log-error<br/>
默认是关闭的，记录严重的警告和错误信息，每次启动和关闭的详细信息等<br/>
`log-err=D:/schoolProjrct/document/mysql-5.7.21-winx64/data/mysqlerr`<br/>
* 查询日志log<br/>
默认是关闭，记录查询的sql语句（慢查询日志假设只要查询超过5s就属于），如果开启会降低mysql的整体性能，=因为记录日志也需要消耗系统的性能<br/>

**3. 数据文件** <br/>
* 路径 <br/>
windows: D:/schoolProjrct/document/mysql-5.7.21-winx64/data<br/>
Linux: 默认路径：/var/lib/mysql<br/>
* frm文件<br/>
存放表结构， 导出建表语句等<br/>
* myd文件<br/>
存放表数据<br/>
* myi文件<br/>
存放表索引<br/>
### 二：索引优化
**1. 性能下降sql慢(执行时间长，等待时间长)** <br/>
* 查询语句写的烂
* 索引失效(单值.复值)
* 关联查询太多join(设计缺陷或不得已)
* 服务器调优及各个参数设置(缓冲.线程数等)<br/>
**2.常见通用的join查询**
* SQL执行顺序<br/>
手写：
```sql
select distinct 
    <select_list>
from
    <left_table><join_type>
join <right_table> on <join_condition>
where
    <where_condition>
group by
    <group_by_list>
having
    <having_condition>
order by
    <order_by_condition>
limit <limit_number>
```
机读：<br/>
```sql
from <left_table>
on <join_condition><join_type> 
join <right_table>
where <where_condition>
group by <group_by_list>
having <having_condition>
select
distinct <select_list>
order_by <order_by_condition>
limit <limit_number>
```
**3. 定期分析表**<br/>
https://www.jb51.net/article/51635.htm<br/>

**3. 索引**<br/>
`索引是数据结构，帮助Mysql高效获得数据的数据结构，排好序的快速查找数据结构，在数据之外，数据库系统还维护着满足特定查找算法的数据结构，这些数据结构以某种方式引用（指向）数据，这样可以在这些数据结构上实现高级算法，这种数据结构就是索引;`<br/>
开发一般不做物理删除只是做逻辑删除：一数据分析，云计算客户的完整信息；二为了索引，保证数据的连续性，索引指向数据不存在，可能导致索引查找挂掉,一般DBA重建索引.<br/>
* 一般来说索引本身也很大，不可能全部放在内存当中，因此索引往往以索引文件形式存储在磁盘上
* 频繁增删的字段不适合建索引，因为不仅数据要删改索引也要删改,所以查询快增删慢
* 解决where和order by查找排序快 <br/>
**优势:**<br/>
* 类似于大学图书馆数目索引，提高数据检索的效率，降低数据库的IO成本
* 通过索引列对数据排序，降低数据的排序的成本，降低了CPU的消耗<br/>
**劣势:**<br/>
* 索引也是一张表，该表保存了主键与索引字段，并指向实体表的记录，所以索引也占用空间
* 提高了查询速度，但是降低了更新表的速度，如insert，update，delete
* 索引只是提高效率的一个因素，如果你的mysql有大量的数据量的表，就需要花时间研究建立做优秀的索引，或优化查询<br/>

**4. 索引的分类** <br/>
`一个表最好不要超过5`
* 单值索引：一个索引只包含单个列，一个表可以有多个单列索引<br/>
* 唯一索引：索引列的值必须唯一，但允许有空值<br/>
* 复合索引：一个索引包含多个列<br/>
* 前缀索引：（Blod这样的字段可以指定索引的长度提高性能，但是会造成order by/ group by不能会用索引）
* 函数索引：用函数会导致索引失效，这时候可以用函数索引（计算好用时直接用索引）
**5.索引结构** <br/>
* BTree索引： 
* Hash索引:
* full-text全文索引：
* R-Tree索引：<br/>
**5. 索引的创建条件**
* 哪些情况下需要创建索引？<br/>
`主键自动创建索引`<br/>
`频繁作为查找条件的字段`<br/>
`外键关系建立索引`<br/>
`查询中排序的字段，排序字段若通过索引访问大大提高排序速度（name，age复合索引order by要注意顺序name age）`<br/>
`单键/组合索引，用组合索引（高并发倾向组合索引）`<br/>
`查询中统计或者分组的字段`<br/>
* 哪些情况不要创建索引<br/>
`频繁更新字段不适合创建索引`<br/>
`where条件用不到的字段不建索引`<br/>
`表记录太少300万数据之后性能下降`<br/>
`数据重复且分布平均的表的字段,分布比接近98% 100%最好, 但是数据不能扫描出来太多，会导致CBO计算走索引花费大于走全表，查询的数量是大表的大部分，应该是30％以下`<br/>
### 三.性能分析
**1.Mysql Query Optimizer**
**2.Mysql常见瓶颈**<br/>
* CPU: CPU在饱和的时候一般发生早数据装入内存或者从磁盘上读取数据的时候
* IO: 磁盘I/O瓶颈发生在装入数据远远大于内存容量的时候
* 服务器硬件性能的瓶颈：top,free, iostat和vmstat来查看系统的性能状态<br/>

### 四.Explain执行计划
https://www.cnblogs.com/yycc/p/7338894.html
SELECT, DELETE, INSERT, REPLACE, UPDATE.<br/>
**1.作用**<br/>
`表的读取顺序`<br/>
`数据读取操作的操作类型`<br/>
`哪些索引可以使用`<br/>
`哪些索引被实际使用`<br/>
`表之间的引用`<br/>
`每张表有多少行被优化器查询`<br/>
**2.各个字段的作用**<br/>
* id:selectch查询的序列号，表示查询中执行select字句或者操作表的顺序,三种顺序<br/>
`id相同，执行顺序从上至下`<br/>
`id不相同，越大的越先执行`<br/>
`id不同又不同`<br/>
* select_type<br/>
`simple简单的select查询，不包含子查询或者union`<br/>
`primary查询中若包含任何复杂子部分，最外层查询则被标记为primary即为最后加载的`<br/>
`subquery在select或者where列表包含的子查询`<br/>
`derived在from列表包含子查询被标记为derived(衍生)，mysql会递归执行这些子查询，把结果放在临时表里面`<br/>
`union若第二个select出现在union之后，则被标记为union；若union包含在from子句的子查询中，外层select将被标记为derived`<br/>
`union result从union表获取结果的select`<br/>
* type<br/>
**从最好到最差system->const->eq_ref->ref->range->index->all一般达到range最好ref**<br/>
`system表只有一行记录（等于系统表），这是const类型的特例，平时不会出现，这个可以忽略不计`<br/>
`const表示通过索引一次就能找到，const用于比较primary或者unique索引，因为只匹配一行数据，所以如将主键至于where列表中，mysql就能将查询转换为一个常量，`<br/>
`eq_ref唯一性全表扫描，对于每一个索引键，表中只有一条记录与之匹配，常见于主键或者唯一索引扫描(人员表，部门表部门总裁只有一个)`<br/>
`ref非唯一性索引扫描，匹配某个单独值的所有行(人员表，部门表部门查找程序员`<br/>
`range只检索给定范围的行，使用一个索引选择行，key列显示了是用那个索引，一般就是在where语句中的between/</>/in等查询，这种范围扫描索引比全表扫描要好，因为它只需要起始于索引的某一个点，不要全表扫描`<br/>
`index Full Index Scan和all的区别index只遍历索引树，这通常比All快，因为索引文件通常比数据文件小（也就是说虽然fullindex和all都是读全表，但是all从硬盘里面读，但是index是从索引里面读）`
### 五：索引优化
**1. 单表** <br/>
```sql
select id,classId from student s where s.name = 'name' and s.age>10 order by classId limit 1
```
`分析第一步explain之后发现type:All,key:null,extra:using filesort,所以先建索引，分析索引.覆盖索引name，age，classId但是s.age有范围，导致索引失效，所以删除索引name，age，classId，建索引name，classId索引`
### 六：索引失效
**1.全值匹配我最爱**<br/>
`最佳左前缀法则：带头大哥不能缺，中间兄弟不能断（否则只有前面的生效）`<br/>
**2.不在索引列上面做任何操作（计算.函数.(自动or手动)类型转换），会导致索引失效转向全表扫描。**<br/>
```mysql
select * from student where left(name) = 'student'
```
**3.存储引擎不能使用索引中范围条件右边的列，范围之后全失效age也会用到着重去排序**
```sql
select id,classId from student s where s.name = 'name' and s.age>10 order by classId limit 1
```
**4. 尽量使用覆盖索引（只访问索引的查询（索引列和查询列），减少select*的使用，但使用了也能用上索引extra：using where只查询索引列extra：using where，using index）**<br/>
**5. mysql在使用不等于（！=或者<>）的时候无法使用索引会导致索引失效**<br/>
**6. is null和is not null也无法使用索引（一般要有默认值，不要没有就是null，就算是走索引，但是在逻辑上面任何值与null运算都是null，取值时容易造成空指针异常）×测试过可以使用索引**<br/>
**7. like以通配符开头的（'%abc...'）mysql索引失效变成全表扫描但是'abc%'可以.**<br/>
`%like加右边`<br/>
`解决'%abc..%索引失效问题？用覆盖索引建的索引和查的字段必须至少不多，多一个就失效，建一个index_name_age'`
```mysql
select id from student where name like '%name%'//没建索引前不生效，建完索引之后生效
select id，name from student where name like '%name%'//没建索引前不生效，建完索引之后生效
select id，name,age from student where name like '%name%'//没建索引前不生效，建完索引之后生效
select id，name,age,email from student where name like '%name%'//没建索引前不生效，建完索引之后也不生效
```
**8.字符串不加单引号索引失效**
```mysql
select * from student name = '2000':
select * from student name = 2000 //mysql在底层自动帮我们做了隐式的数据类型转换，违背第二条
```
**9. 少用or,用它来连接时也导致索引失效,用or分割开的条件，如果or前的条件中的列有索引，而后面的列中没有索引，那么涉及的索引都不会被用到。**

### 七. 优化<br/>
1.小表驱动大表，小的数据集驱动大的数据集<br/>
```mysql
//RBO原理
select * from A where id in (select id from B)
```
等价于：
```java
for select id from B
    for select * from A where A.id = B.id
```
当B表的数据集必须小于A表的数据集的时候用in优于exists
```mysql
select * from A exists (select 1 from B where B.id = A.id)
```
等价于
```java
for select * from A
    for select * from B where B.id = A.id
```
当A表的数据集小于B表的数据集，用exists优于in
`AB表的id建索引`
2. order by关键字优化<br/>
* order by子句，尽量使用用index方式排序，避免filesort方式排序<br/>
```sql
select * from student where age > 20 order by age //good 用上索引index_age_birth
select * from student where age > 20 order by age,birth //good 用上索引index_age_birth,查找一楼二楼，排序一楼二楼
select * from student where age > 20 order by birth //filesort 用上索引index_age_birth,查找一楼二楼，排序二楼
select * from student where age > 20 order by birth,age //filesort 用上索引index_age_birth,查找一楼二楼，排序二楼一楼
select * from student order by birth //filesort 用上索引index_age_birth
select * from student where birth > '2016-01-28 00:00:00' order by birth //filesort 用上索引index_age_birth,查找一楼二楼，排序二楼
select * from student where birth > '2016-01-28 00:00:00' order by age//good用上索引index_age_birth
select * from student order by age ASC, birth DESC//filesort 用上索引index_age_birth order by 默认升序 一升一降 一楼二楼升，降落没用到，产生内部排序
```
`mysql支持两种方式的排序，filesort和index，index效率高，它指mysql扫描索引本身完成排序，filesort方式效率较低`<br/>
`order by满足两种情况，会使用index方式排序：
1.order by语句使用索引最左前列
2.使用where子句与order by子句条件组合满足最左前列`
* 如果不在索引列上，filesort有两种算法:mysql启动双路排序和单路排序<br/>
1.双路排序<br/>
mysql 4.1之前双路排序，字面意思是**两次**扫描磁盘，最终得到数据，读取行指针和order by列，对他们进行排序，然后扫描已经排好的列表，按照列表中的值重新从列表中读取对应的数据输出。（两次I/O非常耗时，出现改进算法）<br/>
2.单路排序<br/>
从磁盘上读取查询需要的所有列，按照order by列在buffer对它们进行排序，然后扫描排序后的列表进行输出，它的效率更快一些，避免了第二次读取数据，并且把随机I/O变成了顺序IO，但是它会使用更多的空间，因为它把每一行都保存在内存中了<br/>
`单路排序出现的问题sort_buffer(一次取太多sort_buffer太小造成多次IO)`<br/>
**优化策略** <br/>
* 尽量不要用select * <br/>
* 增大sort_buffer_size的值<br/>
* 增大max_length_for_sort_data的值<br/>
**总结**<br/>
* mysql两种排序方式：文件排序或扫描有序索引排序<br/>
* mysql能为排序与查询使用相同的索引<br/>
* KEYa_b_c(a,b,c)<br/>
`order by能使用索引最左前缀`<br/>
- order by a<br/>
- order by a,b<br/>
- order by a,b,c<br/>
- order by a DESC,b DESC, c DESC (同升同降)<br/>
* 如果where使用索引的最左前缀定义为常量，则order by能使用索引<br/>
- where a = const order by b,c<br/>
- where a = const and b = const order by c<br/>
- where a = const and b > const order by b,c<br/>
**不能使用索引** <br/>
- order by a ASC, b DESC, c DESC 排序不一致 <br/>
- where b=const order by b,c 丢失a索引<br/>
- where a=const order by c 丢失b索引<br/>
- where a=const order by a,d d不是索引的一部分<br/>
- where a in (...) order by b,c 对于排序来说a大哥是范围失效
**3. group by**<br/>
* group by 实质是先排序后进行分组，遵循索引建的最佳左前缀<br/>
* 当无法使用索引列，增大max_length_for_sort_data参数的设置+ 增大sort_buffer_size参数的设置<br/>
* where高于having，能写在where限定的条件就不要用having限定了<br/>
**4. 慢查询日志** <br/>
* 记录在mysql中响应时间的语句，long_query_time的值sql语句，默认10s, 默认没有开启，如果不调优不建议启动，对性能影响，将日志记录写入文件<br/>
* 查询
```mysql
show variables like '%show_query_log%'
```
* 开启<br/>
```
set global show_query_log = 1;//只对当前数据库_生效，如果mysql重启后则失效，如果永久生效，就必须配置my.cnf
                              //slow_query_log=1
                              //slow_query_log_file=/var/lib/mysql/host_name-slow.log
show variables like 'long_query_time%'//可以使用命令也可以在my.cnf参数里面修改，正好等于不会被记录，大于会被记录
set global long_query_time = 3//设置查询了不起作用，需要重新连接或者开一个新会话才能看到
```







