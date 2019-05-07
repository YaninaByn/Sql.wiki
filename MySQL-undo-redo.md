https://www.cnblogs.com/wyy123/p/7880077.html<br/>
https://www.aneasystone.com/archives/2017/12/solving-dead-locks-three.html<br/>
### 一：查看锁表状况<br/>
SHOW INNODB STATUS
### 二：mysql锁
**1. 行锁**<br/>
mysql的行锁其实是index锁，用到where后面用到index就锁，用不到就表锁，index发现数据太多之后就用意向锁(表锁)<br/>
`InnoDB行锁是通过给索引上的索引项加锁来实现的，如果没有索引，InnoDB将通过隐藏的聚簇索引来对记录加锁。InnoDB这种行锁实现特点意味着：如果不通过索引条件检索数据，那么InnoDB将对表中的所有记录加锁，实际效果跟表锁一样。`
lock会帮你提交事务， lock table之后必须unlock来释放<br/>
lock属于service 还有一种属于存储引擎<br/>
**2. Next-key锁gap锁(间隙锁)**<br/>
next-key = gap + record<br/>
`与隔离级别有关，MySQL默认是repeatable的，所以这两个锁有用，如果换成别的不一定起作用`<br/>
**3. insert(插入意向锁)**<br/>
* 判断锁是否存在加latch(门闩在内部轻量锁，锁页为了防止出现幻读，隐式锁，当发现undo log里面的transtionId发生变化的时候隐式索引变成显式索引锁掉这条记录，如果等待数据主键变成duplicate之后不rollback就会上S锁不会被释放)<br/>
*写数据<br/>
**4. S锁/意向S**<br/>
**5. X锁/意向X**<br/>


