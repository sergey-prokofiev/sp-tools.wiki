# Motivation
This class simplify handling of unmanaged memory. Generally you should not use unmanaged memory in managed code, but such cases sometimes occures  - for example if you use C/C++ libraries or llow level routines.

#How to use
```C#
using (var m = new DisposableUnmanagedMemory(1024, false))
{
    // Memory is accessible with m.Handler property
}

```