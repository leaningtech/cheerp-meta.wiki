+ [Install](https://github.com/leaningtech/cheerp-meta/wiki#install "Install")
+ [Cheerp basics](https://github.com/leaningtech/cheerp-meta/wiki#cheerp-basics "Cheerp basics")
+ [Ready?](https://github.com/leaningtech/cheerp-meta/wiki#ready "Ready?")
+ [Hello, World!](https://github.com/leaningtech/cheerp-meta/wiki#hello-world "Hello, World!")
+ [Tutorials](https://github.com/leaningtech/cheerp-meta/wiki#tutorials "Tutorials")

![Diagram of Cheep usage](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/Diagram_browser.png "Icons from https://github.com/ubuntu/yaru/tree/master/icons, Creative Commons BY-SA 4.0")

Install
-----
Precompiled packages are available for [Ubuntu/Debian](https://github.com/leaningtech/cheerp-meta/wiki/Ubuntu-Debian-installation-using-PPA "Ubuntu/Debian apt packages"), [Windows](https://github.com/leaningtech/cheerp-meta/wiki/Windows-and-macOS-installation#windows "Windows binaries") or [macOS](https://github.com/leaningtech/cheerp-meta/wiki/Windows-and-macOS-installation#macos "macOS binaries").

Otherwise go to the [build instructions](https://github.com/leaningtech/cheerp-meta/wiki/Linux-build-instructions "Linux build instruction") to build directly from sources.

### Cheerp basics
+ Cheerp is command line compatible with clang++/g++ compilers (to be invoked by developers or build tools)

Linux/macOS: `/opt/cheerp/bin/clang++ file.cpp -O3 -o target.js`

Windows: `C:\cheerp\bin\clang++ file.cpp -O3 -o target.js`

Most arguments are exactly the same, while [cheerp specific options](https://github.com/leaningtech/cheerp-meta/wiki/Cheerp-specific-clang-options) are prefixed by `cheerp`.

+ Cheerp compiles from C/C++ sources to a mix of JavaScript, WebAssembly and ams.js

+ The generated files requires no postprocessing and can be put to use directly in a web page or called by any JavaScript engine.

Ready?
-----
Cheerp in itself has no dependencies, but the recommended workflow and the tutorials make use of:
+ a JavaScript engine
+ an Http server
+ a browser

The tutorials require very basic usage of a command line and use Unix notations, but it should be easy to translate to other environments.
You could check [Getting ready](https://github.com/leaningtech/cheerp-meta/wiki/Getting-ready) and come back here in a few minutes when everything is set.

Now we test if everything is set:
1. open the Terminal of your choice
2. `opt/cheerp/bin/clang++ --version` (`C:\cheerp\bin\clang++ --version` on Windows systems)
3. `nodejs --version`
4. `http-server -o`

All set? Go!

Hello, World!
-------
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

Why `webMain()` instead of `main()`?
Why `console.log()` instead of `std::cout<<` or `printf`?
It would have compiled anyhow (try it yourself), but read the Tutorials for discover the differences.

Tutorials
-------
Now that you completed the first tutorial, we advise to going through the others to aquire some important knoledge:
+ [your first WebAssembly program](https://github.com/leaningtech/cheerp-meta/wiki/WebAssembly-output-(wasm-or-wast-mode))
+ [a game of Pong in WebAssembly](https://github.com/leaningtech/cheerp-meta/wiki/Cheerp-Tutorial:-Mixed-mode-C---to-WebAssembly-and-JavaScript).

We recommend also reading the [porting guidelines](https://github.com/leaningtech/cheerp-meta/wiki/Porting-guidelines), but there is plenty of interesting materials in this wiki to get back when you will want/need more, some of the most important topics to check out are:
+ [jsexport attribute](https://github.com/leaningtech/cheerp-meta/wiki/JavaScript-interoperability)
+ Compilation modes tradeoff [JavaScript / Wasm / asm.js](...)
+ [Manipulating the DOM](https://github.com/leaningtech/cheerp-meta/wiki/Browser-side-programming-guide)

You can also try Cheerp without installation thanks to this [Cheerp playground](https://cheerp.cppse.nl) by [Ray Burgemeestre](https://github.com/rayburgemeestre).

Bugs and Questions
------

You can get in touch with us using our [Gitter chat](https://gitter.im/leaningtech/cheerp), or by filing a bug on our [Issue tracker](https://github.com/leaningtech/cheerp-meta/issues).
