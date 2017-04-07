## 进程管理
### 通过名称kill
```
kill $(pgrep irssi)
killall -v irssi
pkill irssi
kill `ps -ef | grep irssi | grep -v grep | awk ‘{print $2}’`
```
##压缩
```
EXAMPLES
     Create archive.tar from files foo and bar.
           tar -cf archive.tar foo bar
     List all files in archive.tar verbosely.
           tar -tvf archive.tar
     Extract all files from archive.tar.
           tar -xf archive.tar -C my_dir
# tar -zcvf /tmp/file.tar.gz .[!.]*    ---------------- 只打包隐藏（这一层），即：隐藏目录里的普通文件还会被打包，且普通目录下的隐藏文件不会被打包
# tar -zcvf file.tar.gz * .[!.]*          ---------------- 全打包，
# tar -zcvf file.tar.gz .            ----------------------好像也行，但会有个错误(?)提示
```
##服务器端口
 - 端口打开检测 $:nc -vz 127.0.0.1 22
 - 查看已经连接的服务端口 $:netstat -a
 - 查看所有的服务端口 $:netstat -ap

##远程服务器
 - 登陆远程 $:ssh ziwa@10.0.1.194
 - 本地执行远程服务器命令 $:ssh ziwa@10.0.1.194 "ls /home"
 - 本地拷贝到远程 $:scp 1.zip ziwa@10.0.1.194:/home/ziwa/
 - 远程拷贝到本地 $:scp ziwa@10.0.1.194:/home/ziwa/1.zip .

##磁盘管理
 - 磁盘大小及占用 $:df -lh
 - 查看当前目录及其指定深度目录的大小 $:du -h --max-depth=0

##用户管理
###超级管理员
 - 添加sudo用户组 $:usermod -aG sudo username
 - 无密码登陆 
```
$:sudo visudo
username ALL=(ALL) NOPASSWD: ALL
```

##一段自动部署脚本
```
rm /tmp/ziwa_server.tar;
tar -cf /tmp/ziwa_server.tar *;
scp /tmp/ziwa_server.tar ubuntu@xxxxxxxx:/home/wwwroot/default/ziwa_server.tar;

ssh ubuntu@xxxxxxxx 'sudo rm /home/wwwroot/default/ziwa_server -rf;
mkdir /home/wwwroot/default/ziwa_server;
tar -xf /home/wwwroot/default/ziwa_server.tar -C /home/wwwroot/default/ziwa_server;
sudo rm /home/wwwroot/default/ci;
ln -s /home/wwwroot/default/ziwa_server /home/wwwroot/default/ci;
cd /home/wwwroot/default/ci;
sudo /home/ubuntu/web/release.sh;'
```