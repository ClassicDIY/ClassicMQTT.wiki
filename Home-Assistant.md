#  Home Assistant Integration

## Video tutorials
* [Home Assistant Installation with MQTT](https://www.youtube.com/watch?v=sVqyDtEjudk)
* [Home Assistant Community Store - Install and Setup Walkthrough](https://www.youtube.com/watch?v=aJTTCAvzpIU&t=727s) (to install the required [canvas-gauge-card](https://github.com/custom-cards/canvas-gauge-card))
* [Understanding MQTT](https://www.youtube.com/watch?v=NjKK5ab0-Kk)

Home assistant configuration files can be found in [code/HomeAssistant](https://github.com/graham22/ClassicMQTT/tree/master/code/HomeAssistant)

<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/HASS.PNG" width="800"/>

Use HomeAssistant Raw Config Editor to copy and paste the content of [code/HomeAssistant/ui-lovelace.yaml](https://github.com/graham22/ClassicMQTT/blob/master/code/HomeAssistant/ui-lovelace.yaml) into your ui configuration.

Using the [Samba share](https://github.com/home-assistant/hassio-addons/tree/master/samba) add on, the code/HomeAssistant/sensors.yaml file can be copied to /config in HomeAssistant. Or you can use the [Configurator](https://github.com/home-assistant/hassio-addons/tree/master/configurator) to simply cut&paste the content to your Home Assistant configuration.

Add the following line to your configuration.yaml

**sensor: !include sensors.yaml**


