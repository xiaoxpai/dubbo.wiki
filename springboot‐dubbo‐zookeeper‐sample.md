前置环境说明

- `JDK 17 `
- `Spring Boot-3.2.6`
- `dubbo-version-3.3` 
- `zookeeper-3.3` 


画图分析

![image](https://github.com/user-attachments/assets/02718e7c-fff6-46c0-b9e6-29a8f57dced3)



启动注册中心zookeeper

```text
2024-12-09 11:16:32,190 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -   ______                  _

2024-12-09 11:16:32,190 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -  |___  /                 | |

2024-12-09 11:16:32,190 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -     / /    ___     ___   | | __   ___    ___   _ __     ___   _ __
2024-12-09 11:16:32,190 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -    / /    / _ \   / _ \  | |/ /  / _ \  / _ \ | '_ \   / _ \ | '__|
2024-12-09 11:16:32,191 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -   / /__  | (_) | | (_) | |   <  |  __/ |  __/ | |_) | |  __/ | |
2024-12-09 11:16:32,191 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -  /_____|  \___/   \___/  |_|\_\  \___|  \___| | .__/   \___| |_|
2024-12-09 11:16:32,191 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -
| |
2024-12-09 11:16:32,191 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -
|_|
2024-12-09 11:16:32,191 [myid:] - INFO  [main:o.a.z.ZookeeperBanner@42] -
2024-12-09 11:16:32,198 [myid:] - INFO  [main:o.a.z.Environment@98] - Server environment:zookeeper.version=3.9.1-1398af177833412e9ead6b9bb737dc9fd7418a45, built on 2023-10-04 09:54 UTC
```

Maven
```xml
 <dependency>
            <groupId>org.apache.dubbo</groupId>
            <artifactId>dubbo</artifactId>
            <version>3.3.0</version>
        </dependency>
<!-- 官方文档指出，dubbo3.x版本必须使用这个依赖-->
        <dependency>
            <groupId>org.apache.dubbo</groupId>
            <artifactId>dubbo-zookeeper-curator5-spring-boot-starter</artifactId>
            <version>3.3.0</version>
        </dependency>
```



userService
- 启动类
```java
@SpringBootApplication 
@EnableDubbo
@DubboService(version = "1.0.0", timeout = 30000)
@RestController
public class UserServiceApplication {
   @Value("${server.port}")
    String port;

    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
 
    @RequestMapping("/hi")
    public String home(@RequestParam String name) {
        return "hi "+name+",i am from port:" +port;
    }
}
```
- 对外提供的接口




jobService
- 启动类
```java
@SpringBootApplication 
@EnableDubbo
@DubboService(version = "1.0.0", timeout = 30000)
@RestController
public class UserServiceApplication {
   @Value("${server.port}")
    String port;

    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
 
    @RequestMapping("/hi")
    public String home(@RequestParam String name) {
        return "hi "+name+",i am from port:" +port;
    }
}
```
- 对外提供的接口



