### 下载jdk安装包（linux版）
https://www.oracle.com/java/technologies/downloads/#java11
![image](https://user-images.githubusercontent.com/64128942/191643248-f0f9dfa2-de7a-4fd0-b1d7-293ac1b86609.png)

### 创建Dockerfile脚本
```
FROM centos:7
MAINTAINER chenyunvar <chenyun.var@qq.com>

ADD jdk-11.0.16.1_linux-x64_bin.tar.gz /usr/local/java/

ENV LANG en_US.utf8
ENV TZ Asia/shanghai
ENV JAVA_HOME /usr/local/java/jdk-11.0.16.1
ENV PATH $JAVA_HOME/bin:$PATH

CMD ["java","version"]
```
Dockerfile文件和jdk安装包放在同一目录下

![image](https://user-images.githubusercontent.com/64128942/191643594-e5310b5d-2021-4706-a7b4-ec5b9abdb184.png)

### 在Dockerfile文件目录下执行docker命令
```
# 构建镜像
docker build -t chenyunvar/jdk11:latest .
# 上传镜像到镜像仓库
docker push chenyunvar/jdk11:latest
```
制作成功的jdk11镜像：
https://hub.docker.com/repository/docker/chenyunvar/jdk11
