Welcome to the air quality monitoring project

Current prototype with the 7 inches RaspberryPi touchscreen with French localisation.
![](https://k9xe9a-dm2305.files.1drv.com/y3m5Tisk41Vw4u_utMktb6zzWMecSgnUYvOPj6akqDp-DOhSxBSXiRxT98ywCFsAaCDp1EPFvT-RJw9DeLrLGqN83U6swLwmSW3coHik0B3CBAJyZPcJBZ3u9kYsRO2bpICqMggXeSyJyaAEgyeMxD3mp9NICNI__-poce0iVQZRsg/IMG_2478.JPG)
![](https://www.dropbox.com/s/jzo86gi2jruarss/aqreading_fr.JPG)

# Introduction
Air quality is defined by 1) gases and 2) particules.
There is an air quality index with some variant by countries.
https://en.wikipedia.org/wiki/Air_Quality_Health_Index_(Canada)
For our air quality monitoring system, we won't be able to mesure this exact index, as it requires expensive captors to mesure for example ozone. However we can get a good qualitative information with several sensors.

# RaspberryPi platform

## Hardware
* if concerned about power, use v2 model B (or even model A)
* Faster, less concerns about consumption v3, model B with integrated WIFI 
* Grove interface using [GrovePi board] (https://www.dexterindustries.com/grovepi/) from Dexter Industies
* Sensors and Actuators using Grove Standards
* MicroSD card, at least 8GB

## OS
OS: Dexter Industry Jessie latest version (the Dexter version contains the drivers for the GrovePi hat)
Not tested, but should also be able to use Raspbian Jessie
Dexter GrovePi libraries

## Air Quality Monitoring Application
Program written in Python with repository in GitHub
For the science project we use:
* aqev.py: main program using Tkinter for the user interface (GUI Python defacto framework) and InitialState.com as the IoT and Analytics online platform
* grove_sensor_oo_lib.py: object oriented encapsulation of the grove sensors, with a tentative to smooth the values of the data to avoid false positive
* grove_co2_lib.py: library to access the CO2 sensor on the serial port of the Raspberry

## Data storage
For now, data are stored directly on the InitialState.com IoT platform
For using a local, we could use a small DB such as SQL lite or direct flat files CSV  
For local storage, it is important to have a rotating buffer, i.e. when there is no more space, it overwrite the oldest entries

## Human inputs/outputs
Implemented using a touchscreen with a Graphical User Interface: 
* start/stop measuring
* Quit the application
* Display of the latest data captured for each sensors
* seconds before the next measure
To do (nice to have):
* enable/disable sending to Internet platform
* enable/disable recording on local file 

For a low cost and low consumption, version it could be using some Grove buttons, with leds, or small screens like two lines small grove LCD

Would be nice to have a power on/off hard button.

## Online storage and reporting (Iot Platform)
Currently using InitialState.com

# Gas Sensors
There are multiple ones, we focus on a) harmful gaz, b) 
### [Harmful gases] (http://wiki.seeed.cc/Grove-Air_Quality_Sensor_v1.3/) 
Mainly detects harmful gases such as carbon monoxide, alcohol, acetone, thinner, formaldehyde. 
It cannot output specific data to describe target gases' concentrations quantitatively.
Type: analog port 

# Not used available other Gas Sensors

### [HCHO sensor] (http://wiki.seeed.cc/Grove-HCHO_Sensor/)
Target gases: HCHO, Benzene, Toluene, Alcohol
Concentration of VOC gas in the air.
Type: analog port 

### [CO2 sensor] (http://wiki.seeed.cc/Grove-CO2_Sensor/)
Infrared CO2 sensor, measurement range from 0-20000 PPM
400 is the average on earth [source] (https://en.wikipedia.org/wiki/Carbon_dioxide_in_Earth's_atmosphere)
Type: digital port 

### [MQ2 sensor] (http://wiki.seeed.cc/Grove-Gas_Sensor-MQ2/)
Combustible gas and smoke (H2, LPG, CH4, CO, Alcohol, Smoke or Propane)
200-10000 ppm
Type: analog port 

### [MQ9 sensor] (http://wiki.seeed.cc/Grove-Gas_Sensor-MQ9/)
LPG, CO, CH4
200-10000 ppm
Type: analog port 

## [Dust sensor] (http://wiki.seeed.cc/Grove-Dust_Sensor/, "Dust Sensor Seeed Wiki")
Detectable range of concentration 0 ~ 8000 pcs/0.01cf

## Other sensors
### Temperature and humidity Sensor

### GPS sensor if portable

## Power
* on socket AC/DC adaptor 5V 2A
* portable: Lipo battery 5v 10A, plus lipo usb charger plus solar panel 5V, 2W or 3W






## At first run
* Expand image size to fit the SD size

Configuration
* network access configuration
* keyboard
* Local time
...

Software Package
* GrovePi python library

For Dev (if required)
* Chromium
* Atom

Hardening

== AirQuality Application
Get the application
* From Github for now
