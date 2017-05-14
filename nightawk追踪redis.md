nightawk追踪redis

nightawk-redis使用[Byte Buddy](http://bytebuddy.net/#/)生成jedis代理，拦截jedis方法调用，详见JedisInterceptor。使用JaRedisFactory代替JedisFactory生成代理对象，JaRedisPool代替JedisPool，JaRedisSentinelPool代替JedisSentinelPool实现

```java
JaRedis.Builder builder = new JaRedis.Builder();
Jedis jedis = builder.build();
String key = UUID.randomUUID().toString();
String value = UUID.randomUUID().toString();
jedis.set(key, value);

JedisPoolConfig config = new JedisPoolConfig();
JaRedisPool pool = new JaRedisPool(config, "127.0.0.1", 6379);
Jedis jedis = pool.getResource();
jedis.set("hello", "world");
```