Flysky PL18 is a well design and manufactured radio, but because there are hardware limitations, EdgeTX cannot be ported to PL18 with full features supported.  The hardware limitations includes:

1. PL18 do not have and SD card slot, although there is a NOR flash inside, but the size only have 8M bytes, essential files can be put in this flash without any problem, but still not enough space for sound files.
2. PL18 uses a sound chip with sound files preinstalled, there is no way to be reprogrammed via the MCU.  If one need to reprogram this sound chip for EdgeTX sounds, the radio need to be disassembled and connect the wiring from a tool to the sound chip, in which it is quite complicated when the sound files need to be updated.
3. PL18 did not comes with the RTC battery, so the RTC cannot works properly after flashing EdgeTX.

So, we provides a way to do some simple modifications to overcome all these problems, thanks for Risto who contribute to this mod.

### Step 1: Install RTC battery and upgrade the flash chip

First you need to disassemble the radio and take out the MCU main PCB, the PCB is located right under the LCD display.  The 
