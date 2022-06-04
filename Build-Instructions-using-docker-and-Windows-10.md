Work-in-progress page

# Build on Windows 10 using docker images

## Installation

Install docker desktop.

## Source

```
git clone --recursive -b main https://github.com/EdgeTX/edgetx.git edgetx_main
```

If you've already got a git working copy, when you update it don't forget to update the submodules too, something like:
```
git fetch origin
git checkout v2.4.0
git submodule update --init --recursive
```

## On host (Windows 10 installation)

## Source directory.
Use a directory with no spaces in the name for the directory containing the source, i.e. not "My Documents" - Note: It's possible to create a symlink/junction point so that 'Documents' points to 'My Documents'.

```
cd /cygdrive/d/Documents/dev/embedded/edgetx/
```

In Cygwin Terminal:
```
docker run -it --rm --mount src="$(cygpath -w $(pwd))",target="/src",type=bind ghcr.io/edgetx/edgetx-dev:2.4 bash
```

Command Prompt (PowerShell):
```
docker run -it --rm --mount src="$(pwd)",target="/src",type=bind ghcr.io/edgetx/edgetx-dev:2.4 bash
```


## In container

```
cd src
```

2.4 only:
```
export PATH="~/edgetx/edgetx-v2.4/radio/util:$PATH"
```

x9d+:

```
mkdir build-x9d-2.4
cd build-x9d-2.4/
cmake -LH ../ > cmake-options.txt
cmake -DPCB=X9D+ CMAKE_BUILD_TYPE:STRING=Release ../
make -j`nproc` firmware
```

NOTE: If getting error on last line related to `nproc` replace `nproc` with integer representing number of processes assigned for the task, for example for 16 processes:
```
make -j16 firmware
```
x7:

```
mkdir build-x7-2.4
cd build-x7-2.4
cmake -LH ../ > cmake-options.txt
cmake -DPCB=X7 CMAKE_BUILD_TYPE:STRING=Release ../
make -j`nproc` firmware
```

tx12:

```
mkdir build-tx12
cd build-tx12
cmake -LH ../ > cmake-options.txt
cmake -DPCB=X7 -DPCBREV=TX12 CMAKE_BUILD_TYPE:STRING=Release ../
make -j`nproc` firmware
```

tx16s:

```
mkdir build-tx16
cd build-tx16
cmake -LH ../ > cmake-options.txt
cmake -DPCB=X10 -DPCBREV=TX16S CMAKE_BUILD_TYPE:STRING=Release ../
make -j`nproc` firmware
```

Building & running simulator (simulator is keyboard-controlled!):
```
make -j`nproc` simu
export DISPLAY=IP_OF_YOUR_WINDOWS_MACHINE:0.0
./simu
```
NOTE: GWSL should be installed and running on Windows host computer

Building & running companion:
```
make -j`nproc` native
export DISPLAY=IP_OF_YOUR_WINDOWS_MACHINE:0.0
./native/companionXX
```
NOTE: GWSL should be installed and running on Windows host computer, XX to be replaced with version, as indicated after build

# References

https://github.com/EdgeTX/build-edgetx