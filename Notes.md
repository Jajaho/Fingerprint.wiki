## Random Notes
- Ttester is C
- Arduino wiring is C++

- **Never take measurements while the 6-pin ISP-plug is attached, it interferes with the the process**
- Picocom 3.1 mag nicht mit WSL, see https://github.com/npat-efault/picocom/issues/94

## Ttester UART Invesigation
- **WITH_UART** in *lcdroutines.c* des ttesters
  Uart wird zusammen mit lcd in *lcdroutines.c* geschrieben falls **WITH_UART** definiert ist.
  Hier wird in ``void lcd_data(unsigned char temp1)`` character abgefangen und durch asci ersetzt, Struktur der Übertragung kommt scheinbar jedoch woander her