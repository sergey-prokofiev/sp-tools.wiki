# Motivation
This class simplify handling of unmanaged memory. Generally you should not use unmanaged memory in managed code, but such cases sometimes occures  - for example if you use C/C++ libraries or llow level routines. COM memory allocation is used.

#How to use
```C#
using (var m = new DisposableUnmanageCOMdMemory(1024))
{
    // Memory is accessible with m.Handler property
}

```