Porting an application or game to the Web platform using Cheerp is the process of obtaining a functional Web application starting from a native C++ code base. The Web should be considered a new platform, and as such it has it's own set of limitations and different APIs to access system capabilities. The main limitations to keep in mind are:

* No real multithreading (although a model similar to multiprocessing is available)
* No filesystem access (besides files that the user has explicitly selected)

The Cheerp compiler provides fully dynamic memory consumption by mapping C++ objects to JavaScript objects. This model introduces additional flexibility including simple and efficient interoperability with browser APIs and JavaScript code, but it also requires a stricter type safety. Most usually C++ applications are already type safe as required, C applications and library on the other hand require some work to improve type safety.

* Custom allocators/type unsafe pool allocators are not supported. The reason is that mapping C/C++ onto JS object requires compile time knowledge of the allocated object type, so it is never allowed to allocate a chunk of memory and assign a type to it only later. The workaround it to disable custom allocators and directly call ```(struct destinationType*)malloc(sizeof(struct destinationType))``` or ```new destinationType()```. Some C libraries (Zlib is an example) call ```malloc```/```free``` indirectly through function pointers contained in a context structure. In such case you will need to replace the indirect call with direct calls to ```malloc``` with a well defined type.
* C library functions ```qsort```/```bsearch``` are not supported as they required a byte-addressable architecture. Our suggested workaround here would be to compile the C file as a C++ file and use the ```std::sort``` or ```std::binary_search``` functions from the c++ library.
* Memory functions such as ```memset```/```memcpy```/```memmove``` are supported if the type is known at compile time.

# Porting process

Here at LeaningTech we have a lot of experience in porting existing large scale code bases to the Web platform using Cheerp. The process that we recommend is top-down one. You should start by roughly getting the whole codebase to compile and afterwards prioritise the porting of not compatible code as required. Cheerp is designed to help the porting process by providing verbose error and warning messages that highlight the code that is definitely (in case of errors) or possibly (in case of warnings) not supported on the Web platform.

To proceed in the porting process we recommend the following steps:
1. Configure the build system the use the Cheerp compiler. Cheerp is derived from clang and it is mostly command line compatible with gcc/clang. Make sure to enable the ```-target cheerp``` command line option.
2. If your codebase is already multiplatform, use the Linux or Unix target as the starting point for the Cheerp version. Cheerp defines the ```__CHEERP__``` macro to make it possible to integrate Cheerp code in the platform specific sections of your codebases.
3. Get most of your cosebase to compile, if some code is not supported and the fix is not immediately obvious, we advise to comment it out using the ```#ifndef __CHEERP__/#endif``` idiom. This makes it possible to get quickly to a rough porting/proof of concept state.
4. Integrate the compiled code into a Web application and test it.
3. Fix type safety and platform specific issues as they required to get your tests to run.

## Additional porting tips
While commenting out code is effective to evaluate the scale of the required porting work and quickly getting to a proof-of-concept state there are some _caveats_ that should be kept in mind.
* Commented out code may lead to hard to debug issues, and we strongly recommend to work under a version control system to always keep an eye on the changes that has been made.
* It is less error prone to comment out whole methods instead of sections of code. Undefined functions/symbols do not stop Cheerp from generating the output JavaScript, so it's valid to comment out whole problematic methods using the ```#ifndef __CHEERP__/#endif``` idiom to proceed further with the porting.
* If you comment out subsections of a method we suggest the following idiom to avoid potential issues.
```
#ifdef __CHEERP__
assert(false && "Missing support for ...");
#else
// Your original code, it will still compile if you switch to a native target
#endif