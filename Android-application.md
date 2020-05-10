# Index

[Main dashboards](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/wiki/Android-application#main-dashboards)

[Bluetooth Setup](https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/wiki/Android-application#bluetooth-setup)

# Main dashboards 

<img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/Main-Status.png" width="40%">
<img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/Main-Debug.png" width="40%">

### Swipe left/right to change view
* Top left icon with the bluetooth logo shows the status of the backgroung connection service. 
   * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/bt_connected.png" width="3%">: service is running and is connected to the ESP32 board
   * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/bt_connecting.png" width="3%">: service is running and is trying to connect to the ESP32 Board
   * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/bt_disconnected.png" width="3%">: service is stopped

* When the service is running the Notificaton bar will also show a notification (the small cyclist). The service could be stopped also opening the notification and clicking on the "Disconnect" button

   <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/Main-PersistentNotification.png" width="20%">

* The bottom right circular button is used for start/stop the connection service
* The first icon and number in the bottom status bar shows the actual riding mode and level
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/off_mode_icon.png" width="3%">: Engine Off
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/power_mode_icon.png" width="3%">: Power Mode
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/cadence_mode_icon.png" width="3%">: Cadence Mode
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/torque_mode_icon.png" width="3%">: Torque Mode
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/emtb_mode_icon.png" width="3%">: E-Mtb Mode
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/walk_mode_icon.png" width="3%">: Walk Mode
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/cruise_mode_icon.png" width="3%">: Cruise Mode

* The bottom status bar could also shows the following icons
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/error_icon.png" width="3%">: System Error, a click over the icon will show the error details
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/brake_icon.png" width="3%">: Brakes engaged
  * <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/street_icon.png" width="3%">: Street mode enabled

* The upper right dots opens the Main Option Menu

  <img src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/Main-OptionMenu.png" width="25%">

# Bluetooth Setup

<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/BT-Cfg.png" width="30%"> 

At the first use of the app it is necessary select the Bluetooth device to connect to.

Press the 'scan' button to start the discovery of nearby Bluetooth devices then select the TSDZ2_ESP32 device and press OK to confirm the selection.

Then start the connection service and insert the Pairing PIN. 

<b>The default PIN is 123456</b> but it is possible to change the pin when you flash a new ESP32 Firmware image.

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>
# ESP32 Configuration
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/ESP32-Config.png" width="30%">
With this screen it is possible to setup.

~ The data update frequency

~ The DS18B20 motor temperature probe pin nr. (leave the default value "4")

~ the message debug level (if a serial interface is connected to the board).

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>
# Bike Configuration
<img align="left" src="https://github.com/TSDZ2-ESP32/TSDZ2-ESP32-Wiki/blob/master/images/Android/Bike-CFG.png" width="30%"> 
This is the main configuration screen to access to all the Controller parameters.

Read [0.20.0-beta1 Configuration Parameters](https://github.com/OpenSource-EBike-firmware/TSDZ2_wiki/wiki/0.20.0-%28DEVELOPMENT%29-%7C-KT-LCD3-%7C-TSDZ2-%7C-Manual) to have a complete description of the various parameters.

For the temperature control, compared to version 0.20.0-beta1, if you have the DS18B20 Themperature sensor connected to the ESP32 board, you could select the value "ESP32". In this case the Controller Throttle ADC input is not used.

<br/><br/><br/><br/><br/><br/>
