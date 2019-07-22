<p align="center"><img src="https://github.com/leaningtech/cheerp-meta/blob/master/media/cheerp_light_background.png" width="300"></p>

# Cheerp - a C/C++ compiler for Web applications

[![Gitter chat](https://badges.gitter.im/leaningtech/cheerp.svg)](https://gitter.im/leaningtech/cheerp)
[![GitHub Issues](https://img.shields.io/github/issues/leaningtech/cheerp-meta.svg)](https://github.com/leaningtech/cheerp-meta/issues)
[![Latest version](https://img.shields.io/badge/cheerp-2.0-brightgreen.svg)](https://leaningtech.com/cheerp/download/)  [![Latest version changelog](https://img.shields.io/badge/cheerp2.0-changelog-brightgreen.svg)](https://github.com/leaningtech/cheerp-meta/wiki/Changelog)

Cheerp is an open-source, commercial C/C++ compiler for Web applications. It allows to compile virtually any C/C++ code (up to C++14) to WebAssembly, JavaScript, asm.js or a combination thereof.

Download latest version: [![Latest version](https://img.shields.io/badge/cheerp-2.0-brightgreen.svg)](https://leaningtech.com/cheerp/download/)  [![Latest version changelog](https://img.shields.io/badge/cheerp2.0-changelog-brightgreen.svg)](https://github.com/leaningtech/cheerp-meta/wiki/Changelog)
Main project link: https://leaningtech.com/cheerp/

This repository is the main reference for documentation, issue tracking, and release notes.

What is Cheerp?
------

Cheerp is a C/C++ compiler for the Web, based and integrated into the LLVM/clang infrastructure, and featuring numerous custom optimisation steps to maximise performance and minimise size of the compiled JavaScript/WebAssembly output. As such, Cheerp is the best performing, most optimised C++ to WebAssembly compiler available on the market.

Cheerp is used mainly to port existing C/C++ libraries and applications to HTML5, but can also be used to write high-performance Web applications and components from scratch. C/C++ gets optimised and compiled into JavaScript/WebAssembly, and can easily be deployed as part of a web page.

![Diagram of Cheep usage](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/Diagram_browser.png)

What is unique about Cheerp?
------

Cheerp enables C/C++ code to be compiled to WebAssembly, JavaScript, asm.js or a combination thereof. Compared to alternative C/C++ compilers for web applications such as Emscripten, Cheerp:
1. Generates up to 30% faster (7% on average) WebAssembly code, but can also compile to a JavaScript output with dynamic memory (garbage-collectible output), zero-overhead DOM manipulation and access to WebApis and superior C++-JavaScript interoperability.
2. Allows to compile a single code base into a combination of WebAssembly and JavaScript by (optionally) tagging portions of the code with ```[[cheerp::genericjs]]``` and ```[[cheerp::wasm]]```.
3. Can generate code up to 20% smaller than Emscripten.

Cheerp is open-source software and is free to use for GPLv2 projects. Non-copyleft commercial licenses, commercial support and consulting packages are available from Leaning Technologies.

Getting Started
------
+ [Install](https://github.com/leaningtech/cheerp-meta/wiki/Home#cheerp-a-c-c-compiler-for-web-applications_getting-started_install "Install")
+ [Cheerp basics](https://github.com/leaningtech/cheerp-meta/wiki/Home#cheerp-a-c-c-compiler-for-web-applications_getting-started_cheerp-basics "Cheerp basics")
+ [Ready?](https://github.com/leaningtech/cheerp-meta/wiki/Home#cheerp-a-c-c-compiler-for-web-applications_getting-started_ready "Ready?")
+ [Hello, World!](https://github.com/leaningtech/cheerp-meta/wiki/Home#cheerp-a-c-c-compiler-for-web-applications_getting-started_hello-world "Hello, World!")
+ [Tutorials](https://github.com/leaningtech/cheerp-meta/wiki/Home#cheerp-a-c-c-compiler-for-web-applications_getting-started_tutorials "Tutorials")

### Install
Precompiled packages are available for [Ubuntu/Debian](https://github.com/leaningtech/cheerp-meta/wiki/Ubuntu-Debian-installation-using-PPA "Ubuntu/Debian apt packages"), [Windows](https://github.com/leaningtech/cheerp-meta/wiki/Windows-and-macOS-installation#windows "Windows binaries") or [macOS](https://github.com/leaningtech/cheerp-meta/wiki/Windows-and-macOS-installation#macos "macOS binaries").

Otherwise [build instructions](https://github.com/leaningtech/cheerp-meta/wiki/Linux-build-instructions "Linux build instruction") to build directly from sources.

### Cheerp basics
###### Cheerp is command line compatible with clang++/g++ compilers (to be invoked by developers or build tools)

Linux/macOS: `/opt/cheerp/bin/clang++ file.cpp -O3 -o target.js`

Windows: `C:\cheerp\bin\clang++ file.cpp -O3 -o target.js`

Most arguments are exactly the same, while [cheerp specific options](https://github.com/leaningtech/cheerp-meta/wiki/Cheerp-specific-clang-options) are prefixed by `cheerp`.

###### Cheerp compiles from C/C++ sources to a mix of Javascript, WebAssembly and ams.js

###### The generated files requires no postprocessing and can be put to use directly in a web page or called by any Javascript engine.

### Ready?
The tutorials assumes a Linux environment and requires very basic usage of a command line. Feel free to check the longer version here: [Ready? Longer version](https://github.com/leaningtech/cheerp-meta/wiki/Ready-longer-version).

Cheerp in itself has no dependencies, but the recommended workflow and the tutorials make use of:
+ a Javascript engine
+ an Http server
+ a browser

1. open the Terminal of your choice
2. `opt/cheerp/bin/clang++ --version` (`C:\cheerp\bin\clang++ --version` on Windows systems)
3. `nodejs --version`
4. `http-server -o`

Please go to [Ready? Longer version] and come back here in a few minutes when everything is set.

### Hello, World!
You are now ready for compiling your first Web application using Cheerp.
Move to a folder of your choice and save the following C++ program as ```hello.cpp```.

```c++
// The cheerp/clientlib.h header contains declarations for the browser APIs
#include <cheerp/clientlib.h>

// webMain is the entry point for web applications written in Cheerp
void webMain()
{
        client::console.log("Hello, World Wide Web!");
}
```

You can then compile this program using the following command line:

```
/opt/cheerp/bin/clang++ -target cheerp hello.cpp -o hello.js
```

Great, you have compiled your first program with Cheerp. You can now run the generated JavaScript directly with
```
nodejs hello.js
```

You can also save this HTML file as ```hello.html```

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Cheerp example 0: hello</title>
    <script defer src="hello.js"></script>
  </head>
  <body>
  <h1 id="pagetitle">Open the console log
	(Ctrl + Shift + J or Ctrl + Option + J)
	to read the output</h1>
  </body>
</html>
```
and from the same folder launch open it (with ```http-server -o``` and selecting "hello.html" from the list of files).

This is what the result should look like: [hello.html](https://githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/hello/hello.html)

### Tutorials
Now that you completed the tutorial 0, we advise to going through the others to aquire some important knoledge:
+ [your first WebAssembly program](https://github.com/leaningtech/cheerp-meta/wiki/WebAssembly-output-(wasm-or-wast-mode))
+ [a game of Pong in WebAssembly](https://github.com/leaningtech/cheerp-meta/wiki/Cheerp-Tutorial:-Mixed-mode-C---to-WebAssembly-and-JavaScript).

We recommend also reading the [porting guidelines](https://github.com/leaningtech/cheerp-meta/wiki/Porting-guidelines), but there is plenty of interesting materials in this wiki to get back when you will want/need more, some of the most important topics to check out are:
+ [jsexport attribute](https://github.com/leaningtech/cheerp-meta/wiki/JavaScript-interoperability)
+ Compilation modes tradeoff [Javascript / Wasm / asm.js](...)
+ [Manipulating the DOM](https://github.com/leaningtech/cheerp-meta/wiki/Browser-side-programming-guide)

You can also try Cheerp without installation thanks to this [Cheerp playground](https://cheerp.cppse.nl) by [Ray Burgemeestre](https://github.com/rayburgemeestre).

Bugs and Questions
------

You can get in touch with us using our [Gitter chat](https://gitter.im/leaningtech/cheerp), or by filing a bug on our [Issue tracker](https://github.com/leaningtech/cheerp-meta/issues).
