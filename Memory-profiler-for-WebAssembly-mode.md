# Memory Profiler
With the upcoming release of Cheerp 2.0, we are introducing a memory profiler. The profiler is usable from the code itself (e.g: to assert that there are no leaks inside a certain block) or from the browser console. We also provide a visualization tool hat can be simply included in the HTML page hosting compiled code to get an overview of real-time memory consumption during the application lifetime. The Memory Profiler tool is only available to customers with a valid [Commercial Licence](https://leaningtech.com/cheerp/buy/).

## Requirements
Our memory profile is build specifically for tracking allocations on WebAssembly memory (i.e. the linear memory heap). Javascript memory can be profiled using the existing, browser-integrated developer tools.

Given that you have a C/C++ project compiled with cheerp, it's only a matter of linking the memprof library, for example:
```
/opt/cheerp/bin/clang++ -target cheerp -cheerp-mode=asmjs -cheerp-pretty-code *.cpp -o target.js **-lmemprof**<
```

We recommend using the -cheerp-pretty-code command line options to get readable stack trace.

## Memory usage graph
You can use the ```memprofui.js``` visualizer to get a real-time view of memory usage. Once you have a file compiled with the memprof library, you only need to add a script tag and initialize the visualizer. The visualizer component needs to access the DOM, so it can only be used for code running in the main thread (i.e. not a WebWorker).

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Cheerp test</title>
  </head>
  <body>
    <script src="target.js"></script> 
    <!-- Add this line, telling the page to load the UI --> 
    <script src="https://cheerp.leaningtech.com/memprofui.js"></script>
    <!-- There are two parameters, the length in seconds of the profiling window and
           how often the samples should be registered in milliseconds.
           Here 60 seconds and sampling every 100ms-->
    <script>var cheerpMemUI = new CheerpMemUI(60, 100)</script>
  </body>
</html>
```
You should see at the bottom of the browser window a graph similar to this one:
![Memory consumption graph](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/MemProfUI_Graph.gif)

On the horizontal axis you can see the time from the start of the program, and on the vertical the memory consumption at any given moment.

The graph has 2 parameters that have to be provided via the constructor: the length of the window you would like to track (in seconds) and the sampling period (in milliseconds). Providing a non-positive number as window length gives an overview over all the lifetime of the page.

## Console based API
On the line ''var cheerpMemUI = new CheerpMemUI(60, 100)'' we created an object cheerpMemUI.
It is usable from the developer console in three ways:

### ```cheerpMemUI.totalLiveMemory()```

Returns the current total amount of allocated memory.

### ```cheerpMemUI.lastSamples()```

Returns an array with the amount of used memory at every step in the profiling window, so that you can examine the total amount at each sample.

### ```cheerpMemUI.liveAllocations()```

Returns information for all the live allocations:

* starting addres of the memory block
* size of the memory block
* stack trace that led to the creation of that block of memory, parsed and formatted

![Using the browser console gives a better formatted stack trace](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/MemProfUI_Console4.gif)

## Introspection API

If you need control on what memory allocations you want to profile, we provide also an introspection API which can be used directly from your code. In this case you need to ```#include <cheerp/memprof.h>``` in addition to compile with -lmemprof.

You will then be able to call these functions:

### ```CHEERP_MEMPROF_TAG cheerpMemProfAnnotate(const char *tag_name);```

Create a named tag that will records the allocations/free that follows. It returns a handle that have to be saved to be able to ask information about this particular tag. Multiple tag can be open at the same time.

### ```void cheerpMemProfLive(CHEERP_MEMPROF_TAG tag);```

Report (on the browser console) the memory allocated after the tag creation and not yet freed. This function have to be called with the handle returned by a call to ```cheerpMemProfAnnotate()```.

### ```void cheerpMemProfClose(CHEERP_MEMPROF_TAG tag);```

Report the memory allocated after the tag creation and yet to be freed, and close the tag. Any following use of the tag is undefined.

### ```size_t cheerpMemProfUsed(CHEERP_MEMPROF_TAG tag);```

Return the amount of memory allocated after the tag creation but not yet freed. Useful to assert that there have been no leaks in a certain portion of a function/program.

### ```size_t cheerpMemProfTotalUsed();```

Return the total amount of memory currently allocated by the program.

### Example
```C+++
auto tag = cheerpMemProfAnnotate("functionX wrapper");
functionX();   //function that should ideally not generate permanent allocations
if (cheerpMemProfUsed(tag) > 0)
{
     // Unexpected leak from functionX()
     
     // Print on the console all the memory allocations created inside functionX and not freed
     cheerpMemProfLive(tag);
     
     assert(false);
}
//close the tag
cheerpMemProfClose(tag);
```

### Performance
We designed the Memory Profiler to be less intrusive as possible, both regarding the performance and modification required on your code.

```cheerpMemProfTotalUsed()``` executes in constant time. The other functions in time linear on the number of memory blocks currently alive. Every malloc/free in the code also have to incur an execution cost that's logarithmic on the number of memory blocks currently alive.