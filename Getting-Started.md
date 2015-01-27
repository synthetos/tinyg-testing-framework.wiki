Installation
===
These are instructions for OSX Yosemite (OSX 10.10). It might work on 10.9. We found this failed on OSX 10.8.5.

* Install nodeJS from here: http://nodejs.org/download/

* Once its all downloaded and installed clone this repo like normal<br>
`git clone https://github.com/synthetos/tinyg-testing-framework.git`

* Open a terminal window and cd into the tinyg-testing-framework/ directory<br>
`cd tinyg-testing-framework/`

* At the terminal run<br>
`npm install`

This will get (almost) everything you need to run. 

You may also need to install grunt to be globally accessible:

* `sudo npm install -g grunt-cli`

After that is complete you should be able to run grunt at the command line and it will attempt to run the test in the `spec/core` folder.

* Now run the test<br>
`grunt --grep @v8`  

The tag v8 is described below.  Just know now that by running `grunt`, grunt looks at the `Gruntfile.js` then looks for the default task (which is mochaTest right now) and runs it.  We will add more specific files and tests as time goes on.

Tags
====
Right now in evert `it()` function there are `@v8` or `@v9` "tags" that allow us to say what we want to run at the command line.  Example:  `grunt --grep @v8` will run all tests that have the `@v8` tag in the `it()` line. 

If a test could / should be used for v8 and v9 then there are both tags: `@v8 @v9` in the `it()` description.  There might be a better syntax for this.  However, for now this is the way it's done.

Gotchas
====
Note that at this time the serial port is hard coded.

TODO: Make this a command line argument to grunt or have auto detection in the script.

Running Tests
====
Go [here](Running-Tests)