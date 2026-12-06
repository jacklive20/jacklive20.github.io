---
title: Spring Boot 启动原理
date: 2026-12-03
updated: 2026-12-03
categories:
  - 后端
description: 分析Spring Boot 启动原理 和 可能导致启动慢的原因
---


# Spring启动类

## 基础结构

```java
package com.example.myapplication;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

## 相关注解

### @SpringBootApplication

- 三个注解的复合

| 组成注解 | 作用 |
| --- | --- |
| `@SpringBootConfiguration` | 标识这是一个配置类，是 `@Configuration` 的派生，允许在启动类中直接定义 `@Bean`。 |
| `@EnableAutoConfiguration` | 开启 Spring Boot 的自动配置机制，根据 classpath 中的依赖自动装配 Bean。 |
| `@ComponentScan` | 开启组件扫描，**默认扫描启动类所在包及其所有子包**下的 `@Component`、`@Service`、`@Controller` 等。 |

#### @SpringBootConfiguration

**由@Configuration和@Indexed两个注解组成**
- **@Configuration**：决定了 @SpringBootConfiguration 标注的类是一个**配置类**，其内部用 @Bean 标记的方法所返回的实例会被注册到 Spring 容器中
- **@Indexed**：这是一个性能优化注解。它会在编译时向 META-INF/spring.components 文件中添加一个条目，**这样 Spring 在扫描组件时，可以利用索引快速定位候选组件，加速应用启动**

#### @EnableAutoConfiguration

**由@Import({AutoConfigurationImportSelector.class}) 和 @AutoConfigurationPackage 两个注解组成**
- AutoConfigurationImportSelector**负责加载候选配置**，会去读取所有依赖jar包下面的文件路径，从中获取所有候选的自动配置类的全限定名
  - my-lib/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports （Spring Boot 2.7+ 版本）
  - my-lib/src/main/resources/META-INF/spring.factories （更早的版本）
  - 这两个配置文件在项目会被第三方作为jar包引用时人工定义，如果是在自己的项目里，一般用@Configuration指定配置类
- 条件化筛选：候选配置类并不会全部生效，它们会经过 @Conditional 系列注解（加在候选配置类上或者里头的bean中）的严格筛选
- 最终通过筛选的配置类会被注册到 Spring 容器中，完成自动装配

#### @ComponentScan

- 用于指示 Spring 扫描指定包（及其子包）下的组件，并将它们自动注册为容器中的 Bean
- 是 XML 配置 `<context:component-scan>` 的注解式等价物
- 通常与 @Configuration 等配合使用
- **生效条件**：@ComponentScan 放在任何带有 @Configuration 的类上，只要这个配置类本身能被应用的入口（如 main 方法加载的配置）扫描到
- **扫描路径**
  - 如果不指定任何路径，@ComponentScan 会默认以**声明该注解的类所在的包为起点**进行扫描（需要**避免“默认包”（Default Package）**）

  > 默认包：
  > - 即未命名包（Unnamed Package）
  > - 一个 Java 类没有写 package 声明，它就不属于任何具名包，就位于“默认包”中
  > - 不能被其他包中的类 import
  > 
  > **扫描范围异常**：如果 @ComponentScan 声明在默认包中的类上，并且没有指定 basePackages，Spring 可能把扫描起点理解为 classpath 根路径，从而去扫描整个 classpath，包括大量第三方 jar，**导致启动变慢甚至扫描到不该加载的类**

  - 可以通过以下属性显式指定扫描路径
    - basePackages / value：直接指定包名字符串（value 是 basePackages 的别名）
    - basePackageClasses：指定一个或多个类的 Class 对象，**Spring 会扫描这些类所在的包**。这种方式是**类型安全**的，能避免因包名重构而出现的硬编码错误
- **扫描范围**
  - 默认情况下，@ComponentScan 会寻找带有 @Component、@Repository、@Service、@Controller 以及 @Configuration 注解的类
  - 可以通过 includeFilters 和 excludeFilters 来精确控制扫描范围
  - @ComponentScan.Filter 支持以下五种类型

| 过滤器类型 | 作用 |
| --- | --- |
| **ANNOTATION**（默认） | 根据注解筛选，例如扫描所有标有 `@Service` 的类 |
| **ASSIGNABLE_TYPE** | 根据类型筛选，例如扫描所有 `Animal` 接口的实现类 |
| **ASPECTJ** | 使用 AspectJ 表达式进行筛选 |
| **REGEX** | 使用正则表达式匹配类的全限定名 |
| **CUSTOM** | 自定义过滤器，需实现 `TypeFilter` 接口 |

- @SpringBootConfiguration 中的 @ComponentScan

```java
@ComponentScan(
    excludeFilters = {@Filter(
    type = FilterType.CUSTOM, // 自定义过滤器
    classes = {TypeExcludeFilter.class}  // 过滤器的具体实现
), @Filter(
    type = FilterType.CUSTOM,
    classes = {AutoConfigurationExcludeFilter.class}
)}
)
```

#### @Import

- 导入第三方库或模块的配置，且不想依赖组件扫描（@ComponentScan）来发现其配置时

```java
// ExternalSmsClient 不在启动类所在的包下，但又要创建为bean时
@SpringBootApplication
@Import(ExternalSmsClient.class)
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

