# Quick Start
### Startup

Note: There are several seeders that will input required entries into the database if the database does **not** contain any entries
This includes a default **Technician** account that is required to log in to MESS and to start creating WorkInstructions, Users, etc.

#### Ensure that once the application has a database connection that you **Change Default Technician Password.**

### (Linux/Ubuntu) Initial Project Setup
For more information on installation we followed this tutorial from [Microsoft](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?tabs=dotnet9&pivots=os-linux-ubuntu-2404)

##### This tutorial utilizes Ubuntu version **24.04**
To list Ubuntu version use:
```bash
cat /etc/*ease
```


#### .NET Setup
Currently MESS utilizes .NET 9.0.200 as of 4/21/2025

##### Note: The SDK installs both the SDK itself and the **runtime**. If you are developing MESS ensure the SDK is installed. If you are only deploying the application install either the SDK or only the **ASP.NET Core Runtime**

- Check if the .NET SDK is already installed
```bash
dotnet --list-sdks
```

- Check if the .NET Runtime is already installed
```bash
dotnet --list-runtimes
```

If you need to install either the SDK or the Runtime please follow this tutorial from [Microsoft](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?tabs=dotnet9&pivots=os-linux-ubuntu-2404)

#### Deployment (Ubuntu)
##### Setup production environment variables.
The method used in this quick start is **not** recommended for production environments but it will suffice for ensuring the application runs on your machine.

1. Alter the bashrc file for the host user account
```bash
sudo nano ~/.bashrc
```

2. Add the following lines

The connection strings should look something like:
```txt
Server=localhost; Database=MESS_Data; User Id=sa; Password=ENTER_YOUR_DB_PASSWORD_HERE; TrustServerCertificate=True;
```

```bash
export ASPNETCORE_ENVIRONMENT="Production"
export ConnectionStrings__MESSConnection="ENTER_CONNECTION_STRING_HERE"

export ASPNETCORE_ENVIRONMENT="Development"
export ConnectionStrings__MESSConnection="ENTER_CONNECTION_STRING_HERE"
```

3. Save the file and source it
```bash
source ~/.bashrc
```

#### Database
For database setup MESS uses SQL Server as its SQL provider. In terms of setting up the database itself, we leave up to the user since there are a variety of different methods on how to setup a SQL Server database. However, if you are simply wanting to test MESS in a production environment please refer to the database setup within the **Local Development** section of this WiKi as it will guide you on how to setup a Dockerized SQL Server instance.

### (Windows) Initial Project Setup To Be Implemented
...

## EF Core (Common Database Interactions)
**NOTE:** *For both of these commands you must be in the MESS.Data directory, otherwise you must specify the base project as well.*
#### Migrations
```shell
dotnet ef migrations add "MIGRATION_NAME" --startup-project ..\MESS.Blazor\MESS.Blazor.csproj
```

#### Updates
```shell
dotnet ef database update --startup-project ..\MESS.Blazor\MESS.Blazor.csproj
```


### Secret Management 
**NOTE:** *This should only be used for development purposes*

Instead of using "appsettings.*.json" for managing environment variables or user secrets
we have opted to utilize the .NET *Secret Manager* for development purposes.
For more information see [.NET Secret Manager](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-9.0&tabs=linux)

### Quick Start
NOTE: If you are deploying to production you should **not** use the Secret Manager.
In terms of the MESS project you should not have to initial the Secret Manager since it will
already be in each appropriate project. However, in the case that the Secret Manager is being
redone use the following command:


##### Instantiate User Manager (New Projects only)
```shell
dotnet user-secrets init
```

##### Set a secret
```shell
dotnet user-secrets set "Key" "Value"

Example

dotnet user-secrets set "DatabaseConnection" "Data Source = 123456.db"

```

#### Setup Development Database connection
```shell
dotnet user-secrets set "ConnectionStrings:MESSConnection" "Data Source=developmentMESSDb.db"
```