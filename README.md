# rydex-backend
Taxi app (backend)

Kafka:
To open docker container:

docker exec -it broker bash

- Display all Kafka topics

```
/opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

If it's empty, create a new topic

```
/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic test-topic \
  --partitions 1 \
  --replication-factor 1
```

Display topic details

```
/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --topic test-topic
```

Send message into topic:

```
/opt/kafka/bin/kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic test-topic
```

Write message
```
Hello Kafka!
My first message
Testing Kafka from Docker
```

Read messages

```
docker exec -it broker bash
```
Then run 

```
/opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic test-topic \
  --from-beginning
```

Exit the container

```
exit
```

![img.png](img.png)
