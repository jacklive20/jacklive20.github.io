---
title: Dubbo两个重要的注解
date: 2026-11-20
updated: 2026-11-20
categories:
  - 后端
description: 从源码分析@DubboReference和@DubboService的原理，理解RPC框架发挥作用的过程
---

Dubbo是一个高性能RPC服务开发框架‌，它涉及到两个十分关键的注解：@DubboReference和@DubboService，他们是如何起到作用的？下面来浅析一下。

# @DubboReference
## 生成BeanDefinition
### 启动类上的注解@EnableDubbo
在项目启动类上标注@EnableDubbo
```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Inherited
@Documented
@EnableDubboConfig
@DubboComponentScan
public @interface EnableDubbo {
    // 省略
}
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Inherited
@Documented
@Import(DubboConfigConfigurationRegistrar.class) // 这个是关键
public @interface EnableDubboConfig {
    // 省略
}

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Import(DubboComponentScanRegistrar.class) // 这个是关键
public @interface DubboComponentScan {
    // 省略
}

```

- DubboConfigConfigurationRegistrar、DubboComponentScanRegistrar 这两个类实现了 **ImportBeanDefinitionRegistrar**接口 , 容器启动时会扫描并执行
```java
public class DubboConfigConfigurationRegistrar implements ImportBeanDefinitionRegistrar {

    @Override
    public void registerBeanDefinitions(AnnotationMetadata importingClassMetadata, BeanDefinitionRegistry registry) {
        // initialize dubbo beans
        DubboSpringInitializer.initialize(registry);
    }
}
```

> ImportBeanDefinitionRegistrar 介绍
> - 在 Spring 容器启动、解析 @Configuration 配置类的过程中，以编程的方式动态地向容器中注册额外的 Bean 定义
> - 配合 @Import：在某个 @Configuration 配置类上，使用 @Import(你的实现类.class) 将其导入
> - 容器启动阶段早期执行
> - Spring 容器启动流程 (refresh)
> │
> ├── 1. invokeBeanFactoryPostProcessors() 开始
> │   │
> │   ├── 【阶段一】执行 BeanDefinitionRegistryPostProcessor
> │   │   │
> │   │   ├── 执行 ConfigurationClassPostProcessor.postProcessBeanDefinitionRegistry
> │   │   │   ├── 解析 @Configuration 类
> │   │   │   ├── 解析 @Import 注解
> │   │   │   │   └── **🔔 触发 ImportBeanDefinitionRegistrar.registerBeanDefinitions()  <-- 在这里执行！**
> │   │   │   └── 解析 @Bean 方法、@ComponentScan 等
> │   │   │
> │   │   └── 执行其他 BeanDefinitionRegistryPostProcessor（如 MyBatis 的 MapperScannerConfigurer）
> │   │
> │   ├── 【阶段二】执行 BeanFactoryPostProcessor.postProcessBeanFactory
> │   │   │
> │   │   ├── 执行 ConfigurationClassPostProcessor.postProcessBeanFactory（增强 @Configuration 类）
> │   │   ├── 执行 PropertySourcesPlaceholderConfigurer.postProcessBeanFactory（解析 ${} 占位符）
> │   │   └── 执行其他自定义的 BeanFactoryPostProcessor
> │   │
> │   └── 结束 invokeBeanFactoryPostProcessors()
> │
> ├── 2. registerBeanPostProcessors() (注册 Bean 后置处理器)
> │
> └── 3. finishBeanFactoryInitialization() (实例化所有单例 Bean)

### Dubbo运行环境初始化

- 这两个Registrar会进行dubbo运行环境初始化，注册一堆基础设施bean定义，其中包括把ReferenceAnnotationBeanPostProcessor（处理注解的核心）

```java
// org.apache.dubbo.config.spring.util.DubboBeanUtils#registerCommonBeans
registerInfrastructureBean(
                registry,
                SpringCompatUtils.referenceAnnotationBeanPostProcessor().getName(),
                SpringCompatUtils.referenceAnnotationBeanPostProcessor());
```

- 还会注册一个DubboInfraBeanRegisterPostProcessor，它有如下特点
  - 实现BeanDefinitionRegistryPostProcessor接口
  - 在postProcessBeanFactory中，执行下面代码
