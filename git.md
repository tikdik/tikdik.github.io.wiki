[参考](https://marklodato.github.io/visual-git-guide/index-zh-cn.html)
##添加remote仓库
```
git remote add origin git@github.com:tikdik/jekyll_demo.git
//查看remote仓库
git remote -v
//删除remote仓库
git remote rm orign
```
##分支管理
```
git checkout -b master origin/master;//创建本地分支master，这里master基于远程orgin的master分支
git push origin test; //创建远程分支test
git push origin --delete test; //删除远程test分支
git branch -D master; //删除本地分支
```
##代码合并
一种是merge合并方式，一种是patch方式
```
//merge方式，通过三方合并之类的技术，保留原始commit记录，生成一个合并记录。
git merge develop
//patch方式
//将其他的commit通过patch方式应用过来，会生成新的commit
git cherry-pick commit-id
//将develop分支功能patch到master分支,相当于自动化从公有祖先后cherry-pick每个commit，中途可能需要解决很多冲突。
git checkout develop
git rebase master
```
##tag
```
//列出现有tag
git tag
//新增tag同时备注
git tag -a v1.1 -m "new v1.1"
//将tag同步远程
git push remote --tags   or     git push remote v1.1
//删除tag
git tag -d v1.1
```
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