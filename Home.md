cloudpush是我对于springcloud微服务框架的一个学习实践，旨在学习微服务架构的同时，实现一个基于websocket协议，可水平拓展的分布式推送产品。
# cloudpush部署
  1.启动配置中心nacos<br/>
  2.启动中间件redis,RocketMQ<br/>
  3.启动各模块cloudpush*<br/>
  4.启动客户端测试连接<br/>
## 1.启动nacos
### 准备
  * [nacos安装包](https://github.com/alibaba/nacos/releases/download/1.1.3/nacos-server-1.1.3.tar.gz)<br/>
  * [用于导入nacos的配置文件](https://github.com/liangQAQ/cloudpush/raw/master/tools/nacos_config.zip)<br/>
### 启动
  更详细的教程在[nacos官网](https://nacos.io/zh-cn/docs/quick-start.html)<br/>
  * 1.解压安装包，进入bin目录下启动,默认的账号密码均为nacos。<br/>
  ![启动1](https://github.com/liangQAQ/cloudpush/blob/master/README/wiki/nacos-start.jpg)
  ![启动2](https://github.com/liangQAQ/cloudpush/blob/master/README/wiki/nacos-login.jpg)
  * 2.导入第二部中准备的zip配置文件(直接选择整个压缩包就行，不用解压)，修改具体服务地址为自己环境的数值
  ![导入1](https://github.com/liangQAQ/cloudpush/blob/master/README/wiki/nacos-import.jpg)
  ![导入2](https://github.com/liangQAQ/cloudpush/blob/master/README/wiki/nacos-update.jpg)
## 2.启动redis,RocketMQ
  略。。网上的介绍有很多。。这里不赘述了
## 3.启动各模块cloudpush*
  * 设置各模块配置中心:<br/>
用于各服务从配置中心来获取eureka,redis,mq等中间件公共地址<br/>
路径:`cloudpush*\src\main\resources\bootstrap.properties`中<br/>
```sh
# 修改配置中心url
spring.cloud.nacos.config.server-addr=*.*.*.*:8848
```
  * 设置websocket服务节点的所在ip<br/>
  由于启动的netty端口做websocket服务而不是springboot自带的tomcat端口，不能根据服务名路由，而且这里websocket的握手请求有通过网关优先分配给较少连接数的服务的设计,所以这里需要手动配置websocket应用节点的ip，即网关通过该ip来访问到具体的websocket应用的地址(一般为与网关通信的内网地址),端口会自适不用配置(默认从9000开始绑定，启动不成功就+1再尝试绑定，直到启动成功为止),启动成功后会写入redis进行计算<br/>
路径:`cloudpush-websocket\src\main\resources\application.yml`<br/>
```
hostip: *.*.*.*
```
  * 优先启动eureka:<br/>
  注册中心优先没的说,task模块目前只用于根据连接数量计算websocket连接的动态路由,也不是运行环境的必要条件（如果不启动就是默认的等比负载）
## 4.启动客户端测试连接
  * [web测试页面](https://github.com/liangQAQ/cloudpush/raw/master/tools/client.rar)<br/>
> http的请求来触发推送示例：  
url：http://localhost:8003/portal/message/send  
method：post  
Content-Type：application/json  
body：
{
    "to": ["1606051985945"],
    "msg": {"key1":"value","key2":"value2"},
    "sendToAll": false
}  
注："to"表示推送的目的地（客户端连接时携带的channelId标识），多个以","分割，"msg"表示推送的内容。
  本人由于涉猎的广度有限。。目前只能用简单的web页面连websocket进行测试..其他客户端sdk等待大家来开发+_+.