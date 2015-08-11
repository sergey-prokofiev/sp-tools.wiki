# Motivation
.NET Core provides ReaderWriterLockSlim class to syncronize multithreaded application. However usage of this class is a bit ugly:
```C#
var lck = new ReaderWriterLock();
lck.AcquireReaderLock(100);
try
{
//now we have RO-lock 
    if(/*some condition*/)                  
    {
        lck.UpgradeToWriterLock()
        try
        {
           //now we have exclusive lock
        }
        finally
        {
             lck.ReleaseWriterLock();
        }
    }
finally
{
    cacheLock.ReleaseWriterLock();
}

```
So the wrapper provides some syntax sugar to manage locks.

#How to use
```C#
using (var roLock = new DisposableReaderWriterLock(lck, LockMode.Read))
{
// now we have RO lock
    using (var wLock = new DisposableReaderWriterLock(lck, LockMode.UpgrateToWrite))
    {
        // now we have exclusive lock
    }
}
```
Please mention that the wrapper does not manage lifetime of the lock object - it is manages scope of locking requests so are obligated to dispose the lock object in time.
For more syntax sugar please review [DisposableExtensions](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableExtensions)