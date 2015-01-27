This page describes how to run tests once you already have the test framework set up. See [here](Getting-Started) for setting up the tesst framework.

##Running A Test
Steps
- Navigate to the test directory. Something like `/Users/yourname/.../tinyg-testing-framework`
- Disconnect any terminal or program that already has claimed the USB port. This may be Chilipeppr's serial-port-json-server, Coolterm (or some other terminal), or your custom controller program. 
- Run the grunt command. Something like `grunt --grep @v8`

###Troubleshooting
These troubleshooting tips are mostly things we've found while running on a Mac/Yosemite (10.10) Most are v8 but may apply to v9.

- If the **USB is having problems connecting** you may get a message like this:
<pre>
Running "mochaTest:test" (mochaTest) task

  1) "before all" hook

  0 passing (46ms)
  1 failing

  /Users/yourname/Projects/tinyg-testing-framework/node_modules/mocha/lib/reporters/base.js:168, index = stack.indexOf(message) + message.length
</pre>
Do in this order until it works: (1) disconnect from any other program that has grabbed the USB port, (2) physically disconnect and reconnect the USB port, (3) reset the TinyG, (4) reboot your system.

- **Tests time out**. It's not getting a response from the board:
<pre>
Running "mochaTest:test" (mochaTest) task
Setting precondition communication and system parameters

 Test parameters:
  Tue Jan 27 2015 08:51:44 GMT-0500 (EST)
  1) "before all" hook

  0 passing (2s)
  1 failing

  1)  "before all" hook:
     Error: timeout of 2000ms exceeded
      at null.<anonymous> (/Users/yuorname/Projects/tinyg-testing-framework/node_modules/mocha/lib/runnable.js:159:19)
      at Timer.listOnTimeout [as ontimeout] (timers.js:112:15)

 Warning: Task "mochaTest:test" failed. Use --force to continue.
 Aborted due to warnings.
</pre>
Do in this order until it works: (1) try running the test again, (2) physically disconnect and reconnect the USB port, (3) reset the TinyG, (4) reboot your system.

- **Mac kernel panics** (reboots). Blame the FTDI USB driver that can get unhappy sometimes. Steps to recover: Reboot your system. Oh, wait, it did this for you. You may have to manually kill the Brackets editor if it fires up again on restart and has become unresponsive.
