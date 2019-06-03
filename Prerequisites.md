The library relies on some third-party libraries. These must be installed in your Arduino IDE for the library to be able to compile:

 - [PubSubClient](https://github.com/knolleary/pubsubclient)
 - [ArduinoJson](https://github.com/bblanchon/ArduinoJson)
 - [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)

The ESPAsyncWebServer library needs another library, depending on the ESP-Chip to want to use:
 - [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP) for the ESP8266 chips.
 - [AsyncTCP](https://github.com/me-no-dev/AsyncTCP) for ESP32

