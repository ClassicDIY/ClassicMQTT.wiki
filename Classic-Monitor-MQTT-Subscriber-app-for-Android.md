A beta version of the Classic Monitor MQTT Subscriber app for Android is available here;

[Android App](https://drive.google.com/drive/folders/1S2BWLFn_nU0NmxXmyhJaz97h0K1_OY6B)

If you have Google Drive installed on your device, simply click on the link to install.
You might be asked to allow the installation of an app from an unknown source.

Once installed, open the app and go click the settings gear.

Disable the Auto Detect Classic and click Apply. If the app managed to detect your classic on your local network, delete it by sliding the entry to the right.

<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/AndroidConfig1.PNG" width="320"/>
<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/AndroidConfig2.PNG" width="320"/>


Restart the app and click the settings gear.

Set MQTT mode as MQTT Subscriber.

Enter the IP address of your MQTT broker (same as Home Assistant if you are using the mosquito broker)

Enter the MQTT port (Usually 1883)

Enter the MQTT user & password

Set the Root Topic to what you entered for the 'ThingName' during the ESP32 setup (defaults to ClassicMQTT)

<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/AndroidConfig3.PNG" width="320"/>

Hit Apply, restart the app.

The navigation bar should initially show "MQTT Broker", click it to connect.



