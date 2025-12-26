Version: 3.9.1

### KRaft 모드 초기화
```
KAFKA_CLUSTER_ID=$(/opt/kafka/bin/kafka-storage.sh random-uuid)
echo $KAFKA_CLUSTER_ID

/opt/kafka/bin/kafka-storage.sh format \
  -t $KAFKA_CLUSTER_ID \
  -c /opt/kafka/config/kraft/server.properties
```

### Kafka 브로커 실행
```
/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/kraft/server.properties
```

### 토픽 생성
```
/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create --if-not-exists \
  --topic llm.request \
  --partitions 1 \
  --replication-factor 1
```

### console-consumer
```
/opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic llm.request \
  --from-beginning \
  --property print.key=true \
  --property key.separator=" | "
```