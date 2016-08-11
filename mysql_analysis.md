###flow chart
``` flow
st=>start:Start
e=>end
op=>operation:Add
cond=>condition:yes or no?

st->op->cond
cond(yes)->e
cond(yes)->op
```
###获取表的总数
```
select count(*) from device;
```
###去重处理
 - 简单的获取不重复的数据
 - 获取不重复数据，并且每条数据的条数

```
Select im1,Count(*) From device Group By im1 Having Count(*) > 1;#从device表中去重im1字段
```
###排序
 - order by key
 - 默认升序(asc),降序(desc)
```
Select im1,Count(*) as sum From device Group By im1 Having Count(*) > 1 order by sum desc;#从device表中去重im1字段，并按照总数降序
```
###导出导入数据库
 - 导出所有表结构和数据
 - 导出所有表结构
 - 导出指定表结构和数据
 - 导出指定表结构
 - 导入数据库
```
mysqldump -u用戶名 -p密码 -d 数据库名 表名 脚本名;
mysqldump -uroot -pdbpasswd dbname >db.sql; #导出所有表结构和数据
mysqldump -uroot -pdbpasswd -d dbname > db.sql; #导出所有表结构
mysqldump -uroot -pdbpasswd -d dbname test>db.sql; #导出test表结构
mysqldump -uroot -pdbpasswd dbname test>db.sql; #导出test表结构和数据
mysql -uroot -pdbpasswd dbname < op.sql  #导入
```