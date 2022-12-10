# 部署相关
1. [网络配置](#网络配置)
2. [打包和运行jar](#打包和运行jar)
3. [Git命令](#Git命令)
4. [mysql-redis-mq安装](#mysql-redis-mq安装)

### 网络配置
firewall-cmd --permanent --zone=public --add-port=22/tcp<br>
firewall-cmd --permanent --zone=public --add-port=80/tcp<br>
firewall-cmd --permanent --zone=public --add-service=ftp<br>
firewall-cmd --permanent --zone=public --add-port=20/tcp<br>
firewall-cmd --permanent --zone=public --add-port=21/tcp<br>
service firewalld restart<br>
firewall-cmd --list-all<br>
ssh root@localhost -p 22 测试本机访问<br>
netstat -tunlp|grep 21

两台linux传送文件<br>
本机/root/.ssh下执行ssh-keygen -t ed25519或ssh-keygen -t rsa -b 4096<br>
将公钥证书id_rsa.pub复制到对方服务器/root/.ssh下改名为authorized_keys<br>
如果有多台计算机需要与对方服务器进行传输，则只需将id_rsa.pub中的内容复制到authorized_keys文件中即可<br>
cat id_rsa.pub >> authorized_keys<br>
scp -P12202  test.txt lasa@192.168.17.201:/data/ls-test

### 打包和运行jar
rmdir /s/q agentServerDir<br>
mkdir agentServerDir<br>
copy /y src\configIP.txt agentServerDir<br>
del /f/s/q bin\configIP.txt<br>
::参考eclipse打包的MANIFEST文件，用Copy required libraries into a sub-folder...<br>
::使用现有的清单文件MANIFEST.MF把bin目录下的所有文件归档到agentServer.jar<br>
jar cvfm agentServer.jar MANIFEST.MF -C bin/ .<br>
::更新现有的归档文件，但jar in jar不能被识别到<br>
jar uvf agentServer.jar -C lib/ .<br>
move /y agentServer.jar agentServerDir<br>
if not exist %cd%/test.txt echo "not exist"

进入目录，调用程序传参数<br>
cmd /c cd C:/Program Files (x86)/Nuctech/SQCSWorkStation && Nuctech.Client.SQCS.CQWorkStation.exe argument

start jre/bin/java -jar -Djava.library.path=/home/watchlib -Dprofiles.active="test" agentServer.jar

nohup java -jar -Djava.library.path=/home/watchlib lasa_send-0.0.1-SNAPSHOT.jar & 在系统后台不挂断地运行命令

`Process p = Runtime.getRuntime().exec(new String[] {"/bin/bash", "-c", "chown " + ftpUser + ":" + ftpUser + " " + path});`<br>
`p.waitFor();`

### Git命令
清理残留<br>
prune loose object耗时间的解决办法：<br>
git gc --aggressive --prune=now

gitbash临时配置ssh<br>
eval &#96;ssh-agent&#96; 反单引号<br>
ssh-add D:/workspace/id_rsa

git config --global user.name "John Doe"<br>
git config --global user.email johndoe@example.com<br>
git config --list

git init 默认创建master分支<br>
先创建.gitignore文件再添加文件到仓库

git pull 在大多数情况下它的含义是一个 git fetch 紧接着一个 git merge 命令

git diff 比较的是工作目录中当前文件和暂存区域快照之间的差异<br>
git diff --staged 比较已暂存文件与最后一次提交的文件差异<br>
git mv file_from file_to 移动或重命名文件<br>
git log -p -2 查看最近的两次提交

git rm -f README 强制删除<br>
git rm --cached README 从Git仓库删除文件但保留在本地<br>
git rm -r --cached folder 从Git仓库删除文件夹但保留在本地<br>
git checkout -- README 撤消文件的修改<br>
git checkout -- . 撤消当前目录文件的修改

git commit -m 'first commit'<br>
git add forgotten_file 开始跟踪新文件，或者把已跟踪的文件放到暂存区<br>
git commit --amend 第二次提交将代替第一次提交的结果（第一次提交后没有push才行）

git tag -a V1.0.0_20220310 -m "my tag" 创建一个附注标签<br>
git push origin V1.0.0_20220310<br>
git push origin --delete V1.0.0_20220310<br>
git checkout -b new_branch V1.0.0_20220310 基于tag创建一个新分支进行修改

基于master分支创建dev分支<br>
git checkout -b dev<br>
git push origin dev<br>
git branch --set-upstream-to=origin/dev

合并dev分支代码到master<br>
git checkout dev<br>
git pull origin dev<br>
git checkout master<br>
git pull origin master<br>
git merge dev<br>
git push origin master

取消合并分支操作<br>
git merge --abort

删除分支<br>
git branch -d hotfix

git reset --soft --hard 历史版本号 【重置到之前版本保留或丢弃stage和本地的修改】<br>
将HEAD指向历史的某个版本并删掉后面的版本<br>
git reset --hard 1ac7f<br>
git push -f

删掉历史的某个版本不影响其它版本并提交一个新版本<br>
git revert -n 1ac7f<br>
git commit -m "修改冲突"<br>
git push

遇到冲突执行git mergetool按照提示操作后执行git commit -a -m "solve conflicts"

<img src="https://user-images.githubusercontent.com/46298170/206342439-e20dab0f-7928-4413-bf27-d8c73a9c3981.png" width="70%" height="70%"/><br>
<img src="https://user-images.githubusercontent.com/46298170/206342480-1b0dbc0c-76af-4a4e-aeec-cb972b76c166.png" width="70%" height="70%"/>

当你试图合并两个分支时， 如果顺着一个分支走下去能够到达另一个分支，那么 Git 在合并两者的时候， 只会简单的将指针向前推进（指针右移fast-forward）<br>
如果不能 Git 会使用两个分支的末端所指的快照以及这两个分支的公共祖先，做一个三方合并形成新的快照并且自动创建一个新的提交指向它

变基（rebase）将提交到某一分支上的所有修改都移至另一分支上，就好像“重新播放”一样<br>
变基的分支提交历史是一条直线没有分叉，实际的开发工作是并行的看上去就像是串行的<br>
rebase是将一系列提交按照原有次序依次应用到另一分支上，而merge是把最终结果合在一起<br>
只对尚未推送或还没有分享给别人的本地修改执行变基操作，从不对已提交并已推送至别处的代码执行变基操作

### mysql-redis-mq安装
https://hub.docker.com/_/mysql<br>
docker pull mysql<br>
先普通启动容器，把/etc/mysql下的配置文件全部拷贝到/var/hl_backup/mysql/conf下<br>

docker run -d -p 3306:3306 --privileged=true --name=mysql \\<br>
-v /var/hl_backup/mysql/log:/var/log \\<br>
-v /var/hl_backup/mysql/data:/var/lib/mysql \\<br>
-v /var/hl_backup/mysql/conf:/etc/mysql \\<br>
-e MYSQL_ROOT_PASSWORD=root 镜像ID

docker cp /usr/share/zoneinfo/Asia/Shanghai 容器ID:/etc/localtime 同步时间

修改/etc/mysql/my.cnf<br>
修改/etc/mysql/conf.d/docker.cnf文件，添加新行skip-grant-tables后重启容器<br>
mysql -uroot -p 登录进去<br>
use mysql;<br>
select user,host,plugin,authentication_string from user;<br>
update mysql.user set authentication_string = '' where user='root';<br>
flush privileges;<br>
alter user 'root'@'localhost' identified by 'root';<br>
创建新用户设置权限<br>
create user 'hanliang'@'%' identified by 'hanliang';<br>
grant all privileges on *.* to 'hanliang'@'%' with grant option;<br>
flush privileges;<br>
删除添加的skip-grant-tables后重启容器

**my.cnf**<br>
>[client]<br>
>default-character-set=utf8<br>
>[mysql]<br>
>default-character-set=utf8
>
>[mysqld]<br>
>init_connect='SET collation_connection = utf8_unicode_ci'<br>
>init_connect='SET NAMES utf8'<br>
>character-set-server=utf8<br>
>collation-server=utf8_unicode_civ<br>
>skip-character-set-client-handshake
>
>pid-file        = /var/run/mysqld/mysqld.pid<br>
>socket          = /var/run/mysqld/mysqld.sock<br>
>datadir         = /var/lib/mysql<br>
>secure-file-priv= NULL
>
>default_authentication_plugin=mysql_native_password<br>
>\# Custom config should go here<br>
>!includedir /etc/mysql/conf.d/

https://hub.docker.com/_/redis<br>
docker pull redis<br>
https://redis.io/docs/manual/config/<br>
下载对应版本的redis.conf放到/var/hl_backup/redis/conf下

docker run -d -p 6379:6379 --privileged=true --name=redis \\<br>
-v /var/hl_backup/redis/conf:/usr/local/etc/redis \\<br>
-v /var/hl_backup/redis/data:/data \\<br>
镜像ID redis-server /usr/local/etc/redis/redis.conf

https://hub.docker.com/_/rabbitmq<br>
docker pull rabbitmq<br>
https://www.rabbitmq.com/configure.html#configuration-files<br>
把rabbitmq.conf放到/etc/rabbitmq下

docker run -d -p 5672:5672 -p 15672:15672 --name rabbitmq \\<br>
-v /var/hl_backup/rabbitmq/conf:/etc/rabbitmq \\<br>
镜像ID

rabbitmq-plugins enable rabbitmq_management

rabbitmqctl add_user admin admin<br>
rabbitmqctl set_user_tags admin administrator<br>
rabbitmqctl set_permissions -p / admin ".\*" ".\*" ".\*"