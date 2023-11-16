
# Roadmap
---
## Präsentation 
---
ca. 5 Seiten
kurz geschrieben was gemacht wird.

Strech Goal:  Prototyp pcb mit MUX um diskrete R, C zu vermessen
- Komponenten Messung verstehen
	- Widerstand
	- Kapazität
### Software
---
- ADG726 implementieren ✅
- **Multiplexer test software:** usart mit ttester implementieren 🔜
	- in AVR-LibC uart nachschauen, keine standard uart lib vorhanden
	- https://www.mikrocontroller.net/articles/AVR-GCC-Tutorial/Der_UART
	- demo project hat uart.c ✅
	- watchdog (see avr-libC wdt.h)
- ttester makefile studieren und ohne battery check und auto shut off kompilieren. ✅
- **ttester:**
	- Problem mit kontinuierlicher Messung, wenn eine Messung einmal gestartet wurde und dann ein anderer Komponententyp angeschlossen wird wird weiter versucht ein Widerstand zu messen - fixed ✅
	- Widerstandmessung und Kondensatormessung werden dauerhaft widerholt - fixed ✅
	- Selbsttest wird aus Versehen ausgeführt
	  *WITH_SELFTEST Wenn Sie diese Option angeben, baut die Software eine Selbsttest-Funktion ein, die gestartet wird wenn Sie alle drei Prüfspitzen verbinden und eine Messung starten. Beispiel: CFLAGS += -DWITH_SELFTEST*  NICHT WIEDER AUFGETAUCHT 🍣
	- Unzuverlässiges Verhalten - schlechtes micro usb Kabel? - Kabel gewechselt, fixed✅
- MUX Steckbrett test ✅
### Hardware
---
- Altium Platine mit 2 Metro mini und mux designen
	- 27k widerstände zu tht machen ❌
	- LT1004 verbinden ✅
	- Power 5v netz anschließen ✅
	- led am surpervisor anschließen ✅
	- dip switch ✅
	- add pinsockets to connect DUTs ✅
	- PCB design rules aus lfscp project ✅
	- Widerstandsplatzierung unter dem ttester fixen ✅
	- Neue outjob version für aisler hinzufügen ✅
	- move dut pins to align with middle of board outline ✅
	- add mounting holes ✅
	- add labels to dut connectors  ✅ and switches✅
	- AVRISP pinout checken ✅
	- add test points ✅
	- think about providing power ✅
	- routing ✅
	- Add uni ulm and ifm logo ✅
	- add version number and name ✅
	- bom✅


# Status Report
---

## 03.10.23
---
- Widerstandsmessung wird alle 30 s automatisch gestartet.
- Kondensatormessung wird alle 33 - 24 s wiederholt
	- Evtl. wird 30s timer nach Abschluss der Messung gestartet?
- Spulenmessung ist ziemlich ungenau, Messfrequenz ~ 2681 kHz
- PCINT für button eingerichtet
- BOARD_LED des ttesters blinkt zweimal bei Messung -> benutzen um messende fest zu stellen 
	- PB5 (netz SCK2 in altium,board_led) ist mit 470k gegen gnd gezogen
	- Lieber (silkscreen 1 -4 ) PB1 -PB4 nehmen (display com), sind normally low
	- ttester_PB3 an supervisor_PC5 (SW3) angeschlossen 
- **ENTDECKUNG: WENN MAN ttester START low lässt schaltet er sich nach einer Messung aus.**
- TXD2 (des ttesters) an TXD1 (des supervisors) angeschlossen um serielle com durch den cp2104 durchzuschleifen

- zu Commit: "PCIE1 triggers randomly":
	- Wenn PCIE1 = 0 und ttester_START = 0 können einzelne Messungen gemacht werden.

- Zu Commit: "board_led not set in automode?"
	- PCICR |= (1 << PCIE1); breaks the code?
	-  Set auto mode once at beginning
## 02.10.23
---
- I/O des supervisor uC konfiguriert
- PCB- und uC onboard-led auf Knopfdruck leuchten lassen

## 12.09.23
---
- Pullup on PB2 of supervisor mc has to be activated.
- project will be uploaded on VE electronic (Bundesregierung)

## 10.08.23
---
- Widerstände und LED geprüft mit Ohmmeter / Dioden Tester
- UART converter wird durch pcb gepowered?

