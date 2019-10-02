cloudpush是我对于springcloud微服务框架的一个学习实践，旨在学习微服务架构的同时，实现一个基于websocket协议，可水平拓展的分布式推送产品。
# cloudpush部署
  1.启动配置中心nacos<br/><br/>
  2.启动中间件redis,RocketMQ<br/><br/>
  3.启动各模块cloudpush*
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
## 2.启动各模块cloudpush*