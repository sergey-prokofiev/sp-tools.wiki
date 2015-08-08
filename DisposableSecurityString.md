#Motivation
In order to manage senstive data, .NET Core provides SecureString class. However it is not a user friendly one. This make string a bit less secure and more friendly.


#How to use

```C#
var str = new SecureString(); 
//....
using (var h = new DisposableSecurityString(str))
{
    // Secure string is accessible with h.DecryptedString property, that is disposed after using block finished.
}
```