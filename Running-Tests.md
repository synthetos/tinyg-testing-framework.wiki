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
