##远程服务器
###登陆远程
ssh ziwa@10.0.1.194
###本地执行远程服务器命令
ssh ziwa@10.0.1.194 "ls /home"
###本地拷贝到远程
scp 1.zip ziwa@10.0.1.194:/home/ziwa/
###远程拷贝到本地
scp ziwa@10.0.1.194:/home/ziwa/1.zip .

##磁盘管理
###磁盘大小及占用
df -lh
###查看当前目录及其指定深度目录的大小
du -h --max-depth=0