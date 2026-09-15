> [!IMPORTANT]
> This wiki is no longer maintained. Current EdgeTX developer/mods documentation has moved to **[edgetx.org/edgetx/latest](https://edgetx.org/edgetx/latest/)**. This page is kept for historical reference and may be outdated.

# Instructions for installing FlySky digital hall gimbals in EdgeTX radios

- [Mechanical mounting](#mechanical-mounting)
- [Electrical wiring](#electrical-wiring)
  * [RadioMaster and Eachine TX16S](#radiomaster-and-eachine-tx16s)
  * [Jumper T16 and T18](#jumper-t16-and-t18)
  * [Jumper T20](#jumper-t20)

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

### Boxer

The boxer mod support starts from EdgeTX 2.9.0.

The connector is similar to the TX16S mod, just need to swap the TX and RX.
![216673578-544e01b7-e3a8-4b9b-8c19-c3edea2b932c](https://user-images.githubusercontent.com/18414861/230499231-cde2ce32-3261-4ddf-93a6-fb3fb3677dab.png)

Installation of Flysky digital hall gimbals into RadioMaster Boxer, using the [Hawk-RC Adapter ring set](http://www.hawk-creation.com/index.php?route=product/product&product_id=6862):

Step 1: mounting the bottom rings using stock RadioMaster analog gimbal screws:
![218251013-cab53a3a-a27a-4347-9a67-1407f7646909](https://user-images.githubusercontent.com/21011587/218251013-cab53a3a-a27a-4347-9a67-1407f7646909.png)

Step 2: mounting top rings using 2x2 M2x6 screws:
![218251059-7a00ca66-dfb9-495c-968f-661e11544faf](https://user-images.githubusercontent.com/21011587/218251059-7a00ca66-dfb9-495c-968f-661e11544faf.png)

Step 3: mounting Flysky digital hall gimbals HZCZ03-ADJ (here HCZC03 from an EL18) with 2x2 M2x6 and 2x2 M2x14 screws to the adapter rings and attaching the gimbal connection cable:
![218251138-e698dd56-5664-4ffa-ba04-6ee223be3382](https://user-images.githubusercontent.com/21011587/218251138-e698dd56-5664-4ffa-ba04-6ee223be3382.png)

Do note that the RX and TX lines of the gimbal connection cable need to be swapped for Boxer, when compared with T16/TX16S/T18 cable, that comes with Hawk-RC adapter rings.

Here a close-up of the correct cable for Boxer - note especially the white (Gimbal RX) and yellow (Gimbal TX) data lines:
![218251207-9879c298-0d79-4a22-af82-326ca607fac9](https://user-images.githubusercontent.com/21011587/218251207-9879c298-0d79-4a22-af82-326ca607fac9.png)

Further, please do note that on Boxer, the UART4 serial connection for digital gimbals is on the right gimbal header (when radio is looked from the back, then left side, as in the above picture), whereas on T16/TX16S/T18 the digital gimbals need to be connected to the left gimbal header.

End-result:
![218251232-83de7b71-a490-4ff1-960b-eb3ebdd20063](https://user-images.githubusercontent.com/21011587/218251232-83de7b71-a490-4ff1-960b-eb3ebdd20063.png)

### Jumper T20
To mod Jumper T20 with Flysky gimbals, you can use the same 3D printing kit for TX16S, however you may need to cut the plastic rods in the casing, the corners of the 3D printing kit and the corners of the gimbals as well in order to fit in the T20.

Step 1: Remove the filtering caps, Jumper T20 uses 100nF caps for gimbal noise filtering, this will affect the serial communication for the flysky mod, so the cap need to be removed (2 caps marked as red in the following photo):
![Weixin Image_20230826110034](https://github.com/EdgeTX/edgetx/assets/18414861/7b91d12e-02db-40b9-ad79-b97a2a4913c6)

Step 2: Cut the casing plastic rods and corners of 3d print kit and gimbal, only a little cut is necessary showing in the following photo:
![Weixin Image_20230810225950](https://github.com/EdgeTX/edgetx/assets/18414861/da61b2be-1ac5-4091-9368-155d0b74796f)

Step 3: Wiring, you need to make a wire to connect the gimbal to the main PCB using the pin outs marked in the following photo:
![Weixin Image_20230826110045](https://github.com/EdgeTX/edgetx/assets/18414861/8f3535db-5546-4bf1-800c-739b3c3a7aa5)

Step 4: Put everything back together, and done!
![Weixin Image_20230826110301](https://github.com/EdgeTX/edgetx/assets/18414861/5f907d1c-ea46-4144-8414-c14353092305)

### Frsky X9D+ 2019
The mod for X9D+ 2019 is contributed by a user in China, he open-sourced what he did in the following link
https://github.com/HIT-bangbang/Flysky-Hall-Sticks-Mod-for-X9D2019
 

