Validation of every method parameters is a well-known practice of [Defensive programming](https://en.wikipedia.org/wiki/Defensive_programming) code sttle. However it makes code harder to understand and maintain:
```C#
void F(IMyInterfcace i1, i2, string s1)
{
    if(i1==null)
    {
        throw new ArgumentNullException("i1")
    }
    if(i2==null)
    {
        throw new ArgumentNullException("i2")
    }
    if(String.ISNullOrEmpty(s1))
    {
        throw new ArgumentNullException("s1")
    }
//...
}
```
The ParametersValidator class simplify parameters check:
```C#
void F(IMyInterfcace i1, string s1, IReadOInlyCollection<ImyAnotherInterface> c, Guid g)
{
    ParametersValidator.IsNotNull(i1, () => i1);
    ParametersValidator.IsNotNullOrWhiteSpace(s1, () => s1);
    ParametersValidator.IsNotNullOrEmpty(s1, () => s1);
    ParametersValidator.IsNotNullOrEmpty(c, ()=>c);
    ParametersValidator.IsNotEmpty(g,()=>g);
//...
}

```