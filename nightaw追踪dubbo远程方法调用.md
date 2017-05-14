nightawk-dubbo3
night-dubbo3没有使用dubbo2.x.x的Filter做扩展，添加了dubbo-traker模块处理tracing信息。并为request添加了Interceptor接口，通过Interceptor修改请求。具体实现参考[dubbo3](https://github.com/YanXs/dubbo3)

在spring中配置方式

方式一：
```xml
<dubbo:tracker address="zipkin://127.0.0.1:9411" transport="http" sampler="counting" samplerate="1.0" flushinterval="2"/>
```
方式一的局限是在dubbo内部创建brave实例收集调用数据，无法追踪SQL或者redis

方式二(推荐)：
```xml
<dubbo:tracker protocol="zipkin" ref="braveRpcTrackerEngine"/>

<bean id="brave" class="com.github.nightawk.core.brave.BraveFactoryBean">
    <property name="serviceName" value="simpleService1"/>
    <property name="transport" value="http"/>
    <property name="transportAddress" value="127.0.0.1:9411"/>
</bean>

<bean id="braveRpcTrackerEngine" class="com.github.nightawk.dubbo.spring.BraveRpcTrackerEngineFactoryBean">
    <property name="brave" ref="brave"/>
</bean>
```
方式二在外部创建了brave，整个应用可以共享brave，可以收集方法内部的数据库请求等