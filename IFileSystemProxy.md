#Motivation
Unit testing is a great tool that allows produce stable code. Coever it's add additional complexity - all the dependencies has to be wrapped by interfaces and mocked in tests. IFileSystemProxy (and it's implemetation FileSystemProxy) allows to mock file system operations.

#How to use
``` C#
void F(IFileSystemProxy p)
{
    var s = p.CreateTempEmptyFolder();
    var fpath = p.Combine(s, '1.txt');
    var files = p.FindFiles(dir, "*.txt", true)
    p.DeleteDirectory(s)
}
```