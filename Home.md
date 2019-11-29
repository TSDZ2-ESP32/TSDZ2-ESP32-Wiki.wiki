# About the TSDZ-ESP32 project
This project allows you to interact with the TSDZ2 e-bike engine via an Android app.
Through the app it is possible:
* monitor all engine parameters
* configure all engine parameters
* update the controller firmware

# Description
The project requires some small hardware modifications that require a minimum of skill in the realization of small electronic circuits.

The project is based on a small micro-controller board (ESP32) that operates as "man in the middle" between the Motor Controller and the Display. The ESP32 board has both WiFi and Bluetooth capabilities and communicates with the Android app.

# HW Components
### ESP32 DevKit
![ESP32 DevKit](https://github.com/TSDZ-ESP32/TSDZ-ESP32-wiki/blob/master/images/ESP32DevKit.jpg)
### DC-DC Step Down converter
![DC-DC Step Down voltage converter](https://github.com/TSDZ-ESP32/TSDZ-ESP32-wiki/blob/master/images/StepDown.png)
### Logic level converter
![Logic level converter](https://github.com/TSDZ-ESP32/TSDZ-ESP32-wiki/blob/master/images/LogicLevelConverter.jpg)

# Wiring scheme
![Wiring scheme](https://github.com/TSDZ-ESP32/TSDZ-ESP32-wiki/blob/master/images/Schema.png)