# Instructions for Installing Flysky Hall Sticks in OpenTX Radios

[[Wiki Home|Home]]

Flysky Hall Sticks is a set of high quality hall sensing gimbals which outputs high precision digital signal directly to the radio transmitter.  The body of the gimbal is fully made by aluminium parts with CNC process.

The hall sensors used are high precision MLX90393 Triaxis Magnetic Node by Melexis.  This sensor provides digital SPI interface that offers a 16-bit output proportional to the magnetic flux density sensed along the X, Y, and Z axes with a 16-bit temperature output for build-in temperature compensation mechanism.

The gimbal set employs 2 sensors, one for each stick and the SPI signals are routed to a MCU in the circuit board that provides a firmware that transform the 3D signal from the sensors to 4 channels output with 16-bits precision each.  The transformation algorithm will combine the 3D signal with factory calibrated settings to ensure the channel outputs are linear and without temperature drifts.

The channel outputs are send to the radio transmitter via a serial channel with 921.6kbps tyransfer speed to ensure minimum latency.  The range of RAW output data has a precision of around 5000 levels.


**Building EdgeTX with Flysky Hall Sticks options** 

You can make use of the build scripts for radiomaster and jumper to do the build.  This option will disable the ADC input for factory installed sticks and reuse the sticks input for UART4 for communicating to the Flysky Hall Sticks.

1. Building for Radiomaster TX16S (2 boards supported: TX16S_1_FS and TX16S_2_FS)
   > python3 build-radiomaster.py -b TX16S_1_FS -t EN
2. Building for Jumper T16/T18 (2 boards supported: T16_FS, T18_FS)
   > python3 build-jumper.py -b T16_FS -t EN


**Wiring for TX16S** 

The TX16S gimbals uses 3.3V for A/D conversion, so the 3.3V power will be output in the gimbal plug and the wiring is quite easy.  All you need to do is to make a 4 wires cable to connect the Flysky Hall Stick to a gimbal plug and the firmware mod will works.

The plug required for the gimbal is a 4P ZH 1.5mm plug as shown in the following figure:
<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/GimbalPlug.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/GimbalPlug.png" width="500"></a>

The plug required for the PCB of TX16S is a 6P SH 1.25mm plug as shown in the following figure:
<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/TX16S-PCBPlug.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/TX16S-PCBPlug.png" width="500"></a>

After installation the TX16S is shown in the following figure:
<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/TX16S-Install.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/TX16S-Install.jpg" width="500"></a>

And the outlook of my TX16S Max, it looks very cool isn't it:
<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/TX16S-Outlook.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/flysky-mod/TX16S-Outlook.jpg" width="500"></a>


**Wiring for T16/T18** 

The T16/T18 gimbals uses 3V for A/D conversion, and it should works as per the specifications of the gimbal.


**Modding Parts**

I gave my design of the 3d printed adapter rings to my friend for free, so that the adapter rings is now available in his shop for others who are interested in it.  As his business was greatly impacted the COVID-19, I wish to show my support to him.  Please click the following link if you are interested in buying a set of adapter rings:

[TX16/18/16S/18S M.O.D FLYSKY Hall Sensor Assembly Kit](http://www.hawk-creation.com/index.php?route=product/product&product_id=6862)

