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
              |
              -- cmd
              |    |-- result
              |
              -- rx
```
and will subscribe to the following tree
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
  "ts": "<device time that RX completed>"
}
```
## tx
Radio messages to be transmitted by the device are published here by the host application in JSON format
```
{
  "msg": "<message to be transmitted as sent to the serial interface",
}
```
