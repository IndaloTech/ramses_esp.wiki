**RAMSES_ESP** firmware can act as a **USB serial gateway** to a RAMSES control system (like an HGI80) and/or as an **MQTT gateway**.
The firmware connects to a local 2.4GHz WiFi network.  This provides the interface between the device and an MQTT broker.
Using it as an MQTT gateway avoids the need to co-locate the device with a host computer running software such as Home Assistant or Domoticz etc.

It also uses the Wifi network to perform Over The Air (**OTA**) updates either directly from this github repository or a local server.
This removes the need for users to install packages such as Arduino or the Espressif development tools to update firmware when new functionality or bug fixes become available.

The firmware is designed to run on an ESP32-S3 connected to a cc1101 radio chip such as The Indalo-Tech ramses_esp.

The default behaviour is to act as a Serial Gateway when plugged into a PC USB port.  Other behaviour requires configuration via the gateway serial port.

NOTE: all configuration commands are strictly case sensitive.

