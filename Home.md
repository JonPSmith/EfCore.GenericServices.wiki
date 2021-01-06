# Welcome to the EfCore.GenericServices wiki!

If you are new to EfCore.GenericServices then make sure to have had a look at the
[Readme file](https://github.com/JonPSmith/EfCore.GenericServices/blob/master/README.md)
which gives an overview of the library. You might also want to look at the longer 
[introductory article](https://www.thereformedprogrammer.net/genericservices-a-library-to-provide-crud-front-end-services-from-a-ef-core-database/).

The Wiki contains the documentation for the EfCore.GenericServices library (referred to as GenericServices in the docs) - see the RHS sidebar. But if you are like me you like to see the code in action, then you are in luck. This repo contains:
- An example ASP.NET Core Razor Page application called 
[RazorPageApp](https://github.com/JonPSmith/EfCore.GenericServices/tree/master/RazorPageApp), which can be run locally (it uses a SQLite in-memory database so that it will run on any platform). 
- [ASP.NET Core MVC version](https://github.com/JonPSmith/EfCoreSqlAndCosmos/blob/master/EfCoreSqlAndCosmos/Controllers/SqlController.cs), with IncludeThen feature. See AddReview/RemoveReview methods in [Book class](https://github.com/JonPSmith/EfCoreSqlAndCosmos/blob/master/DataLayer/EfClassesSql/Book.cs).
- An example EF Core [DataLayer](https://github.com/JonPSmith/EfCore.GenericServices/tree/master/DataLayer). This is important because it shows how to build Domain-Driven Design (DDD)-styled entity classes which GenericServices can work with.

## Versions of EfCore.GenericServices

Since the release of EF Core 5 I couldn't differentiate between EF Core version using netstandard, so from EF Core 5 onward the first number in the version number of this library defines what version of EF Core it works for. So

- [EfCore.GenericServices, version 5.?.?](https://www.nuget.org/packages/EfCore.GenericServices/) works with EF Core 5
- [EfCore.GenericServices, version 3.2.2](https://www.nuget.org/packages/EfCore.GenericServices/3.2.2) works with EF Core 2.1, 3.0, and 3.1

## How the documentation is arranged
The sidebar places **Examples** right at the top, as most programmers like to see the code in action.
The First-level page gives you an overview of the example code, with links to the key classes/views to look at.

The **Introduction/Overview** section describes parts of the system that GenericServices uses, and how to write
that code to best work with GenericServices - such as the possible styles of the EF Core entity classes, what the DTO should do, how to build unit tests and performance figures. Go here if you want to understand something. 

The **"How to" section** is a kind of reference section on how to setup and use GenericServices' features. 
Go here if you want to find out the parameters/settings for each of the commands.

Happy coding!


