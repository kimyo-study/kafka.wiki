# bitnami kafka
 spring 2.7.4 -> 2.5.5 kafka template

https://hub.docker.com/r/bitnami/kafka

### docker 관리자 모드 접속
`docker exec -u 0 -it kafka bash`

### sh 
`/opt/bitnami/kafka/bin`  
docker-compose에 volumes를 통해 마운트  
![image](https://user-images.githubusercontent.com/41179265/194802939-094ef448-0777-47b2-8a5a-035864784adb.png)



```diff
Kafka v2.2+:
토픽생성
+ kafka-topics.sh --bootstrap-server localhost:9092 --topic first_topic --create --partitions 3 --replication-factor 1
토픽목록확인
+ kafka-topics.sh --bootstrap-server localhost:9092 --list

[Kafka v2.1 or less:]
토픽생성
- kafka-topics.sh --zookeeper localhost:2181 --topic first_topic --create --partitions 3 --replication-factor 1
토픽목록확인
- kafka-topics.sh --zookeeper localhost:2181 --list

```
출처 : https://www.conduktor.io/kafka/kafka-topics-cli-tutorial