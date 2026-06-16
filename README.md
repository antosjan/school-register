# SchoolRegister

SchoolRegister is a role-based school management application built with ASP.NET Core MVC. It focuses on core school workflows such as managing students, teachers, groups, subjects and grades, while keeping business logic separated into service, data access and view model layers.

## Why this project matters

This project represents my strongest backend stack: C#, ASP.NET Core, Entity Framework Core and SQL Server. It was developed as a larger academic web application and later cleaned up for public presentation, with updated dependencies, tests and a clearer project structure.

## Features

- Role-based authentication with ASP.NET Core Identity
- Student, teacher, parent and admin-oriented domain model
- Groups, subjects and student-grade management
- Grade reports with role-aware access rules
- Entity Framework Core data access with migrations
- AutoMapper-based mapping between entities and view models
- Unit tests for service-layer behavior
- Localization setup for English and Polish UI support

## Tech stack

- C#
- ASP.NET Core MVC
- Entity Framework Core
- SQL Server / LocalDB
- ASP.NET Core Identity
- AutoMapper
- xUnit

## Architecture

```text
SchoolRegister.Web         MVC controllers, views and Identity UI
SchoolRegister.Services    Business logic and service interfaces
SchoolRegister.DAL         Entity Framework DbContext and migrations
SchoolRegister.Model       Domain models and Identity user types
SchoolRegister.ViewModels  View models used by the web layer
SchoolRegister.Tests       Unit tests for service logic
```

## Getting started

### Requirements

- .NET 8 SDK
- SQL Server LocalDB or SQL Server

### Run locally

```bash
dotnet restore
dotnet build
dotnet test
```

Create or update the local database:

```bash
dotnet ef database update --project SchoolRegister.DAL --startup-project SchoolRegister.Web
```

Start the web application:

```bash
dotnet run --project SchoolRegister.Web
```

The default connection string is configured for SQL Server LocalDB in `SchoolRegister.Web/appsettings.json`.

## Project status

The project builds successfully, the test suite passes, and dependencies have been updated to remove known NuGet vulnerability warnings at the time of cleanup.

## Author

Jan Antos