# Motivation
Once you have to work with nested disposed resources, the code becames looks like:
```C#
using(var a = new A())
{
    using (var b = new B())
    {
        using (var c = new C())
        {
        // do some real work
        }
    }
}
```
CompositeDisposable is dedicated to simplify such cases
# How to use 
```C#
using(var c = new CompositeDisposable(new[]{new A(), new B(), new C()}))
{
  //we can add some disposables later:
 c.Add(new D());
  // do some real work
}
```
Alldisposables are called in the same order as they were added to the composite. If exceptions are thrown by Dispose() members of the composite, it is catched and AggregateException is thrown.