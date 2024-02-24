When initially programmed the only configuration possible is via the USB Serial connection (Interface 0)

## WiFi Configuration
The connection to a local 2.4GHz WiFi network is performed via 2 commands
* wifi ssid _SSID_
* wifi password _PASSWORD_

When both commands have been used to specify values the device will attempt to connect to the specified network.
If either value is mis-typed then after the failure to connect is apparent it is necessary to re-enter one or both of the commands.
Once new values have been specified it is necessary to trigger a new connection attempt with
* wifi restart

## MQTT Configuration
* mqtt broker _BROKER-URL_
* mqtt user _USERNAME_
* mqtt password _PASSWORD_
```
e.g.
mqtt broker http://192.168.253.251:1883
mqtt user mqtt_user
mqtt password secret
```


## OTA Configuration
The default OTA configuration will load the LATEST release from the RAMSES_ESP code repository
To trigger an OTA update use the following command
* ota start

Configuration TBD

## SNTP configuratiom
* sntp server _SERVER-NAME_
```
e.g.
sntp server pool.ntp.org
```




