# Welcome to the sp-tools!
This library simnplifies routing tasks handling on everyday .NET development. It contains usefull helper classes that allow you to simplfy building of your application infrastructure.

***

# How to use
1. Reference the [nuget package](https://www.nuget.org/packages/sp-tools/).
2. Use it.

***

# What's inside?
## Disposable helpers
A set of helpers that simplfy work with disposable resources:
* [DisposableResource](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableResource) - base class for disposable resources that implements IDisposable interface in a right manner.
* DisposableUnmanagedMemory - helper to manage unmanaged memory
* DisposableSecurityString - helper to work with security strings
* DisposableReaderWriterLockSlim - lightweight wrapper on ReaderWriterLockSlim

## Comparison
* ComparableBase - a base class to implement comparision in a right way

## Expressions
* ExpressionUtils - helper to build dynamic linq queries

## Validation
* ParametersValidator - helper dedicated to simplify validation of methods paramaters

## Wrappers
Some wrappers for unit testing
* IFileSystemProxy - proxy on file system
* IObjectMapper - wrapper for object mappers with implementation on AutoMapper

## Converters
* StringBytesArrayTypeConverter - Converts the value of an string type into a byte array type. Usefull for application configuration.