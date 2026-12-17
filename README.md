# GRIT.Web

[GRIT Geographic Risk and Information Technologies](https://www.grit.com.tr/) publishes its products and news in Turkish and English. This repository contains the public ASP.NET Core MVC site and its administration area.

## How the site works

- [Controllers](Controllers) select the page and language. [Razor views](Views) render the public pages.
- The [admin area](Areas) manages content. [AppDbContext](Data/AppDbContext.cs) maps news and administrator records to MySQL using EF Core and Pomelo.
- [Migrations](Migrations) contain schema changes and seed data. Review the initial data before applying it to a new environment.

## Run a development copy

Use the .NET 9 SDK, EF Core 9 CLI and a separate MySQL database. From the repository root, restore and build the web project.

```sh
dotnet restore GRIT.Web.csproj
dotnet build GRIT.Web.csproj --no-restore
```

Set `ConnectionStrings__DefaultConnection` in your local environment. MySQL must be reachable during configuration because the provider detects the server version. Model creation reads `SeedData__AdminUser__FullName`, `SeedData__AdminUser__Email` and `SeedData__AdminUser__PasswordHash`. Changing those values does not rewrite existing migrations.

```sh
dotnet ef database update --project GRIT.Web.csproj
dotnet run --project GRIT.Web.csproj
```

Open the address printed by ASP.NET Core. Switch languages on a news item and verify that its title and summary change together. Keep development credentials and customer data out of commits.
