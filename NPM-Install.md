Running npm install from the root directory looks like this. Note the 2 warnings at the top:

<pre>
macintosh-3:tinyg-testing-framework alden$ npm install
npm WARN package.json tinyg-testing-framework@0.1.0 No repository field.
npm WARN deprecated deflate-crc32-stream@0.1.2: module has been merged into crc32-stream
 
> phantomjs@1.9.13 install /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-mocha/node_modules/grunt-lib-phantomjs/node_modules/phantomjs
> node install.js

Downloading https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.8-macosx.zip
Saving to /var/folders/42/bmx7_hb173v84n8p80y2sqxm0000gn/T/phantomjs/phantomjs-1.9.8-macosx.zip
Receiving...
/ [======================------------------] 55% 0.0s-
Received 9187K total.
Extracting zip contents
Removing /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-mocha/node_modules/grunt-lib-phantomjs/node_modules/phantomjs/lib/phantom
Copying extracted folder /var/folders/42/bmx7_hb173v84n8p80y2sqxm0000gn/T/phantomjs/phantomjs-1.9.8-macosx.zip-extract-1419950182999/phantomjs-1.9.8-macosx -> /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-mocha/node_modules/grunt-lib-phantomjs/node_modules/phantomjs/lib/phantom
Removing /var/folders/42/bmx7_hb173v84n8p80y2sqxm0000gn/T/phantomjs/phantomjs-1.9.8-macosx.zip-extract-1419950182999
Writing location.js file
Done. Phantomjs binary available at /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-mocha/node_modules/grunt-lib-phantomjs/node_modules/phantomjs/lib/phantom/bin/phantomjs
 
> fibers@1.0.2 install /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/sync/node_modules/fibers
> node ./build.js

`darwin-x64-v8-3.14` exists; testing
Binary is fine; exiting
\
> jpegtran-bin@0.2.8 postinstall /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-contrib-imagemin/node_modules/imagemin/node_modules/imagemin-jpegtran/node_modules/jpegtran-bin
> node index.js

✔ pre-build test passed successfully!

> pngquant-bin@0.3.5 postinstall /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-contrib-imagemin/node_modules/imagemin/node_modules/imagemin-pngquant/node_modules/pngquant-bin
> node index.js

✔ pre-build test passed successfully!
 
> optipng-bin@0.3.11 postinstall /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-contrib-imagemin/node_modules/imagemin/node_modules/imagemin-optipng/node_modules/optipng-bin
> node index.js

✔ pre-build test passed successfully!

> gifsicle@0.1.7 postinstall /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/grunt-contrib-imagemin/node_modules/imagemin/node_modules/imagemin-gifsicle/node_modules/gifsicle
> node index.js

✔ pre-build test passed successfully!

> serialport@1.4.9 install /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/serialport
> node-pre-gyp install --fallback-to-build

  CXX(target) Release/obj.target/serialport/src/serialport.o
  CXX(target) Release/obj.target/serialport/src/serialport_unix.o
  CXX(target) Release/obj.target/serialport/src/serialport_poller.o
  SOLINK_MODULE(target) Release/serialport.node
  SOLINK_MODULE(target) Release/serialport.node: Finished
  COPY /Users/alden/Projects/proj80_tinyg-test-framework/tinyg-testing-framework/node_modules/serialport/build/serialport/v1.4.9/Release/node-v11-darwin-x64/serialport.node
  TOUCH Release/obj.target/action_after_build.stamp
grunt-contrib-copy@0.5.0 node_modules/grunt-contrib-copy

grunt-chrome-manifest@0.2.2 node_modules/grunt-chrome-manifest

grunt-contrib-concat@0.3.0 node_modules/grunt-contrib-concat

grunt-contrib-clean@0.5.0 node_modules/grunt-contrib-clean
└── rimraf@2.2.8

time-grunt@0.3.2 node_modules/time-grunt
├── date-time@0.1.1
├── pretty-ms@0.1.0
├── text-table@0.2.0
├── hooker@0.2.3
└── chalk@0.4.0 (has-color@0.1.7, ansi-styles@1.0.0, strip-ansi@0.1.1)

