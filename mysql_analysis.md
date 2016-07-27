###去重后处理
```
Select im1,Count(*) From device Group By im1 Having Count(*) > 1;#从device表中去重im1字段
```
###排序
 - order by key
 - 默认升序(asc),降序(desc)
```
Select im1,Count(*) as sum From device Group By im1 Having Count(*) > 1 order by sum desc;#从device表中去重im1字段，并按照总数降序
```