# Dependency Injection Design Pattern

A C# (.NET 10) console application demonstrating **Constructor Dependency Injection** for loose coupling between business logic and data access layers.

## Overview

Dependency Injection (DI) is a technique where an object receives the dependencies it needs from an external source rather than creating them itself. This lab uses **constructor injection** with an interface so the business logic layer does not depend on a concrete data access implementation.

In this lab:
- **`Employee`**: Model class holding `ID`, `Name`, and `Department`.
- **`IEmployeeDAL`**: Service interface defining `SelectAllEmployees()`.
- **`EmployeeDAL`**: Concrete implementation returning a hardcoded list of sample employees.
- **`EmployeeBL`**: Business logic class that accepts an `IEmployeeDAL` via its constructor and exposes `GetAllEmployees()`.
- **`Program`**: Entry point that injects `EmployeeDAL` into `EmployeeBL` and prints all employees.

## Project Structure

```
DependencyInjection/
├── DependencyInjection.slnx
└── DependencyInjection/
    ├── DependencyInjection.csproj
    ├── Employee.cs
    ├── IEmployeeDAL.cs
    ├── EmployeeDAL.cs
    ├── EmployeeBL.cs
    └── Program.cs
```

## How to Run

Prerequisites: [.NET 10 SDK](https://dotnet.microsoft.com/download)

```bash
cd DependencyInjection
dotnet run
```

## Example Output

```
ID = 1, Name = Haroon, Department = IT
ID = 2, Name = Ali Usman, Department = HR
ID = 3, Name = Mehar, Department = Finance
```
