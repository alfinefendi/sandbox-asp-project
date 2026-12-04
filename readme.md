```COMMON COMMAND LINES```

## DOTNET RUNTIME EXEC
- dotnet clean
- dotnet restore
- dotnet build
- dotnet watch

## GENERATION
- dotnet aspnet-codegenerator controller -name YoursController -m YourModel -dc YourNameSpace.Data.YourNameSpaceContext --relativeFolderPath Controllers --useDefaultLayout --referenceScriptLibraries -- databaseProvider sqlite

## ADD PACKAGE or NPM like
- dotnet add package Microsoft.EntityFrameworkCore.Tools
- dotnet add package [PackageName]

## MIGRATION
- dotnet ef migrations add [YoursState]
- dotnet ef database update

## FIX SDK VERSION
- rm -rf bin o
