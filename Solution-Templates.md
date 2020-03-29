![Harmony Core Logo](images/logo.png)

# Solution Templates

To make it easy to get started with Harmony Core development we provide several solution templates, each of which can be used to create a pre-configured development environment, each of which contains a Visual Studio solution and several projects.

## Installing the Templates

The templates are distributed via a special type of NuGet package called [Harmony.Core.ProjectTemplates](https://www.nuget.org/packages/Harmony.Core.ProjectTemplates). You can download and install the templates by executing the following command:

```
dotnet new -i Harmony.Core.ProjectTemplates
```

You can verify that the templates have been installed by typing:

```
dotnet new --list
```
This command displays a list of all of the templates that are installed in your environment, and you should see at least three Synergy templates listed:

```
Templates                        Short Name     Language    Tags
---------------------------------------------------------------------
Synergy EF Provider Solution     efprovider     Synergy     Solution
Harmony Core Starter Solution    harmonycore    Synergy     Solution
Harmony Core Demo Solution       harmonydemo    Synergy     Solution
```
## The "harmonycore" Template

This is the main solution template that most developers will use when first starting out to develop a new Harmony Core service. It provides a pre-configured set of projects, with all of the required NuGet package references in place for, but does not contain any pre-generated source code.

Specifically, the `harmonycore` template provides:

* A solution folder named `Solution Items` containing a CodeGen user-defined templates file and a batch file containing the typical CodeGen commands that can be used to generate code to define, configure host, test and document Harmony Core services.

* A solution folder named `Templates` containing the Harmony Core CodeGen templates that can be used to automatically generate services based on your repository.

* A repository project named `Repository`, containing an empty repository schema file. This is a placeholder for you to add or reference your own repository.

* A .NET Core class library project named `Services`. This is where the core ASP.NET Web API and OData environments are defined and configured. Initially the project contains three things:
    * A `wwwroot` folder that will contain any static files that are to be served by the web server that exposes the web services that we will build. Initially the folder contains a simple home page that has links to the endpoints exposed by the sample data environment
    * A `BooksData.dbl` file that contains a class that exposes an Entity Data Model for a simple sample dataset.
    * A `Startup` class containing initialization and configuration code.

* A .NET Standard class library project named `Services.Controllers`. As its name suggests, this project is where web service controller classes will be created.

* A .NET Core console application project named `Services.Host` which contains a minimal self-hosting program pre-configured configured to host and expose services defined in the Services.Controllers project.

* A .NET Standard class library project named `Services.Isolated`. If you need to expose code that needs to be [isolated](Isolating-Code.md) from other instances of the same code then this is where you will define that code.

* A .NET Standard class library project named `Services.Models`. This is where the data model and metadata classes will be defined, and is also where the Entity Framework database context class that provides runtime access to data will be defined.

All of these projects have the necessary project and NuGet package references in place and are ready for use.

The `harmonycore` template is designed to get you up and running with a suggested configuration for your development environment, but it is only a time saver. You could also setup the environment manually in Visual Studio by creating and configuring individual projects to meet your exact needs.

The environment that is created does include a repository schema that defined the data structured used in the Harmony Core sample environment, and also contains sequential data and XDL files (in the SampleData folder) so that you can start to build up a service using the sample environment if required.

## The "harmonydemo" Template


## The "efprovider" Template

## Creating a New Solution

To Create a new development solution, first decide which template you wish to use, then use a command like this:

```
dotnet new <templateName> -o <folderName> -n <solutionName>
```
For example to create a new solution named `MyWebServicesAPI` using the `harmonycore` template you might use a command like this:
```
dotnet new harmonycore -o MyWebServicesAPI -n MyWebServicesAPI
```
If you do not use the `-o <folderName>` option to specify the name of a new folder to be created then the solution will be created in the current folder.

If you do not use the `-n <solutionName>` option to specify a name for the new solution then the solution will default to the name of the containing folder.

## Removing the Templates

The Harmony Core solution templates can be removed from your system with the following command:

```
dotnet new -u Harmony.Core.ProjectTemplates
```