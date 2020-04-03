This version of the ClassicMonitor Android app can be setup to subscribe to MQTT messages published by the ClassicMQTT publisher. If you use a cloud based broker like dioty then your classic data can be accessed from anywhere on the internet using the Classic Monitor Android App.

A beta version of the Classic Monitor MQTT Subscriber app for Android is available here;

[Android App V3](https://drive.google.com/drive/folders/1S2BWLFn_nU0NmxXmyhJaz97h0K1_OY6B)

If you have Google Drive installed on your device, simply click on the link to install.
You might be asked to allow the installation of an app from an unknown source.

Once installed, open the app and go click the settings gear.

Disable the Auto Detect Classic and click Apply. If the app managed to detect your classic on your local network, delete it by sliding the entry to the right.

<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/AndroidConfig1.PNG" width="320"/>
<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/AndroidConfig2.PNG" width="320"/>


Restart the app and click the settings gear.

Set the Protocol to MQTT.

Enter the IP address or uri of your MQTT broker.

Enter the MQTT port (Usually 1883)

Enter the MQTT user & password

Set the Root Topic to what you entered as root topic in the publisher setup (defaults to ClassicMQTT)

<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/AndroidConfig4.PNG" width="320"/>

Hit Apply, restart the app.

Hit the 'hamburger' icon to expose the navigation bar, hit '+' and enter the classic name you used when you setup the ClassicMQTT publisher.



