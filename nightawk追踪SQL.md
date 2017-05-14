nightawk追踪SQL
nightawk-jdbc提供如下几种方式监控数据库:
    -- nightawk-commons-jdbc   提供对commons-dbcp BasicDataSource的监控  
    -- nightawk-mybatis 利用mybatis Interceptor机制提供数据库查询监控功能  
    -- nightawk-mysql   提供mysql数据库查询监控功能，如果程序中使用了mybatis推荐使用nightawk-mybatis(不可重复使用)  
    -- nightawk-druid   利用[druid](https://github.com/alibaba/druid)数据源Filter机制，实现TracingFilter监控数据库(与nightawk-mybatis不可重复使用)  
    -- nightawk-tomcat-jdbc  提供对tomcat-jdbc的监控  

* nightawk-mybatis
nightawk-mybatis利用mybatis的Interceptor实现扩展点，详见TracingInterceptor类，目前支持mysql、oracle、DB2 SQL查询和更新时间，
如果要支持支持其他数据库需要扩展DBUrlParser

```xml
<bean id="datasourceMySqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="dataSource" ref="dataSource_mysql"/>
    <property name="plugins">
        <bean class="com.github.nightawk.jdbc.mybatis.MybatisTracingInterceptor">
            <property name="statementTracer" ref="statementTracer"/>
        </bean>
    </property>
</bean>

<bean id="brave" .../>

<bean id="clientTracerMBean" class="com.github.nightawk.core.ClientTracerMBean">
    <constructor-arg value="#{brave.clientTracer()}"/>
</bean>
<bean id="statementTracer" class="com.github.nightawk.jdbc.StatementTracer"/>

<bean id="dataSource_mysql" class="com.github.nightawk.jdbc.mybatis.BasicDataSourceAdapter">
    <constructor-arg ref="dataSource_mysql_origin"/>
</bean>

<bean id="dataSource_mysql_origin" class="org.apache.commons.dbcp.BasicDataSource">
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="url" value="jdbc:mysql://127.0.0.1:3306/test?autoReconnect=true"/>
    <property name="username" value="root"/>
    <property name="password" value="root"/>
</bean>
```

* nightawk-mysql

如果项目中没有使用mybatis框架，对于mysql数据库可以利用MYSQL-JDBC中的StatementInterceptorV2机制拦截statement的执行，nightawk-mysql代码与
[brave-mysql](https://github.com/openzipkin/brave)相同，稍作修改的地方是只关心PreparedStatement的执行情况

```xml
<bean id="brave" .../>

<bean id="clientTracerMBean" class="com.github.nightawk.core.ClientTracerMBean">
    <constructor-arg value="#{brave.clientTracer()}"/>
</bean>

<bean id="statementTracer" class="com.github.nightawk.jdbc.StatementTracer"/>
    
<bean id="preparedStatementInterceptor" class="com.github.nightawk.sphex.mysql.PreparedStatementInterceptor">
    <property name="statementTracer" ref="statementTracer"/>
</bean>
```
修改URL: database.url=jdbc:mysql://127.0.0.1:3306/test?statementInterceptors=com.nightawk.mysql.PreparedStatementInterceptor

* nightawk-druid

如果项目中使用[druid](https://github.com/alibaba/druid)作为数据源，可以使用TracingFilter监控追踪数据库

```xml
<bean id="brave" .../>

<bean id="clientTracerMBean" class="com.github.nightawk.core.ClientTracerMBean">
    <constructor-arg value="#{brave.clientTracer()}"/>
</bean>
<bean id="statementTracer" class="com.github.nightawk.jdbc.StatementTracer"/>

<bean id="dataSource_mysql" class="com.alibaba.druid.pool.DruidDataSource" init-method="init"
          destroy-method="close">
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="url" value="jdbc:mysql://127.0.0.1:3306/test?autoReconnect=true"/>
    <property name="username" value="root"/>
    <property name="password" value="root"/>
    <property name="proxyFilters">
        <list>
           <ref bean="tracingFilter"/>
        </list>
    </property>
</bean>

<bean id="tracingFilter" class="com.github.nightawk.sphex.druid.TracingFilter">
    <property name="statementTracer" ref="statementTracer"/>
</bean>
```

* nightawk-basic
BasicDataSource本身并没有提供Interceptor或者Filter机制对Statement进行拦截，对BasicDataSource进行扩展，扩展类SphexBasicDataSource
以及后面对于DelegatingPreparedStatement的扩展

```xml
<bean id="brave" .../>

<bean id="clientTracerMBean" class="com.github.nightawk.core.ClientTracerMBean">
    <constructor-arg value="#{brave.clientTracer()}"/>
</bean>
<bean id="statementTracer" class="com.github.nightawk.jdbc.StatementTracer"/>

<bean id="basicDataSourceInterceptor" class="com.github.nightawk.jdbc.basic.BasicDataSourceTracingInterceptor">
    <constructor-arg ref="statementTracer"/>
</bean>

<bean id="dataSource_mysql_origin" class="com.github.nightawk.jdbc.basic.SphexBasicDataSource">
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="url" value="jdbc:mysql://127.0.0.1:3306/test?autoReconnect=true"/>
    <property name="username" value="root"/>
    <property name="password" value="root"/>
    <property name="interceptors">
        <list>
            <ref bean="basicDataSourceInterceptor"/>
        </list>
    </property>
</bean>
```

* nightawk-tomcat-jdbc
基于tomcat-jdbc的JdbcInterceptor扩展点，实现对数据库的监控

```xml
<bean id="brave" .../>

<bean id="clientTracerMBean" class="com.github.nightawk.core.ClientTracerMBean">
    <constructor-arg value="#{brave.clientTracer()}"/>
</bean>

<bean id="statementTracer" class="com.github.nightawk.jdbc.StatementTracer"/>

<bean id="tracingMBean" class="com.github.nightawk.jdbc.tomcat.TracingInterceptorMBean">
    <constructor-arg ref="statementTracer"/>
</bean>

<bean id="dataSource_tomcat_jdbc" class="org.apache.tomcat.jdbc.pool.DataSource">
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="url" value="jdbc:mysql://127.0.0.1:3306/test?autoReconnect=true"/>
    <property name="username" value="root"/>
    <property name="password" value="root"/>
    <property name="jdbcInterceptors" value="com.github.nightawk.jdbc.tomcat.TomcatDataSourceTracingInterceptor"/>
</bean>
```