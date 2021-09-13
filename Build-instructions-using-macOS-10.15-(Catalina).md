### Install Xcode command line tools:

- Open `Terminal`
- Run this command:
```
xcode-select —install
```

### Install “brew” (https://brew.sh):

- Run command in `Terminal`:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Install newer Python version:

- Run command in `Terminal`:
```
brew install python
```

### Install Qt 5.12.9:

- Install `aqtinstall` Python package:

```
pip3 install aqtinstall
```

- Install Qt 5.12.9
```
aqt install 5.12.9 mac desktop clang_64
```

### Install ARM toolchain

Download and install ARM GCC from here (installs in `/Applications/ARM/`):
- https://developer.arm.com/-/media/Files/downloads/gnu-rm/10-2020q4/gcc-arm-none-eabi-10-2020-q4-major-mac.pkg

Please note that this installation takes care of allowing the binaries to be run and "un-quarantines" them. If you choose to install the `bz2` archive to another location, you will have to take care of that yourself (see https://disable-gatekeeper.github.io/ for more details).

### Install various dependencies

- With `brew` in a `Terminal`:
```
brew install sdl fox cmake
```

- Install Python dependencies:
```
pip3 install Pillow clang
```

### Fix SDKROOT variable

- Add this to your shell startup script (for `zsh`: `~/.zshrc`):
```
export SDKROOT=$(xcrun --show-sdk-path)
```
- Then restart your Terminal or open a new tab for the change to take effect.

### Compile EdgeTX

- Checkout code
```
git clone --recursive https://github.com/EdgeTX/edgetx.git
```

- Switch into the source directory:
```
cd edgetx
```

- Create build directory and configure build using `cmake`:
```
mkdir -p build

cmake -DPCB=X10 -DPCBREV=TX16S \
   -DCMAKE_PREFIX_PATH=/Users/etx/Src/Qt/5.12.9/clang_64 \
   -DGCC_ARM_PATH=/Applications/ARM/bin/ \
   -DPYTHON_EXECUTABLE=/usr/local/bin/python3 ..
```

Please note that the variables `CMAKE_PREFIX_PATH`, `GCC_ARM_PATH` and `PYTHON_EXECUTABLE` must be specified additionally to what is described in the other compilation HowTos:
- `CMAKE_PREFIX_PATH`: this must point to your Qt installation path.
- `GCC_ARM_PATH`: this must point to where ARM GCC has been installed (and MUST contain `/` at the end).
- `PYTHON_EXECUTABLE`: this allows overriding Python installed as part of MacOS.

- Then build as usual (`-j4` to use 4 CPU cores):
```
make -j4 firmware
```