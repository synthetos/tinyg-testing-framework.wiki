This page describes how to run tests once you already have the test framework set up. See [here](Getting-Started) for setting up the tesst framework.

##Running A Test
### Precursor Steps
- Navigate to the root test directory. Something like `/Users/yourname/.../tinyg-testing-framework`
- Disconnect any terminal or program that already has claimed the USB port. This may be Chilipeppr's serial-port-json-server, Coolterm (or some other terminal), or your custom controller program. 

###Running The Test
Run the test<br>

```bash
jasmine

# If you chose to not install jasmine globally, it's available locally:
node_modules/.bin/jasmine
```

###Troubleshooting
These troubleshooting tips are mostly things we've found while running on a Mac/Yosemite (10.10) Most are v8 but may apply to v9.

- If the **USB is having problems connecting**
Do in this order until it works: (1) disconnect from any other program that has grabbed the USB port, (2) physically disconnect and reconnect the USB port, (3) reset the TinyG, (4) reboot your system.

- **Tests time out**. It's not getting a response from the board
Do in this order until it works: (1) try running the test again, (2) physically disconnect and reconnect the USB port, (3) reset the TinyG, (4) reboot your system.

- **Mac kernel panics** (reboots). Blame the FTDI USB driver that can get unhappy sometimes. Steps to recover: Reboot your system. Oh, wait, it did this for you.
