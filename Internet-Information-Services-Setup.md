The core component of ACE is the Web Application (ACEWebService). One of the coolest things about the ACEWebService is that it is written in ASP.NET Core which means it can be run on any Operating System that supports ASP.NET Core (Windows, Linux, MacOS). Another cool feature is that it is a standalone executable, meaning it can be run simply by double clicking it. Currently, the standalone executable is configured to only listen locally (this is the recommendation), so if we want to expose it externally then we need some sort of host or proxy. This page will discuss using Microsoft Internet Information Services (IIS) to host the ACEWebService.

# .NET Core
First things first, we must make sure .NET Core is installed on our system. In many situations, .NET Core must be installed explicitly. If this is the case in your situation, the download and installation instructions can be found [here](https://www.microsoft.com/net/download/core#/runtime).

# Creating a Site
Once you have the IIS features and .NET Core installed, you can create your ACEWebService site. You can do this with PowerShell and the New-Website cmdlet.
```
New-Website -Name ACEWebService -Port 443 -PhysicalPath C:\inetpub\publishedapps\ACEWebService
```
NOTE: The path specified by the PhysicalPath parameter must exist for the command to work correctly.

You can then check to ensure the website was created correctly with the Get-Website cmdlet.
```
PS C:\> Get-Website

Name             ID   State      Physical Path                          Bindings
----             --   -----      -------------                          --------
ACEWebService    2    Started    C:\inetpub\publishedapps\ACEWebService https *:443: sslFlags=0                   
```

# Configuration File
ASP.NET Core provides a mechanism for adding dynamic configuration information based on the application's environment via the appsettings.json file. For the sake of the precompiled web application, your configurations can be put in the "appsettings.Production.json" file. If you plan on making changes to the source code, you can change the application's environment by altering the **ASPNETCORE_ENVIRONMENT** environment variable in the project menu. The appsettings.json file for your specified environment will be named "appsettings.[Environment].json". If a specific configuration file is not provided, the application will use the default "appsettings.json" file. For more information, please check out Microsoft's documentation on the subject [here](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments).

Currently, the following variables are included in the ACE configuration settings:
* **RabbitMQServer** - The IP Address or hostname of the Rabbit MQ server.
* **RabbitMQUserName** - The user name for the Rabbit MQ server.
* **RabbitMQPassword** - Password for Rabbit MQ server.
* **EncryptionPassphrase** - The passphrase to be used to encrypt sensitive data within the web application. For example, this passphrase is used to encrypt account passwords in the SQL database.
* **ConnectionStrings -> DefaultConnection** - The connection string to be used by the application to communicate with the SQL Server.

# Adding an SSL Certificate
