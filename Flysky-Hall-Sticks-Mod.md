# Instructions for installing FlySky digital hall gimbals in EdgeTX radios

* [Building EdgeTX with FlySky Hall Sticks option](#building-edgetx-with-flysky-hall-sticks-option)
* [Mechanical mounting](#mechanical-mounting)
* [Electrical wiring](#electrical-wiring)
  + [RadioMaster / Eachine TX16S](#radiomaster---eachine-tx16s)
  + [Jumper T16/T18 / RadioKing TX18S](#jumper-t16-t18---radioking-tx18s)

***

FlySky [FS-HZCZ03-ADJ](https://www.flysky-cn.com/hzczspecifications) is a high quality digital hall-effect gimbal set that can be integrated into numerous EdgeTX supported radios. The gimbals feel very solid due to CNC milled aluminum parts.

The position sensing of the gimbal axes is based on [Melexis MLX90393](https://www.melexis.com/en/product/MLX90393/Triaxis-Micropower-Magnetometer) Triaxis magnetometer. This hall-effect sensor IC uses digital SPI interface to output 16-bit values, proportional to the magnetic flux density sensed along the X, Y, and Z axes.

The gimbal set employs two MLX90393 sensors, one for each stick. The SPI signals are routed to a microcontroller in the circuit board that provides a firmware that transform the 3D signal from the sensors to 4 channels output with 16-bits precision each. The transformation algorithm will combine the 3D signal with factory calibrated settings to ensure the channel outputs are linear and without temperature drifts.

The channel outputs are sent to the radio transmitter via UART serial communication with 921.6 kbps transfer speed to ensure minimum latency. The sticks have a resolution of ca. 4500 discretization levels per gimbal axis.


## Building EdgeTX with FlySky Hall Sticks option

You can make use of the build scripts for Radiomaster and Jumper to do the build. This option will disable the ADC input for factory installed sticks and reuse the pins for UART4 for communicating with the FlySky digital hall gimbals.

1. Building for Radiomaster TX16S (2 boards supported: TX16S_1_FS and TX16S_2_FS)
   > python3 build-radiomaster.py -b TX16S_1_FS -t EN
2. Building for Jumper T16/T18 (2 boards supported: T16_FS, T18_FS)
   > python3 build-jumper.py -b T16_FS -t EN

If you wish to manually configure your build, use `-DFLYSKY_HALL_STICKS=YES` to enable the code supporting FlySky digital hall gimbals.

**Presently, on TX16S, FLYSKY_HALL_STICKS code conflicts with trainer in slave mode, thus the radio is NOT usable as a student transmitter.** Internally, the issue stems from code using the same DMA1 Stream2 (see [here](https://github.com/EdgeTX/edgetx/wiki/DMA-mapping-of-TX16S) and [here](https://github.com/EdgeTX/edgetx/issues/766)).

## Mechanical mounting

The original author of FlySky digital gimbal support in EdgeTX, Richard Li, developed in addition a mechanical adapter ring set to easily mount the FlySky digital hall gimbals to various radios: TX16S, T16, T18 and TX18S. He donated the design to his friend at Hawk-RC, who's business was greatly impacted COVID-19. If you are planning to integrate the gimbals into the radio, Richard kindly asks you to consider purchasing the adapter ring set from Hawk-RC:

[TX16/18/16S/18S M.O.D FLYSKY Hall Sensor Assembly Kit](http://www.hawk-creation.com/index.php?route=product/product&product_id=6862)

The adapter ring set comes with 4 plastic parts and a cable. First, the thicker set of plastic rings are mounted into the radio, using the 4 original gimbal screws:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/HawkRC_TX16S_adapter_set_step1.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/HawkRC_TX16S_adapter_set_step1.jpg" width="500"></a>

The adapter ring set is a perfect fit for RadioMaster and Eachine TX16S. For T16/T18 and TX18S, a small plastic protrusion needs to be removed first - for further details, please see the [Hawk-RC product page](http://www.hawk-creation.com/index.php?route=product/product&product_id=6862).

In a second step, the thinner adapter rings are mounted on top, with two M2x6 screws each:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/HawkRC_TX16S_adapter_set_step2.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/HawkRC_TX16S_adapter_set_step2.jpg" width="500"></a>

In a third step, the FlySky gimbals are mounted using two M2x6 screws (outside) and two M2x14 screws (inside) each onto the adapter rings. And finally, the included cable needs to be attached to the left gimbal connector on the TX16S mainboard, circled green on next image:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S_FlySky_gimbal_connection.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S_FlySky_gimbal_connection.jpg" width="500"></a>

## Electrical wiring

### RadioMaster / Eachine TX16S

The TX16S gimbals use 3.3V reference for A/D conversion, so the 3.3V power will be output in the gimbal plug and the wiring is quite easy.  All you need to do is to make a 4 wires cable to connect the Flysky Hall Stick to a gimbal plug and the firmware mod will works.

The plug required for the gimbal is a 4P ZH 1.5mm plug as shown in the following figure:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/GimbalPlug.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/GimbalPlug.png" width="500"></a>

The plug required for the PCB of TX16S is a 6P SH 1.25mm plug as shown in the following figure:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-PCBPlug.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-PCBPlug.png" width="500"></a>

After installation the TX16S is shown in the following figure:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Install.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Install.jpg" width="500"></a>

The final outcome with FlySky FS-HZCZ03-ADJ on RadioMaster TX16S Max:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Outlook.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Outlook.jpg" width="500"></a>

Another example, showing the usage of FlySky Paladin EV gimbals with TX16S and EdgeTX:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S.jpg" width="500"></a>

With a further CMake build option `FLYSKY_HALL_STICKS_EXT3_EXT4` in conjunction with the `FLYSKY_HALL_STICKS` build option, EdgeTX firmware provides additional analog inputs EX3 and EX4 at right TX16S analog stick connector. These can be used, in addition to EX1 and EX2, to connect the Paladin EV gimbal stick end pots and stick end switches. Here the hookup of stick ends shown in detail:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S_hookup.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S_hookup.jpg" width="500"></a>

Please do note that at present day, `FLYSKY_HALL_STICKS_EXT3_EXT4` breaks the configurability with EdgeTX Companion, as Companion is not yet aware of this option. Plans are afoot to remedy this in future version, where YAML configuration file is used instead.

### Jumper T16/T18 / RadioKing TX18S

The T16/T18 gimbals use 3V for A/D conversion, and it should work as per the specifications of the gimbal.