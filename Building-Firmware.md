**YOU SHOULD ONLY NEED TO DO THIS IF YOU ARE MODIFYING THE FIRMWARE IN SOME WAY**

New firmware releases are available via [OTA Updates](https://github.com/IndaloTech/ramses_esp/wiki/Serial-Interface#ota-updates).
***
The firmware as provided in this repository is configured for the [RAMSES_ESP](https://github.com/IndaloTech/ramses_esp/wiki/Hardware#indalotech-ramses_esp).  Other platforms may require changes to various Kconfig.projbuild (and other) files.
***
The steps to build and flash the standard firmware on **windows** are
1. Install Espressif IDF

   Download <https://github.com/espressif/idf-installer/releases/download/offline-5.2.1/esp-idf-tools-setup-offline-5.2.1.exe> and install accepting all the defaults.

   After installation accept opening CMD prompt (not powershell)

   Then, because of Issue 7 ([OTA Broken](https://github.com/IndaloTech/ramses_esp/issues/7)), **in the framework directory**

   `git revert 04ac8e43dbaf37e42452fef034606ae3f04e644b`

2. Clone the ramses_esp github repository

   **In the user home directory** create `esp` as a workspace directory and cd into it 
   ```
   mkdir esp
   cd esp
   ```
   Now clone the repository and cd into the directory
   ```
   git clone ramses_esp https://github.com/IndaloTech/ramses_esp
   cd ramses_esp
   ```

3. Insert the ramses_esp in a host USB port and identify the device address

   Open device manager and identify the COM port **COMnn**.  

   It should appear as _USB JTAG/Serial debug unit (interface 0)(COMnn)

   If you can't see this device 
   - Press and hold the FUNC button
   - Press and release the RESET button
   - Release the FUNC button

4. Build and flash the firmware

   In the following lines **COMnn** must be uppercase
   ```
   idf.py set-target esp32-s3
   idf.py build
   idf.py -p COMnn flash
   ```
   to verify the firmware is running the following will open a _serial_ connection to the device
   ```
   idf.py -p COMnn monitor
   ```

**NOTE:** You can re-run the appropriate IDF CMD script by locating it using _\<Windows Key\>ESP-IDF_

