##ssh方式操作代码
###认证
将.ssh/id_rsa.pub添加到仓库->Settings->Deploy keys中
```
#:vim .ssh/config
添加如下内容
Host github.com
        User ziwa-weizheng
        Port 443
        PreferredAuthentications publickey
        Hostname ssh.github.com
        IdentityFile ~/.ssh/id_rsa
验证
#:ssh -T git@github.com
Hi ziwa-weizheng/test! You've successfully authenticated, but GitHub does not provide shell access
#:ssh -T -ai ~/.ssh/id_rsa git@github.com
Hi ziwa-weizheng/test! You've successfully authenticated, but GitHub does not provide shell access.
```
##同步fork仓库
方法1:github fork的仓库会提示与主仓库的commite版本差，点击Pull Request进行合并请求

方法2：采用命令如下
```
//下载fork的仓库
git clone git@github.com:ziwa-weizheng/ziwa-service.git
git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/develop
  remotes/origin/master
  remotes/origin/pre-release
//添加源仓库
git remote add upstream git@github.com:ziwa-team/ziwa-service.git
//查看远程仓库
git remote -v
//获取源仓库分支代码
git fetch upstream
git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/develop
  remotes/origin/master
  remotes/origin/pre-release
  remotes/upstream/develop
  remotes/upstream/master
  remotes/upstream/pre-release
//切换本地分支merge
git checkout master
git merge upstream/master
git push origin master
```
##取消提交
```
git reset --hard <old-commit-id>
//强制服务器和本地同步
git push -f <remote-name> <branch-name>
```

##不同github账号，多ssh key
[Multiple SSH Keys settings for different github account](https://gist.github.com/jexchan/2351996)
```
$ ssh-keygen -t rsa -C "your_email@youremail.com"
$ ssh-add ~/.ssh/id_rsar
$ ssh-add ~/.ssh/id_rsa_tikdik
$ vim ~/.ssh/config
Host github.com
	User ziwa-weizheng
	Port 443
	PreferredAuthentications publickey 
	Hostname ssh.github.com
	IdentityFile ~/.ssh/id_rsa
Host github.com
	User ziwa-tikdik
	Port 443
	PreferredAuthentications publickey 
	Hostname ssh.github.com
	IdentityFile ~/.ssh/id_rsa_tikdik

```