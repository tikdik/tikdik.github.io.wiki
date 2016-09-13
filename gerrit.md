[gerrit安装](http://blogs.fcoos.net/how-to-install-gerrit-on-an-ubuntu-14-04-server/)
###下载[gerrit](http://gerrit-releases.storage.googleapis.com/index.html)
wget https://gerrit.googlecode.com/files/gerrit-2.7-rc1.war
###初始化
java -jar gerrit-2.7-rc1.war init --batch -d ~/gerrit
###配置url
git config -f ~/gerrit/etc/gerrit.config gerrit.canonicalWebUrl http://localhost:8090/
###启动
~/gerrit/bin/gerrit.sh start

###注意
 - logs目录下可以查看启动错误日志
 - 0.0.0.0:8080不能被占用