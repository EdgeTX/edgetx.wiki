# Instructions for installing FlySky digital hall gimbals in EdgeTX radios

- [Mechanical mounting](#mechanical-mounting)
- [Electrical wiring](#electrical-wiring)
  * [RadioMaster and Eachine TX16S](#radiomaster-and-eachine-tx16s)
  * [Jumper T16 and T18](#jumper-t16-and-t18)

***

FlySky [FS-HZCZ03-ADJ](https://www.flysky-cn.com/hzczspecifications) is a high quality digital hall-effect gimbal set that can be integrated into numerous EdgeTX supported radios. The gimbals feel very solid due to CNC milled aluminum parts.

The position sensing of the gimbal axes is based on [Melexis MLX90393](https://www.melexis.com/en/product/MLX90393/Triaxis-Micropower-Magnetometer) Triaxis magnetometer. This hall-effect sensor IC uses digital SPI interface to output 16-bit values, proportional to the magnetic flux density sensed along the X, Y, and Z axes.

The gimbal set employs two MLX90393 sensors, one for each stick. The SPI signals are routed to a microcontroller in the circuit board that provides a firmware that transform the 3D signal from the sensors to 4 channels output with 16-bits precision each. The transformation algorithm will combine the 3D signal with factory calibrated settings to ensure the channel outputs are linear and without temperature drifts.

The channel outputs are sent to the radio transmitter via UART serial communication with 921.6 kbps transfer speed to ensure minimum latency. The sticks have a resolution of ca. 4500 discretization levels per gimbal axis.

The code includes an automatic detection of FlySky digital hall gimbals on power-up of TX16S/T16/T18 radios and no special build-time option is required. If after initial 70 ms the FlySky gimbals are not detected, the code reverts to sampling analog sticks.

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

### RadioMaster and Eachine TX16S

Two options of hooking up the FlySky digital hall gimbals to TX16S will be presented below - the first option is simpler and requires no soldering, but will cause slight ripple on the analog power rail. The second option does not use analog power rail to supply the electronics of FlySky gimbals, but will require soldering. The second option is highly recommended, as this will not inject the digital noise from the gimbals into the analog rail of the radio.

#### Powering gimbal from the analog power rail

With this option, the FlySky gimbals will be powered from the 3.3V analog rail, provided on the gimbal plug, making the wiring easy. All you need to do is to make a 4 wires cable to connect the Flysky Hall Stick to a gimbal plug and the firmware mod will works. Do note that this option, although more easy to wire, will cause some noise to your radio analogs - pots, sliders and also audio.

The plug required for the gimbal is a 4P [JST ZH](https://www.jst-mfg.com/product/detail_e.php?series=287) 1.5mm plug as shown in the following figure:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/GimbalPlug.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/GimbalPlug.png" width="500"></a>

The plug required for the PCB of TX16S is a 6P [Molex Picoblade](https://www.molex.com/molex/products/part-detail/crimp_housings/0510210600) 1.25mm plug as shown in the following figure:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-PCBPlug.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-PCBPlug.png" width="500"></a>

After installation the TX16S is shown in the following figure:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Install.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Install.jpg" width="500"></a>

#### Powering the gimbals from the digital power rail

The preferred way of powering FlySky digital hall gimbals on TX16S is from digital +3.3V power rail. This requires either soldering a JST PH 4-pin socket onto TX16S mainboard (recommended) or soldering the gimbal hookup wires directly to the mainboard. Hookup plan:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S_better_FlySky_gimbal_hookup.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S_better_FlySky_gimbal_hookup.jpg" width="500"></a>


The final outcome with FlySky FS-HZCZ03-ADJ on RadioMaster TX16S Max:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Outlook.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/TX16S-Outlook.jpg" width="500"></a>

Another example, showing the usage of FlySky Paladin EV gimbals with TX16S and EdgeTX:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S.jpg" width="500"></a>

EdgeTX includes extended channel support for X10 family radios (this includes T16, TX16S, T18, TX18S) in the form of EX3 and EX4 inputs at right analog stick connector together with Flysky digital hall gimbals. EX3 and EX4 can be used, in addition to EX1 and EX2, to connect e.g. the Paladin EV gimbal stick end pots and stick end switches. Here the hookup of stick ends shown in detail:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S_hookup.jpg" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/hw/flysky-mod/FlySky_Paladin_EV_gimbals_on_RM_TX16S_hookup.jpg" width="500"></a>

### Jumper T16 and T18

The T16/T18 gimbals use 3V for A/D conversion, and it should work as per the specifications of the gimbal.