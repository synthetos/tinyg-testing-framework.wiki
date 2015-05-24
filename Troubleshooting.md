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

You probably have some other host connected to the TinyG, like Chilipeppr SPJS or Coolterm. Disconnect it and try again.
