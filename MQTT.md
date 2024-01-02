When an MQTT broker is configured the device will publish the following tree
```
RAMSES
  |
  -- Gateway
       |
       -- <gateway id>
	      |
              -- status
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
              -- control
              |
              -- TX
```