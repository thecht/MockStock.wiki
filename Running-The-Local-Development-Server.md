# Backend Instructions

#### Installing & Running the Project

(1): Download the .NET Core 2.2 SDK.

(2): Clone the backend repo, and open it in Visual Studio Code (using the C# extension) or Visual Studio. If using Visual Studio Code, it should prompt you to download the additional resources necessary to build the project in a menu in the bottom right. (I'm sure Visual Studio allows you to download these resources too, but IDK if its automatic.)

(3): Type `dotnet run` in VS Code's integrated terminal, or in another terminal pointed to the project's root folder, to start the server. It should listen by default at 'localhost:5000'. In an API Testing app like Postman (free), set the address to 'localhost:5000/api/[insertApiRouteHere]', and set the type of request, and give it a try. 

_(NOTE: You will need to set up a local database for routes requiring database access to work.)_

#### Setting Up The Database

(1): Download and install the database program you will use (currently, its using PostgreSQL.), as well as a GUI to inspect its contents, and make sure the database is running. Just make sure your database's user & password is set up to correspond with the application's database connection string defined in the appsettings.Development.json file. NOTE: The app can be made to work with SQL Server or MySQL as well, with just a few lines of code changed. Simply provide a SqlServer or MySQL connection string in appsettings.Development.json and toggle the appropriate EFCore provider in the Startup.cs class. (Providers for SqlServer and MySQL are already listed, but are commented out.)

(2): Run the EF Core migrations using terminal commands in the project's root folder to set up your database schema.

# Entity Framework Core

Entity Framework Core (EF Core) is Microsoft's official .NET Core ORM (Object Relational Mapper). It provides the following benefits:

(1): Allows easy interoperability between different database providers (PostgreSQL, SqlServer, MySQL) by swapping just a few lines of code in the Startup class.

(2): Allows us to treat tables/columns as classes/properties, so its easier to work with in an object-oriented language.

(3): Provides us with a command-line migrations utility which can generate and apply a database schema from our data model C# classes, and track migration versioning to easy apply and roll back to newer or older schema migrations.

See Microsoft's [**EF Core Documentation**](https://docs.microsoft.com/en-us/ef/core/) for details on how to use this ORM framework to interact with a database.

#### Basic EF Core Commands

To update the database schema to the current migration, run:

`dotnet ef database update`

To update the database schema to a specific migration, run:

`dotnet ef database update [insertMigrationName]`

If you need to change the database schema (like add a new column, table, or constraint), you'll need to (1) update the relevant C# code in the DataModels namespace (in ApplicationDbContext.cs or EntityModels.cs) according to your needs and in adherence to EF Core ORM practices, (2) add a "migration", signifying the change in the entity model, and (3) update the database with your new migration.

To add a new migration, run:

`dotnet ef migrations add [insertMigrationName]`

To remove the recent migration before an update, run:

`dotnet ef migrations remove`

After adding your new migrations, you can update your database schema with the update command found above.