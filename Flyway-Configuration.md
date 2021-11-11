## Flyway Configuration
### Step 1:
> Download flyway from flyway site: https://flywaydb.org/download/

> Install Java from link https://www.java.com/en/download/windows-64bit.jsp

> Then download jdbc driver for sql from https://www.microsoft.com/en-us/download/confirmation.aspx?id=11774

### Step 2:
> Unzip the file and copy sqljdbc_auth.dll and past on Program Files/Java/jre-Version/bin

### Step 3: 
> Enable TCP/IP for SQL

> Run command compmgmt.msc

> Go To Sql Configuration Manager under services and applications

> Under SQL Server Network Configuration, Click Protocols for SQLEXPRESS

> Enable TCP/IP protocol.
Make sure: Listen All is set to Yes

> To Enable port 1433

------- Right click TCP/IP and select property

------- Under IPAll set TCP Port to 1433


Note: Restart SQL server to confirm

### Step 4:
> Under flyway.conf
set flyway.url = dbc:jtds:sqlserver://localhost:1433;databaseName=TestMigration;integratedSecurity=true;

## How to run flyway
> Then open command promt on installed path 

> Run flyway by typing following command
flyway-5.2.4>flyway migrate


