With some hardware modifications, it is possible to run a full featured EdgeTX firmware on Flysky PL18 and Paladin EV radios. Natively, these radios have the following limitations with EdgeTX:

1. PL18/PL18EV have limited internal memory that is not big enough to carry a full SD card content. PL18/PL18EV do not have an option to expand the internal memory with a microSD card. Internally, these radios carry a 8 MByte sized NOR flash chip, which is sufficient for EdgeTX configuration files, but not for a full EdgeTX experience. For example, the std. English sound pack w/o explicit script sounds, needs already ca. 26 MBytes.
2. PL18/PL18EV cannot output arbitrary sounds. Instead they use a dedicated sound chip with factory pre-programmed sounds. And it is also not easily possible to reprogram this chip, e.g. using a software only solution.
3. PL18/PL18EV cannot keep by default date and time. PL18 and PL18EV internal printed circuit boards are prepared for real-time-clock battery, but the required battery is not populated by default. For this reason, RTC functionality will not work properly with EdgeTX out of the box.

Below you can find step-by-step tips of how to modify your PL18/PL18EV to overcome the above mentioned problems. Be aware, that warranty will be most certainly lost.

### Step 1: Install RTC battery and upgrade the flash chip

First you need to disassemble the radio and take out the MCU main PCB, the PCB is located right under the LCD display, as shown in the following photo:

![PL18 MCU PCB](https://github.com/EdgeTX/edgetx/assets/18414861/61dfcc52-7f3c-4c79-8f01-d59529d38598)

The RED CIRCLE is the location of the RTC battery, the part that need to be soldered in this location is MS-621, it is a rechargeable battery, which need some time for it to charge up after installation before the RTC works properly.

The BLUE SQUARE is the location of the NOR flash, the original one is W25Q64JV (8MB in size) not enough for all required files in SD card.  With same form factor and pin outs, there is a part available MX25L25645G (32MB in size), just simply de-soldered the old flash and replace with the new one.

### Step 2: Mod for DAC sound output

You need to work on the PCB that mount in the lower part of the radio, first you need to disconnect the output of the sound chip to the audio amplifier by de-soldering the capacitor marked with a RED CIRCLE in the following photo:

![Capacitor from audio chip to audio amplifier](https://github.com/EdgeTX/edgetx/assets/18414861/36de6855-ff27-41fc-ba94-75742f4fbf2a)

Then you need to connector a wire from the DAC output to the sound amplifier input via a capacitor as shown in the following photo:

![DAC connection to audio amplifier](https://github.com/EdgeTX/edgetx/assets/18414861/5defa6ad-ba4d-4da8-9fe7-61e7c69ca7aa)

### Step 3: Flash EdgeTX

The latest development branch of PL18 can be found in the following link:
https://github.com/EdgeTX/edgetx/tree/fs_pl18-rebase-main

And you may following the instructions in this link to flash the EdgeTX firmware:
[[Flashing EdgeTX to Flysky PL18 or Paladin-EV|Flashing-EdgeTX-to-Flysky-PL18-or-Paladin-EV]]

The PL18 firmware now supports the following external module:

1. MPM module:  I have designed and opensourced a MPM hardware with casing that has the same form-factor as the FRM301, you may find more information here:
  https://github.com/pascallanger/DIY-Multiprotocol-TX-Module/tree/master/STM32%20PCB/Flysky%20PL18
2. The Flysky FRM303
3. External MPM
3. External ELRS


Have fun!

And more to come.......... I am trying to work out an internal MPM for PL18 that make use of the UART7 connection, will update upon completed.