## 09.08.23
---  
- Finished soldering DualMetro Prototyp board
## 14.07.23
---  
- Started routing dual metro prototyp pcb

## 13.07.23
---
- Adafruit Metro Mini usb port orientation checked

## 12.07.23
---
- Mit Jonas Otto über mögliche Fehler bei uart mit stdio streams diskutiert
- Nächste Troubleshooting schritte: Siehe goodnotes

## 07.07.23
---
- Letzten Komponenten zum Schaltplan hinzugefügt
- Mit dual metro prototyp pcb layout (erneut) begonnen

## 06.07.23
---
- TX des ttesters war nicht am richtigen pin des supervisor uC angesteckt...
- Sobald dieser Teil des Codes nicht mehr aus kommentiert läuft der code nicht mehr, erkennbar da nachfolgendes blinken ausbleibt
``` C
if (fgets(buf, sizeof buf - 1, stdin) != NULL) {
	SET(PORT, BOARD_LED);
	_delay_ms(1000);
	CLR(PORT, BOARD_LED);                      
}
```
Allein das hier bringt das Program zum Absturz:
``` C
fgets(buf, sizeof buf - 1, stdin)
```

## 01.07.23
---
- ttester Messung durch supervisor gestartet und per adapter ausgelesen
- verified adg726 brekout defaults to channel 1 (of 16)
- Messung über mux ergibt folgenden output über serial:
```
Cell!
4.95V 2.05V 0mVBat. 7.0V OK    
VCC=4.96V

Cell!
4.95V 2.05V 0mVBat. 7.0V OK    
VCC=4.96V

Cell!
4.95V 2.05V 0mVBat. 7.1V OK    
VCC=4.96V

... and so on
```

> Wenn die Kondensatormessung des Testers konfiguriert ist, versucht der Tester vor allen Messungen erst einmal, die Kondensatoren an allen Anschlusspins zu entladen. Wenn das nicht gelingt, also die Restspannung zu hoch bleibt, wird das Entladen nach etwa 12 Sekunden mit der Meldung **„Cell!“** abgebrochen. Dies kann auch dann vorkommen, wenn gar kein Kondensator angeschlossen ist. Die Ursache kann in diesem Fall sein, dass die Entlade-Grenzspannung für diesen ATmega zu niedrig gewählt ist. Man kann eine höhere Restspannung mit der Makefile-Option **CAP_EMPTY_LEVEL** wählen.
> \- ttester_german

	YOU F*CKING IDIOT CONNECTED S1A TO VDD! - solved
- Erfolgreich an Kanal 1 1k Widerstand vermessen 
```
Bat. 6.8V OK    
VCC=4.97V


Testing.
......
1-RR-2          
1001Ohm           
Bat. 6.6V OK    
VCC=4.97V


Testing.
......
1-RR-ww-2 1001Ohm 
49nH if 18nF    
+                5333kHz Q=6.55k Bat. 6.9V OK    
VCC=4.97V


Testing.
......
1-RR-2          
1001Ohm    
```

- Automatisch 1k Widerstand sowie 350nF Cap an MUX source 2 ausgewählt, Messung gestartet und Ergebnis über serial com adapter ausgelesen (siehe Video)
- FAILED to get uart working, fgets scheint main loop zum absturz zu bringen.
  ectl. PlatformIO mit arduino????
- See [[Notes]]/TTester Uart Invesigation


## 24.06.23
---
- Connected metro boards together on breadboard
- Successful com with ttester using under WSL:
``` shell
sudo picocom -b 9600 /dev/ttyUSB0
```
- Failed to set output correctly
- Notes:
	- Both buttons on the strip board breakout are connected to PD7

## 22.06.23
---
- Altium Design DualMetro gestartet

## 14.06.23
---
- *Jajaho/transistortester-scanner* auf H440 WSL gelkont
- *transistortester-scanner (proto)* mega328/Makefile modifiziert
- modifizierter ttester auf metro mini hochgeladen mit avrisp2
``` Bash
cd ./mega328 
make upload
```
- ttester software uart ist in assembler nach AVR-Application-Note AVR305 implementiert
  **Baudrate ca. 9600**
- Mit ohne *-DWITH_SELFTEST* kompiliert und hochgeladen aber
```
warning: #warning "No AUTO_CAL without WITH_SELFTEST!" [-Wcpp]
```
- micro usb kabel getauscht, selbsttest kam nicht mehr auf bisher

