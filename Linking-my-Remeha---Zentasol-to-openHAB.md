# Introduction

When looking for a way to extract data from my Remeha Zentasol, I first ran into commercial solutions which costed over € 100 and where not available for sale in the Netherlands. After that I ran into some abstract sketches for a DIY connector between the Zentasol and a normal serial connection. It kept lingering in the back of my head for months. All I remembered in the end was that the protocol of Zentasol had something to do with RS485. One day when I was shopping on aliexpress.com I searched for it and found for 82 cents, so that was worth a try.

# Setting it up

After some weeks it arrived and when I connected it to my Zentasol and connected to the port I got garbage. But when I switched the two wires, I got a datagram every X seconds. Hooray data. 

# Interpreting data

Next step was interpreting the data, I first tried it myself and then found this abondend project on Googlecode, thanks @andywhite. I still had the problem that I had to found what part of the datagram actually had which meaning. For that I used the configuration of the original Windows software, they contain a bunch of XML's which specificy the meaning of all datagrams. It took me some time to find the correct one but succeeded.

# Publishing the data over MQTT

The data of the Zentasol is received every minute via a crontab:

```
* * * * * /usr/local/bin/vbus_publisher.py
```

The python script which is called, is the following:

```python
#!/usr/bin/env python3

import json
import time
import subprocess

from subprocess import call

import paho.mqtt.client as mqtt

client = mqtt.Client()

client.connect("localhost", 1883, 60)

client.loop_start()

vbus = subprocess.Popen(('cat', '/dev/ttyUSB0'), stdout=subprocess.PIPE)
output = subprocess.check_output(('/usr/local/bin/vbusdecode', '0,15,0.1', '2,15,0.1', '4,15,0.1', '6,8,1', '13,8,1', '7,8,1', '10,15,1', '12,8,1', '16,32,0.1', '-c', '1'), stdin=vbus.stdout)
vbus.stdout.close()
values = output.decode('utf-8').split(' ')
if float(values[0]) < 200.0 and float(values[0]) > -100.0:
    client.publish("events/solar_heating/vbusPi/TC", "{ \"name\": \"temp\", \"type\": \"float\", \"value\": " + values[0] + "}")
    client.publish("events/solar_heating/vbusPi/CD", "{ \"name\": \"temp\", \"type\": \"float\", \"value\": " + values[1] + "}")
    client.publish("events/solar_heating/vbusPi/CU", "{ \"name\": \"temp\", \"type\": \"float\", \"value\": " + values[2] + "}")
    client.publish("events/solar_heating/vbusPi/P1/raw", values[3])
    client.publish("events/solar_heating/vbusPi/P1S/raw", values[4])
    client.publish("events/solar_heating/vbusPi/P2/raw", values[5])
    client.publish("events/solar_heating/vbusPi/LS/raw", values[6])
    client.publish("events/solar_heating/vbusPi/Ph/raw", values[7])
    client.publish("events/solar_heating/vbusPi/KWH", "{ \"name\": \"kwh\", \"type\": \"float\", \"value\": " + values[8] + "}")

client.loop_stop()
```

### Some background about my MQTT-topics.

My MQTT topics end with `/raw` if they only contain a value, otherwise they should contain JSON. I have another component in my network which republish the json on both the `/raw` subtopic and as a persistent message which includes a timestamp.

solar_boiler.items:

```
Group Solar_Boiler_Chart			(Solar_Boiler)
Number Solar_Boiler_TC  "Temperatuur collector [%.1f °C]" <temperature> 	(Temperature, Solar_Boiler_Chart, gChart, gMyOpenHAB, gHistory)	{mqtt="<[k1:events/solar_heating/vbusPi/TC/raw:state:default]"}
Number Solar_Boiler_CU_Max 		"Todays Maximum [%.1f °C]"		<temperature>
Number Solar_Boiler_CU_Min 		"Todays Minimum [%.1f °C]"		<temperature>
Number Solar_Boiler_CU  "Temperatuur voorraadvat (hoog) [%.1f °C]"  <temperature>	(Temperature, Solar_Boiler_Chart, gChart, gMyOpenHAB, gHistory)	{mqtt="<[k1:events/solar_heating/vbusPi/CU/raw:state:default]"}
Number Solar_Boiler_CD  "Temperatuur voorraadvat (laag) [%.1f °C]"  <temperature>	(Temperature, Solar_Boiler_Chart, gChart, gMyOpenHAB, gHistory)	{mqtt="<[k1:events/solar_heating/vbusPi/CD/raw:state:default]"}
Number Solar_Boiler_P1  "Toerental pomp 1 [%d]"  	(gHistory)	{mqtt="<[k1:events/solar_heating/vbusPi/P1/raw:state:default]"}
Number Solar_Boiler_P1S  "Snelheid pomp 1 [%d]"  	(gHistory)	{mqtt="<[k1:events/solar_heating/vbusPi/P1S/raw:state:default]"}
Number Solar_Boiler_LS  "Level sensor [%d]"  	(gHistory, gMyOpenHAB)	{mqtt="<[k1:events/solar_heating/vbusPi/LS/raw:state:default]"}
Number Solar_Boiler_Ph  "Fase [MAP(solar_phases.map):%d]"  	(gHistory, gMyOpenHAB)	{mqtt="<[k1:events/solar_heating/vbusPi/Ph/raw:state:default]"}
Number Solar_Boiler_KWH  "Virtuele opbrengst [%.1f KWH]"  	(gHistory)	{mqtt="<[k1:events/solar_heating/vbusPi/KWH/raw:state:default]"}

Number Solar_Boiler_Chart_Period		"Chart Period"
```

default.sitemap:

```
Text item=Solar_Boiler_CD icon="wind" valuecolor=[Solar_Boiler_Ph=="0"="lightgray",Solar_Boiler_Ph>0="green"] {
			Frame {
				Text item=Solar_Boiler_CU_Max valuecolor=[>25="orange",>15="green",>5="orange",<=5="blue"]
				Text item=Solar_Boiler_CU_Min valuecolor=[>25="orange",>15="green",>5="orange",<=5="blue"]
				Text item=Solar_Boiler_TC
				Text item=Solar_Boiler_CU
				Text item=Solar_Boiler_CD
				Text item=Solar_Boiler_P1
				Text item=Solar_Boiler_P1S
				Text item=Solar_Boiler_LS
				Text item=Solar_Boiler_Ph
				Text item=Solar_Boiler_KWH
			}
			Frame {
				Switch item=Solar_Boiler_Chart_Period label="Chart Period" mappings=[0="Hour", 1="Day", 2="Week"]
				Chart item=Solar_Boiler_Chart period=h refresh=6000 visibility=[Solar_Boiler_Chart_Period==0, Solar_Boiler_Chart_Period=="Uninitialized"]
				Chart item=Solar_Boiler_Chart period=D refresh=30000 visibility=[Solar_Boiler_Chart_Period==1]
				Chart item=Solar_Boiler_Chart period=W refresh=30000 visibility=[Solar_Boiler_Chart_Period==2]
			}
		}
```