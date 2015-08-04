#Motivation
Unit testing is a great tool that allows produce stable code. Coever it's add additional complexity - all the dependencies has to be wrapped by interfaces and mocked in tests. IObjectMapper(and it's implemetation ObjectMapper that use AutoMapper for real work) allows to mock mapping routines.

#How to use
``` C#
AutoMapper.Mapper.CreateMap<C1, C2>();
void F(IObjectMapper p)
{
     var result = obj.Map<C1, C2>(new H1 {Value = 42});
     var result2 = new C2();
     result2 = obj.Map(new C1 { Value = 42 }, result);

}
```