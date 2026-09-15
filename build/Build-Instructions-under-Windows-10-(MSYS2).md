> [!IMPORTANT]
> This wiki is no longer maintained. Current EdgeTX developer/mods documentation has moved to **[edgetx.org/edgetx/latest](https://edgetx.org/edgetx/latest/)**. This page is kept for historical reference and may be outdated.

**Update:** building EdgeTX firmware and Companion with MSYS2 is deprecated as of August 14th, 2025 for EdgeTX v3 branch (the backend modifications are in [PR#6476](https://github.com/EdgeTX/edgetx/pull/6476))! The new method uses Visual Studio - see https://github.com/EdgeTX/edgetx/wiki/Build-Instructions-under-Windows how to build EdgeTX v3+ firmware and EdgeTX v3+ Companion under Windows.

***

Deprecated build instructions using MSYS2:

The document here is meant to help you develop or test changes to EdgeTX on your PC, not to build flight/radio safe version of binaries.

- [Setting up the build environment for EdgeTX](#setting-up-the-build-environment-for-edgetx)
  * [Download and install Visual C++ Redistributable](#download-and-install-visual-c-redistributable)
  * [Download and install the MSYS2](#download-and-install-the-msys2)
    + [First stage of MSYS2 configuration](#first-stage-of-msys2-configuration)
    + [Second stage of MSYS2 configuration](#second-stage-of-msys2-configuration)
- [Building firmware and binaries with a prepared script](#building-firmware-and-binaries-with-a-prepared-script)
- [Building firmware and binaries manually](#building-firmware-and-binaries-manually)
  * [Building firmware for the radio](#building-firmware-for-the-radio)
  * [Building Windows programs](#building-windows-programs)
    + [Step 1 - Building radio simulator library](#step-1---building-radio-simulator-library)
    + [Step 2 - Building EdgeTX Companion binary](#step-2---building-edgetx-companion-binary)
    + [Step 3 - Building EdgeTX Simulator binary](#step-3---building-edgetx-simulator-binary)
    + [Step 4 - Creating an installer](#step-4---creating-an-installer)
    + [Step 5 - Enjoy the end result](#step-5---enjoy-the-end-result)

***

## Setting up the build environment for EdgeTX

The following assumes, you have a fresh installation of 64-bit Windows 10 with all updates installed (tested with English version 21H1 at the time of writing).

### Download and install Visual C++ Redistributable

As a preliminary step, we need Visual C++ Redistributable for Visual Studio 2013 installed. You can fetch it directly from Microsoft:
[https://www.microsoft.com/en-us/download/details.aspx?id=40784](https://www.microsoft.com/en-us/download/details.aspx?id=40784)

Pick the `vcredist_x64.exe` to download (you can click on the images to open them bigger):

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/vcppredistributable.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/vcppredistributable.png" width="500"></a>

Install the downloaded file with administrative credentials.


### Download and install the MSYS2

[https://www.msys2.org/](https://www.msys2.org/)

Install Minimal SYStem 2 (MSYS2), using non-administrative account, to default location *C:\msys64*.

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_setup1.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_setup1.png" width="500"></a>

During installation, accept the default settings and allow at the end of the installation MSYS to be run.

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_setup2.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_setup2.png" width="500"></a>

In the MSYS window, that opened, enter the following line to update MSYS2 package manager database plus base packages and then press Enter:
```
pacman -Syu
```

Note the capital `S` in the command parameters!

When asked to proceed, with the installation, enter capital `Y` and press Enter:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_pkgdb_update1.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_pkgdb_update1.png" width="500"></a>

After the package database and base packages are updated, confirm, again by entering capital `Y` + Enter that the window is being closed next:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_pkgdb_update2.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_pkgdb_update2.png" width="500"></a>

#### First stage of MSYS2 configuration

To make setting up the build environment as easy as possible, we created couple of shell scripts that include all the necessary commands. In the next steps, we download them one by one, make them executable and run them. Active Internet connection is required for the script to be able to download the required packages for installation.

From the Windows Start menu, look for `MSYS2 64bit` and open from that folder `MSYS2 MSYS` (violet icon). A new terminal window should pop up. Enter the following 3 lines, each line at a time:

```
wget -N https://raw.githubusercontent.com/EdgeTX/edgetx/main/tools/setup_buildenv_msys2_stage1.sh
chmod a+x setup_buildenv_msys2_stage1.sh
./setup_buildenv_msys2_stage1.sh
```

If you are interested to see what the script does or which functions it calls, you can open it in a text editor and have look at it - it's pretty self-explanatory. You can alternatively start the script with _--pause_ argument to stop the script execution after each step to better inspect the output. To achieve this, issue `./setup_buildenv_msys2_stage1.sh --pause` as the last command in the above list instead.

After a while, the first stage of the installation in violet MSYS console should finish (this can take some minutes):

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_msys_stage1.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_msys_stage1.png" width="500"></a>

Close the MSYS2 MSYS terminal by entering `exit` or pressing *Ctrl+D*.

#### Second stage of MSYS2 configuration

Start via Start menu the `MSYS2 MinGW 64-bit` (blue icon). Enter the following 3 lines, each line at a time:

```
wget -N https://raw.githubusercontent.com/EdgeTX/edgetx/main/tools/setup_buildenv_msys2_stage2.sh
chmod a+x setup_buildenv_msys2_stage2.sh
./setup_buildenv_msys2_stage2.sh
```

The installation can take many minutes, depending on your Internet and PC speed. When finished, you should be greeted with a bash prompt again:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_mingw_stage2.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_mingw_stage2.png" width="500"></a>

Close the terminal with *Ctrl+D* again. This concludes the build setup preparations.

## Building firmware and binaries with a prepared script

If you wish to learn the steps of how to manually create radio firmware and binaries, skip to the next section. In this section you are presented with a shell script that will automatically fetch the latest EdgeTX source tree from GitHub, configure the build for TX16S radio, build firmware and Companion installer that includes also the TX16S simulation library, all in one go. Active Internet connection is required for the script to be able to download the required files.

Start a new instance of `MSYS2 MinGW 64-bit` (blue icon). A new terminal window should pop up. Enter the following 3 lines, each line at a time:

```
wget -N https://raw.githubusercontent.com/EdgeTX/edgetx/main/tools/msys2_fetch_and_build_all.sh
chmod a+x msys2_fetch_and_build_all.sh
./msys2_fetch_and_build_all.sh
```

If you are interested to see what the script does or which functions it calls, you can open it in a text editor and have look at it - it's pretty self-explanatory. You can alternatively start the script with _--pause_ argument to stop the script execution after each step to better inspect the output. To achieve this, issue `./msys2_fetch_and_build_all.sh --pause` as the last command in the above list instead.

The execution typically takes numerous minutes, depending on your Internet and moreover your PC speed for building the firmware and binaries. When finished, you should see similar screen:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_build_scripted.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/msys2_build_scripted.png" width="500"></a>

If all went smoothly, you should find firmware binary for TX16S under `C:\msys64\home\<your_username>\edgetx\edgetx_main\build-output` and Companion installer under `C:\msys64\home\<your_username>\edgetx\edgetx_main\build-output\companion`

## Building firmware and binaries manually

Start a new instance of `MSYS2 MinGW 64-bit` (blue icon).

If you skipped the semi-automatic build step above, then we will first need to create a folder `edgetx` in the current user home to put the various EdgeTX flavors in the sub-directories there to have a tidy files and folder hierarchy. Enter the following command:

```
mkdir edgetx && cd ~/edgetx
```

We will next fetch the EdgeTX source files from the GitHub main development branch into local subfolder `/edgetx/edgetx_main` in current user home and prepare a build output directory. Issue, in the same terminal window as above, the following commands, one at a time:
```
git clone --recursive -b main https://github.com/EdgeTX/edgetx.git edgetx_main
cd edgetx_main && mkdir build-output && cd build-output
```

To build EdgeTX, we need to minimally specify the radio target, but can further select or de-select a number of build-time options. The following command will create a text-file list of all options for you to look at and saves it in current user home directory:
```
cmake -G "MSYS Makefiles" -Wno-dev -DCMAKE_PREFIX_PATH=$HOME/5.12.9/mingw73_64 -DSDL_LIBRARY_PATH=/mingw64/bin/ -LAH ../ > ~/edgetx/edgetx_main-cmake-options.txt
```
From EdgeTX 2.9 onwards, a change to SDL2 was made and you will need to use instead:
```
cmake -G "MSYS Makefiles" -Wno-dev -DCMAKE_PREFIX_PATH=$HOME/5.12.9/mingw73_64 -DSDL2_LIBRARY_PATH=/mingw64/bin/ -LAH ../ > ~/edgetx/edgetx_main-cmake-options.txt
```

You can use any text editor, even Notepad w/o better alternative, to view the file. On your Windows system it is saved inside your MSYS2 installation to: `C:\msys64\home\<username>\edgetx`.

As an example, we will build next for RadioMaster TX16S (PCB=X10, PCBREV=TX16S), mode 2 default stick (DEFAULT_MODE=2), global variables enabled (GVARS=YES), servo output unit as microseconds (PPM_UNIT=US), include Lua mixer script support (LUA_MIXER=YES) and selected the type as a Release build without debug symbols included (CMAKE_BUILD_TYPE=Release). The CMake command for this is (issue the following without line breaks and be sure to include at the end the two dots and a slash exactly as here listed):
```
cmake -G "MSYS Makefiles" -Wno-dev -DCMAKE_PREFIX_PATH=$HOME/5.12.9/mingw73_64 -DSDL_LIBRARY_PATH=/mingw64/bin/ -DPCB=X10 -DPCBREV=TX16S -DDEFAULT_MODE=2 -DGVARS=YES -DPPM_UNIT=US -DLUA_MIXER=YES -DCMAKE_BUILD_TYPE=Release ../
```

From EdgeTX 2.9 onwards, a change to SDL2 was made and you will need to use instead:
```
cmake -G "MSYS Makefiles" -Wno-dev -DCMAKE_PREFIX_PATH=$HOME/5.12.9/mingw73_64 -DSDL2_LIBRARY_PATH=/mingw64/bin/ -DPCB=X10 -DPCBREV=TX16S -DDEFAULT_MODE=2 -DGVARS=YES -DPPM_UNIT=US -DLUA_MIXER=YES -DCMAKE_BUILD_TYPE=Release ../
```

Do note that the installer packaging at the end of the page, only works when built without the debug symbols. Be sure not to forget the `../` at the end of the line to specify that the main `CMakeLists.txt` can be found one folder up!

To build for other radios, you just need to select another build target by specifying appropriate values for `PCB` and `PCBREV` for your radio. As a tip, which values to use, have a look at a Python script according to your radio manufacturer in a file named `build-<radio-manufacturer>.py` under [https://github.com/EdgeTX/edgetx/tree/main/tools](https://github.com/EdgeTX/edgetx/tree/main/tools)

Starting with 2.8, incl. the main development branch, an additional step is required. Issue:
```
make configure
```
Alternatively, you can issue `make arm-none-eabi-configure` if you only want to build radio firmware or `make native-configure` if you only want to build targets meant to be run on computer (running `make configure` activates both architecture targets).

Only a few seconds later, you should be greeted with "-- Generating done" message.

This command generates the *makefiles* that are required in the next steps to build the so called targets.

### Building firmware for the radio

To build firmware target, issue:
```
make -C arm-none-eabi -j`nproc` firmware
```
This process can take some minutes to complete (the parameter -j'nproc' instructs the make to use as many parallel threads as the current system has CPU cores. This speeds up the build quite significantly).
If successful, you should find _firmware.bin_ binary in the `C:\msys64\home\<username>\edgetx\edgetx_main\build-output\arm-none-eabi` folder that you can flash to your TX16S.

It's a good idea to rename the binaries, so that it is easier later to see the target radio and which options were baked into it. For this, issue in the build folder, e.g.:
```
mv arm-none-eabi\firmware.bin fw_edgetx_main_tx16s_lua-ppmus-mode2_release.bin
```

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_fw.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_fw.png" width="500"></a>

See [EdgeTX User Wiki](https://github.com/EdgeTX/edgetx.github.io/wiki/5-ways-to-flash-EdgeTX-for-the-hardcore) for numerous ways to flash the binary to your radio. Do not forget, that you will need to prepare a EdgeTX microSD card and fill it with the content according to your radio type from [https://github.com/EdgeTX/edgetx-sdcard/releases/tag/latest](https://github.com/EdgeTX/edgetx-sdcard/releases/tag/latest)

The following page lists which zip file you need: [https://github.com/EdgeTX/edgetx-sdcard](https://github.com/EdgeTX/edgetx-sdcard)

You can also use [EdgeTX Flasher](https://github.com/EdgeTX/flasher/releases) to help you to create the SD card content.

### Building Windows programs

#### Step 1 - Building radio simulator library

The CMake line above determines for which radio the library is being built. As we specified TX16S (`-DPCB=X10 -DPCBREV=TX16S` above), the next command will build TX16S dynamic-link-library (DLL):

To build radio simulator library, issue in the same terminal as opened previously:
```
make -C native -j`nproc` libsimulator
```

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_simulibTX16S.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_simulibTX16S.png" width="500"></a>

If you want to build simulator libraries for other radio targets, just re-run the CMake line, `make native-configure` and `make -C native libsimulator` command from this section.

#### Step 2 - Building EdgeTX Companion binary

From EdgeTX 2.10 onwards, Companion only incorporates radio hardware definitions for radio simulator libraries built in Step 1.

To build Companion binary, issue in the same terminal as opened previously:
```
make -C native -j`nproc` companion
```
This can take a while to build.

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_companion.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_companion.png" width="500"></a>

#### Step 3 - Building EdgeTX Simulator binary

From EdgeTX 2.10 onwards, Simulator only incorporates radio hardware definitions for radio simulator libraries built in Step 1.

To build Simulator binary, issue in the same terminal as opened previously:
```
make -C native -j`nproc` simulator
```
If you just built Companion in a previous step, then this will be quite quick process, otherwise it might make some time.

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_full_simulator.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/build_full_simulator.png" width="500"></a>

#### Step 4 - Creating an installer

To create an installer, issue:
```
make -C native installer
```
<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/installer.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/installer.png" width="500"></a>

This creates under build directory `native\companion` subfolder binary `companion-windows-<version>.exe`. Thus, in `C:\msys64\home\<username>\edgetx\edgetx_main\build-output\native\companion`, you can find an installer that you can use to install EdgeTX Companion on your system.

#### Step 5 - Enjoy the end result

After you have run the installation, you can enjoy EdgeTX Windows binaries. Here Companion:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/companion.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/companion.png" width="500"></a>

In order to run simulator, you need to first create a radio profile with Companion! Also, you will have a better user experience, if you copy the SD card content according to your radio target from [https://github.com/EdgeTX/edgetx-sdcard/releases/tag/latest](https://github.com/EdgeTX/edgetx-sdcard/releases/tag/latest) to your system and extract it e.g. to `C:\ProgramData\EdgeTX\simu_sdcard\horus` (here for Horus-class radios). If you wish to experiment with sounds, grab a sound pack according to your locale also from [https://github.com/EdgeTX/edgetx-sdcard-sounds/releases](https://github.com/EdgeTX/edgetx-sdcard-sounds/releases) and integrate it into the sdcard folder.

You can select the SD path during simulator startup:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/simu_start.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/simu_start.png" width="500"></a>

And here, the EdgeTX full simulator in action:

<a href="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/fullsimulator_tx16s.png" target="_blank" title="Click for larger version"><img src="https://raw.githubusercontent.com/wiki/EdgeTX/edgetx/media/build/win10_msys2/fullsimulator_tx16s.png" width="500"></a>