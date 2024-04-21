When initially programmed the only configuration possible is via the USB Serial connection (Interface 0)

Note that all commands are case sensitive.

Once WiFi and MQTT have been configured all commands can be issued via topic ['RAMSES/Gateway/gateway id/cmd'](https://github.com/IndaloTech/ramses_esp/wiki/MQTT#cmd)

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
mqtt user mqtt_user
mqtt password secret
mqtt broker http://192.168.253.251:1883
```
Note an attempt to connect to the broker will be made as soon as _mqtt broker_ is issued.  If required, specify the username and password first.

## OTA Updates
The default OTA configuration will attempt to download the LATEST release from the RAMSES_ESP code repository
To trigger an OTA update use the following command

`ota start`

This will only perform an update if the device firmware version is different to the `latest` version in the github repository

To force an update when the github version matches the existing device version use

`ota force`

To download a specific version rather than latest use
```
ota version <tag>
ota start
```

If you have cloned the RAMSES_ESP repository use the following to use your own copy.
```
ota url <https://github.com/your repoistory>
```
**NOTE**: the logic for latest and specific version paths assume github behaviour


## SNTP configuration
* sntp server _SERVER-NAME_
```
e.g.
sntp server pool.ntp.org
```

## Timezone Configuration
* timezone _TIMEZONE-STRING_

The format of _TIMEZONE-STRING_ is as specified in [gnu libc documentation](https://www.gnu.org/software/libc/manual/html_node/TZ-Variable.html).  These strings are easily mis-typed so the firmware includes abbreviations for the main European zones.

These abbreviations can be seen by entering the timezone command without parameters
```
e.g.
timezone
Supported timezones (For other zones specify full string)
GMT  GMT0BST+1,M3.5.0/01,M10.5.0/02
CET  CET-1CEST0,M3.5.0/02,M10.5.0/03
EET  EET-2EEST-1,M3.5.0/03,M10.5.0/04
WET  WET0WEST+1,M3.5.0/01,M10.5.0/02
IST  IST-1GMT0,M10.5.0/02,M3.5.0/01
```
To use the abbreviation just specify the abbreviation as the parameter - **note: this is case sensitive**
```
e.g.
timezone GMT
```
Other timezones can be specified with the full definition.

## Utility Commands
* cmd

List utility commands
* reset

Trigger a software reset



