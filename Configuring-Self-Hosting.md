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

## Setting Environment Variables Another Way





These two options cause two things to happen:

1. An additional CodeGen command to be executed to generate a new SelfHost.dbl program:

        codegen -s %FILE_STRUCTURES% -ms ^
                -t ODataSelfHost ODataSelfHostEnvironment ^
                -o %SolutionDir%%HostProject% ^
                -n %HostProject% ^
                    %STDOPTS%

2. The enabling of code within the generated program to create and load the ISAM files each time the host program starts, and delete them again when the program ends.

* Save your changes to regen.bat and then execute the batch file to regenerate the code.

The information in the Output window should now end with:

        Task complete, 1 file generated.

        - SelfHost.dbl

### Examine the Self Host Program

* Edit Services.Host\SelfHost.dbl
  
The mainline of the self-hosting program is not too different to the version initially provided by the project template, but you will notice the addition of two new method calls to initialize the environment before host startup, and clean up before program end.

Notice the code UseStartup<Startup>(). This is a reference to the Startup class that we generated and inspected earlier, so this part of the statement configures the environment according to all of the code in our Startup class, and then calls the .Run() method which starts the server running in a console window. The server will continue running until we manually close it down, at which time the Cleanup method will run.

The Initialize and Cleanup methods are below, they essentially:

1. Ensure that environment variables that are needed to open data files are set.
2. Delete any data files that are already present in the data folder.
3. Create a new set of data files in the data folder

The idea is to ensure that in our development environment the data is reset to a known state each time the self-hosting program runs. This behavior is set by the ENABLE_CREATE_TEST_FILES option that we enabled earlier; if that setting is not present then the data files will not be created and deleted on startup and shutdown, but the default environment will still set logical names to the SampleData folder and assume that all files are present in that location.

### Examine the Self Host Environment Class


## Provide Custom Code to Set Logical Names

```
    import System.Collections.Generic

    namespace Services.Host

        public partial class SelfHostEnvironment
                
            partial static method SetLogicalsCustom, void
                required in logicals, @List<string>
            proc
                data logical, string
                data sts, i4
                foreach logical in logicals
                begin
                    xcall setlog(logical,"D:\HarmonyData",sts)
                end
            endmethod

        endclass

    endnamespace
```

### Start the Self-Host Program

It’s finally time to start our self-hosting program and interact with our own web services:

* Press F5 to start the program.

You should once again see the console window appear with text similar to this:

        Hosting environment: Development
        Content root path: C:\Program Files\dotnet
        Now listening on: http://localhost:8085
        Now listening on: https://localhost:8086
        Application started. Press Ctrl+C to shut down.

* Look in the SampleData folder, you should find that the five ISAM files have been created and loaded with data.

These data files will be deleted again when the hosting program closes.

* Leave the program running.

### Test Basic Functionality in a Browser

To verify that the service is running we can ask it to display information about its available endpoints, which we do by navigating to the root path of the OData service:

* Open a Web browser and navigate to https://localhost:8086/odata

You should once again see a response that includes the hyperlink to the service metadata, and a list of the main entities being exposed.

From this information we can determine that we can go to the URL for any of these endpoints and expect to see a collection (EntitySet) of entities of that type. Let’s give that a try:

* Modify the URL in the browser to https://localhost:8086/odata/Customers and press enter.

You should see the data for a collection of customers returned.

* Modify the URL in the browser to https://localhost:8086/odata/Customers(8)

You should now see the data for the single customer that you selected. You should be able to repeat the same process with the other four endpoints.

* Switch focus back to the self-host program and type `Ctrl + C` (you may need to do it twice) to close the program.

You will notice that the program has been logging the activity that resulted from our calls.
