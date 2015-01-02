**This documentation is experimental and pre-release. Using WebWorkers with Cheerp should be stable though.**

# WebWorkers vs. PThreads

PThreads is the main threading API on posix platforms, such as Linux. It makes it possible to run concurrent threads of execution that have the same view of memory (i.e. they run in the same address space).

WebWorkers are a message based concurrency API for the Web platform. A WebWorker is a "thread" which executes a JavaScript file which is completely independent and isolated from the main page code and other WebWorkers. Since the script inside a WebWorker has an isolated view of memory a WebWorker is more similar to a native process, than to a native thread.

# PThread in Cheerp?

Cheerp does not support PThread APIs, as they cannot be mapped on equivalent APIs for the Web platform.

# WebWorkers in Cheerp!

Cheerp is designed to give you full access to all browser APIs, including WebWorkers. As of Cheerp 1.0 you need to apply a [small patch](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-wiki/cheerp-fix-postMessage-clientlib.patch) to the ```clientlib.h``` header to add a few useful overloads to the ```postMessage``` methods.

## Using WebWorkers with Cheerp

You can use Cheerp to generate JavaScript running in the Worker, JavaScript in the main page that run a Worker, or both. Below you find a trivial example ported from http://www.html5rocks.com/en/tutorials/workers/basics/.

```cpp
// cheerpworkerhost.cpp: Code to include in the HTML page
#include <cheerp/client.h>
#include <cheerp/clientlib.h>

using namespace client;

void webMain()
{
        Worker* w = new Worker("cheerpworker.js");
        w->addEventListener("message", cheerp::Callback([](MessageEvent* e) {
                                        console.log((String*)(e->get_data())); }));
        w->postMessage("Hello World");
}
```

```cpp
// cheerpworker.cpp: Code that run inside the worker
#include <cheerp/clientlib.h>
#include <cheerp/client.h>

using namespace client;

void webMain()
{
        addEventListener("message", cheerp::Callback([](MessageEvent* e) { postMessage(e->get_data()); }));
}
```

You can build each files using the following command line (for more information see [[Getting Started]])
```
/opt/cheerp/bin/clang++ -target cheerp file.cpp -o file.js
```
For your convenience here is the needed HTML to execute the code

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Cheerp test</title>
    <script src="cheerpworkerhost.js"></script>
  </head>
  <body>
  </body>
</html>
```