```java
// register ReferenceAnnotationBeanPostProcessor early before
// PropertySourcesPlaceholderConfigurer/PropertyPlaceholderConfigurer
// for processing early init ReferenceBean
// 保证ReferenceAnnotationBeanPostProcessor 先被实例化，并加入BeanPostProcessor
// 以免具备以下两个条件的其他的BeanPostProcessor（实现了BeanFactoryPostProcessor#postProcessBeanFactory接口）
// 1.使用了dubbo相关的注解
// 2.比ReferenceAnnotationBeanPostProcessor#BeanPostProcessor 先执行（比如实现了PriorityOrdered 或 Ordered）
// 在实例化时（即所谓early-init时）报错（因为没法完成对注解的处理）
// 参看：org.apache.dubbo.config.spring.propertyconfigurer.consumer3.PropertySourcesInJavaConfigTest.ConsumerConfiguration
ReferenceAnnotationBeanPostProcessor referenceAnnotationBeanPostProcessor = beanFactory.getBean(
            ReferenceAnnotationBeanPostProcessor.BEAN_NAME, ReferenceAnnotationBeanPostProcessor.class);
// 只有把referenceAnnotationBeanPostProcessor先加到BeanPostProcessor列表中
// 其他bean实例化时，才会调用到它的实现postProcessMergedBeanDefinition和postProcessProperties            
beanFactory.addBeanPostProcessor(referenceAnnotationBeanPostProcessor);

// register PropertySourcesPlaceholderConfigurer bean if not exits
// spring boot 自带PropertySourcesPlaceholderConfigurer
// 原生spring framework是不带的，如果用户没有自定义，在这里兜底
DubboBeanUtils.registerPlaceholderConfigurerBeanIfNotExists(beanFactory, registry);

```
> 根据org.springframework.context.support.PostProcessorRegistrationDelegate#invokeBeanFactoryPostProcessors(org.springframework.beans.factory.config.ConfigurableListableBeanFactory, java.util.List<org.springframework.beans.factory.config.BeanFactoryPostProcessor>)
> （在 AbstractApplicationContext 的 refresh() 方法中被调用）规定的执行顺序
> 第一部分：实例化实现BeanDefinitionRegistryPostProcessor接口（继承自BeanFactoryPostProcessor）的bean，并执行postProcessBeanDefinitionRegistry、postProcessBeanFactory
> - 执行 ConfigurationClassPostProcessor.postProcessBeanDefinitionRegistry (ConfigurationClassPostProcessor实现PriorityOrdered接口，所以最先执行)，注册BeanDefinition到容器中
>   - 解析 @Configuration 
>   - 解析 @Import 注解
>       - **触发 ImportBeanDefinitionRegistrar.registerBeanDefinitions()，注册Dubbo的基础设施bean定义，包括DubboInfraBeanRegisterPostProcessor、ReferenceAnnotationBeanPostProcessor等**
>   - 解析 @Bean 方法、@ComponentScan 等
> - 执行实现Ordered接口的 BeanDefinitionRegistryPostProcessor#postProcessBeanDefinitionRegistry（按照order接口的顺序）
> - 执行普通的BeanDefinitionRegistryPostProcessor#postProcessBeanDefinitionRegistry，直到全部执行完毕
>   - 执行DubboInfraBeanRegisterPostProcessor，但这里只是设置了registry
> - 执行BeanDefinitionRegistryPostProcessor#postProcessBeanFactory
>   - **执行DubboInfraBeanRegisterPostProcessor，提前创建ReferenceAnnotationBeanPostProcessor实例，并更早地加入BeanPostProcessor列表**
> 
> 第二部分：实例化实现BeanFactoryPostProcessor接口的bean，并执行postProcessBeanFactory（第一部分已执行的不会再执行）
> - 扫描所有实现BeanFactoryPostProcessor接口的bean定义，并实例化（所谓的early init，也是ReferenceAnnotationBeanPostProcessor要更早实例化的原因）
> - 执行BeanFactoryPostProcessor#postProcessBeanFactory（按顺序： PriorityOrdered接口、 Ordered接口、普通）
>   - **执行ReferenceAnnotationBeanPostProcessor#postProcessBeanFactory**
> 
> org.springframework.context.support.PostProcessorRegistrationDelegate#registerBeanPostProcessors(org.springframework.beans.factory.config.ConfigurableListableBeanFactory, org.springframework.context.support.AbstractApplicationContext)
> 这个地方是通常把BeanPostProcessor实现类加入BeanPostProcessor列表的地方，执行时机要比invokeBeanFactoryPostProcessors晚，无法应对ealry init的情况


