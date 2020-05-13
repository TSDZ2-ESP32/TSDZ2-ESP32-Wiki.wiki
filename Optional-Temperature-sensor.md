The board support an external DS18B20 temperature sensor.
The sensor could be glued with silicone and or a couple of cable ties to the motor.

![Pinout](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/DS18/DS18B20-Pinout.png)
![Cable](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/DS18/Cable.png)

You should solder the three JST cable wires to the three sensor pin. Check on the back of the board connector the see the pin signals. I suggest also to isolate the three terminals and the cable close to the motor with shrink tubes like in the image above.

If the sensor is installed, select the relative option in the Android application and enter the values for the two temperature thresholds.
The ESP32 start reducing the Max Current and Max Power when the first threshold is crossed and down to 0 when if the temperature reaches the second threshold (linear scale). 

<img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/Bike-CFG-Temperature.png" width="30%">

