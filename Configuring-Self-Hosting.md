![Harmony Core Logo](images/logo.png)

# Configuring Self Hosting

In order to be able to run an instance of your service, you will need to generate a "self-hosting" application.

The term self-hosting refers to the fact that in .NET Core environments, web applications are typically hosted within a custom application that you will also write. In most cases, this will be a simple console application. Even if you ultimately plan to host your services in a web server such as Internet Information Server (IIS), you will still need to generate a self-hosting application, and that application will in-turn be hosted and managed by IIS.

Of course, you are not expected to implement the functionality of a web server yourself, that functionality is provided by the ASP.NET Core environment in the form of a web server called [Kestrel](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel). You simply write an application that uses Kestrel to host an instance of your web site and/or services.

The Harmony Core [solution templates](Solution-Templates) already provide a project for creating a self-hosting console application, the project is called Services.Host, but by default, it doesn't contain any code. This is because the code that will be needed in the self-hosting application will depend on the types of endpoints and other options that you select by configuring the various options in the regen batch file. Several options cause additional code to be generated into the self-hosting program.

## Generating a Self-Hosting Program

To generate the required self-hosting code into the `Services.Host` project you must enable the `ENABLE_SELF_HOST_GENERATION` option in the regen batch file by removing the rem comment from the beginning of the line, like this:

```
set ENABLE_SELF_HOST_GENERATION=YES
```

## Generating Harmony Core Sample Data

In addition to generating a self-hosting application, if you are working with the Harmony Core sample data you can generate additional code that causes the sample data files to be created and loaded each time your server application starts, and deleted again when your server application stops. Using this mechanism means that you will have consistent test data each time you start the service, which can be especially important if you incorporate any type of unit testing within your development environment.

This functionality is unlocked by enabling the `ENABLE_CREATE_TEST_FILES` option in regen batch file, like this:

```
set ENABLE_CREATE_TEST_FILES=-define ENABLE_CREATE_TEST_FILES
```

**IMPORTANT:** Do not enable this option unless you are working with **SAMPLE DATA** and wish to create and delete your data files each time your services start and stop. If you enable this option in a production environment it will **CAUSE YOUR DATA FILES TO BE DELETED!**

## Generating Custom Sample Data

> Skip this section if you are working through the **Creating a Basic Solution** tutorial.

If you are working with your own repository and data files then it is still possible to use the auto-create / auto-delete mechanism to create your own data files as the service starts and ends. To do this you must:

1. Provide a sequential file containing the data to be loaded. The file must be in the same location and have the same file name as the actual data file, but with a `.txt` file extension.
2. Provide an XDL file for the data file, again in the same location, with the same name, but with a file extension of `.xdl`.

## Setting Logical Names for Data File Access

> Skip this section if you are working through the **Creating a Basic Solution** tutorial.

By default, the generated self-hosting code detects any logical names that are used to access your data files, based on the file specifications present in your repository, and sets those logical names to point to the included `SampleData` folder each time your service starts. This means that the easiest way to get up and running with your own data is to drop a copy of your data files into the `SampleData` folder.

In most cases, however, you are likely to want to access your data files from their current location in your environment. To do so you will need to do two things:

1. Prevent the self-hosting code from setting environment variables during service startup.
2. Provide appropriate values for the environment variables another way.

## Preventing Startup from Setting Environment Variables

> Skip this section if you are working through the **Creating a Basic Solution** tutorial.

You can prevent the startup code setting data access environment variables to point to the SampleData folder by enabling the `DO_NOT_SET_FILE_LOGICALS` option in regen batch file, like this:

```
  set DO_NOT_SET_FILE_LOGICALS=-define DO_NOT_SET_FILE_LOGICALS
```

## Customizing Environment Variables

> Skip this section if you are working through the **Creating a Basic Solution** tutorial.

If you suppress the automatic setting of environment variables then you will need to ensure that your services are able to access your data files, by causing those environment variables to be set some other way. Exactly how to do this depends on your exact requirements. You will find several options by reviewing:

* [Setting Environment Variables](Setting-Environment-Variables)
* [Runtime File Specs](Runtime-File-Specs)
* [Multi-tenancy](Multi-Tenancy)

## Generating the Updated Code

