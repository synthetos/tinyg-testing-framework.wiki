<pre>
Macintosh-3:tinyg-testing-framework alden$ npm install
npm WARN package.json tinyg-testing-framework@0.1.0 No repository field.
-
> serialport@1.4.9 install /Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport
> node-pre-gyp install --fallback-to-build

  CXX(target) Release/obj.target/serialport/src/serialport.o
In file included from ../src/serialport.cpp:3:
In file included from ../src/serialport.h:5:
In file included from ../node_modules/nan/nan.h:22:
/Users/alden/.node-gyp/0.10.35/deps/uv/include/uv.h:59:10: fatal error: 'sys/types.h' file not found
#include <sys/types.h> /* size_t */
         ^
1 error generated.
make: *** [Release/obj.target/serialport/src/serialport.o] Error 1
gyp ERR! build error 
gyp ERR! stack Error: `make` failed with exit code: 2
gyp ERR! stack     at ChildProcess.onExit (/usr/local/lib/node_modules/npm/node_modules/node-gyp/lib/build.js:267:23)
gyp ERR! stack     at ChildProcess.emit (events.js:98:17)
gyp ERR! stack     at Process.ChildProcess._handle.onexit (child_process.js:820:12)
gyp ERR! System Darwin 14.0.0
gyp ERR! command "/usr/local/bin/node" "/usr/local/lib/node_modules/npm/node_modules/node-gyp/bin/node-gyp.js" "rebuild" "--name=serialport" "--configuration=Release" "--module_name=serialport" "--version=1.4.9" "--major=1" "--minor=4" "--patch=9" "--runtime=node" "--node_abi=node-v11" "--platform=darwin" "--target_platform=darwin" "--arch=x64" "--target_arch=x64" "--module_main=./serialport" "--host=https://node-serialport.s3.amazonaws.com/" "--module_path=/Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport/build/serialport/v1.4.9/Release/node-v11-darwin-x64" "--remote_path=./serialport/v1.4.9/Release/" "--package_name=node-v11-darwin-x64.tar.gz" "--staged_tarball=build/stage/serialport/v1.4.9/Release/node-v11-darwin-x64.tar.gz" "--hosted_path=https://node-serialport.s3.amazonaws.com/serialport/v1.4.9/Release/" "--hosted_tarball=https://node-serialport.s3.amazonaws.com/serialport/v1.4.9/Release/node-v11-darwin-x64.tar.gz"
gyp ERR! cwd /Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport
gyp ERR! node -v v0.10.35
gyp ERR! node-gyp -v v1.0.1
gyp ERR! not ok 
node-pre-gyp ERR! build error 
node-pre-gyp ERR! stack Error: Failed to execute '/usr/local/bin/node rebuild --name=serialport --configuration=Release --module_name=serialport --version=1.4.9 --major=1 --minor=4 --patch=9 --runtime=node --node_abi=node-v11 --platform=darwin --target_platform=darwin --arch=x64 --target_arch=x64 --module_main=./serialport --host=https://node-serialport.s3.amazonaws.com/ --module_path=/Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport/build/serialport/v1.4.9/Release/node-v11-darwin-x64 --remote_path=./serialport/v1.4.9/Release/ --package_name=node-v11-darwin-x64.tar.gz --staged_tarball=build/stage/serialport/v1.4.9/Release/node-v11-darwin-x64.tar.gz --hosted_path=https://node-serialport.s3.amazonaws.com/serialport/v1.4.9/Release/ --hosted_tarball=https://node-serialport.s3.amazonaws.com/serialport/v1.4.9/Release/node-v11-darwin-x64.tar.gz' (1)
node-pre-gyp ERR! stack     at ChildProcess.<anonymous> (/Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport/node_modules/node-pre-gyp/lib/util/compile.js:76:29)
node-pre-gyp ERR! stack     at ChildProcess.emit (events.js:98:17)
node-pre-gyp ERR! stack     at maybeClose (child_process.js:766:16)
node-pre-gyp ERR! stack     at Process.ChildProcess._handle.onexit (child_process.js:833:5)
node-pre-gyp ERR! System Darwin 14.0.0
node-pre-gyp ERR! command "node" "/Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport/node_modules/.bin/node-pre-gyp" "install" "--fallback-to-build"
node-pre-gyp ERR! cwd /Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport
node-pre-gyp ERR! node -v v0.10.35
node-pre-gyp ERR! node-pre-gyp -v v0.5.19
node-pre-gyp ERR! not ok 
Failed to execute '/usr/local/bin/node rebuild --name=serialport --configuration=Release --module_name=serialport --version=1.4.9 --major=1 --minor=4 --patch=9 --runtime=node --node_abi=node-v11 --platform=darwin --target_platform=darwin --arch=x64 --target_arch=x64 --module_main=./serialport --host=https://node-serialport.s3.amazonaws.com/ --module_path=/Users/alden/.Trash/tinyg-testing-framework/node_modules/serialport/build/serialport/v1.4.9/Release/node-v11-darwin-x64 --remote_path=./serialport/v1.4.9/Release/ --package_name=node-v11-darwin-x64.tar.gz --staged_tarball=build/stage/serialport/v1.4.9/Release/node-v11-darwin-x64.tar.gz --hosted_path=https://node-serialport.s3.amazonaws.com/serialport/v1.4.9/Release/ --hosted_tarball=https://node-serialport.s3.amazonaws.com/serialport/v1.4.9/Release/node-v11-darwin-x64.tar.gz' (1)

npm ERR! serialport@1.4.9 install: `node-pre-gyp install --fallback-to-build`
npm ERR! Exit status 1
npm ERR! 
npm ERR! Failed at the serialport@1.4.9 install script.
npm ERR! This is most likely a problem with the serialport package,
npm ERR! not with npm itself.
npm ERR! Tell the author that this fails on your system:
npm ERR!     node-pre-gyp install --fallback-to-build
npm ERR! You can get their info via:
npm ERR!     npm owner ls serialport
npm ERR! There is likely additional logging output above.
npm ERR! System Darwin 14.0.0
npm ERR! command "node" "/usr/local/bin/npm" "install"
npm ERR! cwd /Users/alden/.Trash/tinyg-testing-framework
npm ERR! node -v v0.10.35
npm ERR! npm -v 1.4.28
npm ERR! code ELIFECYCLE
npm ERR! not ok code 0
Macintosh-3:tinyg-testing-framework alden$ 

</pre>