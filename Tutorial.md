Before starting, please make sure to have Cheerp installed on your computer by following these [instructions](Home#setup). After the setup you can find the cheerp compiler under the following paths:

* **Windows**: C:\cheerp\bin\clang++.exe
* **Mac OS X**: /opt/cheerp/bin/clang++
* **Linux**: /opt/cheerp/bin/clang++

All examples are run from command line.

# Hello World Wide Web!

Save the following C++ program as ```example.cpp```

```c++
// The cheerp/clientlib.h header contains declarations
// for all the browser APIs. The functionalities are only
// declared so that the Cheerp C++ compiler is able to use
// them, but they are simply forwarded (with no additional
// overhead) to the browser at runtime. We do not provide
// any implementation of them so all browser APIs have the
// semantics provided by the browser you are currently using.
#include <cheerp/clientlib.h>

// webMain is the entry point for web applications written in Cheerp.
void webMain()
{
    // client is a C++ namespace that contains all
    // browser APIs declared in cheerp/clientlib.h.
    // console is an object in the client
    // namespace which represent the console object
    // of the browser. We then invoke the log
    // function of the console object. Finally, the
    // C string literal will be implicitly converted to
    // a JavaScript String.
    client::console.log("Hello World Wide Web!");
}
```

You can compile this program using the following command line:

```
/opt/cheerp/bin/clang++ -target cheerp example.cpp -o example.js
```

You can now run the generated JavaScript directly using ```node.js```

```
nodejs example1.js
```

Or you can include it inside an HTML file (e.g. ```example.html```)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Cheerp test</title>
    <script defer src="example.js"></script>
  </head>
  <body>
  <h1 id="pagetitle">Boring static text</h1>
  </body>
</html>
```

And open it in your favorite browser. The message will appear in the browser JavaScript console.

![Cheerp Hello World in Firefox](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-wiki/HelloWorld.png)

## The ```webMain``` entry point

The ```main``` function of a C++ program is the entry point on traditional architectures, and it also contains the whole program since the program will terminate after ```main``` returns. On the other hand ```webMain``` is supposed to initialize the program, setting up event handlers and return control to the browser as soon as possible. After returning you will be eventually notified of the events you registered handlers for.

# Using DOM APIs

```c++
#include <cheerp/clientlib.h>

void webMain()
{
    // client::document represent the Javascript document object
    client::Element* titleElement=client::document.getElementById("pagetitle");
    // Wide strings can also be implicitly converted to JavaScript Strings
    titleElement->set_textContent(L"Exciting dynamic title, with non-Latin letters ΩЯÅ");
}
```

To know the syntax of Web APIs in the client namespace you can check our [online API reference](http://leaningtech.com/API)

![](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-wiki/Dom1.png)

## Using callbacks

Let's extend the previous program to revert the original text after 3 seconds.

```c++
#include <cheerp/client.h>
#include <cheerp/clientlib.h>

// client is a regular C++ namespace, so we can reduce verbosity by using it
using namespace client;

void webMain()
{
    Element* titleElement=document.getElementById("pagetitle");
    // Save the old text, it is a JavaScript String
    String* oldText=titleElement->get_textContent();
    titleElement->set_textContent(L"Exciting dynamic title, with non-Latin letters ΩЯÅ");
    // setTimeout is included in the client namespace like other browser APIs
    // cheerp::Callback is bridge function to invoke C++ lambdas and functions as
    // JavaScript callbaks. We use C++11 lambda in this case.
    setTimeout(cheerp::Callback([titleElement,oldText](client::Event* e)
        {
            titleElement->set_textContent(oldText);
        }), 3000);
}
```