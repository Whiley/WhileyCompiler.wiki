Some premature thoughts on infinite loops...

### injected loop counters to ensure termination

In cases where proving termination isn't possible then one could require a @maxloops annotation which the compiler could translate into a counter.

    while ... @maxloops(1000000)


### where unrolling is beneficial but proving termination isn't possible

    while condition
        dostuff
        assert something   /// proven true when loop is unrolled

translates into

    while condition and n<1000
       dostuff
       n = n+1
    while condition @maxloops(10000000)
       dostuff
       assert something
