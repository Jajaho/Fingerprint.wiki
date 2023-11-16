## Getting Setup For Development

Installation instructions for three environments are provided:
- [Windows](https://github.com/Jajaho/Fingerprint/wiki/Development-Setup:-Windows)
- [WSL2](https://github.com/Jajaho/Fingerprint/wiki/Development-Setup:-Windows-Subsystem-for-Linux-(WSL2))

The latter is a virtual machine running Ubuntu on your Windows PC. It is the recommended solution for people who don't have a Linux machine setup and are ready to go.

Useful Bash Commands

## Related Topics

- [[C Lang]]
- [[AVR GCC make Template]]
- [[CMake]]
- [[Makefile]]
- [[Platformio]]

``` C
// AVR LIBC MAKROS //
// See: https://www.nongnu.org/avr-libc/examples/stdiodemo/hd44780.c 

#define GLUE(a, b) a##b //Conactenates two tokens

/* single-bit macros, used for control bits */

#define SET_(what, p, m) GLUE(what, p) |= (1 << (m))
#define CLR_(what, p, m) GLUE(what, p) &= ~(1 << (m))
#define GET_(/* PIN, */ p, m) GLUE(PIN, p) & (1 << (m))
#define SET(what, x) SET_(what, x)
#define CLR(what, x) CLR_(what, x)
#define GET(/* PIN, */ x) GET_(x)

  

/* multy-bit macros, used to read or write entire registers */

/// ASSIGN(PORT, FIRST_BIT, DATA) The data bits have to be in consequtive ascending order

#define ASSIGN_(what, p, m, v) GLUE(what, p) = (GLUE(what, p) & \ ~((1 << (m)) | (1 << ((m) + 1)) | \ (1 << ((m) + 2)) | (1 << ((m) + 3)))) | \ ((v) << (m))
#define READ_(what, p, m) (GLUE(what, p) & ((1 << (m)) | (1 << ((m) + 1)) | \ (1 << ((m) + 2)) | (1 << ((m) + 3)))) >> (m)
#define ASSIGN(what, x, v) ASSIGN_(what, x, v)
#define READ(what, x) READ_(what, x)
```
## I/O Port Definition

**DDRx** - Data Direction Register (1 = output / 0 = input)  
**PORTxn** - Control the state of an output pin or set up an input pin.  
- Input: 1 activates pullup / 0 deactivates the pullup  
- Output: 1 drives the port high / 0 drives the port low  
**PINxn** - Read pin states from input port pins

**Example code:**
Setup:
``` C
DDRB = (1 << DDB3)|(1 << DDB2)|(1 << DDB1)|(1 << DDB0); //Define directions for port pins 
```
Operation:
``` C
PORTB = (1 << PB7)|(1 << PB6)|(1 << PB1)|(1 << PB0); // Enable pull-ups or set outputs high 
```
Or using these MAKROS:
``` C
#define SETBIT(port, pin) (port |= (1 << pin))
#define CLRBIT(port, pin) (port &= ~(1 << pin))
#define BITSET(port, pin) (port&(1 << pin))
```

## AVR-GCC & AVR-LibC

[AVR-LibC Reference](https://www.nongnu.org/avr-libc/user-manual/index.html)
AVR LibC is an avr specific implementation of the C standard libraries. Contains static libraries and header files.ap

### Directories

The compiler and other programs are located at 
```
~/usr/bin/
```
The libraries are located at 
```
~/usr/lib/avr/lib/
```
Include header files are located at
```
~/usr/lib/avr/lib/avr/include/
```
Contains IO port definitions for different devices

Header files
```
~/usr/lib/gcc/avr/5.4.0/
```

## Standard Types

| Type    | Bitlength | Signum   | Notes            |
| ------- | --------- | -------- | ---------------- |
| uint8_t | 8         | unsigned | can store a char | 

## Notes
- Atomic code blocks are blocks of code that can not be interrupted

## Tool Overview

## Toolchains
- [AVR-GCC](https://www.mikrocontroller.net/articles/AVR-GCC-Tutorial/Exkurs_Makefiles)
	Consists of:
	- *binutils* - set of programming tools (e.g. ld (linker), size, ...) [Wikipedia](https://en.wikipedia.org/wiki/GNU_Binutils)
	- *gcc-avr* - avr-gcc is a free C cross compiler for AVR microcontrollers.
	- [AVR Libc](https://www.nongnu.org/avr-libc/) *(get: avr-libc)*
		AVR Libc is a Free Software project whose goal is to provide a high quality C library for use with GCC on Atmel AVR microcontrollers.
		Together, avr-binutils, avr-gcc, and avr-libc form the heart of the Free Software toolchain for the Atmel AVR microcontrollers.
		They are further accompanied by projects for in-system programming software ([avrdude](http://savannah.nongnu.org/projects/avrdude)), simulation ([simulavr](http://savannah.nongnu.org/projects/simulavr/)) and debugging (avr-gdb, [AVaRICE](http://sourceforge.net/projects/avarice/)).
- [WinAVR](https://www.jakobholz.de/?page_id=617) - prepackaged version of the AVR Libc project
	includes the avr-gcc compiler, programmers notepad, libc std libraries and avrdude
- [MinGW](https://osdn.net/projects/mingw/) - Native windows 32bit port of the GNU Compiler Collection (GCC)
- [MinGW-w64](https://www.mingw-w64.org/) - Fork des MinGW projects um 64bit windows zu unterstützen
- [MPLAB XC8 Compiler](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers) - Eingeschränkte Version des GNU-gcc compilers, höchste Komprimierungsstufe ist Zahloption, make Befehl funktioniert nicht [Quelle](http://stefanfrings.de/avr_tools/)

## Make-Tools
- Make - program for building projects using a makefile
- [CMAKE](https://cmake.org/) - open source, cross-platform tool kit for building, testing and packaging

## Uploader
- [AVRDUDE](https://www.mikrocontroller.net/articles/AVRDUDE) - GNU
	Command line tool, GUI [AVRDUDESS](https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/) available
- ~~avrprog - Atmel~~
- [myAVR ProgTool](https://shop.myavr.de/index.php?sp=download.sp.php&suchwort=dl112#:~:text=Das%20myAVR%20ProgTool%20ist%20ein,beliebig%20kopiert%20und%20verbreitet%20werden.) - (open source)

## IDEs
- (Atmel)/Microchip Studio (based on Visual Studio 2015)
- MPLAB X (based on Netbeans)
- Arduino IDE - Benutzt wiring lib (.cpp basiert)
- PlatformIO

## Guides/Resources
- https://tinusaur.com/guides/winavr-setup-guide/


# Linux Development Tips

### USB Troubleshooting

Verify that the device is visible
``` shell
lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 002: ID f055:9800 MicroPython Pyboard Virtual Comm Port in FS Mode
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
or
``` shell
dmesg | tail
```
There should be a recent message indicating that the the device has been discovered

Problem:
``` Bash
avrdude: usb_open(): cannot read serial number "error sending control message: Operation not permitted"
```
Solution:
``` Bash
sudo make
```

### Serical Communiction

``` shell
picocom /dev/ttyUSB0 -b 9600	
```
Exit with ``Ctrl + A + X``

### Console commands

```
sudo apt install binutils gcc-avr avr-libc avrdude	Install the toolchain
avr-gcc main.c 						                Compile code
avrdude -p m328p -c avrisp2 -P usb
sudo avrdude -c avrisp2 -p m328p -P usb -U eeprom:w:mega328.eep -U flash:w:mega328.hex  

```


# Serial Com

## Picocom

[GitHub Repo](https://github.com/npat-efault/picocom)

Notes:
- User needs access rights for the tty directory
- Custom baudrate feature incompatible with WSL2
Keys:
```
Ctrl + A + X     Quit (Press in consecutive order, release together)
```
## Minicom

Keys:
```
Ctrl + A + Q     Quit
```

## Notes

- In newer releases of the *avr-gcc* compiler the *AVR-SIZE* tool has been removed, to regain an assessment of your MCUs unallocated resources it has to be downloaded and installed separately