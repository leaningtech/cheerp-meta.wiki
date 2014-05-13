The ```duetto::Promise<T>``` class provide functionalities useful to implement asynchronous behavior. They are designed to support duetto asynchronous client/server RPCs, but can be used for other purposes. A ```[[server]]``` method that returns a pointer to a Promise is implemented using asynchronous primitives.

```c++
class Promise<T>
{
public:
    template<class F> void then(F&& then);
    void done(const T&); // or void done() if T is void
    void complete();
}
```
# Promise<T>::then(F&& f)
This method sets the callback to be invoked when the promise is fulfilled. It accepts any function object, such as a function pointer, a C++11 lambda, an ```std::function``` or a generic functor class. The passed callback needs to accept a single argument of type ```const T&``` or no arguments if ```T``` is ```void```. Please note that the callback will not be considered valid until the [complete](#complete) method is called.

# Promise<T>::complete() <a name="complete"></a>
This method finalize the callback, the promise object will not be ready until ```complete``` is called. The callback should have been already set using ```then``` before calling ```complete```

# Promise<T>::done(const T& t) or Promise<void>::done()
This method fulfill the promise with the value ```t```. If the callback is already finalized using ```then``` and ```complete```, it will be called immediately. Otherwise the value is stored inside the promise and the callback will be called whenever it is set. If ```T``` is ```void``` no data is actually passed, but the callback will still be invoked with no arguments.