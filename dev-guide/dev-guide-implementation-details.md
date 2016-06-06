[**HOME**](Home) > **开发指南**

### 实现细节

#### 初始化过程细节

##### 解析服务

* 基于dubbo.jar内的META-INF/spring.handlers配置，Spring在遇到dubbo名称空间时，会回调DubboNamespaceHandler。
* 所有dubbo的标签，都统一用DubboBeanDefinitionParser进行解析，基于一对一属性映射，将XML标签解析为Bean对象。
* 在ServiceConfig.export()或ReferenceConfig.get()初始化时，将Bean对象转换URL格式，所有Bean属性转成URL的参数。
* 然后将URL传给[Protocol扩展点]()，基于扩展点的[Adaptive机制]()，根据URL的协议头，进行不同协议的服务暴露或引用。

##### 暴露服务

**1. 只暴露服务端口：**

* 在没有注册中心，直接暴露提供者的情况下，即：
`<dubbo:service regisrty="N/A" />` 或者 `<dubbo:registry address="N/A" />`
* ServiceConfig解析出的URL的格式为：
`dubbo://service-host/com.foo.FooService?version=1.0.0`
* 基于扩展点的Adaptive机制，通过URL的 dubbo:// 协议头识别，直接调用DubboProtocol的export()方法，打开服务端口。

**2. 向注册中心暴露服务：**

* 在有注册中心，需要注册提供者地址的情况下，即: `<dubbo:registry address="zookeeper://10.20.153.10:2181" />`
* ServiceConfig解析出的URL的格式为: registry://registry-host/com.alibaba.dubbo.registry.RegistryService?export=URL.encode("dubbo://service-host/com.foo.FooService?version=1.0.0")
* 基于扩展点的Adaptive机制，通过URL的 registry:// 协议头识别，就会调用RegistryProtocol的export()方法，将export参数中的提供者URL，先注册到注册中心，再重新传给Protocol扩展点进行暴露：
dubbo://service-host/com.foo.FooService?version=1.0.0
* 基于扩展点的Adaptive机制，通过提供者URL的"dubbo://"协议头识别，就会调用DubboProtocol的export()方法，打开服务端口。

##### 引用服务

**1. 直连引用服务：**

* 在没有注册中心，直连提供者的情况下，即：
`<dubbo:reference url="dubbo://service-host/com.foo.FooService?version=1.0.0" />`
* ReferenceConfig解析出的URL的格式为：
dubbo://service-host/com.foo.FooService?version=1.0.0
* 基于扩展点的Adaptive机制，通过URL的"dubbo://"协议头识别，直接调用DubboProtocol的refer()方法，返回提供者引用。

**2. 从注册中心发现引用服务：**

* 在有注册中心，通过注册中心发现提供者地址的情况下，即：
`<dubbo:registry address="zookeeper://10.20.153.10:2181" />`
* ReferenceConfig解析出的URL的格式为：
registry://registry-host/com.alibaba.dubbo.registry.RegistryService?refer=URL.encode("consumer://consumer-host/com.foo.FooService?version=1.0.0")
* 基于扩展点的Adaptive机制，通过URL的 registry:// 协议头识别，就会调用RegistryProtocol的refer()方法，基于refer参数中的条件，查询提供者URL，如：
dubbo://service-host/com.foo.FooService?version=1.0.0
* 基于扩展点的Adaptive机制，通过提供者URL的"dubbo://"协议头识别，就会调用DubboProtocol的refer()方法，得到提供者引用。
* 然后RegistryProtocol将多个提供者引用，通过Cluster扩展点，伪装成单个提供者引用返回。

##### 拦截服务

* 基于扩展点的[Wrapper机制]()，所有的Protocol扩展点都会自动套上Wrapper类。
* 基于ProtocolFilterWrapper类，将所有Filter组装成链，在链的最后一节调用真实的引用。
* 基于ProtocolListenerWrapper类，将所有InvokerListener和ExporterListener组装集合，在暴露和引用前后，进行回调。
* 包括监控在内，所有附加功能，全部通过Filter拦截实现。

#### 远程调用细节

##### 服务提供者暴露一个服务的详细过程

[[/dev-guide/images/dubbo_rpc_export.jpg]]

上图是服务提供者暴露服务的主过程：

首先ServiceConfig类拿到对外提供服务的实际类ref(如：HelloWorldImpl),然后通过ProxyFactory类的getInvoker方法使用ref生成一个AbstractProxyInvoker实例，到这一步就完成具体服务到Invoker的转化。接下来就是Invoker转换到Exporter的过程。

Dubbo处理服务暴露的关键就在Invoker转换到Exporter的过程(如上图中的红色部分)，下面我们以Dubbo和RMI这两种典型协议的实现来进行说明：

**Dubbo的实现**

Dubbo协议的Invoker转为Exporter发生在DubboProtocol类的export方法，它主要是打开socket侦听服务，并接收客户端发来的各种请求，通讯细节由Dubbo自己实现。

**RMI的实现**

RMI协议的Invoker转为Exporter发生在RmiProtocol类的export方法，它通过Spring或Dubbo或JDK来实现RMI服务，通讯细节这一块由JDK底层来实现，这就省了不少工作量。

##### 服务消费者消费一个服务的详细过程

[[/dev-guide/images/dubbo_rpc_refer.jpg]]

上图是服务消费的主过程：

首先ReferenceConfig类的init方法调用Protocol的refer方法生成Invoker实例(如上图中的红色部分)，这是服务消费的关键。接下来把Invoker转换为客户端需要的接口(如：HelloWorld)。
关于每种协议如RMI/Dubbo/Web service等它们在调用refer方法生成Invoker实例的细节和上一章节所描述的类似。

#### 满眼都是Invoker

由于Invoker是Dubbo领域模型中非常重要的一个概念，很多设计思路都是向它靠拢。这就使得Invoker渗透在整个实现代码里，对于刚开始接触Dubbo的人，确实容易给搞混了。
下面我们用一个精简的图来说明最重要的两种Invoker：服务提供Invoker和服务消费Invoker：

[[/dev-guide/images/dubbo_rpc_invoke.jpg]]

为了更好的解释上面这张图，我们结合服务消费和提供者的代码示例来进行说明：

**服务消费者代码**

```java
public class DemoClientAction {
 
    private DemoService demoService;
 
    public void setDemoService(DemoService demoService) {
        this.demoService = demoService;
    }
 
    public void start() {
        String hello = demoService.sayHello("world" + i);
    }
}
```

上面代码中的’DemoService’就是上图中服务消费端的proxy，用户代码通过这个proxy调用其对应的Invoker(DubboInvoker、 HessianRpcInvoker、 InjvmInvoker、 RmiInvoker、 WebServiceInvoker中的任何一个)，而该Invoker实现了真正的远程服务调用。

**服务提供者代码**

```java
public class DemoServiceImpl implements DemoService {
 
    public String sayHello(String name) throws RemoteException {
        return "Hello " + name;
    }
 
}
```

上面这个类会被封装成为一个AbstractProxyInvoker实例，并新生成一个Exporter实例。这样当网络通讯层收到一个请求后，会找到对应的Exporter实例，并调用它所对应的AbstractProxyInvoker实例，从而真正调用了服务提供者的代码。Dubbo里还有一些其他的Invoker类，但上面两种是最重要的。

#### 远程通讯细节

##### 协议头约定

[[/dev-guide/images/dubbo_protocol_header.jpg]]

##### 线程派发模型

[[/dev-guide/images/dubbo-protocol.jpg]]

* Dispather: all, direct, message, execution, connection
* ThreadPool: fixed, cached






