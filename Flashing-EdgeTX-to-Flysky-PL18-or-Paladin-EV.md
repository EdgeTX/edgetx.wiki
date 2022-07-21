This page lists recommended steps to install EdgeTX onto Flysky PL18 or Paladin EV radios.

- [Preparatory steps](#preparatory-steps)
- [Building firmware for PL18 or Paladin EV](#building-firmware-for-pl18-or-paladin-ev)
- [Backing up Flysky Bootloader](#backing-up-flysky-bootloader)
- [Flashing EdgeTX bootloader and firmware](#flashing-edgetx-bootloader-and-firmware)
- [Preparing internal SPI flash](#preparing-internal-spi-flash)

***

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/edgetx_pl18ev.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/edgetx_pl18ev.jpg" width="500"></a>

Please keep in mind that at present day, EdgeTX support for Flysky PL18 or Paladin EV radios is still in development - the upcoming v2.8 is scheduled to provide first release. Use EdgeTX on PL18 or Paladin EV for testing purposes only at the moment. A lot of EdgeTX functionality is already successfully implemented for PL18 / Paladin EV, but not all. For example, as one visible missing feature - the Neopixel power LEDs and Paladin EV stick end LEDs remain presently dark.

Due to PL18 and Paladin EV radio hardware differences when compared to other EdgeTX supported radios, full EdgeTX experience, as known from other supported color screen radios, will not be possible with PL18 and Paladin EV, at least not without some hardware modifications. Factory PL18 and Paladin EV do not have real-time-clock, arbitrary sound output and expandable storage, latter due to lack of microSD card slot. PL18 and Paladin EV come with internal 8 MB SPI flash chip, where from factory, part of Flysky PL18 or Paladin EV firmware is stored. EdgeTX uses this memory chip as a microSD card substitute. Due to limited size of 8 MB, full EdgeTX SD card contents does not although fit into the internal memory. As arbitrary sound output is not possible anyhow, you can skip copying the chunky \SOUNDS SD card subfolder.

If you ever want to restore Flysky original firmware to your PL18 or Paladin EV at a later date, it is crucial that you follow successfully the _Backing up Flysky Bootloader_ section. As only, if the radio is restored with Flysky bootloader, you can use Flysky Assistant to fully restore the SPI flash contents via Flysky online servers.

## Preparatory steps

* remove the FRM301 RF-module. This module likely will never run with Open-Source software due to proprietary API that Flysky desires to keep confidential. You can use [Flysky FJR2 JR-micro bay adapter](https://www.flysky-cn.com/b1700-specifications) to attach arbitrary JR micro bay RF-modules to PL18 or Paladin EV instead.
* fully charge the battery of your PL18 or Paladin EV before starting with backup or flashing steps below.
* Download and install latest STM32CubeProgrammer, see for instructions: [https://github.com/EdgeTX/edgetx/wiki/Unbrick-your-radio](https://github.com/EdgeTX/edgetx/wiki/Unbrick-your-radio) (you need to make an account at ST to be able to download it).
* Peel off the left rubber handle on your PL18. That should reveal two hidden buttons. The top button is the DFU button, the bottom button is the ultimate master power-off button and will be required to be used to exit DFU mode.

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/pl18_hidden_buttons.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/pl18_hidden_buttons.jpg" width="500"></a>

## Building firmware for PL18 or Paladin EV

Presently, you need to build your own firmware for PL18 / Paladin EV, but thanks to GitPod support, this is very easy. For more about building EdgeTX firmware with GitPod, see: [https://github.com/EdgeTX/edgetx/wiki/Building-radio-firmware-in-a-webbrowser-with-Gitpod](https://github.com/EdgeTX/edgetx/wiki/Building-radio-firmware-in-a-webbrowser-with-Gitpod)

The latest code for PL18 / Paladin EV can be currently found in `VirtualFS` branch.

* Open with your browser: [https://gitpod.io/#https://github.com/edgetx/edgetx/tree/VirtualFS](https://gitpod.io/#https://github.com/edgetx/edgetx/tree/VirtualFS)
* Run in GitPod terminal: `cmake -Wno-dev -DPCB=PL18 -DDEFAULT_MODE=2 -DCMAKE_BUILD_TYPE=Release ../` Feel free to add custom build parameters, e.g. `-DHELI=NO` to disable the heli tab, if you so like.
* `make arm-none-eabi-configure`
* ```make -C arm-none-eabi -j`nproc` firmware``` wait for the firmware to build - it takes extra long until the prompt is returned.
* Download the `\build\arm-none-eabi\firmware.bin` to your computer and rename it, e.g. to `ETX_VFS_PL18.bin`

## Backing up Flysky Bootloader

**This step is crucial, if you ever wish to return/restore back to Flysky firmware on your PL18 or Paladin EV.**

* Make sure PL18 is powered down. Take a microUSB cable. Attach it on the PL18 side only for now. Put the radio flat on the table. Next, press and hold the upper hidden button down while you attach the other end of the USB cable into the computer with STM32CubeProgrammer installed. This connects PL18 in DFU mode.
* You should have heard the typical sound from your computer, when you attach an USB device. Start STM32CubeProgrammer.
* The STM32F429BIT6 in the PL18 should have been detected on the right side of the STM32CubeProgrammer screen under USB configuration as a USB with a number, typically USB1. Open the drop-down menu next to Port to see if you see USB1 listed there and can select it. Click the green Connect button on top right.

<img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/stm32cb_connect.png">

* You might be greeted with some seemingly random content, do not get alarmed - this is all perfectly fine and just showing some of the first bytes of memory that are currently saved on the microcontroller. Most importantly, the lower right corner should now list under field Cortex-M4.

<img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/stm32cb_chipinfo.png">

* Next we read out the STM32F4 memory from your radio. In Device memory tab, make sure Address is `0x08000000` (`0x08000000` is the starting address of flash memory on STM32F4 microcontrollers). Enter size: `0x200000` (instead of default `0x400`). (`0x200000` is 2 MByte in hex, the size of STM32F429BIT6 internal flash). Click blue `Read` button. It takes ca. 5 sec. to read the full memory into your computer.

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/stm32cb_read.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/stm32cb_read.png" width="500"></a>

* Click the drop-down arrow on Read command and pick `Save-As`.

<img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/stm32cb_saveas.png">

* Give it a name, such as `PL18_factory.bin` and save it somewhere safe. This file is your ticket back to Flysky firmware on your radio, if you ever wish to restore your operating system. Check that the file is at least 1 MByte in size, if not - something went wrong and do NOT continue until this is sorted out.
* If you plan to continue flashing EdgeTX bootloader and firmware next, skip all the following steps of this section, otherwise be sure to continue - as your radio will drain the battery otherwise.
* Click the green `Disconnect` button on top right of STM32CubeProgrammer.
* Eject the radio from your operating system, similarly as you would safely disconnect an USB stick.
* Disconnect the USB cable from the radio.
* Press the briefly the bottom hidden button (this resets the power circuitry inside PL18 - basically powers down).

## Flashing EdgeTX bootloader and firmware

If your radio is already connected successfully in DFU mode to STM32CubeProgrammer, you can skip the first three steps below.

* Make sure PL18 is powered down. Take a microUSB cable. Attach it on the PL18 side only for now. Put the radio flat on the table. Next, press and hold the upper hidden button down while you attach the other end of the USB cable into the computer with STM32CubeProgrammer installed. This connects PL18 in DFU mode.
* You should have heard the typical sound from your computer, when you attach an USB device. Start STM32CubeProgrammer.
* The STM32F429BIT6 in the PL18 should have been detected on the right side of the STM32CubeProgrammer screen under USB configuration as a USB with a number, typically USB1. Open the drop-down menu next to Port to see if you see USB1 listed there and can select it. Click the green Connect button on top right. You might be greeted with some seemingly random content, do not get alarmed - this is all perfectly fine and just showing some of the first bytes of memory that are currently saved on the microcontroller. Most importantly, the lower right corner should now list under field Cortex-M4.
* Open the left menu fully, by clicking the button with three white horizontal bars on top left. After clicking it, the menu should open and the 3 bars become vertical bars. Click `Erasing & programming` (a green icon, with a down arrow and a flat rectangular shaped device under it).
* Click blue `Browse` button behind `File path` field and navigate to and open the previously GitPod built PL18 binary. Leave `Verify programming` selected and make sure `Run after programming` is not selected.
* Click the blue button `Start Programm...` in the middle of the STM32CubeProgrammer. First you should see some messages about erasing sectors and the green progress bar will go back and forth between left and right. This should be followed by a Download in Progress notification with green progress bar at the bottom of the STM32CubeProgrammer growing from left to right. **Takes ca. 2 minutes.**
* When flashing has completed, you should be greeted with `File download complete` pop-up. **Continue to wait!** Briefly thereafter you should see `Download verified successfully` pop-up. In case you are only seeing the latter pop-up, then it is likely just covering the `File download complete` pop-up, that is underneath it. Click `OK` on both pop-ups to dismiss them.
* Click the green `Disconnect` button on top right of STM32CubeProgrammer.
* Eject the radio from your operating system, similarly as you would safely disconnect an USB stick.
* Disconnect the USB cable from the radio.
* Press the briefly the bottom hidden button (this resets the power circuitry inside PL18 - basically powers down).

## Preparing internal SPI flash

* Make sure your PL18 / Paladin EV is powered down. Pull both horizontal trims (TR7 and TR8) together and power up into EdgeTX bootloader that you can hopefully see. If nothing happens, wait at least 3 minutes.

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/edgetx_bootloader_pl18.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/edgetx_bootloader_pl18.jpg" width="500"></a>

* If EdgeTX bootloader started, select erase internal flash (second option from the top). You navigate up/down with TR3 and Exit/Enter with TR4. 

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/pl18_bootloader_keys.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-pl18/pl18_bootloader_keys.jpg" width="500"></a>

* The flash erase can take some minutes to complete. Reboot. 

* Enter EdgeTX bootloader again and attach USB cable again. This time a drive should pop up on your computer. This is the 8 MB SPI flash re-purposed as a mini-storage. The first time you attach it to your computer, you might be prompted to format it - accept and format the SPI flash with FAT filesystem. As soon as file system has been created on the flash, you can start filling it, as you would normally fill EdgeTX content onto SD card (use the [c480x320.zip](https://github.com/EdgeTX/edgetx-sdcard/releases) of the SD card repository). Remember that you only have 8 MB, and by default you will have no audio output (without the mod), thus you can skip filling SOUNDS.

* Reboot the radio. You should be greeted with EdgeTX. Run the analogs calibration - be sure to calibrate the sticks, pots and side sliders. PL18/Paladin EV is a touch-screen radio - for navigation around the user interface - use the touch screen.