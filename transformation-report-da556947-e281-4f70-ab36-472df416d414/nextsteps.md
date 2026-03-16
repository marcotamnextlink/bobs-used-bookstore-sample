# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Overview

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a NuGet package restore to ensure all dependencies are resolved correctly before building:

```bash
dotnet restore
```

Review the output for any warnings about deprecated or unlisted packages that may need to be updated.

---

## 2. Build the Solution

Perform a full solution build to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Ensure the build completes with zero errors and review any warnings, particularly those related to nullable reference types, obsolete APIs, or target framework compatibility.

---

## 3. Run Unit Tests

Execute the test project to verify that existing business logic behaves as expected after the migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test results carefully. Any failing tests should be investigated to determine whether the failure is due to a migration issue or a pre-existing defect.

---

## 4. Verify Runtime Behavior of the Web Project

Run the web application locally to confirm it starts and functions correctly:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Manually verify the following:
- The application starts without runtime exceptions.
- Key pages and routes load correctly.
- Any database connections defined in `Bookstore.Data` are functioning as expected.
- Authentication or session handling, if present, behaves correctly.

---

## 5. Validate Data Layer

If `Bookstore.Data` uses Entity Framework Core, confirm that migrations are up to date and the database schema is compatible:

```bash
dotnet ef migrations list --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

If migrations are missing or out of sync, generate a new migration:

```bash
dotnet ef migrations add PostMigrationValidation --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

Apply pending migrations to the target database:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project likely defines cloud infrastructure. Review its contents to confirm that:
- Target runtime identifiers (e.g., `linux-x64`) are appropriate for the deployment environment.
- Any Lambda function handlers or other compute references point to the correct updated project output paths.
- Environment-specific configuration values (e.g., connection strings, bucket names) are correctly set for the target environment.

---

## 7. Publish the Web Application

Once local validation is complete, publish the web application for deployment:

```bash
dotnet publish app/Bookstore.Web/Bookstore.Web.csproj --configuration Release --output ./publish
```

Verify the contents of the `./publish` directory to confirm all required assemblies, static assets, and configuration files are present.

---

## 8. Deploy Using the CDK Project

If the CDK project is used to manage infrastructure and deployment, synthesize and deploy the stack:

```bash
cd app/Bookstore.Cdk
dotnet build
cdk synth
cdk deploy
```

Confirm that the deployed application is accessible and functioning in the target environment after deployment completes.