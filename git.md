##tag
###列出现有tag
git tag
###新增tag同时备注
git tag -a v1.1 -m "new v1.1"
###将tag同步远程
git push remote --tags   or     git push remote v1.1
###删除tag
git tag -d v1.1
##配置
###修改本地仓库分支信息
git config --local -e
##patch
###标准patch
```
git diff master > patch
git apply patch
```
###git专有
```
git format-patch -M master
//检查patch文件
git apply --stat xx.patch
//是否可以应用成功
git apply --check xx.patch
//应用
git am --signoff < xx.patch
git apply xx.patch
```