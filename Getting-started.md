This document explains how to get a local development environment up and running. For production environments, please refer to [getting production ready](Deploying).

## Authentication
The application expects use of Microsoft Authentication Library ([MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet)) for authentication.

If you would like to use a different authentication mechanism or no authentication. You will need to modify code in the [Startup](src/UDS.Net.Web/Startup.cs).

## Data source
The application also anticipates use of MS SQL. You can use [any provider that works with EF Core](https://docs.microsoft.com/en-us/ef/core/providers/?tabs=dotnet-core-cli). Be sure to follow instructions for configuration and modifications to the [Startup](src/UDS.Net.Web/Startup.cs).