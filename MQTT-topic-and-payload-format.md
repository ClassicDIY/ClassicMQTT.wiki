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
