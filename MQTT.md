# MQTT Broker 
To use MQTT as the host interface you need an MQTT Broker in your network

There are a number of choices including:
## Home Assistant MQTT Broker Addon
This is normally only available if you are running [Home Assistant OS](https://github.com/home-assistant/operating-system).  It's not available if you are running Home Assistant in a container such as docker.

See [Home Assistant Add-on: Mosquitto broker](https://github.com/home-assistant/operating-system) for installation instructions.

## Mosquitto 
An open source implementation of both an MQTT Broker and a client

Installation depends on your platform/OS.

See here [Mosquitto download](https://mosquitto.org/download/).  

Installing Mosquitto will also give you access to command line subscribe and publish tools.

# MQTT Explorer
A useful graphical interface that will allow you to test and control MQTT devices.

[MQTT Explorer](https://mqtt-explorer.com/) allows you to easily subscribe to and publish MQTT topics.

There is a [Home Assistant Addon](https://community.home-assistant.io/t/addon-mqtt-explorer-new-version/603739) for MQTT Explorer

# MQTT Topics
When an MQTT broker is configured the device will publish the following tree
```
RAMSES
  |
  -- GATEWAY
       |
       -- <gateway id>
	      |
              -- info
              |    |-- firmware
              |    |-- version
              |    |-- latest
              |
              -- cmd
              |    |-- result
              |
              -- rx
```
and will subscribe to the leaves of the following tree
```
RAMSES
  |
  -- GATEWAY
       |
       -- <gateway id>
	      |
              -- cmd
              |    |-- cmd
              |
              -- tx
```
## gateway id
This is the gateway <device id>
e.g. `18:123456`

The device publishes the value `online` to this field when it connects to the broker.

If the connection from the device is lost the broker will change this value to `offline`.

You can find the **device_id** value and status for all registered devices by subscribing to **RAMSES\GATEWAY\\+**

## info
The device publishes status data for the gateway here
```
firmware: The name of the firmware
version: The version of firmware currently active
latest: The version of the firmware maarked as latest on the OTA server
```


## cmd
Any command that can be issued via the serial interface can be published via `cmd/cmd`.
Obviously, commands that affect the wifi or MQTT configuration should be avoided.

The CLI produces a basic JSON response in `cmd/result`
```
{
  "cmd":<echo of cmd/cmd>,
  "err":<menu system result>,
  "return":<command result code>
}
```
## rx
Radio messages received by the device are published by the device here in JSON format
```
{
  "msg": "<received message as reported in serial interface",
  "ts": "<device time when RX completed>"
}
```
## tx
Radio messages to be transmitted by the device are published here by the host application in JSON format
```
{
  "msg": "<message to be transmitted as sent to the serial interface"
}
```
