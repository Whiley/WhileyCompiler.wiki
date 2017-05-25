WebAssembly does not support control register flags such as carry and overflow. We therefore need to use other detection mechanisms.
### Unsigned addition

for `a+b` we have:

    carry = add_u(a,b) < a

### Signed addition

for `a+b` we have:

    overflow = b>0 and a > (intmax - b) or b < 0 and a < (intmin - b)

### Resources

* [Ensure that operations on signed integers do not result in overflow (securecoding.cert.org)](https://www.securecoding.cert.org/confluence/display/c/INT32-C.+Ensure+that+operations+on+signed+integers+do+not+result+in+overflow)
    

