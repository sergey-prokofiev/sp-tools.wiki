#Motivation
Unit testing is a great approach that allows produce stable code. However it's add additional complexity - all the dependencies has to be wrapped by interfaces and mocked in tests. IDateTimeProxy(and it's implemetation DateTimeProxy) allows to mock DateTime static methods and run tests with predefined set of dates.

#How to use
``` C#
void F(IDateTimeProxy p)
{
    var now = p.Now();
    var utcNow = p.UtcNow();
    var offset = p.CurrentOffset()
    if (now > new DateTime(2015, 09, 01))
    { 
     ....
    }
    if (utcNow < new DateTime(1979, 09, 01))
    { 
     ....
    }
}
```