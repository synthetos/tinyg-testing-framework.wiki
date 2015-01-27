This page describes how to run tests once you already have the test framework set up. See [here](Getting-Started) for setting up the tesst framework.

##Running A Test
Steps
- Navigate to the test directory. Something like `/Users/yourname/.../tinyg-testing-framework`
- Disconnect any terminal or program that already has claimed the USB port. This may be Chilipeppr's serial-port-json-server, Coolterm (or some other terminal), or your custom controller program. 
- Run the grunt command. Something like `grunt --grep @v8`

###Troubleshooting
- If the USB is having problems connecting you may get a message like this:
<pre>
Running "mochaTest:test" (mochaTest) task

  1) "before all" hook

  0 passing (46ms)
  1 failing

  /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/mocha/lib/reporters/base.js:168, index = stack.indexOf(message) + message.length
</pre>
Do in this order (1) disconnect from any other program that has grabbed the USB port, (2) pyhsically disconnect and reconnect the USB port, (3) reset the TinyG, (4) reboot your system.