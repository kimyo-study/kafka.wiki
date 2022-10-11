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
![image](https://user-images.githubusercontent.com/41179265/194984562-45bf800e-84d2-487d-ad8f-11a25cac2262.png)  
![image](https://user-images.githubusercontent.com/41179265/194984518-9a0576f9-9cd2-4383-b208-0ecbc7f796bc.png)  
사용 -> `{host}/actuator/metrics/kafka.consumer.fetch.manager.fetch.size.avg`

### prometheus
https://mvnrepository.com/artifact/io.micrometer/micrometer-registry-prometheus

[application.yml]  
```yml
management:
  endpoints:
    web:
      exposure:
        include: "metrics, prometheus"
```

[build.gradle]  
```diff
plugins {
-    id 'org.springframework.boot' version '2.5.5'
+    id 'org.springframework.boot' version '2.7.4'
    id 'io.spring.dependency-management' version '1.0.14.RELEASE'
    id 'java'
}
...

dependencies {
+    implementation 'io.micrometer:micrometer-registry-prometheus:1.9.4'
...
}
```

docker-image : `bitnami/prometheus`  



### grafana