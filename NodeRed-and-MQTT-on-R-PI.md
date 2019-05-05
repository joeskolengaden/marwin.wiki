

Reference :+1: [oneguyoneblog.com](https://oneguyoneblog.com/2017/06/20/mosquitto-mqtt-node-red-raspberry-pi/) , 
               [randomnerdtutorials.com](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)

************
Setting up your own local, private and secure ‘Internet of Things’ (IoT) server is easy with Mosquitto, Node Red and a Raspberry Pi. Sometimes this route is preferable to a cloud-based IoT solution. Because ‘the cloud‘ is just someone else’s computer, and you never know where your data will end up or when they will alter or terminate their services.

In this tutorial we will set up a basic server/broker using a Raspberry Pi (any model), Mosquitto and Node Red.
***********
# Mosquitto MQTT broker
***********
MQTT (Message Queue Telemetry Transport) is a machine-to-machine messaging protocol for use on top of the TCP/IP protocol. It is designed to provide lightweight publish/subscribe communication to “Internet of Things” devices. It is commonly used for geo-tracking fleets of vehicles, home automation, sensor networks, and utility-scale data collection.

Mosquitto is a popular MQTT server (‘broker’) that has great community support and is easy to install and configure.
**********
# Node Red
**********
Node-RED is a programming tool developed by IBM for wiring together hardware devices, APIs and online services. It provides a browser-based editor that makes it easy to wire together flows using a wide range of nodes that can be deployed to its runtime in a single click.

# What can you do with Node-RED?

Node-RED makes it easy to:

Access your RPi GPIOs
Establish an MQTT connection with other boards (Arduino, ESP8266, etc)
Create a responsive graphical user interface for your projects
Communicate with third-party services (IFTTT.com, Adafruit.io, Thing Speak, etc)
Retrieve data from the web (weather forecast, stock prices, emails. etc)
Create time triggered events
Store and retrieve data from a database
Here’s a library with some [examples](http://flows.nodered.org/) of flows and nodes for Node-RED.


**********
# Installing the Mosquitto MQTT broker
**********
Download and install the required packages:

`sudo apt-get update`

`sudo apt-get install mosquitto mosquitto-clients`

The MQTT broker is now operating on your Pi’s TCP port 1883.
 You can test Mosquitto by installing the ["MQTT Lens"](https://chrome.google.com/webstore/detail/mqttlens/hemojaaeigabkbcookmlgmdigohjobjm) extension for Google Chrome.
***********
# Securing MQTT with passwords
***********
By default, Mosquitto will allow anonymous access. We will now set Mosquitto up to require usernames and passwords from clients before they can connect. Use the utility mosquitto_passwd to generate the passwords file /etc/mosquitto/passwd:

`sudo mosquitto_passwd -c /etc/mosquitto/passwd yourusernamehere`

Replace ‘yourusernamehere’ with your new username. Then create a new (empty) configuration file which tells Mosquitto to use the passwords file:

`sudo nano /etc/mosquitto/conf.d/default.conf`

In the file, copy and paste the following two lines:

`allow_anonymous false`
`password_file /etc/mosquitto/passwd`

Save the file and restart the broker:

`sudo systemctl restart mosquitto`

You can now test Mosquitto again with MQTT Lens. It will be unable to connect to the broker unless you configure it to use your username and password.

#Installing Node Red

Install the latest node.js, the run-time environment for executing JavaScript code server-side:

`sudo apt-get install nodejs`

Install Node Red:

`sudo apt-get install nodered`

or install latest version

`pi@raspberry:~ $ bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)`

Make Node Red start automatically when the Pi boots:

`sudo systemctl enable nodered.service`

Start Node Red:

`sudo node-red`

Now you can find the browser-based GUI of Node Red at http://<IP address of your Pi>:1880

#Install Node-Red-Dashboard

`npm install node-red-dashboard`

