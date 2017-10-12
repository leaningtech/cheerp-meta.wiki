# Generate WebAssembly output

Setting the command line flag `-cheerp-mode=wasm` lets Cheerp generate binary WebAssembly output. The produced binary `output.wasm` is a standalone WebAssembly module and requires a JavaScript loader run in a browser. The corresponding loader can be generated using the flag `-cheerp-wasm-loader=loader.js`.

```
/opt/cheerp/bin/clang++ \
  -target cheerp \
  -cheerp-mode=wasm \
  -cheerp-linear-heap-size=128 \
  -cheerp-wasm-loader=loader.js \
  -o output.wasm \
  input.cpp
```

The command above will generate a binary WebAssembly module `output.wasm` and a corresponding JavaScript loader `loader.js` from the C++ source file `input.cpp`.

**Note:** when `-cheerp-wasm-loader` is omitted and FFI calls (e.g. external or JavaScript functions) are used in the module, Cheerp will emit `unreachable` instructions at the position where the FFI function should have been called.

For debugging purposes, human-readable WebAssembly output can be generated using `-cheerp-mode=wast`.

# WebAssembly heap size

Since WebAssembly uses linear memory with a certain size, the heap size can be set using `-cheerp-linear-heap-size=128`. The unit of the `-cheerp-linear-heap-size` is megabytes, and when omitted defaults to 1 megabyte.