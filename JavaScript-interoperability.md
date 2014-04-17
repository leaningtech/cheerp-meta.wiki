Duetto supports advanced JS interoperability through two different mechanisms:

# The [[jsexport]] attribute

You can use the ```[[jsexport]]``` attribute on C++ class and struct definitions. The compiler will impose some limitations of the class, some of those limitations are temporary and may be removed as the implementations mature:

* The class must not use virtual methods or inherit from any class that does
* The class must have a trivial destructor, which means that all base classes and members must have a trivial destructor as well.
* Member fields can't be accessed from JavaScript, only methods can.

Enforcing that the class has a trivial destructor means that no custom operation happens in the destructor. This make it possible to fully rely on the JavaScript garbage collector to clean up the object. See the example below:

```c++
class [[jsexport]] JsStruct
{
private:
        float a;
        int b;
public:
        JsStruct(float _a, int _b):a(_a),b(_b)
        {
        }
        void test()
        {
                client::console.log("Invoked test");
        }
};
```
It's now possible to create and use the JsStruct instances from JavaScript, for example

```js
var testExport = new JsStruct(3.0, 42);
testExport.test();
```

# The __asm__ keyword

Similarly to traditional architecture you can use the ```__asm__``` keyword to write native code directly in the middle of C++ code. For Duetto native code is plain JavaScript. This functionality can be used to interface with external JS libraries which have no Duetto compatible headers yet. At the moment returning values and passing arguments are not supported.

```c++
__asm__("alert('Alert from __asm__')");
```