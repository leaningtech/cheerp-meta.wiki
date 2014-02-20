# Introduction
Duetto is a C++ compiler for the Web. As so it provides full access to all the capabilities provided by modern browsers. Duetto is not a framework, so it does not provide any high level construct such as widgets or abstraction layers. You are free to build such capabilities on top of the browser APIs exposed by Duetto.

Please note that when are using any browser API you are directly using the implementation which is provided by the browser. There is no implementation or abstraction layer inside Duetto.

# Hello World!

```c++
#include <duetto/client.h> //Misc client side stuff
#include <duetto/clientlib.h> //Complete DOM/HTML5 interface

using namespace client;

void webMain()
{
        console.log("Hello World (Wide Web)!");
}
```

# Accessing the DOM

## The client namespace

Browser APIs are declared inside headers which are provided with Duetto, namely

```c++
#include <duetto/client.h> //Misc client side stuff
#include <duetto/clientlib.h> //Complete DOM/HTML5 interface
#include <duetto/webgl.h> //WebGL interface
```

All classes, global variables and methods which are exposed by the browser are declared into the ```client`` namespace. You can easily import all the functionalities into your program.

```c++
using namespace client;
```

## The document object

You can access ```document``` global object directly from C++ code. In the next example we will add an event handler to run our code after the DOM is fully loaded.

```c++
#include <duetto/client.h> //Misc client side stuff
#include <duetto/clientlib.h> //Complete DOM/HTML5 interface

using namespace client;

void loadCallback()
{
        HTMLElement* body=document.get_body();
        //TODO: Do something with the document body
}

void webMain()
{
        document.addEventListener("DOMContentLoaded",Callback(loadCallback));
}
```

## Manipulating the DOM

## Using DOM Strings

## Loading data (XMLHttpRequest)

# Accessing the DOM, under the hood

## Supporting new APIs

## Accessing external JavaScript libraries