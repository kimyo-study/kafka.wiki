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
```yml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```
![image](https://user-images.githubusercontent.com/41179265/194983198-64e68d7e-8a23-4f28-8876-87832343bae6.png)

![image](https://user-images.githubusercontent.com/41179265/194983175-f5e4eb3d-1faf-457c-97dd-a0f013bd235e.png)  
사용 -> `{host}/actuator/metrics/kafka.consumer.fetch.manager.fetch.size.avg`

### prometheus
https://mvnrepository.com/artifact/io.micrometer/micrometer-registry-prometheus
```yml
management:
  endpoints:
    web:
      exposure:
        include: "metrics, prometheus"
```
![image](https://user-images.githubusercontent.com/41179265/194984095-39be5e5f-1b76-487a-b2c3-70e00c19fe69.png)
스프링 2.5.5 -> 2.7.4
프로메테우스 1.9.4
![image](https://user-images.githubusercontent.com/41179265/194984129-97844d73-4b83-4edf-b06e-922670cc2890.png)


### grafana