官方网站
https://cn.dubbo.apache.org/zh-cn/ 

## 特性：
### 服务发现
默认提供 Nacos、Zookeeper 等注册中心适配并支持自定义扩展。

### 流量管控
Dubbo 提供的基于路由规则的流量管控策略
实现全链路灰度、金丝雀发布、按比例流量转发、动态调整调试时间、设置重试次数

### 通信协议
支持 HTTP/2、gRPC、TCP、REST 等任意通信协议，切换协议只需要修改一行配置，支持单个端口上的多协议发布



### 可扩展性
通过扩展 (Filter、Router、Service Discovery、Configuration 等) 自定义调用、管控行

### 认证鉴权
支持基于 TLS 的传输链路认证与加密通信以及基于请求身份的权限校验

### 可观测性
可观测指标（Metrics、Tracing、Accesslog）
了解服务运行状态，Admin 控制台、Grafana


### 丰富生态

一站式微服务生态适配：注册中心、网关、限流降级、负载均衡、一致性事务、异步消息、Tracing 等