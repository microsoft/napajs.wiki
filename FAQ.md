# Table of Contents
- [General](#general)
  - [Why Napa.js? When should I use it?](#why)
- [Installation](#install)
  - [Windows](#windows)
    - [I have Visual Studio 2015/2017 installed, why did `npm install napajs` fail?](#vs-installed)
- [Functionality](#functionality)
  - [Can I require Node.js modules within Napa.js?](#use-node-module)
  - [Can I access variables from different JavaScript thread?](#access-variable-across-threads)
- [Design considerations](#design)

## <a name="general"></a> General
### <a name="why"></a> Q: Why Napa.js? When should I use it?
A: Here is a [longer version](Why-Napa.js). In short, Napa.js provides a multi-threaded JavaScript programming model that enables developers to write computation heavy code in JavaScript, without blocking Node event loop.

You should use it when:
- CPU bound server logic that may block Node event loop
- Complex workflow that may involve parallel execution of JavaScript code

## <a name="install"></a> Installation
### <a name="windows"></a>Windows
#### <a name="vs-installed"></a>Q: I have Visual Studio 2015/2017 installed, why did `npm install napajs` fail with following message: ""
A:

## <a name="functionality"></a> Functionality
### <a name="use-node-module"></a>Q: Can I run Node.js modules within Napa.js?
A:

### <a name="access-variable-across-threads"></a> Q: Can I access variables from different JavaScript thread?
A:

## <a name="design"></a> Design considerations