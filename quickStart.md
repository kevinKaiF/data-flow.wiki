整个dataflow系统分为三部分dashboard,node,dubbo-service
## 启动之前准备好
* mysql数据库
* zookeeper
## 启动步骤
1. 启动dubbo-service
data-flow将实例的配置信息，以及系统信息存放在mysql数据库。与该数据库的访问封装成dubbo，所以dubbo-service提供与该数据库交互。

执行`init.sql`初始化数据库

解压
``` 
tar -zxvf data-flow-service-assembly.tar.gz
```
修改数据库配置
```
cd data-flow-service/conf
vi db.properties
```
启动
```
sh data-flow-service/bin/start.sh
```
关闭
```
sh data-flow-service/bin/stop.sh
```
2. 启动dashboard
dashboard是个管理系统，管理实例instance的生命周期，还有系统的告警配置。

解压
``` 
tar -zxvf data-flow-dashboard-assembly.tar.gz
```
修改zk地址
```
cd data-flow-dashboard/conf
vi application.properties
```
启动
```
sh data-flow-dashboard/bin/start.sh
```
关闭
```
sh data-flow-dashboard/bin/stop.sh
```
3. 启动node
node用于运行实例instance，分为producer和consumer两种，本质上没什么区别，只是想分离生产者实例和消费者实例。
node-producer会运行producer类型的实例instance，而node-consumer会运行consumer类型的实例instance

解压
``` 
tar -zxvf data-flow-node-producer-assembly.tar.gz
```
修改zk地址
```
cd data-flow-node-producer/conf
vi application.properties
```
启动
```
sh data-flow-node-producer/bin/start.sh
```
关闭
```
sh data-flow-node-producer/bin/stop.sh
```
data-flow-node-consumer的操作同上

4. 访问http://host:9099/dashboard
![dashboard](image/dashboard-main.png)
左边栏有4个目录：
* 数据实例
 创建数据数据实例需要三个步骤：
 ![step1](image/instance-create-step1.png)
 ![step2](image/instance-create-step2.png)
 ![step3](image/instance-create-step3.png)
* 输出数据源
* 节点监控
* 系统配置