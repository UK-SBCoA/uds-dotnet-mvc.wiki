This document explains how to get a local development environment up and running. For production environments, please refer to [getting production ready](Deploying).

## Authentication
The application expects use of Microsoft Authentication Library ([MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet)) for authentication.

If you would like to use a different authentication mechanism or no authentication. You will need to modify code in the [Startup](src/UDS.Net.Web/Startup.cs).

Comment out these lines:


## Data source
The application also anticipates use of MS SQL. You can use [any provider that works with EF Core](https://docs.microsoft.com/en-us/ef/core/providers/?tabs=dotnet-core-cli). Be sure to follow instructions for configuration and modifications to the [Startup](src/UDS.Net.Web/Startup.cs).

## SQLite
If you don't have access to an MS SQL server, and need a quick up-and-running local demo, follow these steps to add a [simple sqlite db](https://docs.microsoft.com/en-us/ef/core/get-started/overview/first-app?tabs=netcore-cli). Do not follow these instructions for a production environment.

### 1. Add the Microsoft.EntityFrameworkCore.Sqlite Nuget package to the UDS.Net.Data project.
### 2. Modify the DBContexts in the UDS.Net.Data project to use sqlite. `protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder) => optionsBuilder.UseSqlite("Filename=TempDatabase.db");`
### 3. Modify the UDSContext to not use temporal tables.
### 4. Modify the UDS.Net.Web/Startup.cs to use sqlite. Comment out the existing configuration for MS SQL and add a line for each context similar to this `services.AddEntityFrameworkSqlite().AddDbContext<UdsContext>();`
### 5. Use the command line to create the sqlite db 
Navigate to the UDS.Net.Data directory and use these EF Core commands to generate the sqlite temp database file.
`dotnet ef database update --startup-project ../UDS.Net.Web --context UdsContext`
`dotnet ef database update --startup-project ../UDS.Net.Web --context UserContext`

## Build and run
Now you should be able to build and run the solution.