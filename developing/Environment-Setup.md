![Harmony Core Logo](images/logo.png)

# Environment Setup

[<Previous Topic](Required-Tools) | [Next Topic>](Repository-Setup)

---

## Verifying your .NET Core SDK Version

The first thing we need to do is verify the version of the .NET Core SDK that you have installed. We require at least version 2.1: 

1. Verify that your computer is connected to the Internet.

2. Open a Command Prompt window and type the following command:

```
    dotnet --version
```

You should see a response Similar to this:

```
    C:\>dotnet --version
    2.1.403
```

If you don’t get a response, or if you see a version number lower than 2.1 then you don’t have the required SDK and you must remedy that. You can download the .NET Core SDK from https://www.microsoft.com/net/download

## Creating an HTTPS Developer Certificate

We’ll be using HTTPS to access the services that we create, so we’ll be needing a trusted SSL certificate. Fortunately .NET Core now has the tools needed to both create a certificate, and make the certificate trusted on the local machine.

3. In the command prompt window, execute this command to generate an SSL certificate:
```
    dotnet dev-certs https
```
You may see a message saying “A valid HTTPS certificate is already present”. If so, no problem, you already have a certificate.

## Trusting the HTTPS Developer Certificate

Having created an HTTPS developer certificate the next step is to register the certificate as trusted on your local system.

4. Execute the following command:
```
    dotnet dev-certs https --trust
```
If no certificate was previously trusted then you’ll see a confirmation dialog, and should click the **`Yes`** button to trust the certificate.

![Certificate trust](images/CertificateTrust.png)

If your developer certificate is already trusted you will see a message similar to this:
```
    A valid HTTPS certificate is already present.
```
In this case no further action is needed.

## Install Harmony Core Project Template

The next thing we will do is download and install the Harmony Core project template, which is provided via a NuGet package  [Harmony.Core.ProjectTemplates](https://www.nuget.org/packages/Harmony.Core.ProjectTemplates). 

5. Type the following command to install the Harmony Core project template:
```
    dotnet new -i Harmony.Core.ProjectTemplates
```
6. Next verify that the project template was installed successfully. Type this command:
```
    dotnet new --list
```
You swill see a list of installed project templates, and you should see the Harmony Core template named **`harmonycore`** included in the list:

```
Templates                                         Short Name         Language          Tags
----------------------------------------------------------------------------------------------------------------------------
Console Application                               console            [C#], F#, VB      Common/Console
Class library                                     classlib           [C#], F#, VB      Common/Library
Harmony Core Starter Solution                     harmonycore        Synergy           Solution
Unit Test Project                                 mstest             [C#], F#, VB      Test/MSTest
NUnit 3 Test Project                              nunit              [C#], F#, VB      Test/NUnit
NUnit 3 Test Item                                 nunit-test         [C#], F#, VB      Test/NUnit
xUnit Test Project                                xunit              [C#], F#, VB      Test/xUnit
Razor Page                                        page               [C#]              Web/ASP.NET
MVC ViewImports                                   viewimports        [C#]              Web/ASP.NET
MVC ViewStart                                     viewstart          [C#]              Web/ASP.NET
ASP.NET Core Empty                                web                [C#], F#          Web/Empty
ASP.NET Core Web App (Model-View-Controller)      mvc                [C#], F#          Web/MVC
ASP.NET Core Web App                              razor              [C#]              Web/MVC/Razor Pages
ASP.NET Core with Angular                         angular            [C#]              Web/MVC/SPA
ASP.NET Core with React.js                        react              [C#]              Web/MVC/SPA
ASP.NET Core with React.js and Redux              reactredux         [C#]              Web/MVC/SPA
Razor Class Library                               razorclasslib      [C#]              Web/Razor/Library/Razor Class Library
ASP.NET Core Web API                              webapi             [C#], F#          Web/WebAPI
global.json file                                  globaljson                           Config
NuGet Config                                      nugetconfig                          Config
Web Config                                        webconfig                            Config
Solution File                                     sln                                  Solution
```

The **`harmonycore`** template allows you to create a Visual Studio solution containing various projects that are recommended for getting started with Harmony Core development. Specifically the template provides:

* A solution folder named **`Solution Items`** containing a CodeGen user-defined templates file and a batch file containing the typical CodeGen commands that can be used to generate code to define, configure host, test and document Harmony Core services.

* A solution folder named **`Templates`** containing the Harmony Core CodeGen templates that can be used to automatically generate services based on your repository.

* A repository project named **`Repository`**, containing an empty repository schema file. This is a placeholder for you to add or reference your own repository.

* A .NET Core class library project named **`Services`**. This is where the core ASP.NET Web API and OData environments are defined and configured. Initially the project contains three things:
    * A **`wwwroot`** folder that will contain any static files that are to be served by the web server that exposes the web services that we will build. Initially the folder contains a simple home page that has links to the endpoints exposed by the sample data environment
    * A **`BooksData.dbl`** file that contains a class that exposes an Entity Data Model for a simple sample dataset.
    * A **`Startup`** class containing initialization and configuration code.

* A .NET Standard class library project named **`Services.Controllers`**. As its name suggests, this project is where web service controller classes will be created.

* A .NET Core console application project named **`Services.Host`** which contains a minimal self-hosting program pre-configured configured to host and expose services defined in the Services.Controllers project.

* A .NET Standard class library project named **`Services.Isolated`**. If you need to expose code that needs to be [isolated](Isolating-Code.md) from other instances of the same code then this is where you will define that code.

* A .NET Standard class library project named **`Services.Models`**. This is where the data model and metadata classes will be defined, and is also where the Entity Framework database context class that provides runtime access to data will be defined.

All of these projects have the necessary project and NuGet package references in place and are ready for use.

The **`harmonycore`** template is designed to get you up and running with a suggested configuration for your development environment, but it is only a time saver. You could alse setup the environment manually in Visual Studio by creating and configuring individual projects to meet your exact needs.

## Recommended Chrome Plugin

If you use the Chrome browser there are several Chrome extensions that improve how JSON data is rendered within the browser. This can make testing of GET operations in the browser a much more pleasant experience.

One such extension that we have used and can reccomend is [JSON Viewer](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh).

---

[<Previous Topic](Required-Tools) | [Next Topic>](Repository-Setup)

---