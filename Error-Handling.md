Handling errors during runtime is one of the more problematic areas of everyday programming. This is an attempt to discuss various approaches to error handling found in other languages.

## return value
### return error values
Simula didn't provide any specific mechanism to deal with errors. So you would have to use return values, this is also the approach taken in most older languages, also C.

### return variant record

### bottom value for all types

NaN in IEEE754 floating point.

Abel has bottom.

## callback
### function pointer
### Binding virtual functions
Beta uses virtual functions for error-handling. When calling a function/object you subclass it first and bind

## long jump
### exceptions
