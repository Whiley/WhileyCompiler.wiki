Handling errors during runtime is one of the more problematic areas of everyday programming. This is an attempt to discuss various approaches to error handling found in other languages that are relevant to imperative programming.

(Very sketchy. Work in progress.)

## return value
### return error values
Simula didn't provide any specific mechanism to deal with errors. So you would have to use return values, this is also the approach taken in most older languages, also C.

### return variant record

Rust.

### bottom value for all types

NaN in IEEE754 floating point is an example of a bottom type.

Abel has bottom. (expand)

## callback (sync)

May allow the computation to continue after failure. One example of this is floating point exceptions another is emulation of hardware instructions that are missing on a CPU.

### function pointer

### Binding virtual functions
Beta uses virtual functions for error-handling. When calling a function/object you subclass it inline and bind a virtual function in the current context with some custom action you want to be performed on errors.

## callback (async)

Futures/Promises.


## long jump
### exceptions
