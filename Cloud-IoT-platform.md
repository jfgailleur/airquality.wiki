Cloud IoT platform

# Requirements:
* online, ondemand, selfservice
* store events/data points
* display dashboards
* share online real-time dashboards


# Standards:
[MQTT](http://mqtt.org/)
MQTT is a machine-to-machine (M2M)/"Internet of Things" connectivity protocol. It was designed as an extremely lightweight publish/subscribe messaging transport.


# Current evaluation
## InitialState.com
Online storage and graphs
Pro: easy to stream data from python code (Streamer package), store event data for long time (if I got it right)
Con: not free yet store event data, cannot share public dashboard (or has to be on the highest tier)
Online storage and graphs
https://github.com/InitialState/grovepi/wiki
http://support.initialstate.com/knowledgebase/articles/590085-how-to-stream-events-in-python

## freeboard.io
https://freeboard.io
Example using dweet.io
Pro: very easy to use (at least with dweet.io), push JSON docs, public shared boards 
Con: have to pay to capture event history (an can keep only one month back)
http://helloraspberrypi.blogspot.ca/2015/04/iot-at-dweetio-python-on-rpi-2-to-send.html
library python for dweet.io: https://github.com/bliti/pydweet

# to investigate from magpi March 2017
Particule Cloud
Cayenne
Resign.io

# To investigate
https://www.intorobotics.com/complete-list-of-best-iot-platforms/

## allthingstalk.com
http://docs.allthingstalk.com/tutorials/setup-raspberry-pi-rapid-development-kit/



## thinger.io
https://thinger.io/
How to send event from RaspberryPi: https://github.com/thinger-io/Docs/tree/gh-pages/linux

# Big Players
## Amazon

## Google

## IBM
https://www.ibm.com/internet-of-things/platform/watson-iot-platform/
Based on BlueMix

## SAP
https://www.sap.com/canada/product/technology-platform/iot-platform-cloud.html
https://www.sap.com/solution/internet-of-things/iot-platform.html