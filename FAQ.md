# Table of Contents
- [General](#general)
  - [Why Napa.js? When should I use it?](#why)
  - [What's the long term goal of Napa.js? How does it get along with Node.js?](#long-term)
- [Installation](#install)
  - [Linux](#linux)
- [Functionality](#functionality)
  - [Can I require Node.js modules within Napa.js?](#use-node-module)
  - [Can I access variables from different JavaScript thread?](#access-variable-across-threads)
- [Design considerations](#design)

## <a name="general"></a> General
### <a name="why"></a> Q: Why Napa.js? When should I use it?
A: Here is a [longer version](Why-Napa.js). In short, Napa.js provides a multi-threaded JavaScript programming model that enables developers to write computation heavy code in JavaScript, without blocking Node event loop.

You should use it when:
- CPU bound logic that may block Node event loop
- Complex workflow that may involve parallel execution of JavaScript code

### <a name="long-term"></a> Q: What's the long term goal of Napa.js? How does it get along with Node.js?
A: Though JavaScript is already awesome without multi-threading today, we thought it could be even better if a wide spectrum of usage which are CPU bound can be supported, even thrive in JavaScript world. Napa.js is an experiment to this quest, simply because we have [these](https://github.com/Microsoft/napajs/wiki/Why-Napa.js#requirement) requirements and cannot be satisfied with existing solutions. 

There were lots of challenges, from API (how to expose multi-threading capability carefully without messing up single-thread simplicity of JavaScript) to performance (how to deal with message passing, and shared memory with minimum overhead). Through a 2-year journey, our usage in Bing confirmed this pattern actually worked. And we were glad to graduate Napa.js to the public. There is still a lot to do, our [roadmap](https://github.com/Microsoft/napajs/wiki/roadmap) reveals some of these.

A relevant question is, how does Napa.js get along with Node.js? Since it's a runtime that builds from scratch, which can run without dependency on Node.js, also supporting modules in Node's way, does it make Napa.js a competitor of Node.js? 

A short answer is **No**. We loved and benefited from Node.js so much, and appreciated its idea and ecosystem that makes building backend system much easier. With this consideration, instead of distributing Napa.js as a separate runtime, we distribute Napa.js as a node module. It's harder, we admit, since we have to take care of multiple Node versions, but it's healthier for the ecosystem. Also Napa.js is focusing on computational scenarios, so many core modules in Node like `http` are not supported by Napa. We take an approach to support core modules from Node only when it's absolutely necessary, either because they are also important to support computational scenarios, or they are widely used, that many cornerstone modules from NPM cannot run without. We will learn and see. Also, please bear in mind that how you use Napa.js might change the path. 

To make Napa.js usable before supporting many Node modules, we introduced the concept of [Node zone](https://github.com/Microsoft/napajs/wiki/Introduction#node-zone), through which you can offload IO work or any code depending on modules that Napa.js doesn't support to Node event loop.

## <a name="install"></a> Installation
### <a name="linux"></a>Linux
#### <a name="linux-dlopen"></a>Q: I run the command `npm install napajs`. Why it fails with following message: 
> module.js:597  
> return process.dlopen(module, path._makeLong(filename));  
>                ^  
> Error: libnapa.so: cannot open shared object file: No such file or directory

A: It's a known issue in Napajs v0.1.13. Please refer to [Issue #80](https://github.com/Microsoft/napajs/issues/80) for workaround and updates.

#### <a name="linux-glibcxx"></a>Q: I run the command `npm install napajs`. Why it fails with following message: 
> /usr/lib/x86_64-linux-gnu/libstdc++.so.6: version `GLIBCXX_3.4.22' not found

A: You didn't install the latest libstdc++6 libraries. Use the following command to install:
```
sudo apt-get upgrade libstdc++6
```
(See [this post](https://stackoverflow.com/questions/43070900/version-glibcxx-3-4-22-not-found) for more details)

Note: this issue only happens when you are using the pre-built binaries. You do not have to depends on libstdc++6 if you [build napajs by yourself](https://github.com/Microsoft/napajs/wiki/build-napa.js).

## <a name="functionality"></a> Functionality
### <a name="use-node-module"></a>Q: Can I run Node.js modules within Napa.js?
A: Yes and No. Napa.js support modules in the same way as Node.js does, but at present Napa.js doesn't support all Node.js built-in and core modules. If the module you want to use doesn't depend (directly or indirectly) on them, then you can use it, otherwise you cannot.

### <a name="access-variable-across-threads"></a> Q: Can I access variables from different JavaScript thread?
A: In JavaScript, each thread has its own heap, so you cannot access variable from different JavaScript thread. But, there are two ways you can communicate between JavaScript threads.
1) [Passing](https://github.com/Microsoft/napajs/blob/master/docs/api/zone.md#execute-by-name) object by arguments during `execute` and `broadcast`
2) [Sharing](https://github.com/Microsoft/napajs/blob/master/docs/api/store.md#intro) objects via `store` API

## <a name="design"></a> Design considerations