This project used Visual Studio CODE with the PlatformIO extension.
Here is a video tutorial for the VSCode & PlatformIO setup;

[PlatformIO for ESP32 Tutorial](https://www.youtube.com/watch?v=0poh_2rBq7E)


The Log level can be set in the platform.ini file by setting APP_LOG_LEVEL to one of the following;

* #define ARDUHAL_LOG_LEVEL_NONE       (0)
* #define ARDUHAL_LOG_LEVEL_ERROR      (1)
* #define ARDUHAL_LOG_LEVEL_WARN       (2)
* #define ARDUHAL_LOG_LEVEL_INFO       (3)
* #define ARDUHAL_LOG_LEVEL_DEBUG      (4)
* #define ARDUHAL_LOG_LEVEL_VERBOSE    (5)

The [firmware.bin](https://github.com/graham22/ClassicMQTT/releases) file is available if you simply want to upload the ESP32 code using a [ESP32 Flash Download Tool](http://iot-bits.com/esp32/esp32-flash-download-tool-tutorial/)