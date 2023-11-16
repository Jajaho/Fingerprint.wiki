## Prerequisites: 

Windows 10 - might work on newer versions, but only Windows 10 has been tested

## Step-by-Step Guide:

1. Install **git** and add to path variable.
2. Clone the repo
3. Download & install **CMake** ``v3.24.2-windows-x86 64.msi``.
	Find it here: [GitHub](https://github.com/Kitware/CMake/releases) or [cmake.org](https://cmake.org/download/) -  [(instant download)](https://github.com/Kitware/CMake/releases/download/v3.24.2/cmake-3.24.2-windows-x86_64.msi)
1. Download & install **avr-gcc** ``12.1.0-x64-windows``.
	Find it here: [blog.zakkemble.net](https://blog.zakkemble.net/avr-gcc-builds/) - [(instant download)](https://github.com/ZakKemble/avr-gcc-build/releases/download/v12.1.0-1/avr-gcc-12.1.0-x64-windows.zip)
5. Download, install and add **MinGW** to the path variable.
	Find it here: [GitHub](https://github.com/niXman/mingw-builds-binaries/releases) - [(instant download)](https://github.com/niXman/mingw-builds-binaries/releases/download/12.2.0-rt_v10-rev0/x86_64-12.2.0-release-posix-seh-rt_v10-rev0.7z) 
1. Download & install **VSCode**.
	1. Install C/C++, CMake and CMake extensions
	2. In the .vscode folder:
	3. Set the *compilerPath* to where you installed MinGW earlier `/avr-gcc-12.1.0/bin/avr-gcc.exe`.
2. In the **Cmake Tools Extension** Settings:
	1. Make sure the location of the mingw64 location is set.
	2. Cmake: Generator: MinGW Makefiles
	3. Double check that the path variable includes the CMake, git, avr-gcc, and mingw (only for make)
3.  Download **Zadig** ``2.8`` from [https://zadig.akeo.ie/](https://zadig.akeo.ie/) to install WinUsb drivers for Atmel avrisp mk2
4.  Start Zadig and select the avrisp mk2, click install
5.  Install CP2104 VCP Windows drivers from [https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads)

Click here: [**CP210x Windows Drivers**](https://www.silabs.com/documents/public/software/CP210x_Windows_Drivers.zip)