* v0.4.4 Convert MQTT TX to JSON.
Fixes [Tx topic should accept command packets as JSON and not string](https://github.com/IndaloTech/ramses_esp/issues/2)

* v0.4.3 Fix timezone DST offsets

* v0.4.2 Add LOG filter control

* v0.4.1 OTA enhancements
1. Allow force of update to matching version
2. Update/downgrade to explicit version

* v0.4.0 Replace use of linenoise library for USB serial interface (Fixes Issue 1 [CR LF characters between messages](https://github.com/IndaloTech/ramses_esp/issues/1)

* v0.3.10 Fix potential CC1101 configuration error.  Ensure all Controller SYNC messages are detected.

* v0.3.9 Fix Issue 6 [Need to add timezone to allow timestamps to be consistent with local host time](https://github.com/IndaloTech/ramses_esp/issues/6)

* v0.3.8 Fix Issue 3 [Timestamps should be in ISO8601 format](https://github.com/IndaloTech/ramses_esp/issues/3)

* v0.3.7 Fix problems with multiple TX messages in a small interval of time from MQTT (Issue 4 [Radio interface blocks when stressed by ramses_rf](https://github.com/IndaloTech/ramses_esp/issues/4) and Issue 5 [Multiple RQ in succession only receive final RP](https://github.com/IndaloTech/ramses_esp/issues/5))

* v0.3.6 Command restructure

* v0.3.5 Add generic command via MQTT

* v0.3.4 MQTT message TX

* v0.3.3 Add Soft Reset command

* v0.3.2 Add username/password authentication to mqtt

* v0.3.1 Remove timestamp from USB RX messages

* v0.3.0 Publish RX messages

* v0.2.7 Rename components to be ramses specific (no-op change)

* v0.2.6 Publish Firmware version topics.

* v0.2.5 SNTP client added.

* v0.2.2 Allow reset of NVS

* v0.2.1 Generate unique gateway Device ID

* v0.2.0 Add OTA functionality

* v0.1.0 Initial version