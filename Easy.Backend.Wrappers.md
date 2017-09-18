# Motivation
[Unit tests](https://martinfowler.com/bliki/UnitTest.html) are very popular now days it it is a fundamental part of [TDD](https://en.wikipedia.org/wiki/Test-driven_development) approach.
However, code is unit testable only in case when all the dependencies are passed to any class as interfaces(dependency injection pattern). Within unit tests we can replace these dependencies with mocks or stub. It allows to:
* Simplify setup of testing environment(for example just mock 3rd party http call)
* Dramatically speedup tests execution time (mock all remote calls, file operations, database calls etc.)
* Emulate needed complex component state without additional operation - mocks will return needed data without preliminary steps that are needed in real components 
However, .NET framework provides a lot of static methods that can't be mocked. For example File.Copy will  always copy a file etc. This library solves this issue with providing mocks to most popular static method.

# Interfaces
The following interfaces are provided:
* IDateTimeWrapper - wraps static calls of the DateTime class
* IFileSystemWrapper - wraps static calls of the Path, File, Directory classes
* ITaskWrapper - wraps static calls of the Task class from TPL
* IThreadWrapper - wraps static calls of the Thread class

# Usage
* reference [library](https://www.nuget.org/packages/Easy.Backend.Wrappers/) in your project
* register dependencies in your DI container. Mass registration of assembly's all types is usually supported in most popular containers. For example Unity suggests (register by convention)[https://msdn.microsoft.com/en-us/library/dn178463.aspx#sec23] feature
* Inject interfaces into your classes and mock it in your unit tests. 