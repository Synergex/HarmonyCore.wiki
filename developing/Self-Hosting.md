![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Data-Environment) | [Next Topic>](Api-Documentation)

# Self Hosting

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

## Configuring a Self-Hosting Environment

[Back to top](#devpartner-2018-workshop)

The next thing we need to do is provide some additional code into the Services.Host project; adding self-hosting code that knows about our Harmony Core environment that our Services project is exposing.

Again we will be using CodeGen to provide the base environment that we need.

### Generate a new Self-Host Program

63.	In Solution Items edit regen.bat and un-comment the set commands for ENABLE_SELF_HOST_GENERATION and ENABLE_CREATE_TEST_FILES.

These two options cause two things to happen
* An additional CodeGen command to be executed to generate a new SelfHost.dbl program:

        codegen -s %FILE_STRUCTURES% -ms ^
                -t ODataStandAloneSelfHost ^
                -o %SolutionDir%%HostProject% ^
                -n %HostProject% ^
                    %STDOPTS%

* The enabling of code within the generated program to create and load the ISAM files each time the host program starts, and delete them again when the program ends.

64.	Type Ctrl+S to save changes then select Tools > Generate Code.

The information in the Output window should now end with:

        Task complete, 1 file generated.

        - SelfHost.dbl

### Examine the Self Host Program

65.	Edit Services.Host\SelfHost.dbl

The mainline of the self-hosting program is not too different to the version initially provided by the project template, but you will notice the addition of two new method calls to initialize the environment before host startup, and clean up before program end.

Notice the code UseStartup<Startup>(). This is a reference to the Startup class that we generated and inspected earlier, so this part of the statement configures the environment according to all of the code in our Startup class, and then calls the .Run() method which starts the server running in a console window. The server will continue running until we manually close it down, at which time the Cleanup method will run.

The Initialize and Cleanup methods are below, they essentially:

* Ensure that environment variables that are needed to open data files are set.
* Delete any data files that are already present in the data folder.
* Create a new set of data files in the data folder

The idea is to ensure that in our development environment the data is reset to a known state each time the self-hosting program runs. This behavior is set by the ENABLE_CREATE_TEST_FILES option that we enabled earlier; if that setting is not present then the data files will not be created and deleted on startup and shutdown, but the default environment will still set logical names to the SampleData folder and assume that all files are present in that location.

### Start the Self-Host Program

It’s finally time to start our self-hosting program and interact with our own web services:

66.	Press F5 to start the program.

You should once again see the console window appear with text similar to this:

        Hosting environment: Development
        Content root path: C:\Program Files\dotnet
        Now listening on: http://localhost:8085
        Now listening on: https://localhost:8086
        Application started. Press Ctrl+C to shut down.

67.	Look in the SampleData folder, you should find that the five ISAM files have been created and loaded with data.

These data files will be deleted again when the hosting program closes.

68.	Leave the program running.

### Test Basic Functionality in a Browser

To verify that the service is running we can ask it to display information about its available endpoints, which we do by navigating to the root path of the OData service:

69.	Open a Web browser and navigate to https://localhost:8086/odata

You should once again see a response that includes the hyperlink to the service metadata, and a list of the main entities being exposed.

From this information we can determine that we can go to the URL for any of these endpoints and expect to see a collection (EntitySet) of entities of that type. Let’s give that a try:

70.	Modify the URL in the browser to https://localhost:8086/odata/Customers and press enter.

You should see the data for a collection of customers returned.

71.	Modify the URL in the browser to https://localhost:8086/odata/Customers(8)

You should now see the data for the single customer that you selected. You should be able to repeat the same process with the other four endpoints.

72.	Switch focus back to the self-host program and type `Ctrl + C` (you may need to do it twice) to close the program.

You will notice that the program has been logging the activity that resulted from our calls.

---

[<Previous Topic](Data-Environment) | [Next Topic>](Api-Documentation)

---