Reference :+1: [oneguyoneblog.com](https://oneguyoneblog.com/2017/06/20/mosquitto-mqtt-node-red-raspberry-pi/)

Setting up your own local, private and secure ‘Internet of Things’ (IoT) server is easy with Mosquitto, Node Red and a Raspberry Pi. Sometimes this route is preferable to a cloud-based IoT solution. Because ‘the cloud‘ is just someone else’s computer, and you never know where your data will end up or when they will alter or terminate their services.

In this tutorial we will set up a basic server/broker using a Raspberry Pi (any model), Mosquitto and Node Red.

# Mosquitto MQTT broker

MQTT (Message Queue Telemetry Transport) is a machine-to-machine messaging protocol for use on top of the TCP/IP protocol. It is designed to provide lightweight publish/subscribe communication to “Internet of Things” devices. It is commonly used for geo-tracking fleets of vehicles, home automation, sensor networks, and utility-scale data collection.

Mosquitto is a popular MQTT server (‘broker’) that has great community support and is easy to install and configure.

# Node Red

Node-RED is a programming tool developed by IBM for wiring together hardware devices, APIs and online services. It provides a browser-based editor that makes it easy to wire together flows using a wide range of nodes that can be deployed to its runtime in a single click.

# Installing the Mosquitto MQTT broker

Download and install the required packages:

`sudo apt-get update`
`sudo apt-get install mosquitto mosquitto-clients`