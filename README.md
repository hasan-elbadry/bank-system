# Bank System API

A REST API for a banking domain: customers, branches, accounts and bank cards, with the relationships between them.

**Stack:** ASP.NET Core Web API · C# · Entity Framework Core · SQL Server

## What's inside

- `Controllers` — `CustomerController`, `BranchController`, `AccountController`
- `Dtos` — request and response shapes for each entity, including combined create endpoints (customer with branch, account and card)
- `Data/ApplicationDbContext` — EF Core model configuration

## Endpoints at a glance

- Create a customer, a branch, an account or a bank card
- Create a customer together with a branch, an account and a card in one call
- Read a customer with their accounts, branches and cards

## Running it

```bash
dotnet ef database update
dotnet run
```

Then open `/swagger` for the API explorer.
