# 部署相关
1. [网络配置](#网络配置)
2. [打包和运行jar](#打包和运行jar)
3. [Git命令](#Git命令)
4. [linux命令](#linux命令)
5. [docker基础](#docker基础)
6. [mysql-redis-mq安装](#mysql-redis-mq安装)

### 网络配置
firewall-cmd --permanent --zone=public --add-port=22/tcp<br>
firewall-cmd --permanent --zone=public --add-port=80/tcp<br>
firewall-cmd --permanent --zone=public --add-service=ftp<br>
firewall-cmd --reload<br>
firewall-cmd --list-all<br>
ssh root@localhost -p 22 测试本机访问<br>
netstat -nlpt 查看服务端口

两台linux传送文件<br>
本机/root/.ssh下执行ssh-keygen -t ed25519或ssh-keygen -t rsa -b 4096<br>
将公钥证书id_rsa.pub复制到对方服务器/root/.ssh下改名为authorized_keys<br>
如果有多台计算机需要与对方服务器进行传输，则只需将id_rsa.pub中的内容复制到authorized_keys文件中即可<br>
cat id_rsa.pub >> authorized_keys

scp命令要确保使用的用户具有可读写远程服务器目录和文件的权限<br>
scp -P 12202 test.txt lasa@192.168.17.201:/data/test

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
jar包读取配置文件<br>
ClassLoader.getSystemResourceAsStream("configIP.txt");<br>
if not exist %cd%/test.txt echo "not exist"

进入目录，调用程序传参数<br>
cmd /c cd C:/Program Files (x86)/Nuctech/SQCSWorkStation && Nuctech.Client.SQCS.CQWorkStation.exe argument

start jre/bin/java -jar -Djava.library.path=/home/watchlib -Dprofiles.active="test" agentServer.jar

在系统后台不挂断地运行命令<br>
nohup java -jar testApp.jar &

exeJar.bat后台启动jar<br>
@echo off<br>
if "%1"=="h" goto begin<br>
start mshta vbscript:createobject("wscript.shell").run("""%~nx0"" h",0)(window.close)&&exit<br>
:begin<br>
start /b jre/bin/java -jar -Dprofiles.active="test" sqc-be-start-0.0.1-SNAPSHOT.jar

startBat.vbs后台启动jar<br>
Set hd = CreateObject("Wscript.Shell")<br>
hd.run "cmd /c exeJar.bat",vbhide

设置目录权限<br>
`Process p = Runtime.getRuntime().exec(new String[] {"/bin/bash", "-c", "chown " + ftpUser + ":" + ftpUser + " " + path});
p.waitFor();`

把jar做成windows服务<br>
https://github.com/winsw/winsw/releases<br>
把WinSW-x64.exe改名为jar包名.exe，sample-minimal.xml改名为jar包名.xml<br>
<img src="https://user-images.githubusercontent.com/46298170/233916358-671d6507-eb0c-41b9-a2e1-60f48ad3cf39.png" width="85%" height="85%"/><br>
打普通jar包<br>
&ensp;&ensp;`<build>`<br>
&ensp;&ensp;&ensp;&ensp;`<plugins>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<plugin>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<groupId>org.springframework.boot</groupId>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<artifactId>spring-boot-maven-plugin</artifactId>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<configuration>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<skip>true</skip>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`</configuration>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`</plugin>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<plugin>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<groupId>org.apache.maven.plugins</groupId>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<artifactId>maven-jar-plugin</artifactId>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<configuration>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<archive>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<addMavenDescriptor>false</addMavenDescriptor>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`</archive>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<excludes>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<exclude>*.yml</exclude>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`<exclude>META-INF/maven/**</exclude>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`</excludes>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`</configuration>`<br>
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;`</plugin>`<br>
&ensp;&ensp;&ensp;&ensp;`</plugins>`<br>
&ensp;&ensp;`</build>`<br>

瘦身jar包<br>
1. 正常编译出jar包，解压出lib文件夹<br>
2. 编译出不带lib文件夹的jar包<br>
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId> 
            <artifactId>spring-boot-maven-plugin</artifactId>
            <configuration>
                <mainClass>com.johnnian.App</mainClass>
                <layout>ZIP</layout>
                <includes> 
                    <include>
                        <groupId>nothing</groupId>
                        <artifactId>nothing</artifactId>
                    </include>  
                </includes>
            </configuration>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
     <plugins>
<build>
```
3. 解压出来的lib文件夹和步骤2编译的jar包放在同一个目录, 运行下面命令：<br>
java -Dloader.path=/path/lib -jar /path/sample-0.0.1-SNAPSHOT.jar

### linux命令
条件杀进程<br>
ps -ef|grep ffmpeg|awk '{print $2}'|xargs kill -9

查看目录大小<br>
df -h<br>
du -hd1

查看全路径的指定文件<br>
find / -name *.tar

删除当前目录及子目录中距当前时间2天前创建的文件<br>
find ./ -ctime 2|xargs rm -f

查看服务端口<br>
netstat -nlpt | grep 8089

修改查看日期时间<br>
date -s "20220525 09:36:50"<br>
hwclock --show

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
以上说的是还未push的commit，对于已经push的需要强制推送 git push -f 来覆盖被reset的commit<br>
将HEAD指向历史的某个版本并删掉后面的版本<br>
git reset --hard 1ac7f<br>
git push -f<br>
git revert 历史版本号 【revert掉自己的提交】

删掉历史的某个版本不影响其它版本并提交一个新版本<br>
git revert -n 1ac7f<br>
git commit -m "修改冲突"<br>
git push

遇到冲突执行git mergetool按照提示操作后执行git commit -a -m "solve conflicts"

<img src="https://user-images.githubusercontent.com/46298170/206342439-e20dab0f-7928-4413-bf27-d8c73a9c3981.png" width="75%" height="75%"/><br>
<img src="https://user-images.githubusercontent.com/46298170/206342480-1b0dbc0c-76af-4a4e-aeec-cb972b76c166.png" width="75%" height="75%"/>

当你试图合并两个分支时， 如果顺着一个分支走下去能够到达另一个分支，那么 Git 在合并两者的时候， 只会简单的将指针向前推进（指针右移fast-forward）<br>
如果不能 Git 会使用两个分支的末端所指的快照以及这两个分支的公共祖先，做一个三方合并形成新的快照并且自动创建一个新的提交指向它

变基（rebase）将提交到某一分支上的所有修改都移至另一分支上，就好像“重新播放”一样<br>
变基的分支提交历史是一条直线没有分叉，实际的开发工作是并行的看上去就像是串行的<br>
rebase是将一系列提交按照原有次序依次应用到另一分支上，而merge是把最终结果合在一起<br>
只对尚未推送或还没有分享给别人的本地修改执行变基操作，从不对已提交并已推送至别处的代码执行变基操作

### docker基础
docker把源代码和运行环境和配置等组件打包成镜像，哪里运行都一样<br>
镜像是只读模板类似java类，容器是镜像的可运行实例类似java实例<br>
容器只包含应用需要的最小linux系统环境<br>
通过端口先找到docker容器再操作里面的应用程序

<img src="https://user-images.githubusercontent.com/46298170/210468205-6e7b2a1b-939a-4b97-b0cc-ce7cc4b7b47e.png" width="35%" height="35%"/>

安装所需的软件包和仓库<br>
yum install -y yum-utils

添加软件源(建议用国内源)<br>
yum-config-manager \\<br>
--add-repo \\<br>
http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo

重建索引<br>
yum makecache fast

安装Docker Engine<br>
yum install docker-ce docker-ce-cli containerd.io

启动Docker<br>
systemctl enable docker<br>
systemctl start docker<br>
service docker start<br>
测试<br>
docker version

到阿里云的[容器镜像服务 ACR]，点击[管理控制台]，再到[镜像加速器]

查看命令帮助<br>
docker 命令 --help

获取镜像，以latest作为默认标签<br>
docker pull 仓库名[:标签名]<br>
镜像是多层存储结构，下载也是一层层的去下载并给出了每一层的ID的前12位

列出镜像，一个镜像可以对应多个标签但只有唯一的ID<br>
docker images [-f]过滤器参数

设置镜像标签<br>
docker tag ID newtagname

查看镜像，容器，数据卷所占用的空间<br>
docker system df

删除虚悬镜像(dangling image仓库名和标签名都是none)<br>
docker image prune

删除镜像<br>
docker rmi ID或仓库名<br>
注意：先要取消镜像的所有标签并且没有别的镜像依赖也没有容器依赖(即使容器没有运行)<br>
docker rmi -f $(docker images -qf before=hello-world:latest)

在当前目录导出导入镜像<br>
docker save -o 文件名.tar 仓库名<br>
docker load --input 文件名.tar

运行一个容器<br>
-i 交互式 -t 终端 -d 后台运行 -p 指定端口映射(主机端口:容器端口) -v 挂载路径(主机路径:容器路径) --name 容器名字<br>
docker run -it --name=my_ubuntu ubuntu /bin/bash<br>
查看操作系统版本<br>
cat /etc/os-release<br>
退出容器并停止容器<br>
exit

查看容器信息和占用空间，包含已退出的<br>
docker ps -as

只看退出的<br>
docker ps -a -f status=exited

ctrl+p+q 退出容器但不停止容器

启动已停止的容器，重启容器，停止容器<br>
docker start/restart/stop ID

docker rm [-f]强制 ID<br>
删除停止的容器<br>
docker container prune

运行守护式容器，必须有一个前台进程不然会自动退出，默认不会进入容器<br>
docker run -d redis

跟踪日志输出<br>
docker logs -f ID或名字<br>
列出最新200条容器日志<br>
docker logs --tail=200 ID或名字

进入后台运行的容器<br>
docker exec -it ID /bin/bash   // 用exit不会导致容器的停止，attach进入则会

从容器到主机，从主机到容器，拷贝文件<br>
docker cp ID:容器内路径 主机路径<br>
docker cp 主机路径 ID:容器内路径<br>
特殊符号需要转义<br>
docker cp CorsConfig\$1.class c9b2:/usr/local/tomcat/webapps/sqc-sys/WEB-INF/classes/com/swcares/sqc/config

在当前目录导出导入容器<br>
docker export ID > 文件名.tar<br>
cat 文件名.tar | docker import - hanliang/ubuntu:7.7

<img src="https://user-images.githubusercontent.com/46298170/210467516-5783a46a-80c5-4bdf-bba2-073a46a43ee9.png" width="75%" height="75%"/><br>
<img src="https://user-images.githubusercontent.com/46298170/210467773-9a57b856-f889-4246-8304-167c4b9de542.png" width="75%" height="75%"/>

docker commit是黑箱操作，添加新的修改后的层，多次修改会使镜像臃肿
给hanliang/ubuntu7.7添加vim功能后提交成为一个新的镜像<br>
进入容器执行：apt-get update，apt-get -y install vim<br>
docker commit -m="new hanliang/ubuntu image" -a="author" ID hanliang/ubuntu:7.7.7

容器数据卷用来数据持久化，把容器内的数据保存到主机的硬盘，实现数据共享互通<br>
docker run -it --privileged=true -v /主机磁盘路径:/容器内的目录 仓库名 /bin/bash<br>
docker run -it --privileged=true -v /tmp/host_data:/tmp/docker_data --name=first hanliang/ubuntu:7.7.7 /bin/bash<br>
docker inspect ID 查看挂载"Mounts": [

继承容器数据卷，实现复用<br>
docker run -it --privileged=true --volumes-from first --name=second hanliang/ubuntu:7.7.7 /bin/bash

创建数据卷关联到容器内的目录<br>
docker volume create todo-db<br>
docker run -d -v todo-db:/etc/todos getting-started

查看数据卷信息<br>
docker volume inspect todo-db

清除docker日志文件<br>
<img src="https://user-images.githubusercontent.com/46298170/236594625-f929ceb9-f4e6-4b8f-aede-dde224408bd4.png" width="75%" height="75%"/>

### mysql-redis-mq-minio安装
https://hub.docker.com/_/mysql<br>
docker pull mysql<br>
先普通启动容器，把/etc/mysql下的配置文件全部拷贝到/var/hl_backup/mysql/conf下<br>

docker run -d -p 3306:3306 --privileged=true --name=mysql \\<br>
-v /var/hl_backup/mysql/log:/var/log \\<br>
-v /var/hl_backup/mysql/data:/var/lib/mysql \\<br>
-v /var/hl_backup/mysql/conf:/etc/mysql \\<br>
-e MYSQL_ROOT_PASSWORD=root 镜像ID

docker cp /usr/share/zoneinfo/Asia/Shanghai 容器ID:/etc/localtime 同步时间<br>
执行date查看修改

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
下载对应版本的redis.conf放到/var/hl_backup/redis/conf下<br>
requirepass 123456<br>
bind 127.0.0.1<br>
daemonize no<br>
protected-mode no

docker run -d -p 6379:6379 --privileged=true --name=redis \\<br>
-v /var/hl_backup/redis/conf:/usr/local/etc/redis \\<br>
-v /var/hl_backup/redis/data:/data \\<br>
镜像ID redis-server /usr/local/etc/redis/redis.conf

https://hub.docker.com/_/rabbitmq<br>
docker pull rabbitmq<br>
https://www.rabbitmq.com/configure.html#configuration-files<br>
把rabbitmq.conf放到/var/hl_backup/rabbitmq/conf下

docker run -d -p 5672:5672 -p 15672:15672 --name=rabbitmq \\<br>
-v /var/hl_backup/rabbitmq/conf:/etc/rabbitmq \\<br>
镜像ID

rabbitmq-plugins enable rabbitmq_management

rabbitmqctl add_user admin admin<br>
rabbitmqctl set_user_tags admin administrator<br>
rabbitmqctl set_permissions -p / admin ".\*" ".\*" ".\*"

https://hub.docker.com/r/minio/minio<br>
podman run -p 9000:9000 -p 9001:9001 \\<br>
quay.io/minio/minio server -v /var/hl_backup/minio/data:/data --console-address ":9001"<br>
http://127.0.0.1:9000/<br>
minioadmin/minioadmin