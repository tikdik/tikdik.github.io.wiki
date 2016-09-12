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
