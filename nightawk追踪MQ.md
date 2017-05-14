nightawk追踪kafka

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