### 生成ReferenceBean定义
  ReferenceAnnotationBeanPostProcessor#postProcessBeanFactory的处理逻辑：识别所有@DubboReference的注入点，生成相应的ReferenceBean<T>定义（beanDefinition），并加入注册器（registry）

| 步骤 | 内容 | 目的 |
| --- | --- | --- |
| ① 遍历 bean definition | 识别 FactoryBean / 普通 Bean | 找出所有潜在的 @DubboReference 注入点 |
| ② 分类处理 | 跳过 ReferenceBean 本身；单独处理 Java-config @Bean 上的 @DubboReference | 兼容注解式 Java 配置 |
| ③ prepareInjection | 提前注册 ReferenceBean 的 BeanDefinition | 让 reference bean 可被 XML/其它配置共享、尽早参与装配（只是注册定义，还没有实例化） |
| ④ 移除自身 BeanDefinition | 避免重复注册 BeanPostProcessor | 规避 Spring BeanPostProcessorChecker 告警 |
| ⑤ 发布 DubboConfigInitEvent | 触发早期配置初始化监听器 | 通知相关组件做后续初始化 |

  - beanDefintion注册后，在beanFactory的beanDefinitionMap中可以见到类似这样一个条目
![Dubbo ReferenceBean 在 beanDefinitionMap 中的注册条目](image.png)

  - DubboConfigInitEvent的监听方
    - DubboConfigApplicationListener
      - 实例化DubboConfigBeanInitializer
        - 实例化各类相关manager beans（referenceBeanManager、configManager、moduleModel）
        - 实例化各类dubbo config beans
        - 初始化ReferenceBean（如果没有发生early-init，这时候应该还没有ReferenceBean生成）
    - 初始化ApplicationDeployer和ModuleDeployer（待研究）
    - DubboBootstrapApplicationListener（废弃）
    - DubboObservationAutoConfiguration（待研究，打通可观测性链路）

## 实例化
### 依赖注入
- ReferenceAnnotationBeanPostProcessor#postProcessProperties
- 实现了org.springframework.beans.factory.config.InstantiationAwareBeanPostProcessor#postProcessProperties
- 源代码如下
``` java
@Override
    public PropertyValues postProcessProperties(PropertyValues pvs, Object bean, String beanName)
            throws BeansException {
        try {
            // 扫描当前 bean 上所有带 @DubboReference/@Reference 的字段和 setter 方法
            // 结果封装为AnnotatedInjectionMetadata，并缓存
            AnnotatedInjectionMetadata metadata = findInjectionMetadata(beanName, bean.getClass(), pvs);
            // 注入前置准备（ReferenceAnnotationBeanPostProcessor#postProcessBeanFactory已调用，这里再兜底一下）
            prepareInjection(metadata);
            // 注入
            metadata.inject(bean, beanName, pvs);
        } catch (BeansException ex) {
            throw ex;
        } catch (Throwable ex) {
            throw new BeanCreationException(
                    beanName, "Injection of @" + getAnnotationType().getSimpleName() + " dependencies is failed", ex);
        }
        return pvs;
    }
```
- 注入的地方有一段关键的代码，即获取需要注入的对象org.apache.dubbo.config.spring.beans.factory.annotation.ReferenceAnnotationBeanPostProcessor#doGetInjectedBean
``` java
protected Object doGetInjectedBean(
            AnnotationAttributes attributes,
            Object bean,
            String beanName,
            Class<?> injectedType,
            AnnotatedInjectElement injectedElement)
            throws Exception {

        if (injectedElement.injectedObject == null) {
            throw new IllegalStateException(
                    "The AnnotatedInjectElement of @DubboReference should be inited before injection");
        }
        
        // injectedElement.injectedObject 为 demoService
        // 这个正是在prepareInjection时注册的beanDefinition
        return getBeanFactory().getBean((String) injectedElement.injectedObject);
    }
```

  - 由于beanDefinition 是 ReferenceBean<T>(也就是ReferenceBean<DemoService>)，是一个工厂（FactoryBean），所以会执行ReferenceBean#getObject，来进行实例化