## 13.06.23
---
- 2x ADG726 auf Breakout aufgelötet, ein weiteres PCB zerstört
-  SST Simple Serial Terminal auf Windows installiert
- Serial output von ttester konnte nicht empfangen werden
- Mit Serial-Adapter an Buchsenleiste 220 Ohm Widerstand und 225 nF Kondensator vermessen.
  **Device: FT232R USB UART**
  **Baud: 19200**
```
Not calibrated!
For calibration
                
Testing.
...
1-||-                Vloss=.4%       OFF
RR-3     [C]
222.2nF ESR=.00Ohm
+
1-||-                Vloss=.3%       RR-3     [C]
225.0nF ESR=.00Ohm
+
1-||-                Vloss=.3%       
1-||-3        [C]
?               
1-||-3        [C]
?               
1-||-3        [C]
?               
1-||-3        [C]
?               
1-||-3        [C]
?               
1-||-3        [C]
?               OFF

Not calibrated!
For calibration
OFF
                
Testing.
...

1-RR-ww-3 
  [RL]3      [RL]
220.7Ohm          
OFF
OFFBat. 5.7V empty!
VCC=4.87V...
1-RR-
Bat. 6.0V empty!


Not calibrated!
For calibration
OFF

```
- TODO:
	- Low Battery auto shutoff fixen.
- `NO_CUSTOM_BAUD=1 picocom dev/ttyUSB0 --baud 19200 ` environment variable `NO_CUSTOM_BAUD` before ist erst im 3.2 release verfügbar, aktuell in apt 3.1
- picocom 3.2a kompiliert:
``` Bash

CPPFLAGS=-DNO_CUSTOM_BAUD make clean
CPPFLAGS=-DNO_CUSTOM_BAUD make

cp picocom ~/bin
cp picocom.1 ~/man/man1

./picocom dev/ttyUSB0 --baud 19200
``` 

Output: 
``` Bash
$ ./picocom dev/ttyUSB0 --baud 19200
picocom v3.2a

port is        : dev/ttyUSB0
flowcontrol    : none
baudrate is    : 19200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        : 
omap is        : 
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no


FATAL: cannot open dev/ttyUSB0: No such file or directory
```

- `NO_CUSTOM_BAUD=1 ./picocom dev/ttyS2 --baud 19200` wurde mit V3.2a ausgeführt, konnte keine Erfolgreiche Verbindung herstellen
- `sudo ./picocom -b 19200 /dev/ttyUSB0` erfolgreiche Verbindung
```
picocom v3.2a

port is        : /dev/ttyUSB0
flowcontrol    : none
baudrate is    : 19200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        : 
omap is        : 
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no
```
 - Erfolgreiches Auslesen:  `sudo ./picocom -b 19200 /dev/ttyUSB3` WICHTIG SUDO!
``` Bash
[sudo] password for jakob: 
picocom v3.2a

port is        : /dev/ttyUSB3
flowcontrol    : none
baudrate is    : 19200
parity is      : none
databits are   : 8
stopbits are   : 1
escape is      : C-a
local echo is  : no
noinit is      : no
noreset is     : no
hangup is      : no
nolock is      : no
send_cmd is    : sz -vv
receive_cmd is : rz -vv -E
imap is        : 
omap is        : 
emap is        : crcrlf,delbs,
logfile is     : none
initstring     : none
exit_after is  : not set
exit is        : no

Type [C-a] [C-h] to see available commands
Terminal ready

VCC=4.83V

                
Testing.
......

1-RR-ww-3 
  [RL]
1-RR-3      [RL]
220.6Ohm          

Bat. 5.8V empty!OFF
```
## 11.06.23
---
- AZN Mai 23 an Björn gesendet
- mega328 aus Software/trunk .eep und .hex auf metro gespielt

## 08.06.23
---
- Testprogramm erfolgreich mit avr-gcc 5.4.0 kompiliert und mit avrdude/avrispmk2 hochgeladen
- ADG726 A und B Multiplexer können zu unterschiedlichen Pin Nummern in ihren respektablen Domänen geschaltet werden 
- Implemented ADG726 setup und set channel functionality

## 07.06.23
---
- **MUSS NOCH AZN ABGEBEN**
- CMakeLists.txt zu tsc_proto/multiplexer hinzugefügt, Cmake findet compiler nicht
- CMake buildsystem erfolgreich eingerichtet

