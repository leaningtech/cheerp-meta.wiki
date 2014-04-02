## Does Duetto enforce C++ type safety at run-time? 

No. Similarly to what happens when compiling native code from C++, type information is only used to enforce type safety at compile time. Generated code (both from duetto or from traditional compilers) keeps no type information at run-time. This also means that type safety has no overhead at run-time. If you change the internal representation of an object using e.g. a JavaScript debugger, the results will probably be bad, unless you know very well what you are doing.

## What features of C++ are currently not supported?

duetto currently supports most of C++ features. While we try very hard to have a full C++11 compatibility, some features are currently not supported:

* Virtual inheritance. Not to be confused with virtual methods, which are supported even with multiple inheritance.  Virtual inheritance - using virtual bases to resolve diamond shaped inheritance trees - currently are not supported in duetto.
* Global ordering of pointers. This means that pointers have a definite ordering (as required by the standard) only if they are part of the same array. Unrelated pointers at the moment have undefined ordering, which means that constructs like ```std::map<void*>``` will not work in duetto.

## Is duetto free software? Or is it proprietary?

Duetto is 100% free software. The duetto compiler itself is licensed under the University of Illinois/NCSA license, like the LLVM and clang projects the duetto compiler is based on. Duetto headers and libraries which provide access to browser and other functionalities both at low and high level are released under the GPLv2+ license.

## Should I release my code as GPL if I use duetto?

Yes, you should. You are using GPL headers and linking with GPL libraries so your code is considered derived work of duetto. If you don't want to release the source code of your programs, Leaning Technologies Ltd (the company behind the development of Duetto) offers proprietary-friendly commercial licenses and support. Please visit http://leaningtech.com for more infomation.