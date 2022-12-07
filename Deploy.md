# 部署相关
1. [打包和运行jar](#打包和运行jar)

### 打包和运行jar
rmdir /s/q agentServerDir  \
mkdir agentServerDir  \
copy /y src\configIP.txt agentServerDir  \
del /f/s/q bin\configIP.txt  \
::参考eclipse打包的MANIFEST文件，用Copy required libraries into a sub-folder...  \
::使用现有的清单文件MANIFEST.MF把bin目录下的所有文件归档到agentServer.jar  \
jar cvfm agentServer.jar MANIFEST.MF -C bin/ .  \
::更新现有的归档文件，但jar in jar不能被识别到  \
jar uvf agentServer.jar -C lib/ .  \
move /y agentServer.jar agentServerDir  \
if not exist %cd%/test.txt echo "not exist"

进入目录，调用程序传参数  \
cmd /c cd C:/Program Files (x86)/Nuctech/SQCSWorkStation && Nuctech.Client.SQCS.CQWorkStation.exe argument

start jre/bin/java -jar -Djava.library.path=/home/watchlib -Dprofiles.active="test" agentServer.jar