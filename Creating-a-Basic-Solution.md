![Harmony Core Logo](images/logo.png)

# Creating a Basic Solution

Using the [harmonycore](Solution-Templates#the-harmonycore-template) template is a quick way to create a basic development environment for a custom Harmony Core service that you can easily customize to meet your exact needs.

## Creating the New Solution

In the following steps, you will create a new development solution from the `harmonycore` template. The template provides the overall solution and project infrastructure is needed to create a custom Harmony Core service, and has all of the project and Nuget package references that you might need already in place, but the regen batch file is in pristine state, and the solution does not contain any pre-generated code. When using this template you are responsible for specifying the data structures and features that your service will have.

To create a new solution:

1. Make sure the template is installed on your machine, and that you have the latest version available:

```
dotnet new -i Harmony.Core.ProjectTemplates
```

2. Open a Windows command prompt and move to the location where you would like the solution to be created. In the next step, a subfolder will be created in this location, and files and folders for the new solution will be added to that subfolder.

3. Enter a command like the one below to create a new solution. Specifying the `-o <folderName>` option allows you to create a new subfolder for the solution, otherwise the solution will be created in the current folder. By default, the name of the new solution will be based on the name of the containing folder, but you can specify the `-n <solutionName>` option to provide a custom name for the solution.

```
dotnet new harmonycore [-o <folderName>] [-n <solutionName>]
```

You should see various messages scroll by as the solution is created. Here is an example of the output when creating a new solution in a sub folder named MyApi:

```
D:\> dotnet new harmonycore -o MyApi
The template "Harmony Core Starter Solution" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on MyApi\MyApi.sln...
  Restore completed in 458.49 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 458.49 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 458.49 ms for D:\MyApi\Services.Host\Services.Host.synproj.
  Restore completed in 458.48 ms for D:\MyApi\Services\Services.synproj.
  Restore completed in 458.49 ms for D:\MyApi\Services.Models\Services.Models.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Repository/Repository.synproj...
  Nothing to do. None of the projects specified contain packages to restore.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services/Services.synproj...
  Restore completed in 32.96 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 32.99 ms for D:\MyApi\Services\Services.synproj.
  Restore completed in 32.94 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 32.93 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Controllers/Services.Controllers.synproj...
  Restore completed in 29.27 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 29.24 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Host/Services.Host.synproj...
  Restore completed in 28.72 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 28.72 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 28.74 ms for D:\MyApi\Services\Services.synproj.
  Restore completed in 28.72 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 37.26 ms for D:\MyApi\Services.Host\Services.Host.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Isolated/Services.Isolated.synproj...
  Restore completed in 27.17 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 27.2 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 27.17 ms for D:\MyApi\Services.Models\Services.Models.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Models/Services.Models.synproj...
  Restore completed in 25.96 ms for D:\MyApi\Services.Models\Services.Models.synproj.

Restore succeeded.

D:\>
```

## Opening the Solution in Visual Studio

Having used the `dotnet` command-line tool to create your new development solution,  you can now work in Visual Studio from this point on. Although Visual Studio 2017 is theoretically supported, we find that .NET Core development in Visual Studio 2017 is not in great shape, and Microsoft are putting all of their resources on Visual Studio 2019, which we strongly recommend using.

Start Visual Studio and use the `Open a Project or Solution` option to open the new solution, then go to Solution Explorer. If you can't see Explorer, select `View -> Solution Explorer` from the menu. If the contents of the Solution Explorer are expanded, start by clicking the `Collapse All` button. Having done so you should see something like this:

![Harmony Core Logo](images/DemoTemplateProjects.png)

## Providing Your Repository Schema


## Configuring The Regen Batch File

One of the advantages when using the `harmonycore` template as the starting point for Harmony Core development is that code generation is built into the solution. Code generation uses repository definitions to create the OData and Entity Framework classes needed to expose your data via OData web services. 

1. In Solution Explorer, expand the `Solution Items` folder and double-click regen.bat, which opens it in the Visual Studio editor.

2. Find the code that sets the `DATA_STRUCTURES` environment variable. Notice that this setting lists all the repository structures for the sample data (which is described in [Understanding the Sample Data and Repository](#understanding-the-sample-data-and-repository) below). 

Before you can generate code the names of the repository structures for the data you want to be exposed must be listed in the DATA_STRUCTURES environment variable. For the sample data and repository, this is already configured, so don’t change this setting.

Pick options
ODATA
SELF HOST
CREATE DATA
API VERSIONING
NO ENDPOINTS!!!!

3. Close and save the regen batch file. 

## Generating Initial Code

4. With the solution open in Visual Studio, select **Tools > Command Prompt** from the Visual Studio menu, and at the command prompt navigate to the solution directory (e.g., "cd ..").

5. Move up to the solution folder, then execute the regen.bat file, like this:
    ```
    cd ..
    regen.bat
    ````

You should see messages as the code generation process completes, and if all is well the final message should say "DONE".

The following files are generated:
- DbContext.dbl, which has an entity framework `DbContext` class, is generated to the Services.Models folder.
- EdmBuilder.dbl, which has an entity framework `EdmBuilder` class, is generated to the Services folder.
- Startup.dbl, which has a `Startup` class, is generated to the Services folder.

## Adding Generated Code to Projects


## Building the Solution


## Running Your Service For the First Time

In the Visual Studio Solution Explorer, right-click the Services.Host project and select **Set as StartUp Project**. This ensures that the correct project will start when you run or debug your solution from Visual Studio.

Start the application

You should see output that ends with something like the following.

```
  API documentation is available at https://localhost:8086/api-docs
  Hosting environment: Development
  Content root path: D:\MyWebServices\Services.Host\bin\Debug\netcoreapp2.1\
  Now listening on: http://localhost:8085
  Now listening on: https://localhost:8086
  Application started. Press Ctrl+C to shut down.
```

Visiting Your Services Home Page

To view the home page for the web service, use a browser to navigate to https://localhost:8086.

## Testing GET Operations in a Browser

There are no operations to test yet, just service info and metadata.

## Stopping The Service

Stop the server application by switching focus to the command prompt and pressing Ctrl + C.
