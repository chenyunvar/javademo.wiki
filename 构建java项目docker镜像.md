# 构建jdk11镜像 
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

# 构建java项目镜像
### 在java项目根目录下创建Dockerfile脚本
```
# Docker image for springboot file run
# VERSION 1.0.0
# Author: chenyunvar
# 基础镜像使用jdk11
FROM chenyunvar/jdk11:latest
# 作者
MAINTAINER chenyunvar<chenyun.var@qq.com>
# 映射文件
VOLUME /tmp
# 将你的jar包改名为app.jar，更换成java项目打出来的jar包
ADD domain-test-starter/target/domain-test-starter-0.0.1-SNAPSHOT.jar ./app.jar
# 这里指jar包里面填的端口，才能映射暴露出去，更换成java项目配置的端口
EXPOSE 8088
# 启动脚本
ENTRYPOINT java -Xms128m -Xmx512m -jar /app.jar
```
### 执行项目构建
```
#!/bin/bash
# java项目打包
mvn clean package
# 构建项目运行环境镜像，此命令会执行上面的dockerfile，domain_test:1.0为java项目镜像名
docker build -t domain_test:1.0  .
# 镜像打标签
docker tag domain_test:1.0 127.0.0.1:5000/domain_test:1.0
# 镜像上传到私服
docker push 127.0.0.1:5000/domain_test:1.0
# 在docker上运行java项目
docker stop domain_test
docker rm domain_test
docker run --name domain_test -d -p 8088:8088 domain_test:1.0
```
创建shell文件，运行即可在docker容器中运行java项目

![image](https://user-images.githubusercontent.com/64128942/191649458-894c03bb-c554-4680-8320-bbdcae5def05.png)
![image](https://user-images.githubusercontent.com/64128942/191649533-fac4f3d4-3932-465e-8d4d-f2c59fa52c76.png)