### 获取注入对象（代理）
执行ReferenceBean#getObject
- 实际获得的是通过动态代理获得的一个代理对象
```java
public T getObject() {
        if (lazyProxy == null) {
            createLazyProxy();
        }
        return (T) lazyProxy;
}

private void createLazyProxy() {
        // set proxy interfaces
        // see also: org.apache.dubbo.rpc.proxy.AbstractProxyFactory.getProxy(org.apache.dubbo.rpc.Invoker<T>, boolean)
        List<Class<?>> interfaces = new ArrayList<>();
        // DemoService定义的接口
        interfaces.add(interfaceClass);
        // EchoService、Destroyable里定义的接口
        Class<?>[] internalInterfaces = AbstractProxyFactory.getInternalInterfaces();
        Collections.addAll(interfaces, internalInterfaces);
        if (!StringUtils.isEquals(interfaceClass.getName(), interfaceName)) {
            // add service interface
            try {
                Class<?> serviceInterface = ClassUtils.forName(interfaceName, beanClassLoader);
                interfaces.add(serviceInterface);
            } catch (ClassNotFoundException e) {
                // generic call maybe without service interface class locally
            }
        }

        // 通过动态代理的方式生成代理对象
        if (NativeDetector.inNativeImage()) {
            generateFromJdk(interfaces);
        }

        if (this.lazyProxy == null
                && (StringUtils.isEmpty(this.proxy) || CommonConstants.DEFAULT_PROXY.equalsIgnoreCase(this.proxy))) {
            generateFromJavassistFirst(interfaces);
        }

        if (this.lazyProxy == null) {
            generateFromJdk(interfaces);
        }
    }
    
    private void generateFromJavassistFirst(List<Class<?>> interfaces) {
        try {
            this.lazyProxy = Proxy.getProxy(interfaces.toArray(new Class[0]))
                    .newInstance(new LazyTargetInvocationHandler(new DubboReferenceLazyInitTargetSource()));
        } catch (Throwable fromJavassist) {
            // try fall back to JDK proxy factory
            try {
                this.lazyProxy = java.lang.reflect.Proxy.newProxyInstance(
                        beanClassLoader,
                        interfaces.toArray(new Class[0]),
                        new LazyTargetInvocationHandler(new DubboReferenceLazyInitTargetSource()));
                logger.error(
                        PROXY_FAILED,
                        "",
                        "",
                        "Failed to generate proxy by Javassist failed. Fallback to use JDK proxy success. "
                                + "Interfaces: " + interfaces,
                        fromJavassist);
            } catch (Throwable fromJdk) {
                logger.error(
                        PROXY_FAILED,
                        "",
                        "",
                        "Failed to generate proxy by Javassist failed. Fallback to use JDK proxy is also failed. "
                                + "Interfaces: " + interfaces + " Javassist Error.",
                        fromJavassist);
                logger.error(
                        PROXY_FAILED,
                        "",
                        "",
                        "Failed to generate proxy by Javassist failed. Fallback to use JDK proxy is also failed. "
                                + "Interfaces: " + interfaces + " JDK Error.",
                        fromJdk);
                throw fromJavassist;
            }
        }
    }

```

实例化出来的代理类反编译结果

