
# Dubbo2.6.x概述
是一个分布式服务框架，致力于提供高性能和透明化的RPC远程服务调用方案，以及SOA服务治理方案。

---

### Dubbo核心功能

1. **高性能的 RPC 通信**：Dubbo 提供高效的远程调用功能，支持多种协议和序列化方式，保证在高并发场景下的性能和稳定性。
2. **自动服务注册与发现**：通过注册中心（如 Zookeeper、Nacos 等），Dubbo 能够实现服务的自动注册和发现，简化服务管理。
3. **负载均衡**：内置多种负载均衡策略，如随机、轮询、一致性哈希等，以确保服务调用的均匀分布和高可用性。
4. **服务治理**：支持服务的动态配置和管理，包括限流、熔断、降级等机制，增强系统的弹性和稳定性。
5. **可扩展性**：Dubbo 具有高度的可扩展性，开发者可以通过 SPI（Service Provider Interface）机制自定义扩展功能。


---



### Dubbo 能做什么
1. **分布式系统设计的核心工具**：Dubbo 被设计为一个用于分布式系统的核心工具。它可以帮助解决分布式系统中的通信、服务发现、负载均衡等关键问题，开发者可以依赖 Dubbo 构建复杂的分布式系统。
2. **强调性能和易用性**：Dubbo 注重高性能，这对于需要处理大量请求的系统来说至关重要。同时，透明化的 RPC 调用意味着开发者可以更加专注于业务逻辑，而不用关心底层的通信细节，提升了开发效率。
3. **全面的服务治理**：Dubbo 不仅提供 RPC 调用功能，还包含了服务注册与发现、负载均衡、熔断、限流等完整的服务治理机制，这些功能在大规模系统中是必不可少的，有助于保证系统的稳定性和高可用性。
4. **面向 SOA 的设计**：Dubbo 的设计理念契合 SOA 架构，这意味着它特别适合于构建面向服务的系统。通过 Dubbo，企业可以实现服务的解耦和模块化，提高系统的可维护性和扩展性。


---


### 拓展

如果你想了解Dubbo是如何工作的，可以参考架构部分
- [Dubbo Architecture](https://cn.dubbo.apache.org/en/docs/v2.7/user/preface/architecture/)

![image](https://github.com/xiaoxpai/dubbo/assets/39144603/f74ba1c9-be8f-4c35-8b6f-3cefd2fd50e7)

  
![image](https://github.com/xiaoxpai/dubbo/assets/39144603/793f9643-fcd5-49ff-b2da-f9583ca55176)



### Dubbo-Admin

源码下载
- [download dubbo-admin source](https://github.com/apache/dubbo-admin/releases/tag/0.6.0)



