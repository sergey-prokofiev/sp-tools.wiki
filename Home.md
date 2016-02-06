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
* [DisposableUnmanagedMemory](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableUnmanagedMemory) - helper to manage unmanaged memory
* [DisposableUnmanagedCOMMemory](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableUnmanagedCOMMemory) - helper to manage unmanaged memory using COM allocator
* [DisposableSecurityString](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableSecurityString) - helper to work with security strings
* [DisposableReaderWriterLockSlim](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableReaderWriterLockSlim) - lightweight wrapper on ReaderWriterLockSlim
* [DisposableReaderWriterLock](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableReaderWriterLock) - lightweight wrapper on ReaderWriterLock
* [DisposableExtensions](https://github.com/sergey-prokofiev/sp-tools/wiki/DisposableExtensions) - Add more functinal-style syntax sugar for disposables.
* [CompositeDisposable](https://github.com/sergey-prokofiev/sp-tools/wiki/CompositeDisposable) - dispose a collection of your disposables as a one object.

## Comparison
* [ComparableBase](https://github.com/sergey-prokofiev/sp-tools/wiki/ComparableBase) - a base class to implement comparision in a right way

## Expressions
* [ExpressionUtils](https://github.com/sergey-prokofiev/sp-tools/wiki/ExpressionUtils) - helper to build dynamic linq queries

## Validation
* [ParametersValidator](https://github.com/sergey-prokofiev/sp-tools/wiki/ParametersValidator) - helper dedicated to simplify validation of methods paramaters

## Wrappers
Some wrappers for unit testing
* [IFileSystemProxy](https://github.com/sergey-prokofiev/sp-tools/wiki/IFileSystemProxy) - proxy on file system
* [IObjectMapper](https://github.com/sergey-prokofiev/sp-tools/wiki/IObjectMapper) - wrapper for object mappers with implementation on AutoMapper
* [IDateTimeProxy](https://github.com/sergey-prokofiev/sp-tools/wiki/IDateTimeProxy) - proxy on date time static members

## Converters
* [StringBytesArrayTypeConverter](https://github.com/sergey-prokofiev/sp-tools/wiki/StringBytesArrayTypeConverter) - Converts the value of an string type into a byte array type. Usefull for application configuration.

## Command Line Parser
* [CommandLineParser](https://github.com/sergey-prokofiev/sp-tools/wiki/CommandLineParser) - simple command line parse.

### Logging considerations
The library do some logs. [Common Logging](https://github.com/net-commons/common-logging) is used to make logs. It supports most of popular log frameworks - please review it's documentation how to configure logs.