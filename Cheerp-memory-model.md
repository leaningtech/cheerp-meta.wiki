Cheerp maps C++ objects to JavaScript objects. Understanding how this happens it's critical to understand the compilation process.

# JavaScript types used in Cheerp

## JavaScript Objects

```js
var obj={x: 0, y: 1}
```
A JavaScript object is a map from strings (property names) to references. Objects do not have a definite type and the set of properties is allowed to change over time, although this is highly discouraged for performance reasons.

Cheerp uses JavaScript objects to represent struct and class instances, or more technically any instance of an LLVM StructType. Cheerp creates the objects and set all the properties at creation time since C++ does not allow them to change anyway. This is also the best from a JavaScript engine point of view to generate efficient code.

## Primitive values: Numbers

```js
var num = 3.4;
var int = 42;
```
In JavaScript there is a single numerical type: ```Number``` which is IEEE 64-bit floating point (aka double). Since a double has 52 bit of mantissa it's possible to store all valid 32-bit integers into a double. On the other hand it's not possible to represent the whole numeric range of 64-bit integers, which are not natively supported by Cheerp.

```Numbers``` instances are immutable, it's never possible to change the internal value of a ```Number```, it's only possible to overwrite the reference (e.g. ```var num``` in the example above) with a new value of Number.

## Primitive values: String

```js
var str = "SomeText";
````
JavaScript Strings are not used directly by Cheerp, but they are accessible to the user and are necessary to pass data to many DOM/HTML APIs. JavaScript Strings are encoded using UTF-16 (2 bytes per character) and are immutable. It's never possible to change a specific character of an existing string. ASCII strings used by C++ need to be slowly converted to String when necessary since they have a different memory layout (1 byte per character versus 2 bytes per character). It could be possible to efficiently convert 2-bytes wide strings to ```String``` but that is not supported yet.

## JavaScript Array and TypedArrays

```js
var a = [{x: 0, y: 1},{x: 2, y: 3}]
var typedA = new Int32Array(10);
```
JavaScript arrays are used for various purposes by Cheerp, mostly to represent C++ arrays. They are mutable, as it is possible to change the contained values. They are also dynamic since it's possible to add and remove any element and even create holes. This behaviour is not internally used by Cheerp. Users have access to the ```Array``` type and are free to use it.

## Passing by reference

```js
var obj={x: 0, y: 1}
var num=42
var str="SomeText";
weirdFunc(obj,num,str);
```
In JavaScript all parameters are passed by reference. So inside ```weirdFunc``` it's possible to change the content of the passed objects, like ```obj```. Also ```num``` and ```str``` are passed by reference, but since they are immutable they can be considered more similar to const references or even as copies. The main effect is that a called function has no way to change the value of the number in a manner which is visible by the caller. This means that we need to use a trick to support C++ pointers to integers and floating point values.

# C++ pointers in Cheerp

C++ pointers need to support the following operations:

* Loading or storing a value from them
* Doing pointer arithmetic, which is fully defined by the standard only for C++ arrays
* Comparing for equality
* Ordering, which is fully defined for C++ arrays and left unspecified for unrelated objects

JavaScript references support equality comparison, but they have no ordering and do not support any arithmetic. Moreover, although Numbers are passed by reference as well, they are immutable and behave like being passed by copy.

```js
var a = [{x: 0, y: 1},{x: 2, y: 3}];
var typedA = new Int32Array(10);
var objPtr = {d: a, o: 1};
var objMemberPtr = {d: a[1], o: 'y'};
var numPtr = {d: typedA, o: 3};
```
The solution is to conceptually represent pointers as a tuple of a container object, and an offset into the object, which can be a string if the pointer refers to a member object. This solution provide:

* Pointer arithmetic, by operating on the offset field
* Pointer ordering in arrays, by comparing the offset field
* Read/Write access to numerical values, by accessing the container object at the right offset

This solution is also inefficient if used every time. Moreover, objects allocated inside an array or members of other objects have a clear container object which can be used to forge pointers, on the other hand top-level objects created on the stack or using ```new``` would require an additional wrapper array only for the purpose of creating pointers.

It's possible to remove this overhead in most cases by analyzing code at compile time. The idea is: if we observe that the pointer is not used for pointer arithmetic, but only used to load or store data or to access members, it's possible to use it directly as a JavaScript object.

# Objects kinds

At object creation time we know if we are creating an isolated object or an array. C++ only allows pointer arithmetic on arrays, so if we are creating just an object we know that doing pointer arithmetic on it would be undefined behavior. We can exploit this to avoid creating the wrapper arrays in such cases. 

Such objects are represented as pure JavaScript references and are as cheap as regular JavaScript objects. We only need to add a 'self' link inside the object which references itself. Now it's possible to create a pointer by re-using the object itself as a container. This style of handling pointers is marked as ```COMPLETE_OBJECT``` in the Cheerp compiler.

```js
var obj={x: 0, y: 1}
obj.s = obj
//func2 wants a pointer or a C++ reference to the object
func2({d:obj, o:'s'});
```
Arrays can be similarly optimized to avoid creating a pointer when all the uses are local to the function. A pointer can be created on the fly as required. This style of handling pointers are marked as ```COMPLETE_ARRAY``` is the Cheerp compiler. A ```COMPLETE_ARRAY``` is a pointer which is known to be point at the first element (the 0-th element) of an array. This optimization makes it possible to simplify pointer arithmetics, since we know that the offset to start from is 0.

```js
var a = [{x: 0, y: 1},{x: 2, y: 3}];
a[1].x = 5;
//func3 wants a pointer to an object of the type contained in the array
func3({d:a, o:0});
```
If a pointer does not fall in one the two categories above it's represented directly as a pair of an object and an offset. Those pointers are called ```REGULAR```.

# Optimizations

What we want to do is to inspect code at compile time to be able to avoid using ```REGULAR``` pointers as much as possible. The idea is that We can avoid creating a pointer temporary object if a pointer is:

* Not used for arithmetic
* Only directly loaded
* Only used to access members

This property needs to be computed for pointers being passed to every method to to be able to propagate it correctly through the call graph. It is also necessary to take special care for virtual methods and indirect method calls. Still, since Cheerp works as an whole program optimizer and it has full knowledge about the call graph it should be possible to use this optimizations in most contexts.