The document here is meant to help you develop or test changes to EdgeTX on your PC, not to build flight/radio safe version of binaries.

## Setting up the build environment for EdgeTX

* Download [Ubuntu 20.04](https://ubuntu.com/download/desktop) and install it (using Minimal installation type is sufficient. Allow _Download updates while installing Ubuntu_. 3rd party software is not required, unless you need this for graphics or WiFi adapter on your PC).
* When the installer has finished and the obligatory reboot is done, log in. Install updates using Software Updater (click _Activities_ in top left corner, type in _Software Updater_ and press _Enter_). **Restart** the PC and log in again after reboot.
* To make setting up the build environment as easy as possible, we created a shell script that includes all the necessary commands. In the next steps, we download it, make it executable and run it. Active Internet connection is required for the script to be able to download the required packages for installation. Start, by opening a terminal window (click _Activities_ in the top left corner, type _terminal_ and press _Enter_). Enter the following 3 lines, each line at a time and enter your password (with sudo rights) if asked:
```
wget https://raw.githubusercontent.com/EdgeTX/edgetx/2.4/tools/setup_buildenv_ubuntu20.04.sh
```
```
chmod a+x setup_buildenv_ubuntu20.04.sh
```
```
./setup_buildenv_ubuntu20.04.sh
```
* If all went smoothly, you should not have seen any errors.

If you are interested to see what the script does or which functions it calls, you can open it in a text editor and have look at it - it's pretty self-explanatory (_gedit_ for example in Ubuntu is a text editor with syntax highlighting). You can alternatively start the script with _--pause_ argument to stop the script execution after each step to better inspect the output. To achieve this, issue `./setup_buildenv_ubuntu20.04.sh --pause` as the last command in the above list instead.

It's best to reboot the PC before continuing to next steps. This concludes the build setup preparations.

## Building EdgeTX firmware for the radio

For tidy files and folder hierarchy, it's best to create a dedicated subfolder in the current user home for EdgeTX, as a container for various EdgeTX flavors and builds. In the terminal window, issue the following commands, one at a time:
```
mkdir ~/edgetx
```
```
cd ~/edgetx
```

We will next fetch the EdgeTX source files from the GitHub main development branch of version 2.4 into local subfolder /edgetx/edgetx-v2.4 in current user home, prepare the environment and build output directory. Issue, in the same terminal window as above, the following commands, one at a time:
```
git clone --recursive -b 2.4 https://github.com/EdgeTX/edgetx.git edgetx-v2.4
```
```
cd edgetx-v2.4
```
```
export PATH="~/edgetx/edgetx-v2.4/radio/util:$PATH"
```
```
mkdir build-output
```
```
cd build-output
```

To build EdgeTX, we need to minimally specify the radio target, but can further select or de-select a number of build-time options. The following command will create a text-file list of all options for you to look at and saves it in current user home directory:
```
cmake -LH ../ > ~/edgetx-v2.4-cmake-options.txt
```

You can use, e.g. _gedit_ under Ubuntu to view the file.

As an example, we will build next for RadioMaster TX16S (PCB=X10, PCBREV=TX16S), mode 2 default stick (DEFAULT_MODE=2), global variables enabled (GVARS=YES), servo output unit as microseconds (PPM_UNIT=US), opted to save memory and build without helicopter mixes (HELI=NO), include Lua scripting support (LUA=YES), include support for NMEA GPS connected to AUX2 (INTERNAL_GPS=YES) and selected the type as a Release build without debug symbols included (CMAKE_BUILD_TYPE=Release). The CMake command for this is (issue the following without line breaks and be sure to include at the end the two dots and a slash exactly as here listed):
```
cmake -DPCB=X10 -DPCBREV=TX16S -DDEFAULT_MODE=2 -DGVARS=YES -DPPM_UNIT=US -DHELI=NO -DLUA=YES -DINTERNAL_GPS=YES -DCMAKE_BUILD_TYPE=Release ../
```
If you want to include the debug symbols, use `-DCMAKE_BUILD_TYPE=Debug` instead.

The CMake generates the _makefile_ that is required in the next step to build the firmware. For this, issue:
```
make -j`nproc` firmware
```
This process can take some minutes to complete (the parameter -j'nproc' instructs the make to use as many parallel threads as the current system has CPU cores. This speeds up the build quite significantly).
If successful, you should find two binaries, that you can flash into your radio, called _bootloader.bin_ and _firmware.bin_ in the current folder.

It's a good idea to rename the binaries, so that it is easier later to see the target radio and which options were baked into it. For this, issue in the build folder, e.g.:
```
mv bootloader.bin bl_edgetx-v2.4_tx16s_lua-ppmus-mode2-gps_release.bin
```
```
mv firmware.bin fw_edgetx-v2.4_tx16s_lua-ppmus-mode2-gps_release.bin
```

You will need to prepare a clean microSD card and fill it with the content according to your radio type from https://github.com/EdgeTX/edgetx-sdcard/releases/tag/latest
The following page lists which zip file you need: https://github.com/EdgeTX/edgetx-sdcard

The first flashing step is to put EdgeTX bootloader in the radio. Please note, that current OpenTX bootloader cannot yet flash EdgeTX firmware, so an update is required. EdgeTX bootloader on the other hand, can also flash OpenTX firmware.

You can use [OpenTX Companion](https://www.open-tx.org/downloads.html), [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html), or, in case your radio is equipped with a microSD card and already running OpenTX, flash the bootloader via running OpenTX.

For flashing with OpenTX Companion or STM32CubeProgrammer, power off the radio and attach it to the PC (attached this way, it connects via DFU-mode).

For flashing via microSD card, copy the bootloader and firmware binaries to your radio's microSD card FIRMWARE directory. Power-up your radio as usual and navigate to SYSTEM -> SD-card > FIRMWARE and press Enter on the bootloader binary. A menu should pop-up, where you can select _Flash bootloader_. Select it and wait for the process to finish. Power off the radio. Hold trims T1 and T4 towards the middle and power on the radio. You should be presented with a new flashy EdgeTX bootloader. Select _Write Firmware_ and select the EdgeTX firmware file you copied earlier to your microSD card (do not select the bootloader binary!). Long press Enter/roller to start flashing the main radio firmware. When the process is finished, the progress bar turns green. Click once Enter and choose _Exit_. If all went smoothly, your radio should now boot into your own built EdgeTX.