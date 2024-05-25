# Preparing build environment

## Arch Linux

```
sudo pacman -Syy
sudo pacman -S base-devel qt5-base openssl cmake git nasm alsa-lib libglvnd libjpeg-turbo qt5-serialport qt5-svg qt5-x11extras wayland qt5-tools libx11 freetds libfbclient mariadb-libs postgresql-libs pipewire python mesa systemd-libs
```

## Debian/Ubuntu

```
sudo apt-get update
sudo apt-get install build-essential cmake git libasound2-dev libglvnd-dev libturbojpeg0-dev libqt5serialport5-dev libqt5sql5-sqlite libqt5svg5-dev libqt5x11extras5-dev libusb-1.0-0-dev pkg-config python3-minimal qtbase5-dev libx11-dev libpipewire-0.3-dev libegl-dev libgl-dev libssl-dev pkg-config liblzma-dev libsystemd-dev
```

### For Raspberry Pi CEC support

```
sudo apt-get install libcec-dev libp8-platform-dev libudev-dev
```

## Fedora

```
sudo dnf -y group install "C Development Tools and Libraries" "Development Tools"
sudo dnf -y install cmake git alsa-lib-devel fedora-packager mesa-libEGL-devel libftdi-c++-devel mesa-libGL-devel libglvnd-devel pipewire-devel qt5-qtserialport-devel qt5-qtbase-devel qt5-qtsvg-devel qt5-qtx11extras-devel openssl-devel turbojpeg-devel libusb1-devel libX11-devel libzstd-devel pkg-config qt5-qttools wget xz-devel libayatana-appindicator-gtk3-devel systemd-devel
```

## LibreELEC 

You can find the add-on sources here on branches of my LibreELEC fork: https://github.com/awawa-dev/LibreELEC.tv/ For example `libreelec-11.0-hyperhdr` branch. Adjust HyperHDR package properties in `packages/addons/service/hyperhdr/package.mk` Follow LibreELEC's manual on how to build the image. For example: 

LibreELEC 11/RPi:
```
PROJECT=RPi ARCH=arm DEVICE=RPi4 make image
PROJECT=RPi DEVICE=RPi4 ARCH=arm ./scripts/create_addon hyperhdr
```

LibreELEC 12/RPi:
```
PROJECT=RPi ARCH=aarch64 DEVICE=RPi4 make image
PROJECT=RPi DEVICE=RPi4 ARCH=aarch64 ./scripts/create_addon hyperhdr
```

PC(x86_64):
```
PROJECT=Generic ARCH=x86_64 DEVICE=Generic make image
PROJECT=Generic DEVICE=Generic ARCH=x86_64 ./scripts/create_addon hyperhdr
```

## Windows
We assume a 64bit Windows 10. Install the following;
- [Git](https://git-scm.com/downloads) (Check during installation: Add to PATH)
- [CMake (Windows win64-x64 Installer)](https://cmake.org/download/) (Check during installation: Add to PATH)
- [Visual Studio 2022 Community Edition](https://visualstudio.microsoft.com/downloads/)
  - Select 'Desktop development with C++'
  - On the right, just select `MSVC v143 VS 2022 C++ x64/x86-Buildtools` and latest `Windows 10 SDK`. Everything else is not needed, but you can stay with default selection.
- [OpenSSL](https://slproweb.com/products/Win32OpenSSL.html) (for QT5.15-6.2: OpenSSL v1.1.1, for QT6: OpenSSL 3)
- [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/releases)
- [Python 3 (Windows x86-64 executable installer)](https://www.python.org/downloads/windows/) (Check during installation: Add to PATH and Debug Symbols)
  - Open a console window and execute `pip install aqtinstall`.
  - Now we can download Qt to _C:\Qt_ `mkdir c:\Qt && aqt install -O c:\Qt 6.2.2 windows desktop win64_msvc2019_64 -m qtserialport`
  - May need to add Qt path before compiling, for example: `set CMAKE_PREFIX_PATH=C:\Qt\6.2.2\msvc2019_64\lib\cmake\` or for older `set Qt5_Dir=C:\Qt\5.15.2\msvc2019_64\lib\cmake\Qt5\`
  - Optional for package creation: [NSIS 3.x](https://sourceforge.net/projects/nsis/files/NSIS%203/) ([direct link](https://sourceforge.net/projects/nsis/files/latest/download))

Hint: after you execute the configuration command in the build folder (for example ```cmake -DCMAKE_BUILD_TYPE=Release ..```) you should receive *.sln solution project file that can be opened in Visual Studio.

## MacOs
First install brew manager.  
Next: `brew install qt@6 cmake xz pkg-config`

# Compiling and installing HyperHDR

### The general quick & recommended way

```bash
git clone --recursive https://github.com/awawa-dev/HyperHDR.git hyperhdr
cd hyperhdr
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j $(nproc)

# if this get stucked and dmesg says out of memory try:
make -j 2

# Run it from the build directory
bin/hyperhdr -d
# webui is located on http://localhost:8090 or 8091 and https on 8092

# BUILD INSTALLERS (recommended method to install HyperHDR)
# build the installer after the compilation 
cpack
# or compile and build the package using one command
cmake --build . --target package --config Release
# install the package in the normal way using e.g. for Linux "sudo apt install <the package you built>"
```

### Download
 Creates hyperhdr directory and checkout the code from github

```
export HYPERHDR_DIR="hyperhdr"
git clone --recursive --depth 1 https://github.com/awawa-dev/HyperHDR.git "$HYPERHDR_DIR"
```

### Preparations
Change into hyperhdr folder and create a build folder
```
cd "$HYPERHDR_DIR"
mkdir build
cd build
```

### Generate the make files:

To generate make files with automatic platform detection and default settings:

```
cmake -DCMAKE_BUILD_TYPE=Release ..
```

Platform should be auto detected. For Windows, you can also force following settings (optional):

```sh
# You might need to setup MSVC env first
call "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat"
cmake -DPLATFORM=windows -G "Visual Studio 17 2022" -DCMAKE_BUILD_TYPE=Release ..
```

In Visual Studio select _hyperhdr_ project as default for the solution to run it after compilation.

### Run make to build HyperHDR

The `-j $(nproc)` specifies the amount of CPU cores to use.
```bash
make -j $(nproc)
```

On Windows run
```bash
cmake --build . --config Release -- -maxcpucount
```
Maintainer: To build installer, install [NSIS](https://nsis.sourceforge.io/Main_Page) and set env `VCINSTALLDIR="C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC"`

### Install HyperHDR into your system

Build the package using for example using ```cpack``` (it's described above) and then install the package.
