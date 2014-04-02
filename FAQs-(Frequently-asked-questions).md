## Does Duetto enforce C++ type safety during run-time? What happens if I change manipulate an object using the JavaScript debugger of my browser?

No. Similarly to what happens when compiling native code from C++, type information is only used to enforce type safety during compilation. Generated code (both from Duetto or from traditional compilers) keep no type information at run-time. This also means that type safety has no overhead at run-time. If you change the internal representation of an object using a JavaScript debugger, the results will probably be bad, unless you know very well what you are doing.

## What features of C++ are currently not supported?

We try very hard to support all C++, and we currently support most of it.

Currently not supported features are:
* Virtual inheritance. Please do not confuse virtual inheritance (which means using virtual bases to resolve diamond shaped inheritance trees) with virtual methods. Virtual methods, even with multiple inheritance, work correctly in Duetto.
* Global ordering of pointers. This means that pointers have a definite ordering (as required by the standard) only if they are part of the same array. Unrelated pointers at the moment have undefined ordering, which means that constructs like ```std::map<void*>``` will not work in Duetto.

## Is duetto free software? Or is it proprietary?

Duetto is 100% free software. The duetto compiler itself is licensed under the University of Illinois/NCSA license, like the LLVM and clang projects the duetto compiler is based on. Duetto headers and libraries which provide access to browser and other functionalities both at low and high level are released under the GPLv2+ license.

## If I use Duetto should I release my code as GPL?

Yes you should, since you using GPL headers and linking with GPL libraries your code is considered derived work of Duetto. If you don't want to release the source code of your programs, Leaning Technologies Ltd (the company behind the development of Duetto) offers proprietary-friendly commercial licenses and support. Please visit http://leaningtech.com for more infomation.