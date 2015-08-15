#Motivation
Do you also consider that one line calls of disposables like 
```C#
using(var a = new A())
{
    X();
}
```
and like
```C#
using(var a = new DisposableReaderWriterLockSlim(l, ReadMode.Write))
{
   i++;
}
```
are too verbose? Let's add more functional-style syntax sugar!

#How to use
```C#
(new A()).RunSafe(()=>X()); // A should implement IDisposable
...
val l = new ReaderWriterLockSlim();
l.WithWriteLock( () => {i++;} );
l.WithReadLock( () => {a = i;} ); //Overloads with timeouts are also supportable.

//And now simple locks are also supported
val l = new ReaderWriterLock();
l.WithWriteLock( () => {i++;} );
l.WithReadLock( () => {a = i;} );

```
