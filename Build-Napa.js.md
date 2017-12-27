Most of the time, there is no need to build Napa.js. When consuming Napa.js via `npm install napajs`, npm will first try to download the pre-build binaries for the current platform. The following situations are when build will happen:
* using `npm install napajs --no-fetch` to specify a force build
* current platform is not in [supported pre-build platforms](https://github.com/Microsoft/napajs/wiki/Supported-pre-build-platforms).
* you are using other platform rather than Node.js. See [Build Napa.js for Electron](https://github.com/Microsoft/napajs/wiki/Build-Napa.js-for-Electron).
* you want to build and test 'napajs' from source code. This is especially helpful when you have a combination of OS/compiler/Node version that is not explicitly mentioned as supported. 

# 1. Install prerequisites
* Install C++ compilers that support C++14:
    * Windows: Visual C++ Build Tools [2015](http://landinghub.visualstudio.com/visual-cpp-build-tools) / [2017](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017), or [Visual Studio](https://www.visualstudio.com/vs/cplusplus/)
    * Linux: [via Apt-get](https://askubuntu.com/questions/618474/how-to-install-the-latest-gcurrently-5-1-in-ubuntucurrently-14-04)
    * OSX: `xcode-select --install`
* Install CMake: 
    * Linux: [via Apt-get](https://askubuntu.com/questions/355565/how-to-install-latest-cmake-version-in-linux-ubuntu-from-command-line)
    * OSX: [via brew](http://macappstore.org/cmake/)
    * [Download or build](https://cmake.org/install/)
* Install cmake-js: `npm install -g cmake-js`

# 2. Build
## Build via npm install
* Add argument **--no-fetch** to the install command: `npm install --no-fetch`

## Build from source
* Clone the source code
  * Enter command line
  * Enter the directory that napajs will be cloned in its sub-folder named 'napajs'
  * `git clone https://github.com/Microsoft/napajs.git`
* Run command `npm install --no-fetch` at the root directory of local repo.

# 3. Test
Enter the root directory of local repo in command line.
* Run test: `npm test` 
* Run unittest: `npm run unittest`