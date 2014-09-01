C++11 introduces a standard syntax for custom attributes, which is ```[[attributename]]```. Cheerp take advantage of a few custom attributes to provide special semantics not exposed in the C++ language otherwise.

# ```[[client]]```
This attribute applies only to functions. When building client/server applications in a single codebase it will instruct the compiler to include the function and the client side (see -duetto-side in [Command line options]). The functions marked ```[[client]]``` are also ignored when building server side code. It's not necessary to explicitly set this attribute on every method, by default all functions are always built for the currently selected side (using the -duetto-side command line option, which defaults to client). This attribute is only necessary when mixing client and server code in the same source file/translation unit. It must be noted that any code which does not depend on browser or server provided functionality can be always left without any special attribute and can be shared between the client and the server.

# ```[[server]]```
Similarly to ```[[client]]``` to attributes instruct the compiled to build the function on for the server side. ```[[server]]``` functions are special because the compiler will also automatically generated the RPC boilerplate that allows client code to transparently invoke server functions. By default this happen synchronously, but we also support and recommend using asynchronous RPCs using [Promises].

# ```[[noinit]]```

This attribute can be applied to any object. It is a type safe alternative to the following C++ idiom used to allocate storage for an object without actually constructing/initializing it. In the sample below ```T``` stands for any type.

```c++
typename aligned_storage<sizeof(T)>::type obj;
```

Most usually a placement new is then used to construct the object in place. This solution may be required if you need strict, manual control on object initialization. The ```[[noinit]]``` attribute lets you directly use an object of the right type, but the compiler will not call the constructor on it.

The equivalent code using ```[[noinit]]``` is:

```c++
T obj [[noinit]];
```

Please note that, similarly to the usual, type-unsafe solution you have to manually invoke the destructor as required.