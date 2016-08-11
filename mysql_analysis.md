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