## 06.06.23
---
- Started development of *multiplexer.c*
- Installed usbip on thinkpad e15

**Meeting TLDR:**
Fragen:
- Wenn die Präsentationsplatine nur eine LED haben soll, dann muss ja die Generierung der puf auch auf dem uC passieren? Oder soll die led einfach nur sagen: "Ok, vermessene Komponenten-Werte sind alle in einem definiertem Rahmen."?
	- Björn: Dont't worry it will be very simple. 
	  Basiert auf einfachen größer kleiner Vergleichen
Todo: 
	- Angriff simulieren (am Ende).
	- Mux implementieren (Falls möglich so, dass es später noch für ttester benutzt werden kann).
	- Neue Host-Proto Platine mit Breakout Pcbs und Möglichkeiten um versch Bauteile anzustecken, **Layout Software nicht vorgegeben**.


## 04.06.23
---
- Fixed usb/ip client
- wsl_test1 erfolgreich geflashed
- ssh ist kaka, github CLI setup
- tsc-proto erfolgreich mit github cli geclont
- GetResistance.c angeschaut

## 28.05.23
---
- Es existiert eine Portierung des Transistor Testers in die Arduino IDE mit dem Namen [ArduTester](https://projecthub.arduino.cc/plouc68000/2deffc0d-6478-4298-8355-26f5cd82e68b) (v1.13)
- .ino Dateien sollten für Platformio zu .cpp Dateien umbenannt werden [Source](https://community.platformio.org/t/import-arduino-project/16110)
- Blinky unter Verwendung des Arduino Frameworks auf board geflashed.
- Test projekt mit avr-gcc + make auf wsl erfolgreich kompiliert, usbipd hat aber arbeit verweigert
- usbipd installation kaputt gegangen

#### Möglichkeiten zum weiteren Vorgehen:
- ttester code mit original make files configurieren
	- Pro:
			- Vorhandener Code muss nicht neu geschrieben werden
	- Contra:
		- Display wird nicht benötigt, ist das im makefile configurierbar?
		- Automatische Komponenten Erkennung ist ungewollt für meine Anwendung aber inhärent im Code eingebettet -> Source Code Modifikation unvermeidbar ❌
		
- ArduTester - Portierung des ttester von gcc/make zur Arduino IDE, Minimale Änderungen 
	- Änderungen zu ttester (siehe [[ArduTester_V1-13_ReadMe.txt]]):
		- insbesindere wurden .c zu .ino files umbenannt
		- main.c -> ArduTester_1_13.ino
		- es wird **nicht** die Arduino.h lib verwendet
	- Pro:
	- Contra:
		- Keinen Gewinn im Vergleich dazu gleich den ttester Code zu benutzen
		
- Die Messungsmethoden des ttester-codes in modifizierter Version verwenden, main.c aber im Zweifel neu schreiben *(tsc-proto/stripped/)* ✅
	- Pro: 
		- Messfunktionen sind besonders für Kapazitäten recht kompliziert und bedienen sich Assembler cross-Compilern und anderen Tricks
	- Contra: 
		- Verstehen des Codes und modifizieren ist nicht trivial
- Völlig neu schreiben in c oder in arduino
	- Pro: Mann muss sich nicht in komplizierten ttester code einarbeiten
	- Contra: Evtl sind meine Messungen nicht gut genug.

#### Wahl der Entwicklungsumgebung
- PlatformIO
	- Pro: 
		- Automatisches Download der Dependencies und Konfortables Compilieren und Hochladen (auch mit avrisp)
	- Contra: 
		- avr ohne Arduino Framework bisher nicht umsetzbar
		- In neue IDE Architektur einlernen
- WSL + gcc/make ✅
	- Pro:
		- Makefile ist vorhanden
	- Contra:
		- Picocom funktioniert in V3.1 nicht unter WSL
		- USBIPD nötig, weitere Fehlerquelle
- Arduino IDE
	- Pro:  Hohe Abstraktion führt zu weitgehend Plattform unabhängigen Code
	- Contra: 
		- Unverhersehbare Seiteneffekte (Timer 0 wird für delay verwendet)



## 22.11.22 
---
- No display connected
- Protype measures Capacitor continously and reports measurement over USART to picocom 
- Measures Resistor fine
- Testing starts automatcaly after boot - Selftest!?
- Testing still starts automatically with selftest and auto_cal options disabled.
- Testing seemingly goes on forever, or restarts with long button press

