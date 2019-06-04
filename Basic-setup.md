To use EspHomeBase, you need to declare a pointer for EspHomeBase instance:

```c
EspHomeBase *_server;
```

In your setup function, get the instance of the EspHomeBase class. Then you should wait for EspHomeBase to load and parse the configfile. Eventually set the desired operating mode for the library.

```c
_server = EspHomeBase::getInstance();
// wait till EspHomeBase is ready and set up
while (!EspHomeBase::ready) 
{
    delay(5);
}   
// set connection mode of EspHomeBase.
_server->changeMode(MODE_HTTP);
```

The available operating modes are:
 - `MODE_MQTT` Device connects to a MQTT-Broker for communicating with a SmartHome server like openHAB or FHEM.
 - `MODE_HTTP` Device starts a webserver. Device can be controlled/read via a webpage.
 - `MODE_AP_HTTP` Just for testing. Works as `MODE_HTTP` but device does not connect to an existing Network, but opens up an wireless access point.