```java
public class DemoServiceDubboProxy0 implements ClassGenerator.DC, DemoService, EchoService, Destroyable {
    public static Method[] methods;
    private InvocationHandler handler;

    // 业务代码运行时，调用demoService.sayHello，实际走的是这个
    public String sayHello(String var1) {
        Object[] var2 = new Object[]{var1};
        Object var3 = this.handler.invoke(this, methods[0], var2);
        return (String)var3;
    }

    public CompletableFuture sayHelloAsync(String var1) {
        Object[] var2 = new Object[]{var1};
        Object var3 = this.handler.invoke(this, methods[1], var2);
        return (CompletableFuture)var3;
    }

    public Object $echo(Object var1) {
        Object[] var2 = new Object[]{var1};
        Object var3 = this.handler.invoke(this, methods[2], var2);
        return var3;
    }

    public void $destroy() {
        Object[] var1 = new Object[0];
        this.handler.invoke(this, methods[3], var1);
    }

    public DemoServiceDubboProxy0() {
    }

    public DemoServiceDubboProxy0(InvocationHandler var1) {
        this.handler = var1;
    }
}
```

LazyTargetInvocationHandler源码

```java
public class LazyTargetInvocationHandler implements InvocationHandler {
    private final LazyTargetSource lazyTargetSource;
    private volatile Object target;

    public LazyTargetInvocationHandler(LazyTargetSource lazyTargetSource) {
        this.lazyTargetSource = lazyTargetSource;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        String methodName = method.getName();
        Class<?>[] parameterTypes = method.getParameterTypes();
        if (parameterTypes.length == 0) {
            if ("toString".equals(methodName)) {
                if (target != null) {
                    return target.toString();
                } else {
                    return this.toString();
                }
            } else if ("hashCode".equals(methodName)) {
                return this.hashCode();
            }
        } else if (parameterTypes.length == 1 && "equals".equals(methodName)) {
            return this.equals(args[0]);
        }

        if (target == null) {
            // 这里才会真正获取实际代理对象
            // 调用org.apache.dubbo.config.spring.ReferenceBean#getCallProxy
            target = lazyTargetSource.getTarget();
        }
        if (method.getDeclaringClass().isInstance(target)) {
            try {
                return method.invoke(target, args);
            } catch (InvocationTargetException exception) {
                Throwable targetException = exception.getTargetException();
                if (targetException != null) {
                    throw targetException;
                }
            }
        }
        throw new IllegalStateException("The proxied interface [" + method.getDeclaringClass() + "] contains a method ["
                + method + "] that is not implemented by the proxy class [" + target.getClass() + "]");
    }
}
```

```java
// org.apache.dubbo.config.spring.ReferenceBean#getCallProxy
private Object getCallProxy() throws Exception {
        if (referenceConfig == null) {
            synchronized (LockUtils.getSingletonMutex(applicationContext)) {
                if (referenceConfig == null) {
                    referenceBeanManager.initReferenceBean(this);
                    applicationContext
                            .getBean(
                                    DubboConfigApplicationListener.class.getName(),
                                    DubboConfigApplicationListener.class)
                            .init();
                    logger.warn(
                            CONFIG_DUBBO_BEAN_INITIALIZER,
                            "",
                            "",
                            "ReferenceBean is not ready yet, please make sure to "
                                    + "call reference interface method after dubbo is started.");
                }
            }
        }
        // get reference proxy
        // Subclasses should synchronize on the given Object if they perform any sort of extended singleton creation
        // phase.
        // In particular, subclasses should not have their own mutexes involved in singleton creation, to avoid the
        // potential for deadlocks in lazy-init situations.
        // The redundant type cast is to be compatible with earlier than spring-4.2
        if (referenceConfig.configInitialized()) {
            // 这里会创建正式的代理
            return referenceConfig.get();
        }
        synchronized (LockUtils.getSingletonMutex(applicationContext)) {
            return referenceConfig.get();
        }
    }
```

# @DubboService
- 生成BeanDefinition：ServiceAnnotationPostProcessor（实现BeanDefinitionRegistryPostProcessor#postProcessBeanDefinitionRegistry）扫描/读取注解 → 构建并注册 ServiceBean 的 BeanDefinition
- 实例化ServiceBean（ServiceConfig 子类）：afterPropertiesSet()，把自身登记进 ConfigManager + 标记 deployer pending
- DubboBootstrapApplicationListener （实现org.springframework.context.ApplicationListener#onApplicationEvent）监听 ContextRefreshedEvent（ApplicationContext 完成初始化或刷新时），执行deployer.start()
- 在deployer.start() 完成服务注册
