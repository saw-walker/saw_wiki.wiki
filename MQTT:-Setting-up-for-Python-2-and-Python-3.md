This guide provides step-by-step instructions on how to install MQTT and necessary Python libraries for both Python 2 and Python 3, along with an example of how to use them to publish and subscribe to messages.

> [!NOTE]
> The following instructions were tested in Rasperry Pi (Buster) and Ubuntu (>18.04) 

# 1. Installing MQTT

MQTT (Message Queuing Telemetry Transport) is a lightweight messaging protocol commonly used in IoT (Internet of Things) applications. It is particularly useful to share data between programs running in Python 3 and Python 3. For example, you might want to run Google's mediapipe in python 3, but use the extracted markers in a Python 2 that uses other libraries that can only be used in Python 2.


To install MQTT on your system, you can use the Mosquitto MQTT broker. Follow these steps:

1. Update the package list to ensure you have the latest version of available packages:

```shell
sudo apt update
```

2. Install the Mosquitto MQTT broker:

```shell
sudo apt install mosquitto
```

3. (Optional) Install the Mosquitto client utilities for testing purposes:

```shell
sudo apt install mosquitto-clients
```

4. Check the status of Mosquitto:

```shell
sudo systemctl status mosquitto
```

# 2. Installing Python Libraries

We'll need the Paho MQTT client library for Python to interact with MQTT brokers. Here's how to install it for both Python 2 and Python 3:

## For Python 2:
```shell
sudo pip install paho-mqtt
```

## For Python 3:
```shell
sudo pip3 install paho-mqtt
```

# 3. Example: MQTT Publishing and Subscribing

Below is an example of how to use Python to publish and subscribe to MQTT messages in an object-oriented manner.

## Publisher (publisher.py):

```python
import paho.mqtt.client as mqtt
import time, sys

class MQTT_Publisher():
    def __init__(self):
        self.setup_mqtt()
        self.main()
            
    def setup_mqtt(self):
        try:
            broker = "localhost"  # MQTT broker address
            port = 1883  # MQTT broker port
            self.topic = "test"  # Topic to publish messages to

            self.client = mqtt.Client()
            self.client.connect(broker, port)
        except:
            print("[INFO] [{0}]: [MQTT_Publisher] - Failed to initialize mqtt publisher. Retrying in 1 sec".format(time.time()))
            time.sleep(1)
            self.setup_mqtt()
        return
            
    def main(self):
        print("[INFO] [{0}]: [MQTT_Publisher] - Started Ok".format(time.time()))
        while True:
            time.sleep(1)
            try:
                # Do some logic

                data = "Hello, MQTT! This is a text like message"
                self.client.publish(self.topic, data)
                               
            except KeyboardInterrupt:
                self.client.disconnect()
                sys.exit(0)
            except:
                print("[INFO] [{0}]: [MQTT_Publisher] - Unexpected error".format(time.time()))
                
if __name__ == "__main__":
    mqttPub = MQTT_Publisher()
```

## Subscriber (subscriber.py):

```python
import paho.mqtt.client as mqtt
import sys

class MQTT_Subscriber():
    def __init__(self):
        self.setup_mqtt()
        self.main()
        
    def setup_mqtt(self):
        broker = "localhost"  # MQTT broker address
        port = 1883  # MQTT broker port
        topic = "test"  # Topic to subscribe to
        
        self.client = mqtt.Client()
        self.client.connect(broker, port)

        self.client.on_message = self.on_message
        self.client.subscribe(topic)
        return
        
    def on_message(self, client, userdata, msg):
        data = str(msg.payload.decode("utf-8"))
        
        # Do some logic with the received data
        print("I received: ", data)
        return
    
    def main(self):
        try: 
            self.client.loop_forever()
        except KeyboardInterrupt:
            self.client.disconnect()
            sys,exit(0)


if __name__ == "__main__":
    mqttSub = MQTT_Subscriber()
```

# 4. Test the Example

To test the above examples, open two terminals and do the following:

1. In the first terminal run:

```shell
python publisher.py
``` 

You should see something like:

```shell
[INFO] [1709403425.99]: [MQTT_Publisher] - Started Ok
```

2. In the second terminal run:

```shell
python3 subscriber.py
``` 

You should see something like:

```shell
I received:  Hello, MQTT! This is a text like message
I received:  Hello, MQTT! This is a text like message
I received:  Hello, MQTT! This is a text like message
I received:  Hello, MQTT! This is a text like message
```
