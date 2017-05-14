Nightawk是一个基于[Zipkin](http://zipkin.io/)实现分布式链路追踪的库，zipkin官网给出的架构如下  

![image](http://opvsp0g0q.bkt.clouddn.com/architecture-1.png)

nightawk使用Java reporter [brave](https://github.com/openzipkin/brave)收集链路信息

创建brave:  
```java
<bean id="brave" class="com.github.nightawk.core.brave.BraveFactoryBean">
    <property name="serviceName" value="dubbo-simpleService1"/>
    <property name="transport" value="http"/>
    <property name="transportAddress" value="127.0.0.1:9411"/>
</bean>
```
