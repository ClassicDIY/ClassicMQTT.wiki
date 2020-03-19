# ESP32 Classic MQTT Publisher 

The [ESP32](https://www.amazon.ca/Development-Wireless-Module-Bluetooth-Arduino/dp/B07HG5XHLB/ref=sr_1_7?crid=2TVCRO81CV0D4&keywords=esp32+development+board&qid=1580566571&sprefix=esp32%2Caps%2C367&sr=8-7) Classic MQTT publisher will read data from your classic over Modbus and publish it to a MQTT broker. 
If you use a cloud based broker like [dioty](http://www.dioty.co/) then your classic data can be accessed from anywhere on the internet using the [Android MQTT subscriber App](https://github.com/graham22/ClassicMQTT/wiki/Classic-Monitor-MQTT-Subscriber-app-for-Android).

Note: Since the classic only supports one network connection over TCP, you must turn off the ESP32 when using the midnite solar local application. However you can use both [HomeAssistant](https://github.com/graham22/ClassicMQTT/wiki/Home-Assistant) and the [Android MQTT subscriber App](https://github.com/graham22/ClassicMQTT/wiki/Classic-Monitor-MQTT-Subscriber-app-for-Android) at the same time.

# Prograqmming the ESP32 MQTT publisher
<p>
Once you download extract the ZIP file for this project
the code for the ESP32 implementation is available in the ClassicMQTT-master\code\ESP32\ClassicMQTT folder.
</p>

This project uses Visual Studio CODE with the PlatformIO extension.
Here is a video tutorial for the VSCode & PlatformIO setup;
[PlatformIO for ESP32 Tutorial](https://www.youtube.com/watch?v=0poh_2rBq7E)

Once setup with the PlatformIO extension, use File->Open Folder to open the project selecting the ClassicMQTT-master\code\ESP32\ClassicMQTT folder.

With the ESP32 connected to the PC's usb port, press the PlatformIO Upload (->) in the bottom toolbar to begin the compile and upload process. The Terminal will display "Connecting......______....." when attempting to connect to the ESP32, press and hold the "Boot" button on the ESP32 until the upload begins.


<p>
Once programmed, reboot the ESP32, the led will flash when it's in AP mode. Using a wireless device, select the "ClassicMQTT" wifi access point with "ClassicMQTT" as the AP password. 
</p>
<p>
Please refer to [this github project](https://github.com/prampec/IotWebConf) for more details.
</p>
<p align="center">
  <img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/SetupPage.PNG" width="640"/>
  
  The AP Password is initially set to ClassicMQTT and must be changed to be able to apply the changes (can reuse ClassicMQTT)
  Once the app is in Station mode, the setup page can be accessed with admin:AP Password
</p>


The Log level can be set in the platform.ini file by setting APP_LOG_LEVEL to one of the following;

* #define ARDUHAL_LOG_LEVEL_NONE       (0)
* #define ARDUHAL_LOG_LEVEL_ERROR      (1)
* #define ARDUHAL_LOG_LEVEL_WARN       (2)
* #define ARDUHAL_LOG_LEVEL_INFO       (3)
* #define ARDUHAL_LOG_LEVEL_DEBUG      (4)
* #define ARDUHAL_LOG_LEVEL_VERBOSE    (5)

## Useful tools
* [MQTTfx](https://mqttfx.jensd.de/)
* [MQTT Explorer](http://mqtt-explorer.com/)

## MQTT 
Below is a list of MQTT topics assuming the "ThingName" is set to "ClassicMQTT" in the ESP32 Wifi setup.

## Telemetry
* ClassicMQTT/tele/LWT = Offline
* ClassicMQTT/tele/LWT = Online

## Status
###  ClassicMQTT/classic/stat/info = 
`{"appVersion":"","buildDate":"20180206","deviceName":"Workshop","deviceType":"Classic","endingAmps":10.81,"hasWhizbang":true,"lastVOC":5.01,"model":"Classic 200 (rev 4)","mpptMode":11,"netVersion":"","nominalBatteryVoltage":12,"unitID":-1901700000}`

###   ClassicMQTT/classic/stat/readings = 
`{"BatTemperature":18.61,"NetAmpHours":0,"ChargeState":0,"InfoFlagsBits":-1577046016,"ReasonForResting":104,"NegativeAmpHours":-1459,"BatVoltage":13.71,"PVVoltage":15.21,"VbattRegSetPTmpComp":14.7,"TotalAmpHours":63,"WhizbangBatCurrent":0.41,"BatCurrent":0.91,"PVCurrent":0.71,"ConnectionState":0,"EnergyToday":0.41,"EqualizeTime":7200,"SOC":100,"Aux1":false,"Aux2":false,"Power":12.01,"FETTemperature":31.31,"PositiveAmpHours":2094,"TotalEnergy":109.51,"FloatTimeTodaySeconds":16842,"RemainingAmpHours":63,"AbsorbTime":7200,"ShuntTemperature":23.01,"PCBTemperature":39.41}`

## Commands
###  ClassicMQTT/classic/cmnd/wake  
* SNOOZE_PUBLISH_RATE = 5 minutes
* WAKE_PUBLISH_RATE = 5 seconds

Once a Wake command is received, the ESP32 will publish "ClassicMQTT/classic/stat/info" once and "ClassicMQTT/classic/stat/readings" every 5 seconds 60 times.



