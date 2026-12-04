# ExpenseTracker API

A RESTful API for tracking personal expenses, built with **ASP.NET Core (.NET 8)**. Users register and log in with JWT authentication, organize spending into categories, record expenses, and get summary reports by month, year and category.

## Features

- **Authentication:** registration and login with ASP.NET Core Identity, JWT bearer tokens, email availability check. Roles `Admin` and `SuperUser` are seeded at startup.
- **Categories:** create, read, update and delete.
- **Expenses:** create, read, update and delete, with optional filtering by month and year.
- **Reports:**
  - Monthly report: total spent, plus the categories of the largest and smallest single expense in the period.
  - Total spent per category.
- **API docs:** Swagger UI with JWT support.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | ASP.NET Core Web API, .NET 8 |
| Database | SQL Server, Entity Framework Core 8 (code first, migrations) |
| Auth | ASP.NET Core Identity, JWT Bearer |
| Mapping | AutoMapper |
| Docs | Swagger / OpenAPI (Swashbuckle) |

## Architecture

```
ExpenseTracker/        Host: Program.cs, configuration, DI setup
Presintation/          API controllers
Service/               Business logic and Specification implementations
ServiceAbestraction/   Service interfaces
Domain/                Entities and repository / unit of work / specification contracts
Presistance/           EF Core contexts, migrations, generic repository, unit of work, data seed
Shared/                DTOs
```

Patterns used: Repository, Unit of Work, Specification (with a query evaluator), dependency injection, DTOs with AutoMapper. There are two databases: one for expenses and categories, and one for Identity users.

## Getting started

**Prerequisites:** .NET 8 SDK, SQL Server, and the EF Core CLI (`dotnet tool install --global dotnet-ef`).

```bash
git clone https://github.com/Mo7sensaber/ExpenseTracker.git
cd ExpenseTracker
```

Configure your connection strings and JWT key outside the repo:

```bash
dotnet user-secrets init --project ExpenseTracker
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=.;Database=ExpenseTrackerDb;Trusted_Connection=True;TrustServerCertificate=True" --project ExpenseTracker
dotnet user-secrets set "ConnectionStrings:IdentityConnection" "Server=.;Database=ExpenseTrackerDb.Identity;Trusted_Connection=True;TrustServerCertificate=True" --project ExpenseTracker
dotnet user-secrets set "JWToptions:SecretKey" "<your-long-random-secret>" --project ExpenseTracker
```

Create both databases from the migrations:

```bash
dotnet ef database update --project Presistance --startup-project ExpenseTracker --context ExpenceContext
dotnet ef database update --project Presistance --startup-project ExpenseTracker --context IdContext
```

Run the API:

```bash
dotnet run --project ExpenseTracker --launch-profile https
```

Swagger UI opens at `https://localhost:7272/swagger`. Register or log in, click **Authorize**, and enter `Bearer <token>`.

## API overview

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/api/Authentication/Register` | No | Create an account, returns a token |
| POST | `/api/Authentication/Login` | No | Log in, returns a token |
| GET | `/api/Authentication/GetUser` | Yes | Current user with a fresh token |
| GET | `/api/Authentication/EmailExist?email=` | No | Check if an email is registered |
| GET | `/api/Categories` | Yes | All categories |
| GET | `/api/Categories/{id}` | Yes | One category |
| POST | `/api/Categories` | Yes | Create a category |
| PUT | `/api/Categories` | Yes | Update a category |
| DELETE | `/api/Categories?id=` | Yes | Delete a category |
| GET | `/api/Expenses?month=&year=` | Yes | Expenses, optionally filtered by month and year |
| GET | `/api/Expenses/{id}` | Yes | One expense |
| POST | `/api/Expenses` | Yes | Create an expense |
| PUT | `/api/Expenses` | Yes | Update an expense |
| DELETE | `/api/Expenses/{id}` | Yes | Delete an expense |
| GET | `/api/Report/MonthlyExpenseReport?month=&year=` | Yes | Total and highest / lowest expense categories |
| GET | `/api/Report/TotalExpensesPerCategory` | Yes | Total spent per category |

Request and response shapes are documented in Swagger.

## Current limitations and next steps

- Expenses and categories are shared by all users; per-user data isolation is the next step.
- Role-based authorization: the roles exist but endpoints are not yet restricted by role.
- No automated tests yet.
- No Docker setup and no deployment yet.

## Author

**Mohsen Saber**, Back-End Developer (ASP.NET Core)

- LinkedIn: https://www.linkedin.com/in/mohsen-saber-4b04bb259
- GitHub: https://github.com/Mo7sensaber
