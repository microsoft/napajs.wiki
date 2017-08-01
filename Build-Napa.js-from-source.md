You may want to build and test 'napajs' from source code, this is especially helpful when you have a combination of OS/compiler/Node version that is not explicitly mentioned as supported. 

# 1. Install prerequisites
* Install C++ compilers that support VC14: 
    * Windows: [VC 2015 Build Tools](http://landinghub.visualstudio.com/visual-cpp-build-tools) or [VS 2017 Build Tools](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017)
    * Linux: [via Apt-get](https://askubuntu.com/questions/618474/how-to-install-the-latest-gcurrently-5-1-in-ubuntucurrently-14-04)
    * OSX: `xcode-select --install`

* Install CMake: [Download or build](https://cmake.org/install/), [Apt-get (Linux/Ubuntu)](https://askubuntu.com/questions/355565/how-to-install-latest-cmake-version-in-linux-ubuntu-from-command-line)
* Install cmake-js: `npm install -g cmake-js`

# 2. Clone the source code
* Enter command line
* Enter the directory that napajs will be cloned in its sub-folder named 'napajs'
* `git clone https://github.com/Microsoft/napajs.git`

# 3. Build
Run following command at the root directory of local repo:

`cmake-js rebuild`

# 4. Test
Enter the root directory of local repo in command line.
* Run test: `npm test` 
* Run unittest: `npm run unittest`