# PCB Installation

The borad should be connected to the wires coming from the LCD cable.

This description takes as reference the 6 wire connector. Below an image showing the LCD connector on the Controller side.

<table style="width:100%">
<tr>
<td>
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/raw/master/PCB/MotorConn.png" width="400px">
</td>
<td>

| Function | 6 pin Cable color|
|-|-|
|Controller TX - LCD RX|Brown |
|Controller RX - LCD TX|Orange |
|+Battery|Green|
|+LCD|White|
|Ground|Black|
|Brake (not used)|Violet|

</td>
</tr>
</table>

<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/raw/master/PCB/PCB.jpg" width="50%">
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/raw/master/PCB/PCB-Rear.jpg" width="50%">

* The Power connector is a JST XH type 3 Pin (2,54 mm pitch)
* The optional Themperature Sensor Connector is a JST GH type 3 Pin (1,25 mm pitch)
* The Controller/LCD connector is a JST GH type 4 Pin (1,25 mm pitch)

![Power Connector](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/raw/master/PCB/JST-XH-3P.jpg)
![Themperature Sensor Connector](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/raw/master/PCB/JST-GH-3P.jpg)
![Controller/LCD Connecotr](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/raw/master/PCB/jst-GH-4P.jpg)

The relative cable with matching connectors could be easly found. (e.g. search on Aliexpress JST XH or JST GH )

The antenna connector is a UF.L (IPEX) connector. The Antenna should be suited for 2.4GHz (bluetooth) operation. 
Search on Aliexpress UF.L (or IPEX) wire Antenna 2.4GHz.
![Antenna Connecotr](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/raw/master/PCB/antenna.jpg)


## Wiring Scheme