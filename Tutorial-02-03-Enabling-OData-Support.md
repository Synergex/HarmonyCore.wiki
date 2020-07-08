![Harmony Core Logo](images/logo.png)

# Enabling OData Support

Before you can start really implementing your RESTful API by choosing to add various types of endpoints, etc., you first need to get various pieces of "scaffolding" code in place to support a basic OData environment.

[![VIDEO: Creating a Basic Solution](https://img.youtube.com/vi/l0xJBhOM35Y/0.jpg)](https://youtu.be/l0xJBhOM35Y)

As you probably already know, data-centric Harmony Core OData services rely heavily on the automatic generation of code, and that code generation is based on three things:

* Information about your data structures and files, obtained from your repository.
* Information about how to do certain things, pre-defined in various CodeGen template files.
* Information from the developer about what their goals and objectives are, via logic defined in a batch file.

When designing Harmony Core we defined various options that developers can pick and choose from in order to produce a RESTful web service that meets their needs. Assuming that an appropriate repository is in place, the developer has to provide two types of information:

* Which repository (data) structures are to be exposed by the RESTful web service.
* Which Harmony Core options are to be used.

The developer currently expresses these choices by editing a code generation batch file named `regen.bat`.

Note that we are currently working on a software utility to replace the regen.bat file, but it's not yet ready for prime-time use.

## Selecting the Structure(s) to Include

1. In Solution Explorer, double-click on `Solution Items\regen.bat` to edit the file.

2. Scroll down until you find a section of code that looks like this:

   ```
   rem =========================================================================
   rem Specify the names of the repository structures to generate code from:

   set DATA_STRUCTURES=
   set DATA_ALIASES=%DATA_STRUCTURES%
   set DATA_FILES=%DATA_STRUCTURES%

   set FILE_STRUCTURES=%DATA_STRUCTURES%
   set FILE_ALIASES=%DATA_ALIASES%
   set FILE_FILES=%DATA_FILES%

   ```

This is where you get to specify the names of the repository STRUCTURES associated with the data that you want your RESTful web services to expose.

Notice that the other five environment variables being set here have default values based on the value of the `DATA_STRUCTURES` variable. This is because we are making several assumptions about the state of a "typical" repository, if there is such a thing:

* We're assuming that your data STRUCTURES have meaningful names, in other words, names that make sense to use in the URLs of a RESTful web service. For example, the name CUSTOMERS will probably work reasonably well as it is relatively obvious what the name refers to, whereas CTMMST is not so obvious.

* We're also assuming that each STRUCTURE is assigned to exactly one FILE definition and that the name of that FILE definition is the same as the name of the STRUCTURE.

If these assumptions are correct, as indeed they are for the Harmony Core sample repository, then all you need to do is list the structures that you want to use, separated by spaces, in the `DATA_STRUCTURES` environment variable.

3. Update the value of the `DATA_STRUCTURES` environment variable to specify the names of the five main repository structures in the Harmony Core sample data set, like this:

   ```
   set DATA_STRUCTURES=CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS
   ```

When working with your own repository you may find that you need to specify more information using some of the other environment variables. Just below in the batch file, you will find a brief description relating to the use of each of the other environment variables. 

## Code Generation Options

The code generation batch file defines various options that determine what source files are generated, from which CodeGen templates, and in some cases what code is generated within those files.

4. Scroll down in the batch file until you find a large block of commented out `set` statements that look like this:

   ```
   rem set ENABLE_ODATA_ENVIRONMENT=YES
   rem set ENABLE_SELF_HOST_GENERATION=YES
   rem set ENABLE_CREATE_TEST_FILES=-define ENABLE_CREATE_TEST_FILES
   rem set DO_NOT_SET_FILE_LOGICALS=-define DO_NOT_SET_FILE_LOGICALS
   rem set ENABLE_GET_ALL=-define ENABLE_GET_ALL
   rem set ENABLE_GET_ONE=-define ENABLE_GET_ONE
   rem set ENABLE_POSTMAN_TESTS=YES
   rem set ENABLE_ALTERNATE_KEYS=-define ENABLE_ALTERNATE_KEYS
   rem set ENABLE_COUNT=-define ENABLE_COUNT
   rem set ENABLE_PROPERTY_ENDPOINTS=-define ENABLE_PROPERTY_ENDPOINTS
   rem set ENABLE_SELECT=-define ENABLE_SELECT
   rem set ENABLE_FILTER=-define ENABLE_FILTER
   rem set ENABLE_ORDERBY=-define ENABLE_ORDERBY
   rem set ENABLE_TOP=-define ENABLE_TOP
   rem set ENABLE_SKIP=-define ENABLE_SKIP
   rem set ENABLE_RELATIONS=-define ENABLE_RELATIONS
   rem set ENABLE_RELATIONS_VALIDATION=-define ENABLE_RELATIONS_VALIDATION
   rem set ENABLE_PUT=-define ENABLE_PUT
   rem set ENABLE_POST=-define ENABLE_POST
   rem set ENABLE_PATCH=-define ENABLE_PATCH
   rem set ENABLE_DELETE=-define ENABLE_DELETE
   rem set ENABLE_SPROC=-define ENABLE_SPROC
   rem set ENABLE_ADAPTER_ROUTING=-define ENABLE_ADAPTER_ROUTING
   rem set ENABLE_AUTHENTICATION=-define ENABLE_AUTHENTICATION
   rem set ENABLE_CUSTOM_AUTHENTICATION=-define ENABLE_CUSTOM_AUTHENTICATION
   rem set ENABLE_FIELD_SECURITY=-define ENABLE_FIELD_SECURITY
   rem set ENABLE_SIGNALR=-define ENABLE_SIGNALR
   rem set ENABLE_UNIT_TEST_GENERATION=YES
   rem set ENABLE_CASE_SENSITIVE_URL=-define ENABLE_CASE_SENSITIVE_URL
   rem set ENABLE_CORS=-define ENABLE_CORS
   rem set ENABLE_IIS_SUPPORT=-define ENABLE_IIS_SUPPORT
   rem set ENABLE_OVERLAYS=-f o
   rem set ENABLE_ALTERNATE_FIELD_NAMES=-af
   rem set ENABLE_READ_ONLY_PROPERTIES=-define ENABLE_READ_ONLY_PROPERTIES
   rem set ENABLE_TRADITIONAL_BRIDGE_GENERATION=YES
   rem set ENABLE_XFSERVERPLUS_MIGRATION=YES
   rem set ENABLE_XFSERVERPLUS_MODEL_GENERATION=YES
   rem set ENABLE_BRIDGE_SAMPLE_DISPATCHERS=-define ENABLE_BRIDGE_SAMPLE_DISPATCHERS
   rem set ENABLE_BRIDGE_OPTIONAL_PARAMETERS=YES
   ```

Each of these options is used to enable or disable some feature, or some functionality within the resulting RESTful web service. Each of these options does one of two things:

* Cause additional source files to be generated.
* Cause some change in the content of the files being generated.

## Selecting Options for a Basic OData Environment

The next step is to select the specific options needed to get a basic OData environment up and running.

5. Remove the `rem` comments from the following option:

   ```
   set ENABLE_ODATA_ENVIRONMENT=YES
   ```

## Generating the Initial Code

6. Save your changes to the regen batch file.

7. Use the `Tools > Command Prompt (x64)` menu option to open a Windows command prompt.

8. In the command prompt, type the following commands:

   ```
   cd ..
   regen
   ```

As the regen batch file executes you will see various messages confirming which source files are being generated, like this:

   ```
   codegen -s CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -a CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -fo CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -t ODataModel ODataMetaData -i D:\MyApi\Templates -o D:\MyApi\Services.Models -n Services.Models -e -lf -u D:\MyApi\UserDefinedTokens.tkn -rps D:\MyApi\Repository\bin\Debug\rpsmain.ism D:\MyApi\Repository\bin\Debug\rpstext.ism -r

   Task complete, 10 files generated.

    - Customer.dbl
    - Item.dbl
    - Order.dbl
    - OrderItem.dbl
    - Vendor.dbl
    - CustomerMetaData.dbl
    - ItemMetaData.dbl
    - OrderMetaData.dbl
    - OrderItemMetaData.dbl
    - VendorMetaData.dbl

   codegen -s CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -a CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -fo CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -t ODataController -i D:\MyApi\Templates -o D:\MyApi\Services.Controllers -n Services.Controllers -e -lf -u D:\MyApi\UserDefinedTokens.tkn -rps D:\MyApi\Repository\bin\Debug\rpsmain.ism D:\MyApi\Repository\bin\Debug\rpstext.ism -r

   Task complete, 5 files generated.

    - CustomersController.dbl
    - ItemsController.dbl
    - OrdersController.dbl
    - OrderItemsController.dbl
    - VendorsController.dbl

   codegen -s CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -ms -a CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -fo CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -t ODataDbContext -i D:\MyApi\Templates -o D:\MyApi\Services.Models -n Services.Models -e -lf -u D:\MyApi\UserDefinedTokens.tkn -rps D:\MyApi\Repository\bin\Debug\rpsmain.ism D:\MyApi\Repository\bin\Debug\rpstext.ism -r

   Task complete, 1 file generated.

    - DbContext.dbl

   codegen -s CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -ms -a CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -fo CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -t ODataEdmBuilder ODataStartup -i D:\MyApi\Templates -o D:\MyApi\Services -n Services -ut CONTROLLERS_NAMESPACE=Services.Controllers MODELS_NAMESPACE=Services.Models -e -lf -u D:\MyApi\UserDefinedTokens.tkn -rps D:\MyApi\Repository\bin\Debug\rpsmain.ism D:\MyApi\Repository\bin\Debug\rpstext.ism -r

   Task complete, 2 files generated.

    - EdmBuilder.dbl
    - Startup.dbl

   DONE!
   ```
If you inspect the output closely you will see that a total of 18 source files were generated into three different locations:

```
Services
Services.Controllers
Services.Models
```
## What Code was Generated

The CodeGen commands that were just executed by the regen batch file generated the following source files:

### In the Services.Models Project Folder

Model classes. Classes that are used to "wrap" an instance of a Synergy record in an OO way. One model class is produced for each of the repository structures selected for processing.

* Customer.dbl
* Item.dbl
* Order.dbl
* OrderItem.dbl
* Vendor.dbl

Metadata classes. Classes that provide additional information about the model classes, as well as things like keys and relationships, to the Harmony Core environment. One metadata class is produced for each of the repository structures selected for processing.

* CustomerMetaData.dbl
* ItemMetaData.dbl
* OrderMetaData.dbl
* OrderItemMetaData.dbl
* VendorMetaData.dbl

DB Context class. A class that represents the available data, and is used by code elsewhere in the service to access data at runtime.

* DbContext.dbl

### In the Services.Controllers Project Folder

Controller classes. Web service controllers that expose web service endpoints to consumers of the service. Initially these controllers don't have any functionality because no endpoint types have been selected yet. One controller class is produced for each of the repository structures selected for processing.

* CustomersController.dbl
* ItemsController.dbl
* OrdersController.dbl
* OrderItemsController.dbl
* VendorsController.dbl

### In the Services Project Folder

EDM Builder class. A class that builds an `Entity Data Model` for use by the Synergy EF Core provider that is used to access the data.
* EdmBuilder.dbl

Startup class. A class that contains code to configure the ASP.NET, OData and EF Core environments at service startup.
* Startup.dbl

## Adding the Code to the Visual Studio Projects

The next step is to add the new source files that were just generated to the various Visual Studio projects:

9. Right-click on the `Services` project and select `Add > Existing Item`, then select the two source files (`EdmBuilder.dbl and Startup.dbl`) and click the `Add` button.

10. Repeat the process for the Services.Controllers project, adding five new source files the names of which all end with `Controller.dbl`.

11. Repeat the process for the Services.Models project, adding eleven new source files, all of the .dbl files except AppSettings.dbl which was already in the project.

It would be a good idea to take a few minutes to review and start to become familiar with some of the code that was just added.

## Building the Service

You don't have a fully working solution yet, but to check that things are in good shape you can attempt to build the service.

12. From the menu, select `Build > Rebuild Solution`.

13. Check the Output window, where you should see something like this:

    ```
    1>------ Rebuild All started: Project: Repository, Configuration: Debug Any CPU ------
    2>------ Rebuild All started: Project: Services.Models, Configuration: Debug Any CPU ------
    3>------ Rebuild All started: Project: Services.Controllers, Configuration: Debug Any CPU ------
    4>------ Rebuild All started: Project: Services.Isolated, Configuration: Debug Any CPU ------
    5>------ Rebuild All started: Project: Services, Configuration: Debug Any CPU ------
    6>------ Rebuild All started: Project: Services.Host, Configuration: Debug Any CPU ------
    6>	bin\Debug\netcoreapp3.1\(0,0): Error DBL-F-NULPR: %DBL-F-NULPR, No primary files specified
    6>Done building project "Services.Host.synproj" -- FAILED.
    StopBuild: Build canceled because project Services.Host failed to build.
    Build has been canceled.
    ```

All of the code that was just generated should compile, but the Services.Host project will currently fail. The reason for the failure is that the project does not currently contain any self-hosting code.

***
> Next topic: [Configuring Self Hosting](Tutorial-02-04-Configuring-Self-Hosting)
***
