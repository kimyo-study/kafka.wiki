### spring kafka metric
```java
    @Bean
    public ApplicationRunner runner(
        KafkaTemplate<String,String> kafkaTemplate,
        KafkaListenerEndpointRegistry kafkaListenerEndpointRegistry
    ){
        return args -> {
            var producerMetrics = kafkaTemplate.metrics();
            var container = kafkaListenerEndpointRegistry.getListenerContainer("clip2-listener");
            var consumerMetrics = container.metrics();
        };
    }
```
이렇게 metric 정보를 뽑아내게 되면 내가 원하는 위치에서 내가 원하는 값만 추출하거나, 그걸 정제해서 사용할 수 있음  
코드량이 증가하고, 잘못된 계산식이 나올 수 있다. 따라서 metric 을 직접 사용해서 보는 경우는 드물다 -> actuator를 사용하는 경우가 많다.  

### metric with spring actuator

### prometheus

### grafana