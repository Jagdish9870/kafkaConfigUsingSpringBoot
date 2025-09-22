steps to start setup:
start kafka and Zookeeper 
       #: bin/zookeeper-server-start.sh config/zookeeper.properties
       #: bin/kafka-server-start.sh config/server. properties
kafka will run on localhost:9092 by default, and Zookeeper on localhost:2181.

Run the application
To test the message flow:
#: Send a POST request to http://localhost:8080/api/kafka/publish with a message parameter.
Observe the Kafka logs and the consumer logs in your Spring Boot console to verify
that the message is consumed.

# : curl -X POST "http://localhost:8080/api/kafka/publis?message=hello kafka"

