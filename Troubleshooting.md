This page contains some common errors and what to d about them

### Test Won't Start - errs out immediately with:
```
ShopMac:tinyg-testing-framework home$ jasmine

Test parameters:
  Sun May 24 2015 15:44:53 GMT-0400 (EDT)
Started

events.js:72
        throw er; // Unhandled 'error' event
              ^
TinyGError:: SerialPort Error: [Error: Cannot open /dev/cu.usbmodemfa12241]
ShopMac:tinyg-testing-framework home$ 
```
Do in this order until it works: (1) disconnect from any other program that has grabbed the USB port, (2) physically disconnect and reconnect the USB port, (3) reset the TinyG, (4) reboot your system.

###Tests Time Out
It's probably not getting a response from the board
Do in this order until it works: (1) try running the test again, (2) physically disconnect and reconnect the USB port, (3) reset the TinyG, (4) reboot your system.

- **Mac kernel panics** (reboots). Blame the FTDI USB driver that can get unhappy sometimes. Steps to recover: Reboot your system. Oh, wait, it did this for you.
You probably have some other host connected to the TinyG, like Chilipeppr SPJS or Coolterm. Disconnect it and try again.