- 替代组件扫描，实现精确控制

```java
// 不使用注解@SpringBootApplication，而替换成下面这三个注解时
// 需要通过@Import指定需要创建为bean的类或者component类
@SpringBootConfiguration
@EnableAutoConfiguration
@Import({OrderService.class, AuditConfig.class})
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

- 聚合分散的配置，如@Import({ SomeConfiguration.class, AnotherConfiguration.class })

## Spring 容器启动

- 关键语句 `SpringApplication.run(MyApplication.class, args)`
- 主要流程
  - **创建应用上下文（Create ApplicationContext）**：根据你的 classpath（类路径）自动推断并创建合适的 ApplicationContext 实例。例如，如果检测到 Servlet 相关的类，它会创建 Web 应用上下文；否则，可能创建标准应用上下文
  - **注册命令行属性源 (Register CommandLinePropertySource)**：将你传递给 main 方法的命令行参数（args）转化为 Spring 环境中的属性，使其可以在应用中被访问和使用
  - **刷新应用上下文 (Refresh Context)**：这是最核心的一步。它会加载所有的单例 Bean，触发自动配置 (Auto-configuration)，并完成依赖注入。简而言之，就是实例化所有组件并建立它们之间的关系，让整个应用“活”起来
  - **触发启动运行器 (Trigger Runners)**：在上下文刷新完成后，它会查找并执行所有实现了 CommandLineRunner 或 ApplicationRunner 接口的 Bean。这为你提供了一个“应用已启动，可以执行自定义初始化逻辑”的钩子

# Spring 启动慢

## 主要原因

### I/O阻塞

- **数据库连接池初始化**：HikariCP默认在启动时创建minimum-idle数量的连接。如果数据库网络延迟高或连接数设得较大，这一步可能阻塞数秒甚至更久
- **配置中心/注册中心拉取**：连接Nacos、Apollo等配置中心时，如果网络抖动，可能触发失败重试机制（默认会重试多次），从而耗时叠加
- **消息队列连接**：建立RabbitMQ、Kafka连接也会阻塞启动
- **其他阻塞情况**：在@PostConstruct、afterPropertiesSet、init-method 等方法中中执行远程调用、预热缓存、加载大文件等操作

### 组件扫描与类加载

- **组件扫描范围过大**：@ComponentScan默认扫描主类所在包及子包。如果路径设置过宽（如com），或者出现默认包问题，可能会扫描并加载大量第三方库中无用的@Component和@Configuration类，造成显著开销
