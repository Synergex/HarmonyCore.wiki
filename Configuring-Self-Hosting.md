![Harmony Core Logo](images/logo.png)

# Configuring Self Hosting

Soon after generating the first endpoints in your service, you will need to generate a self-hosting environment to allow you to run and test your service.

The term self-hosting refers to the fact that in .NET Core environments, web applications are typically hosted within a custom application that you will also write. In most cases, this will be a simple console application. Even if you ultimately plan to host your services in a web server such as Internet Information Server (IIS), you will still need to generate a self-hosting application, and that application will in-turn be hosted and managed by IIS.

The Harmony Core [solution templates](Solution-Templates) already provide a project for creating a self-hosting console application, the project is called Services.Host, but by default, it doesn't contain any code. This is because the code that will be needed in the self-hosting application will depend on the types of endpoints and other options that you select by configuring the various options in the regen batch file. Several options cause additional code to be generated into the self-hosting program.

## Generating a Self-Hosting Program

To generate the required self-hosting code into the `Services.Host` project you must enable the `ENABLE_SELF_HOST_GENERATION` option in the regen batch file by removing the rem comment from the beginning of the line, like this:

```
  set ENABLE_SELF_HOST_GENERATION=YES
```

Enabling this option causes two new source files to be generated into the Services.Host folder the next time the regen batch file is executed:

```
  SelfHost.dbl
  SelfHostEnvironment.dbl
```

Note that these new source files are not automatically added to the Visual Studio Services.Host project, so you must do that manually.

## Generating Harmony Core Sample Data

In addition to generating a self-hosting application, if you are working with the Harmony Core sample data you can generate additional code that causes the sample data files to be created and loaded each time your server application starts, and deleted again when your server application stops. Using this mechanism means that you will have consistent test data each time you start the service, which can be especially important if you incorporate any type of unit testing within your development environment.

This functionality is unlocked by enabling the `ENABLE_CREATE_TEST_FILES` option in regen batch file, like this:

```
  set ENABLE_CREATE_TEST_FILES=-define ENABLE_CREATE_TEST_FILES
```

**IMPORTANT:** Do not enable this option unless you are working with **SAMPLE DATA** and wish to create and delete your data files each time your services start and stop. If you enable this option in a production environment it will **CAUSE YOUR DATA FILES TO BE DELETED!**

## Generating Custom Sample Data

It is possible to use the auto-create / auto-delete mechanism to create your own data files as the service starts and ends. To do this you must:

1. Provide a sequential file containing the data to be loaded. The file must be in the same location and have the same file name as the actual data file, but with a `.txt` file extension.
2. Provide an XDL file for the data file, again in the same location, with the same name, but with a file extension of `.xdl`.

## Setting Logical Names for Data File Access

By default, the generated self-hosting code detects any logical names that are used to access your data files, based on the file specifications present in your repository, and sets those logical names to point to the included `SampleData` folder each time your service starts. This means that the easiest way to get up and running with your own data is to drop a copy of your data files into the `SampleData` folder.

In most cases, however, you are likely to want to access your data files from their current location in your environment. To do so you will need to do two things:

1. Prevent the self-hosting code from setting environment variables during service startup.
2. Provide appropriate values for the environment variables another way.

## Preventing Startup from Setting Environment Variables

You can prevent the startup code setting data access environment variables to point to the SampleData folder by enabling the `DO_NOT_SET_FILE_LOGICALS` option in regen batch file, like this:

```
  set DO_NOT_SET_FILE_LOGICALS=-define DO_NOT_SET_FILE_LOGICALS
```

## Customizing Environment Variables

If you suppress the automatic setting of environment variables then you will need to ensure that your services are able to access your data files, by causing those environment variables to be set some other way. Exactly how to do this depends on your exact requirements. You will find several options by reviewing:

* [Setting Environment Variables](Setting-Environment-Variables)
* [Runtime File Specs](Runtime-File-Specs)
* [Multi-tenancy](Multi-Tenancy)

## Understanding the SelfHost Program

## Understanding the SelfHostEnvironment Class

## Starting the Self-Host Program

### Starting the Self-Host Program From Visual Studio 

You should see a console window appear with text similar to this:

```
  Hosting environment: Development
  Content root path: C:\Program Files\dotnet
  Now listening on: http://localhost:8085
  Now listening on: https://localhost:8086
  Application started. Press Ctrl+C to shut down.
```

Look in the SampleData folder, you should find that the five ISAM files have been created and loaded with data. These data files will be deleted again when the hosting program closes.

### Starting the Self-Host Program From the Command Line 

## Stopping the Self-Host Program

### Stopping the Self-Host Program From Visual Studio 

Look in the SampleData folder, you should find that the five ISAM files have been deleted.

### Stopping the Self-Host Program From the Command Line 

Switch focus back to the self-host program, then type `Ctrl + C` to close the program.

***
If you are working the **Creating a Basic Solution** tutorial, continue with [Entity Collection Endpoints](Entity-Collection-Endpoints)
***