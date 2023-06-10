Flysky PL18 is a well design and manufactured radio, but because there are hardware limitations, EdgeTX cannot be ported to PL18 with full features supported.  The hardware limitations includes:

1. PL18 do not have and SD card slot, although there is a NOR flash inside, but the size only have 8M bytes, essential files can be put in this flash without any problem, but still not enough space for sound files.
2. PL18 uses a sound chip with sound files preinstalled, there is no way to be reprogrammed via the MCU.  If one need to reprogram this sound chip for EdgeTX sounds, the radio need to be disassembled and connect the wiring from a tool to the sound chip, in which it is quite complicated when the sound files need to be updated.
3. PL18 did not comes with the RTC battery, so the RTC cannot works properly after flashing EdgeTX.

So, we provides a way to do some simple modifications to overcome all these problems, thanks for Risto who contribute to this mod.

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