grunt-concurrent@0.5.0 node_modules/grunt-concurrent
├── async@0.2.10
└── pad-stdio@0.1.1 (lpad@0.2.1)

jshint-stylish@0.1.5 node_modules/jshint-stylish
├── chalk@0.4.0 (strip-ansi@0.1.1, has-color@0.1.7, ansi-styles@1.0.0)
└── text-table@0.2.0

grunt-newer@0.6.1 node_modules/grunt-newer
├── async@0.2.9
└── rimraf@2.2.4 (graceful-fs@2.0.3)

grunt-mocha-test@0.12.4 node_modules/grunt-mocha-test
├── hooker@0.2.3
└── mkdirp@0.5.0 (minimist@0.0.8)

grunt-usemin@2.1.1 node_modules/grunt-usemin
├── debug@0.7.4
└── lodash@1.0.1

grunt-contrib-cssmin@0.9.0 node_modules/grunt-contrib-cssmin
├── chalk@0.4.0 (has-color@0.1.7, ansi-styles@1.0.0, strip-ansi@0.1.1)
├── clean-css@2.1.8 (commander@2.1.0)
└── maxmin@0.1.0 (pretty-bytes@0.1.2, gzip-size@0.1.1)

mocha@2.1.0 node_modules/mocha
├── diff@1.0.8
├── growl@1.8.1
├── escape-string-regexp@1.0.2
├── commander@2.3.0
├── debug@2.0.0 (ms@0.6.2)
├── mkdirp@0.5.0 (minimist@0.0.8)
├── glob@3.2.3 (inherits@2.0.1, graceful-fs@2.0.3, minimatch@0.2.14)
└── jade@0.26.3 (commander@0.6.1, mkdirp@0.3.0)

grunt-contrib-uglify@0.4.1 node_modules/grunt-contrib-uglify
├── chalk@0.4.0 (has-color@0.1.7, ansi-styles@1.0.0, strip-ansi@0.1.1)
├── maxmin@0.1.0 (pretty-bytes@0.1.2, gzip-size@0.1.1)
└── uglify-js@2.4.16 (uglify-to-browserify@1.0.2, async@0.2.10, optimist@0.3.7, source-map@0.1.34)

grunt-mocha@0.4.11 node_modules/grunt-mocha
├── lodash@2.3.0
├── mocha@1.18.2 (diff@1.0.7, growl@1.7.0, commander@2.0.0, debug@2.1.1, glob@3.2.3, mkdirp@0.3.5, jade@0.26.3)
└── grunt-lib-phantomjs@0.4.0 (semver@1.0.14, eventemitter2@0.4.14, temporary@0.0.8, phantomjs@1.9.13)

grunt-contrib-htmlmin@0.3.0 node_modules/grunt-contrib-htmlmin
├── pretty-bytes@0.1.2
├── chalk@0.4.0 (has-color@0.1.7, ansi-styles@1.0.0, strip-ansi@0.1.1)
└── html-minifier@0.6.9 (relateurl@0.2.6, change-case@2.1.6, clean-css@2.2.22, cli@0.6.5, uglify-js@2.4.16)

grunt-contrib-watch@0.6.1 node_modules/grunt-contrib-watch
├── async@0.2.10
├── tiny-lr-fork@0.0.5 (debug@0.7.4, faye-websocket@0.4.4, noptify@0.0.3, qs@0.5.6)
├── lodash@2.4.1
└── gaze@0.5.1 (globule@0.1.0)

sync@0.2.3 node_modules/sync
└── fibers@1.0.2

grunt-svgmin@0.4.0 node_modules/grunt-svgmin
├── each-async@0.1.3
├── pretty-bytes@0.1.2
├── chalk@0.4.0 (has-color@0.1.7, ansi-styles@1.0.0, strip-ansi@0.1.1)
└── svgo@0.4.5 (colors@0.6.2, whet.extend@0.9.9, coa@0.4.1, sax@0.6.1, js-yaml@2.1.3)

