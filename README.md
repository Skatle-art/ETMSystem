# Employee Transport Management System

An early-stage, .NET console application exploring how employee transport services could be organised and managed through a structured application.

## Project scope and current status
This is an independent learning project inspired by a real employee-transport coordination process. The current implementation is at an early stage, with client-management functionality as the initial area of implementation. It should not be considered a complete transport-management product.

## Technical focus
- C# and .NET 10
- Entity Framework Core
- SQL Server
- Spectre.Console for console interaction
- Dependency injection
- Separation of responsibilities across controller, service and repository components

## Architectural direction
The project is organised around a layered approach, separating console interaction, application logic and data access. The structure provides a practical setting to explore how these responsibilities communicate and how data is persisted.

## Project structure
```text
ETMSystem/
├── Controller/
├── Data/
├── Models/
├── Repository/
├── Service/
├── View/
└── Program.cs
```

## Run locally
Prerequisites: .NET 10 SDK and a configured SQL Server instance.

```bash
dotnet restore
dotnet build
dotnet run
```

Database connectivity depends on the connection string and database configuration used in the local environment. Do not commit credentials or production connection strings.

## Developer
Katleho Molefe

GitHub: https://github.com/Skatle-art