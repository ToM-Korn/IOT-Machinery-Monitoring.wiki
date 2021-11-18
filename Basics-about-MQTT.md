
## Existing Platforms 
AWS works with MQTT
Bosh seems to build on AWS so they also work with MQTT

## Literature 
https://mqtt.org/

https://www.amazon.com/dp/B07JBRCWWZ

https://docs.aws.amazon.com/iot/latest/developerguide/mqtt.html

https://docs.bosch-iot-suite.com/hub/how-to/protocol-adapters/mqttadapter/



## Differences at AWS 
AWS IoT differences from MQTT version 3.1.1 specification
The message broker implementation is based on the MQTT v3.1.1 specification, but it differs from the specification in these ways:

* AWS IoT supports MQTT quality of service (QoS) levels 0 and 1 only. AWS IoT doesn't support publishing or subscribing with QoS level 2. When QoS level 2 is requested, the message broker doesn't send a PUBACK or SUBACK.

* In AWS IoT, subscribing to a topic with QoS level 0 means that a message is delivered zero or more times. A message might be delivered more than once. Messages delivered more than once might be sent with a different packet ID. In these cases, the DUP flag is not set.

* When responding to a connection request, the message broker sends a CONNACK message. This message contains a flag to indicate if the connection is resuming a previous session.

* Before sending additional control packets or a disconnect request, the client must wait for the CONNACK message to be received on their device from the AWS IoT message broker.

* When a client subscribes to a topic, there might be a delay between the time the message broker sends a SUBACK and the time the client starts receiving new matching messages.

* When a client uses the wildcard character # in the topic filter to subscribe to a topic, all strings at and below its level in the topic hierarchy are matched. However, the parent topic is not matched. For example, a subscription to the topic sensor/# receives messages published to the topics sensor/, sensor/temperature, sensor/temperature/room1, but not messages published to sensor. For more information about wildcards, see Topic filters.

* The message broker uses the client ID to identify each client. The client ID is passed in from the client to the message broker as part of the MQTT payload. Two clients with the same client ID can't be connected concurrently to the message broker. When a client connects to the message broker using a client ID that another client is using, the new client connection is accepted and the previously connected client is disconnected.

* On rare occasions, the message broker might resend the same logical PUBLISH message with a different packet ID.

* Subscription to topic filters that contain a wildcard character can't receive retained messages. To receive a retained message, the subscribe request must contain a topic filter that matches the retained message topic exactly.

* The message broker doesn't guarantee the order in which messages and ACK are received.