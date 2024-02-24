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
              |    |-- result
              |
              -- RX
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
              |    |-- cmd
              |
              -- TX
```