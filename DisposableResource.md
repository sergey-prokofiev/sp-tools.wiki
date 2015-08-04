#Motivation
.NET provides IDisposable interface to manage resources. However, corect implem entation of the interface is not trivial. Sp-tools provides DisposableResource class that cares about all the details.

#How to use
Just inherit your class from DisposableResource:
```C#
    public class MyDisposableClass : DisposableResource
    {
        protected override void DisposeResources(bool disposeManagedResources)
        {
            //Dispose your resources. In most cases just ignore disposeManagedResources. But if you want more details...
            if (disposeManagedResources)
            {
                // Dispose was called from finalizer and you should not manage disposing of manage resources
            }
            else
            {
                // Dispose was called directly and you should manage disposing of all the resources owned by the class
            }
        }
    }
```
