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
`grunt`  

Grunt looks at the `Gruntfile.js` then looks for the default task (which is mochaTest right now) and runs it.  We will add more specific files and tests as time goes on, and probably replace grunt with some native javascript.