grunt-contrib-jshint@0.9.2 node_modules/grunt-contrib-jshint
├── hooker@0.2.3
└── jshint@2.4.4 (console-browserify@0.1.6, exit@0.1.2, underscore@1.4.4, minimatch@0.4.0, shelljs@0.1.4, cli@0.4.5, htmlparser2@3.3.0)

grunt-bower-install@1.0.2 node_modules/grunt-bower-install
├── wiredep@1.2.2 (chalk@0.1.1, through2@0.4.2, glob@3.2.11, lodash@1.3.1)
└── bower-config@0.5.2 (osenv@0.0.3, graceful-fs@2.0.3, optimist@0.6.1, mout@0.9.1)

load-grunt-tasks@0.2.1 node_modules/load-grunt-tasks
├── globule@0.1.0 (minimatch@0.2.14, glob@3.1.21, lodash@1.0.1)
└── findup-sync@0.1.3 (glob@3.2.11, lodash@2.4.1)

grunt@0.4.5 node_modules/grunt
├── which@1.0.8
├── dateformat@1.0.2-1.2.3
├── eventemitter2@0.4.14
├── getobject@0.1.0
├── rimraf@2.2.8
├── colors@0.6.2
├── async@0.1.22
├── grunt-legacy-util@0.2.0
├── exit@0.1.2
├── nopt@1.0.10 (abbrev@1.0.5)
├── hooker@0.2.3
├── minimatch@0.2.14 (sigmund@1.0.0, lru-cache@2.5.0)
├── glob@3.1.21 (inherits@1.0.0, graceful-fs@1.2.3)
├── lodash@0.9.2
├── coffee-script@1.3.3
├── underscore.string@2.2.1
├── iconv-lite@0.2.11
├── js-yaml@2.0.5 (argparse@0.1.16, esprima@1.0.4)
├── grunt-legacy-log@0.1.1 (underscore.string@2.3.3, lodash@2.4.1)
└── findup-sync@0.1.3 (glob@3.2.11, lodash@2.4.1)

grunt-contrib-compress@0.9.1 node_modules/grunt-contrib-compress
├── prettysize@0.0.3
└── archiver@0.9.1 (buffer-crc32@0.2.5, lazystream@0.1.0, readable-stream@1.0.33, zip-stream@0.3.7, tar-stream@0.3.3, file-utils@0.1.5, lodash@2.4.1)

grunt-contrib-connect@0.7.1 node_modules/grunt-contrib-connect
├── connect-livereload@0.3.2
├── open@0.0.4
├── async@0.2.10
├── portscanner@0.2.2 (async@0.1.15)
└── connect@2.13.1 (uid2@0.0.3, methods@0.1.0, debug@0.8.1, cookie-signature@1.0.1, pause@0.0.1, fresh@0.2.0, qs@0.6.6, bytes@0.2.1, buffer-crc32@0.2.1, raw-body@1.1.3, batch@0.5.0, cookie@0.1.0, compressible@1.0.0, negotiator@0.3.0, send@0.1.4, multiparty@2.2.0)

grunt-contrib-imagemin@0.7.2 node_modules/grunt-contrib-imagemin
├── pretty-bytes@0.1.2
├── async@0.7.0
├── chalk@0.4.0 (strip-ansi@0.1.1, has-color@0.1.7, ansi-styles@1.0.0)
└── imagemin@0.4.9 (stat-mode@0.2.0, ware@0.3.0, rimraf@2.2.8, image-type@0.1.4, nopt@3.0.1, tempfile@0.1.3, fs-extra@0.10.0, imagemin-svgo@0.1.1, imagemin-jpegtran@0.1.0, imagemin-pngquant@0.1.3, imagemin-optipng@0.1.0, imagemin-gifsicle@0.1.1)

serialport@1.4.9 node_modules/serialport
├── bindings@1.2.1
├── sf@0.1.7
├── nan@1.3.0
├── async@0.9.0
└── optimist@0.6.1 (wordwrap@0.0.2, minimist@0.0.10)
macintosh-3:tinyg-testing-framework alden$ 
</pre>