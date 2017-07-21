![dataflow结构图](image/dataflow-structure.png)
整个dataflow的结构图如上所示。<br>
设计思路就是将每一份数据同步的抽象为instance，可以理解为一个线程。<br>
Dashboard系统就是管理instance的生命周期，将instance的信息通过dubbo服务保存到db。<br>
Node则是用于执行instance的系统，Node由zookeeper进行集群管理。<br>
Dashboard启动instance时，按负载均衡的方式选中一个Node执行instance，Node可以将数据发送到不同的系统。

## dashboard
![](image/dashboard-main.png)
dashboard是个管理系统