## MESS Local Development
This will outline a tutorial on how to get the MESS application running on your local machine.

#### Database Setup (Docker)
For local development we have created a Dockerfile that will setup a local instance of the SQL Server database to run tests on. Of course this can be replaced by any other instance of a SQL Server database. NOTE: You may have to modify the connection string for the database if you deviate from this guide.

### 1. Ensure that you have Docker **installed** and **running** on your machine.

Follow this guide for your desired Operating System if you currently do not have Docker installed: https://docs.docker.com/desktop/setup/install/windows-install/

### 2. Open a bash terminal and enter the following commands:

These commands come from the [Docker Hub for SQL Server](https://hub.docker.com/r/microsoft/mssql-server)
_ENTER_YOUR_DB_PASSWORD_HERE_ : This should be the same password that is used within your secrets/environment variables.

This command will download and start a Docker instance of a **SQL Server version 2022** on the **Linux Ubuntu 22.04** OS
```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=ENTER_YOUR_DB_PASSWORD_HERE" -e "MSSQL_PID=Evaluation" -p 1433:1433  --name MESS_Data -d mcr.microsoft.com/mssql/server:2022-preview-ubuntu-22.04
```

### 3. Connecting to the Database
To connect to the database locally refer to the section on setting up environment variables and secrets. The connection string within the secrets file should look like:

```json
  "ConnectionStrings:MESSConnection": "Server=localhost; Database=MESS_Data; User Id=sa; Password=ENTER_YOUR_DB_PASSWORD_HERE; TrustServerCertificate=True;"
```

NOTE: If you recieve an error when attempting to apply the Entity Framework Core migrations you may have to manually create the _MESS_Data_ database within the SQL Server instance. You should be able to use an IDE database extension, SQL Server Management Studio, or some other database tool to alter the instance.

Once you have the connection string set


#### IDE
For the MESS application the IDE should not matter. During initial development the team used a variety of Open Source Compliant IDE's and Editors including:
- Visual Studio Community
- Visual Studio Code
- JetBrain's Rider