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
        print("[INFO] [{0}]: [MQTT_Publisher] - Starting".format(time.time()))
        while True:
            time.sleep(0.0001)
            try:
                # Do some logic
                data = {
                    "test": 'Hello, MQTT! This is a Json like message'
                }
                self.client.publish(self.topic, json.dumps(data))

                data = "Hello, MQTT! This is a text like message"
                self.client.publish(self.topi, data)
                               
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

class msg():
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
        self.client.loop_forever()

if __name__ == "__main__":
    mqttSub = MQTT_Subscriber()
        
```