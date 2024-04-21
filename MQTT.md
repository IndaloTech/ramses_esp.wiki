When an MQTT broker is configured the device will publish the following tree
```
RAMSES
  |
  -- Gateway
       |
       -- <gateway id>
	      |
              -- info
              |    |-- firmware
              |    |-- version
              |
              -- cmd
              |    |-- cmd
              |
              -- rx
```
and will subscribe to the following tree
```
RAMSES
  |
  -- Gateway
       |
       -- <gateway id>
	      |
              -- cmd
              |    |-- result
              |
              -- tx
```
## gateway id
This is the gateway <device id>
e.g. `18:123456`

The device publishes the value `online` to this field when it connects to the broker.

If the connection from the device is lost the broker will change this value to `offline`.