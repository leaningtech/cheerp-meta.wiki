## This feature will be released shortly
### *** The memory profiler is offered only through the [Commercial Licence](https://leaningtech.com/cheerp/buy/) ***

***
# Memory Profiler
To help development with cheerp, we offer a memory profiler, either callable from the code itself (for example to assert that there have not been leak inside a certain block), from the browser console or running you application in a browser of choice and checking the memory usage graph.

## Requirements
Our memory profile is build specifically for tracking allocations on the WASM/ASMJS part of the programs, since on Javascript we rely on having the garbage collector.
And being an additional tool is made available through the Commercial Licence.

Given that you have a C/C++ project compiled with cheerp, it's only a matter of linking the memprof library, so for example from:
<pre>/opt/cheerp/bin/clang++ -target cheerp -cheerp-mode=asmjs -cheerp-pretty-code *.cpp -o target.js</pre>
to
<pre>/opt/cheerp/bin/clang++ -target cheerp -cheerp-mode=asmjs -cheerp-pretty-code *.cpp -o target.js <b>-lmemprof</b></pre>

We recommend also providing the option -cheerp-pretty-code, that keeps the stack trace more readable.

## Memory usage graph
Once you have a file compiled with the memprof library, you only need to change the following html file to launch both the Javascript file obtained through Cheerp and the memprofui.js (also a C++ file compiled with Cheerp!)
```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Cheerp test</title>
  </head>
  <body>
    <script src="YourScript.js"></script> 
    <script src="memprofui.js"></script> <!-- Add this line, telling the page to load the UI --> 
    <script>var cheerpMemUI = new CheerpMemUI(60, 100)</script> <!-- Add also this line --> 
    <!-- There are two parameters, the length in seconds of the profiling window and
           how often the samples should be registered in milliseconds.
           Here 60 seconds and sampling every 100ms !-->
  </body>
</html>
```
Now open the file on your preferred browser, and you should be able to see your application and a graph similar to this one:
![Memory consumption graph](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/MemProfUI_Graph.gif)

On the horizontal axis the time from the start of the program, and on the vertical the memory consumption at any given moment.
The graph has 2 main parameters that have to be provided via the call to the constructor: the length of the window you would like to track and the sampling period in milliseconds.

## Additional information through the console
On the line ''var cheerpMemUI = new CheerpMemUI(60, 100)'' we created an object cheerpMemUI.
It is callable from the developer console in three ways:
### cheerpMemUI.totalLiveMemory()
Returns the current total amount of allocated memory.

### cheerpMemUI.lastSamples()
Returns an array of the value of the occupied memory at every step during the last profiling window, so that you can look/examine the total amount step by step

### cheerpMemUI.liveAllocations()
Returns all the informations for all the live allocations:
- starting addres of the memory block
- size of the memory block
- stack trace that led to the creation of that block of memory, parsed and formatted

![Calls via the browser console give an better access to the stack trace](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/MemProfUI_Console4.gif)

## Methods callable directly from you code
Should you want to have more control about when to perform sampling/what information you prefer to see, we provide also the possibility of calling the memory profiler directly from your code. In this case you need to ``#include <cheerp/memprof.h>`` in addition to compile with -lmemprof.

You will then be able to call these functions:
### CHEERP_MEMPROF_TAG cheerpMemProfAnnotate(const char *tag_name);
Create a named tag that will records the allocations/free that follows. It returns a handle that have to be saved to be able to ask information about this particular tag. Multiple tag could co-exist.

### void cheerpMemProfLive(CHEERP_MEMPROF_TAG tag);
Report (calling console.log()) the memory allocated after the tag creation and currently yet to be freed. This function have to be called with the handle returned by a call to cheerpMemProfAnnotate().

### void cheerpMemProfClose(CHEERP_MEMPROF_TAG tag);
Report the memory allocated after the tag creation and yet to be freed, and close the tag. Any following use of the tag is undefined.

### size_t cheerpMemProfUsed(CHEERP_MEMPROF_TAG tag);
Return the amount of memory allocated after the tag creation but not yet freed. Useful for example to assert that there have been no leaks in a certain portion of a function/program.

### size_t cheerpMemProfTotalUsed();
Return the total amount of memory currently allocated by the program.

### Example
```C
auto tag = cheerpMemProfAnnotate("functionX wrapper");
functionX();   //function that should ideally not generate permanents allocations
if (cheerpMemProfUsed(tag) > 0)
{
     //Oh noo, we have a leak inside functionX()
     
     //get the informations from cheerpMemProf about memory created inside functionX that leaked
     cheerpMemProfLive(tag);
     
     assert(false);  //a drastic solution
}
//close the tag
cheerpMemProfClose(tag);
```

### Performance
cheerpMemProfTotalUsed() executes in constant time while the other functions in time linear on the number of memory blocks currently alive. Every malloc/free in the code also have to incur an execution cost that's log-linear on the number of memory blocks currently alive.

## Behind the scenes
We strove for having a profiler less intrusive as possible, both regarding the performance and modification required on your code.
Should you have any idea for a possible improvement / feature request, get in [contact](info@leaningtech.com).