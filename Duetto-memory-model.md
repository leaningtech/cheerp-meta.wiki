Duetto maps C++ objects to JavaScript objects. Understanding how this happens it's critical to understand the compilation process.

# JavaScript types used in Duetto

## JavaScript Objects

```js
var obj={x: 0, y: 1}
```
A JavaScript object is a map from strings (property names) to references. Objects do not have a definite type and the set of properties is allowed to change over time, although this is highly discouraged for performance reasons.

Duetto uses JavaScript objects to represent struct and class instances, or more technically any instance of an LLVM StructType. Duetto creates the objects and set all the properties at creation time since C++ does not allow them to change anyway. This is also the best from a JavaScript engine point of view to generate efficient code.

## Primitive values: Numbers

```js
var num = 3.4;
var int = 42;
```
In JavaScript there is a single numerical type: ```Number``` which is IEEE 64-bit floating point (aka double). Since a double has 52 bit of mantissa it's possible to store all valid 32-bit integers into a double. On the other hand it's not possible to represent the whole numeric range of 64-bit integers, which are not natively supported by Duetto.

```Numbers``` instances are immutable, it's never possible to change the internal value of a ```Number```, it's only possible to overwrite the reference (e.g. ```var num``` in the example above) with a new value of Number.

## Primitive values: String

```js
var str = "SomeText";
````
JavaScript Strings are not used directly by Duetto, but they are accessible to the user and are necessary to pass data to many DOM/HTML APIs. JavaScript Strings are encoded using UTF-16 (2 bytes per character) and are immutable. It's never possible to change a specific character of an existing string. ASCII strings used by C++ need to be slowly converted to String when necessary since they have a different memory layout (1 byte per character versus 2 bytes per character). It could be possible to efficiently convert 2-bytes wide strings to ```String``` but that is not supported yet.

## JavaScript Array and TypedArrays

```js
var a = [{x: 0, y: 1},{x: 2, y: 3}]
var typedA = new Int32Array(10);
```
JavaScript arrays are used for various purposes by Duetto, mostly to represent C++ arrays. They are mutable, as it possible to change the contained values. They are also dynamic since it's possible to add and remove any element and even create holes. This behavior is not internally used by Duetto. Users have access to the ```Array``` type and are free to use it.

## Passing by reference

```js
var obj={x: 0, y: 1}
```

# C++ pointers in Duetto
# Objects kinds
# Optimizations