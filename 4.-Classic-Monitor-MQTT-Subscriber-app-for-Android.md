This version of the Classic Monitor Android app can be setup to subscribe to MQTT messages published by the ClassicMQTT publisher. If you use a cloud based broker like [dioty](http://www.dioty.co/) then your classic data can be accessed from anywhere on the internet using the Android App. Once you sign up for dioty go to [http://www.dioty.co/mqtt](http://www.dioty.co/mqtt) to get your connection settings that you will use in the app and the ClassicMQTT publisher.

A beta version of the Classic Monitor MQTT Subscriber app for Android is available here;

[Android App V3](https://drive.google.com/drive/folders/1S2BWLFn_nU0NmxXmyhJaz97h0K1_OY6B)

If you have Google Drive installed on your device, simply click on the link to install.
You might be asked to allow the installation of an app from an unknown source.

Once installed, open the app and go click the settings gear.

When the Protocol is set to MODBUS, the app accesses the classic's data directly on your local network using the MODBUS protocol as it does in the Google Play version 2.x of the app. Version 3 of the app includes a new feature that implements the MQTT subscriber protocol.

Here are the steps to configure MQTT;

Set the Protocol to MQTT.

Enter the IP address or uri of your MQTT broker.

Enter the MQTT port (Usually 1883)

Enter the MQTT user & password

Set the Root Topic to what you entered as root topic in the publisher setup (defaults to ClassicMQTT)

<img src="https://github.com/graham22/ClassicMQTT/blob/master/pictures/AndroidConfig4.PNG" width="320"/>

Hit Apply, restart the app.

Hit the 'hamburger' icon to expose the navigation bar, hit '+' and enter the classic name you used when you setup the ClassicMQTT publisher.

<img src="https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/NavBar.PNG" width="320"/>


