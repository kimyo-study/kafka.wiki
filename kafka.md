# bitnami kafka
https://hub.docker.com/r/bitnami/kafka

### docker 관리자 모드 접속
`docker exec -u 0 -it kafka bash`

### sh 
`/opt/bitnami/kafka/bin`  
docker-compose에 volumes를 통해 마운트  
![image](https://user-images.githubusercontent.com/41179265/194802939-094ef448-0777-47b2-8a5a-035864784adb.png)


토픽 목록 확인하기
```diff
Kafka v2.2+:
+ kafka-topics.sh --bootstrap-server localhost:9092 --list
Kafka v2.1 or less:
- kafka-topics.sh --zookeeper localhost:2181 --list
```
출처 : https://www.conduktor.io/kafka/kafka-topics-cli-tutorial