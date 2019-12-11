# Node.js
* _Node.js_ definition from their website: Node.js® is a JavaScript runtime built on Chrome’s V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient.
* _V8 engine_ is the open-source JS engine that runs in Chrome, Opera and Vivaldi browsers and is responsible for compiling JavaScript directly to native machine code that your computer can execute
* !!! Node functions aren't executed in the browser
* Node is built on an enhanced version of the V8 engine(added file system API, an HTTP library, and a number of operating system–related utility methods)
* Node.js is a program we can use to execute JavaScript on our computers. In other words, it’s a JavaScript runtime.

great ES6 support (ES6 - version 6 of the ECMA Script programming language. ECMA Script is the standardized name for JavaScript)
* you can write your JavaScript using the latest and most modern syntax
* you don’t generally have to worry about compatibility issues

npm
* Node comes bundled with a package manager called npm
* npm is _the_ package manager for javascript
* world's largest software registry (over 600,000 packages of JavaScript code available to download)
* to install a package **globally** run `npm install -g (package name not in ())` in terminal
* to install a package **locally** run `npm init -y` which will create and auto-populate a `package.json` file in the same folder. Then run `npm install (package name not in () --save` which might create a `package-lock.json` file
* don't forget to add the packages as dependencies in the javascript
