# Frequently asked questions

## Does Duetto enforce C++ type safety during run-time? What happens if I change manipulate an object using the JavaScript debugger of my browser?

No. Similarly to what happens when compiling native code from C++, type information is only used to enforce type safety during compilation. Generated code (both from Duetto or from traditional compilers) keep no type information at run-time. This also means that type safety has no overhead at run-time. If you change the internal representation of an object using a JavaScript debugger, the results will probably be bad, unless you know very well what you are doing.

## What features of C++ are currently not supported?

We try very hard to support all C++, and we currently support most of it.

Currently not supported features are:
* Virtual inheritance. Please do not confuse virtual inheritance (which means using virtual bases to resolve diamond shaped inheritance trees) with virtual methods. Virtual methods, even with multiple inheritance, work correctly in Duetto.
* Global ordering of pointers. This means that pointers have a definite ordering (as required by the standard) only if they are part of the same array. Unrelated pointers at the moment have undefined ordering, which means that constructs like ```std::map<void*>``` will not work in Duetto at the moment.