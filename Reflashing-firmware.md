**YOU SHOULD ONLY NEED TO DO THIS IF YOU HAVE BRICKED THE DEVICE IN SOME WAY**

New firmware releases are available via [OTA Updates](https://github.com/IndaloTech/ramses_esp/wiki/Serial-Interface#ota-updates).

***
The binary images provided in this repository are configured for the [RAMSES_ESP](https://github.com/IndaloTech/ramses_esp/wiki/Hardware#indalotech-ramses_esp).  Other platforms may require the firmware to be rebuilt.
***

The steps to build and flash the standard firmware on **windows** are
1. Install Espressif IDF

   Although any version of the IDF should work, in case you end up rebuilding the code, you should download this specific version for releases v0.4.9 and earlier

   Download <https://github.com/espressif/idf-installer/releases/download/offline-5.2.1/esp-idf-tools-setup-offline-5.2.1.exe> and install accepting all the defaults.

   After installation accept opening CMD prompt (not powershell)

   Then, because of Issue 7 ([OTA Broken](https://github.com/IndaloTech/ramses_esp/issues/7)), **in the framework directory**

   `git revert 04ac8e43dbaf37e42452fef034606ae3f04e644b`

2. Download the binary files for the release to be flashed

   For the latest supported release, browse to 
   <https://github.com/IndaloTech/ramses_esp/releases/latest>

   Download all the .bin files

   Only the latest version accessed by this url is officially supported.
   Any newer tags marked _Pre-release_ are development only and should not be used.

3. Flash the device

   Plug in the device and identify the com port using Device Manager.
   It should appear as 

   `JTAG/Serial debug unit (interface 0)COMxx`

   If you can't see this device 
   - Press and hold the FUNC button
   - Press and release the RESET button
   - Release the FUNC button

   It should now be visible.

   Open the ESP-IDF command shell

   Execute this command

   `esptool.py --port <port> write_flash
            0x00000 bootloader.bin
            0x08000 partition-table.bin
            0x0d000 ota_data_initial.bin
            0x10000 ramses_esp.bin`
  

   

