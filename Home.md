![dataflow结构图](image/dataflow-structure.png)
整个dataflow的结构图如上所示。<br>
设计思路就是将每一份数据同步的抽象为instance，可以理解为一个线程。<br>
Dashboard系统就是管理instance的生命周期，将instance的信息通过dubbo服务保存到db。<br>
Node则是用于执行instance的系统，Node由zookeeper进行集群管理。<br>
Dashboard启动instance时，按负载均衡的方式选中一个Node执行instance，Node可以将数据发送到不同的系统。

## dashboard
![](image/dashboard-main.png)
dashboard是个管理系统管理，有数据实例、输出数据源、节点监控和系统配置这个四个目录。
### 数据实例
数据实例用于管理instance的创建，修改，删除，启动，关闭。
### 输出数据源
配置instance需要输出的地方。
### 节点监控
监控producer和consumer两种类型的节点，可以查看节点同步的最后位置以及异常日志。
### 系统配置
目前主要配置Node系统的告警，暂时只支持邮件告警。
