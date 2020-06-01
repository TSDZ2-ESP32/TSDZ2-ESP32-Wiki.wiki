# PCB Installation

This is the complex part of the modification. Requires **soldering skill** because you need to cut the wires coming from the Motor controller board and going to the LCD connector and solder these thin wires to a couple of small Wire to Board connectors.

![PCB Position](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/PCBInstalled.jpg)
![Motor](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/motor.jpg)

This description takes as reference the 6 wire LCD connector. Below an image showing the LCD connector of the Motor Controller and the corresponding signals.

<table style="width:100%">
<tr>
<td>
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/MotorConn.png" width="300px">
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


**N.B.**

**It appears that some controllers have cables of different colors. (The +LCD White wire is Yellow and the Brake Violet wire is Red) Take the connector image as a reference and once the cables have been cut, check with a tester the correspondence between the signal and the color of the cable.**


## Wiring Scheme
![Wiring scheme](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/Wiring.png)

## PCB Connectors
The back side of the PCB shows the signal name for each connector pin.

<table style="width:100%">
<tr>
<td>
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/PCB.jpg" width="110%">
</td>
<td>
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/PCB-Rear.jpg" width="80%">
</td>
</tr>
</table>

* The Power connector is a **JST-XH 3 Pin** (2,54 mm pitch)
* The optional Temperature Sensor Connector is a **JST-GH 3 Pin** (1,25 mm pitch)
* The Controller/LCD connector is a **JST-GH 4 Pin** (1,25 mm pitch)

![Power Connector](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/JST-XH-3P.jpg)
![Temperature Sensor Connector](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/JST-GH-3P.jpg)
![Controller/LCD Connecotr](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/jst-GH-4P.jpg)

**The relative cable with matching connectors could be easly found. (e.g. search on Aliexpress JST XH or JST GH)**

The antenna connector is a U.FL (IPEX) connector. The antenna is just a wire that should be routed to the ouside of the motor togheter with the other cables.
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/PCB/antenna.jpg" width="50%">
You could fix the antenna wire to one of the cables with some tape or better a shrink tube. The Antenna should be suited for 2.4GHz (bluetooth) operation. 
Search on Aliexpress U.FL (or IPEX) wire Antenna 2.4GHz.

