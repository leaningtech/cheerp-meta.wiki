# Numerical types in the browser

On the browser platform the only natively supported numeric type is Number, which is an IEEE 64-bit floating point value (a.k.a. ```double```). doubles can be used to implement 32-bit integers since their range is fully representable inside a double.

# 64-bit integers support on Duetto

Supporting 64-bit integers on other hand is not possible as the range of 64-bit integers is larger than the range of 64-bit doubles. Since duetto is designed to expose all the capabilities and limitations of the browser platform we do not define ```int64_t``` and ```uint64_t``` in ```<stdint.h>```. Moreover on duetto both ```long``` and ```long long``` are 32-bit wide (this is allowed by the C++ standard).

If you are using 64-bit integers in your code and you want to compile it using duetto you have multiple options:

1. You can use 32-bit integers if their range is enough for your purposes.
2. Use doubles if you are ok with losing precision with values larger than 2^52 (the size of the mantissa on doubles is 52 bit)
3. If you actually need 64-bit precision we provide a drop-in replacement for 64bit integers implemented as a class.

# 64-bit integers emulation on duetto

We provide a drop-in replacement for 64-bit integers. It is defined in the ```<duetto/int64utils.h>``` header. The classes are available as ```duetto::Int64``` and ```duetto::UInt64```. 

If you ```#define DUETTO_EMULATE_INT64``` before including the header you will find ```int64_t``` and ```uint64_t``` defined as well, this could be useful to quickly start the porting of a large codebase which use 64-bit integers extensively. Beware that the emulated implementation is slower than using either doubles or int32_t.