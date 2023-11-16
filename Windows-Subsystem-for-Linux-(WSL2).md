## Prerequisites

Windows 10

## Step-by-Step Installation Guide for WSL2
This guide will install WSL2 with the most recent Ubuntu distro. 
See also [[Ubuntu Cheat Sheet]]

# Installation

## WSL (under Windows)

1. Important: Enable *SVM Mode* in your BIOS settings (press F11 on startup)
2. Install the Ubuntu distro ``(default option)``
```PowerShell(Administrator)
wsl --install
```
2. Enable Copy & Pasting
	1. Right click ion the ubuntu terminal window and open "*Properties*"
	2. Enable the "*Use Ctrl+Shift+C/V as Copy/Paste*" option

## Compiler, Libraries & Auxiliary Programms

``` Bash
sudo apt install binutils gcc-avr avr-libc avrdude 
```


## Git

Git comes preinstalled with Ubuntu.
1. Check version
```bash
git --version
```
2. Update 
```bash
sudo apt install git
```
3. Set global username and e-amil address
```bash
git config --global user.email "jajaho2@web.de"
git config --global user.name "Jakob Holz"
```
4. Cache username & password for 1h
```bash
git config --global credential.helper cache --timeout=3600
```


## VSCode

1. Install VSCode on Windows
2. If VSCode is already in use consider adding a new profile to store your extension config
3. Install the WSL extension in VSCode

![WSL](https://github.com/Jajaho/Fingerprint/assets/28218941/9407e5ec-84fd-4695-96ce-ffcaf7e9c791)

3. Install the C/C++ Extension

![C_Cpp](https://github.com/Jajaho/Fingerprint/assets/28218941/b2717f9b-0b70-40e5-9424-2bcdc2b39982)

Make sure the extension is installed on the wsl not local.
4. Adjust Compiler and Include Path, use gui or edit the c_cpp_properties.json file in the .vscode folder of your project directly to enable IntelliSense
   Sugested config: 
``` json
"configurations": [
        {
            "name": "AVR-GCC on WSL",
            "includePath": [
                "${workspaceFolder}/**",
                "/usr/lib/avr/include"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/avr-gcc",
            "cStandard": "c17",
            "cppStandard": "gnu++17",
            "intelliSenseMode": "linux-gcc-x64"
        }
    ],
    "version": 4
```


## USB/IP

Enables access to USB devices connected to the Windows system.
[GitHub Repo](https://github.com/dorssel/usbipd-win) [GitHub Wiki](https://github.com/dorssel/usbipd-win/wiki/WSL-support#wsl-setup)

1. USB/IP Server: Install **usbipd** via the **Windows** package manager.
``` PowerShell
winget install usbipd
```
2. USB/IP Client: From **within WSL**, install the user space tools for USB/IP and a database of USB hardware identifiers.
``` shell
sudo apt install linux-tools-virtual hwdata
sudo update-alternatives --install /usr/local/bin/usbip usbip `ls /usr/lib/linux-tools/*/usbip | tail -n1` 20
```

## Upload

From the `build` directory:
``` Bash
sudo make upload  
```
## Picocom

To get the lightweight serial com program working under WSL2 it has to be compiled without the *custom baudrate feature* because the custom baudrate feature triggers the use of an underling newer, but with WSL2 (currently) incompatible feature. See code below on how to do under Ubuntu. 
``` Shell
CPPFLAGS=-DNO_CUSTOM_BAUD make clean
CPPFLAGS=-DNO_CUSTOM_BAUD make

cp picocom ~/bin
cp picocom.1 ~/man/man1

./picocom dev/ttyUSB0 --baud 19200
```

Alternatively the `NO_CUSTOM_BAUD=1 picocom dev/ttyUSB0 --baud 19200 ` environment variable `NO_CUSTOM_BAUD` can be set (starting release 3.2)


# Usage

## Coding in WSL

1. Open the light blue remote connection menu.

![Pasted image 20230514131747](https://github.com/Jajaho/Fingerprint/assets/28218941/2fc6aa6d-a56e-445b-bb57-6e4ab9134b3b)



## Attaching a USB device

1. Open an elevated windows prompt (e.g. PowerShell as Administrator)
2. List all USB devices
``` PowerShell
$ usbipd wsl list
BUSID  DEVICE                                      STATE
1-7    USB Input Device                            Not attached
4-4    STMicroelectronics STLink dongle, STMic...  Not attached
5-2    Surface Ethernet Adapter                    Not attached
```
3. Attach usb device to linux using its BUSID
``` PowerShell
> usbipd wsl attach --busid 4-4
[sudo] password for user:
```


## Picocom 

Attach usb device first 
``` Bash
sudo ./picocom -b 19200 /dev/ttyUSB3
```


## File Explorer

The linux filesystem can be accesed via the Windows *explorer.exe* even though windows and linux have different file systems, didn't get Linux fileexplorer like Nautilus to work.

![explorer](https://github.com/Jajaho/Fingerprint/assets/28218941/971c586d-e183-4b56-aa8b-c9ea5594e3f4)


# Resources

- [Program your microcontrollers from WSL2 with USB support](https://blog.golioth.io/program-mcu-from-wsl2-with-usb-support/)