Make sure that you have saved your changes to the regen batch file, then use the `Tools > Command Prompt (x64)` menu option to open a Windows command prompt. In the command prompt, type the following commands:

```
cd ..
regen
```
As the regen batch file executes you will see various messages confirming which source files are being generated. Look for the word `DONE` to indicate that all code generation tasks completed successfully.

## Which Additional Files were Generated

Having enabled the 'ENABLE_SELF_HOST_GENERATION' option, two additional source files will have been generated into the Services.Host folder:

```
Services.Host\SelfHost.dbl
Services.Host\SelfHostEnvironment.dbl
```
## Adding the Code to the Visual Studio Projects

The next step is to add the new source files that were just generated to the Visual Studio project:

1. Right-click on the `Services.Host` project and select `Add > Existing Item`
2. Select the two new source files and click the `Add` button.

## Building the Code

The entire solution should now be in a buildable and runnable (although there are no endpoints yet) state. To build the project, select `Build > Rebuild Solution` from the Visual Studio menu. Check the `Output` window, you should see something like this:

```
1>------ Rebuild All started: Project: Repository, Configuration: Debug Any CPU ------
2>------ Rebuild All started: Project: Services.Models, Configuration: Debug Any CPU ------
3>------ Rebuild All started: Project: Services.Controllers, Configuration: Debug Any CPU ------
4>------ Rebuild All started: Project: Services.Isolated, Configuration: Debug Any CPU ------
5>------ Rebuild All started: Project: Services, Configuration: Debug Any CPU ------
6>------ Rebuild All started: Project: Services.Host, Configuration: Debug Any CPU ------
========== Rebuild All: 6 succeeded, 0 failed, 0 skipped ==========
```

## Running the Code

In Visual Studio, press `F5` (start debugging) to start the self-hosting application. You should see a console window appear with text similar to this:

```
Hosting environment: Development
Content root path: D:\MyApi\Services.Host\bin\Debug\netcoreapp3.1\
Now listening on: http://localhost:8085
Now listening on: https://localhost:8086
Application started. Press Ctrl+C to shut down.
```
Look in the SampleData folder, you should find that the five ISAM files have been created and loaded with data. These data files will be deleted again when the hosting program closes.

## Interacting with the Service

Your web service currently has very limited functionality, because you have not yet enabled the options to create any data-centric endpoints. But there is SOME functionality present. All OData services provide two things:

1. An OData Service Document that lists the OData entities that the service knows about.
2. An OData Metadata document that defines the operations and data types exposed by the service.
3. A starter page for API documentation based on Swagger UI, although your service currently has no endpoints to document!

## Viewing the Service Home Page

Solutions based on the `harmonycore` template include a static HTML home page that includes links to both of these resources.

Use a web browser to open the URL https://localhost:8086. You should see a very the service home page, that looks like this:

![Harmony Core Logo](images/HomePageBasic.png)

## Viewing the OData Service Document

Click on the [OData Service Document](https://localhost:8086/odata) link and you should see something like this:

![Harmony Core Logo](images/ODataEndpoints.png)

This document lists the data types that the service knows about; but we haven't yet implemented any operations for any of those types, so the information is not currently useful to us.

## Viewing the OData Metadata Document

Click on the [OData Metadata Document](https://localhost:8086/odata/$metadata) link and you should see something like this:

![Harmony Core Logo](images/ODataMetaData.png)

This XML document currently defines the data types that are going to be exposed by the service, but again, there is not yet any information about service endpoints because none have been created yet.

## Viewing the API Documentation

Click on the [API Documentation](https://localhost:8086/api-docs) link and you should see something like this:

![Base API Documentation](images/ApiDocsNoEndpoints.png)

Notice the text **No operations defined in spec!** This is because the API documentation for Harmony Core services is generated at runtime based on the web service endpoints exposed by the service, and your service does not currently expose any endpoints.

## Stopping the Self-Host Program

To stop the self-hosting program, either type `Shift + F5` (stop debugging) in Visual Studio, or focus the console window and type `Ctrl + C`.

Look in the SampleData folder, you should find that the five ISAM files have been deleted.

If you prefer you can also stop the self-hosting program directly from the console application by setting focus to that window and then typing `Ctrl + C` to close the program.

***
> Next topic: [Entity Collection Endpoints](Entity-Collection-Endpoints)
***