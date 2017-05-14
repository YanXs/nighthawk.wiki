nightawk目前支持消息中间件kafka和rabbitmq的追踪  
nightawk-kafka:  
由于kafka producer发送的是key, value的byte数组，为了传递trace信息，需要在序列化时在value bytes前面加上tracing bytes。consumer端在拿到value bytes后需要判断是否含有tracing bytes，如果含有trace信息可以继续追踪。为此，使用AbstractTracingSerializer实现producer端的编码，ListenableTracingConsumer消费

Consumer:

```java
Consumer<String, byte[]> consumer = new KafkaConsumer<>(props);
ListenableTracingConsumer<String, String> listenableTracingConsumer =
      new ListenableTracingConsumer<>(consumer, Pattern.compile("test"), 
      new StringDeserializer());
        
// create brave
Brave brave = ...
listenableTracingConsumer.addListener(
        new AbstractTracingListener<String, String>(brave) {
            @Override
            public void onPayload(Payload<String, String> payload) {
                try {
                    Sleeper.JUST.sleepFor(2000, TimeUnit.MILLISECONDS);
                } catch (InterruptedException e) {
                    throw new RuntimeException(e);
                }
            }
        });
listenableTracingConsumer.start();
```

Producer:

```java
Properties props = new Properties();
props.put("tracing.component", brave);
props.put("value.serializer", "com.github.nightawk.mq.kafka.TracingSerializer");
KafkaProducer<String, byte[]> producer = new KafkaProducer<>(props);
......
```