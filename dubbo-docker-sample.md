为了适应docker网络环境（尤其是指bridge、joined等隔离环境），dubbo提供了两个额外的系统属性:  
* register.address.ip 注册到注册中心的ip地址  
* register.address.port 注册到注册中心的端口，同时也是TCP监听端口  
不论注册哪个ip，dubbo默认始终是绑定0.0.00:port地址，其中port受具体配置影响 

下面介绍sample工程本地运行流程： 
 
1. 首先，clone工程到本地 
```sh
git clone xxx
cd dubbo-docker-sample
```
2. 本地maven打包  
```sh
mvn clean install  
```
3. docker build构建镜像  
```sh
docker build --no-cache -t dubbo-docker-sample . 
```
Dockerfile
```sh
FROM openjdk:8-jdk-alpine
ADD target/dubbo-docker-sample-0.0.1-SNAPSHOT.jar app.jar
ENV JAVA_OPTS=""
ENTRYPOINT exec java $JAVA_OPTS -jar /app.jar
```
4. 从镜像创建容器并运行
```sh
docker run -e "JAVA_OPTS=-Ddubbo.address.ip=30.5.97.7 -Ddubbo.address.port=20880" -p 20880:20880 -it dubbo-docker-sample
```
假设宿主机ip为30.5.97.7。    
启动容器后，注册到注册中心的provider地址为：30.5.97.7:20880，容器的监听地址为：0.0.0.0:20880  

5. 测试
从另外一个宿主机或容器执行：`telnet 30.5.97.7 20880`，测试网络是否通畅
