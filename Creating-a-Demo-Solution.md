![Harmony Core Logo](images/logo.png)

# Creating a Demo Solution

Using the [harmonydemo template](Solution-Templates#the-harmonydemo-template) is a quick way to create a fully configured and working Harmony Core development environment, and is a great way for a new Harmony Core developer to become familiar with how Harmony Core works. You can also use the resulting solution as the starting point for your own Harmony Core development, as it is easy to remove the code that is generated for the Harmony Core sample environment and start generating code for your own data structures and business logic instead. 

## Creating the New Solution

In the following steps, we’ll create a solution from the `harmonydemo` template, which provides everything you need (projects, references, sample code, and data, etc.) to get a simple web service up and running in a few easy steps. 

To create a new solution:

1. Make sure the template is installed on your machine, and that you have the latest version available:

```
dotnet new -i Harmony.Core.ProjectTemplates
```

2. Open a Windows command prompt and move to the location where you would like the solution to be created. In the next step, a subfolder will be created in this location, and files and folders for the new solution will be added to that subfolder.

3. Enter a command like the one below to create a new solution. Specifying the `-o <folderName>` option allows you to create a new subfolder for the solution, otherwise the solution will be created in the current folder. By default, the name of the new solution will be based on the name of the containing folder, but you can specify the `-n <solutionName>` option to provide a custom name for the solution.

```
dotnet new harmonydemo [-o <folderName>] [-n <solutionName>]
```

You should see various messages scroll by as the solution is created. Here is an example of the output when creating a new solution in a sub-folder named MyApi:

```
D:\> dotnet new harmonydemo -o MyApi
The template "Harmony Core Demo Solution" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on MyApi\MyApi.sln...
D:\MyApi\TraditionalBridge\TraditionalBridge.synproj : warning NU1503: Skipping restore for project 'D:\MyApi\TraditionalBridge\TraditionalBridge.synproj'. The project file may be invalid or missing targets required for restore. [D:\MyApi\MyApi.sln]
  Restore completed in 487.16 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 487.08 ms for D:\MyApi\Services\Services.synproj.
  Restore completed in 487.08 ms for D:\MyApi\Services.Host\Services.Host.synproj.
  Restore completed in 487.13 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 487.08 ms for D:\MyApi\Services.Models\Services.Models.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Repository/Repository.synproj...
  Nothing to do. None of the projects specified contain packages to restore.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services/Services.synproj...
  Restore completed in 33.58 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 33.61 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 33.58 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 33.68 ms for D:\MyApi\Services\Services.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Controllers/Services.Controllers.synproj...
  Restore completed in 32.91 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 32.91 ms for D:\MyApi\Services.Models\Services.Models.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Host/Services.Host.synproj...
  Restore completed in 27.57 ms for D:\MyApi\Services\Services.synproj.
  Restore completed in 28.28 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 28.29 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 27.58 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 30.45 ms for D:\MyApi\Services.Host\Services.Host.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Isolated/Services.Isolated.synproj...
  Restore completed in 28.43 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 28.65 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 28.65 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\Services.Models/Services.Models.synproj...
  Restore completed in 26.78 ms for D:\MyApi\Services.Models\Services.Models.synproj.

Restore succeeded.
Running 'dotnet restore' on MyApi\TraditionalBridge/TraditionalBridge.synproj...

Restore succeeded.


D:\>
```

You may notice an NU1503 warning early in the output:

```
Running 'dotnet restore' on MyApi\MyApi.sln...
D:\MyApi\TraditionalBridge\TraditionalBridge.synproj : warning NU1503: Skipping restore for project 'D:\MyApi\TraditionalBridge\TraditionalBridge.synproj'. The project file may be invalid or missing targets required for restore. [D:\MyApi\MyApi.sln]
```

This warning is produced because the new solution includes a Traditional Synergy ELB project. When a .NET Core solution is created, Microsofts tooling performs a NuGet package restore on each project in the solution to download and required dependencies. But doing a NuGet restore on a Traditional Synergy project isn't valid, hence the warning message, which can be ignored.

## Build and Run the Web Service

Once you’ve created a solution from the `harmonydemo` template, you can use .NET Core command-line tools (included in the .NET Core SDK) to build the solution and run the resulting Harmony Core web service.

To build and run the simple web service, open a command prompt, make sure you are in the same folder as the new solution that was just created, then set the environment variable `SolutionDir` to point to that location, ensuring that the path specified ends with a trailing backslash character:

```
cd <solutionFolder>
set SolutionDir = %CD%\
```

Then move into the Services.Host directory, which contains the project that defines the self-hosting program. From here you can build the solution, like this:

```
cd Services.Host
dotnet build
```

As the project builds, you will see various messages, like this:

```
D:\MyApi\Services.Host> dotnet build
Microsoft (R) Build Engine version 16.5.0+d4cbfca49 for .NET Core
Copyright (C) Microsoft Corporation. All rights reserved.

  Restore completed in 29.4 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 29.36 ms for D:\MyApi\Services\Services.synproj.
  Restore completed in 29.36 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 29.34 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 31.99 ms for D:\MyApi\Services.Host\Services.Host.synproj.
  Restore completed in 28.51 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 28.46 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 28.46 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 29.08 ms for D:\MyApi\Services.Host\Services.Host.synproj.
  Restore completed in 28.49 ms for D:\MyApi\Services\Services.synproj.
  Repository ->
  Restore completed in 5.79 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 5.79 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 35.05 ms for D:\MyApi\Services\Services.synproj.
  Restore completed in 34.68 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 34.71 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 35.94 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 31.8 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 31.15 ms for D:\MyApi\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 31.16 ms for D:\MyApi\Services.Models\Services.Models.synproj.
  Restore completed in 31.15 ms for D:\MyApi\Services.Controllers\Services.Controllers.synproj.
  Services.Models -> D:\MyApi\Services.Models\bin\Debug\netcoreapp3.1\Services.Models.dll
  Services.Controllers -> D:\MyApi\Services.Controllers\bin\Debug\netcoreapp3.1\Services.Controllers.dll
  Services.Isolated -> D:\MyApi\Services.Isolated\bin\Debug\netcoreapp3.1\Services.Isolated.dll
  Services -> D:\MyApi\Services\bin\Debug\netcoreapp3.1\Services.dll
  Services.Host -> D:\MyApi\Services.Host\bin\Debug\netcoreapp3.1\Services.Host.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:19.16

D:\MyApi\Services.Host>
```

If you see a “Build succeeded” message near to the end of the output, your Harmony Core application is ready to run.

Now you can start the self-hosting program by entering the following command:

```
dotnet run
```

As the self-hosting program starts you should see output similar to this:

```
API documentation is available at https://localhost:8086/api-docs
Hosting environment: Development
Content root path: D:\MyApi\Services.Host\bin\Debug\netcoreapp3.1\
Now listening on: http://localhost:8085
Now listening on: https://localhost:8086
Application started. Press Ctrl+C to shut down.
```

## Testing the Web Service

If you read the output from the hosting program you will notice that part of the information is the URL that your web service is listening at. By default this will be:

```
https://localhost:8086.
```

Open a web browser and navigate to that URL; you should see the default home page for the Harmony Core demo service. This is simply a static HTML page that contains various links to various things exposed by the service. 

Try out some of the links on the page. For example, if you click on the [Single customer](https://localhost:8086/odata/v1/Customers(1)) link you should see a response that looks something like this:

```
    // 20191212142744
    // https://localhost:8086/odata/v1/Customers(1)

    {
      "@odata.context": "https://localhost:8086/odata/v1/$metadata#Customers/$entity",
      "@odata.etag": "W/\"YmluYXJ5J0FDQUFBQUFBNHhsU3FRPT0n\"",
      "CustomerNumber": 1,
      "Name": "San Pablo Nursery",
      "Street": "1324 San Pablo Dam Road",
      "City": "San Pablo",
      "State": "CA",
      "ZipCode": 94806,
      "Contact": "Karen Graham",
      "Phone": "(555) 912-2341",
      "Fax": "(555) 912-2342",
      "FavoriteItem": 13,
      "PaymentTermsCode": "01",
      "TaxId": 559244251,
      "CreditLimit": 2000.00,
      "GlobalRFA": "ACAAAAAA4xlSqQ=="
    }
```

This confirms that the web service is working.

If the data looks more like this:

```
{"@odata.context":"https://localhost:8086/odata/v1/$metadata#Customers/$entity","@odata.etag":"W/\"YmluYXJ5J0
FDQUFBQUFBNHhsU3FRPT0n\"","CustomerNumber":1,"Name":"San Pablo Nursery","Street":"1324 San Pablo Dam Road","Cit
y":"San Pablo","State":"CA","ZipCode":94806,"Contact":"Karen Graham","Phone":"(555) 912-2341","Fax":"(555) 912-2342","FavoriteItem":13,"PaymentTermsCode":"01","TaxId":559244251,"CreditLimit":2000.00,"GlobalRFA":"ACAAAAAA4x
lSqQ=="}
```
Then you don't have a JSON-formatting browser plug-in installed. Not to worry, that's what the data actually looks like!

## Stopping the Self-Hosting Program

When you are finished testing, close your browser and stop the server application by switching focus to the command prompt window and pressing Ctrl + C.

## Working in Visual Studio

Earlier, you created, built and ran a sample web service from a Windows command prompt. You could continue using the .NET Core command-line tools to build, test, and run the web service, and you could use a text editor to edit the various source files. But it is more productive to work in and IDE like Visual Studio!

1. Open the solution in Visual Studio. You can do this from a Windows command prompt by moving to the solution folder and then entering the following command, where `solutionName` is the name of your Harmony Core solution:
    ```
    solutionName.sln`
    ```

2. Once the solution is open in Visual Studio, click the **Collapse All** button in the Solution Explorer toolbar. If Solution Explorer is not visible in Visual Studio, open it by pressing Ctrl + Alt + L.

3. Right-click the Services.Host project node in Solution Explorer and select **Set as StartUp Project** from the context menu. This ensures that the correct project will start when you run or debug your solution from Visual Studio.

## Generating Code

One of the advantages to using the `harmonydemo` template as the starting point for Harmony Core development is that code generation is built into the solution. Code generation uses repository definitions to create the OData and Entity Framework classes needed to expose your data via OData web services. 

1. In Solution Explorer, expand the `Solution Items` folder and double-click regen.bat, which opens it in the Visual Studio editor.

2. Find the code that sets the `DATA_STRUCTURES` environment variable. Notice that this setting lists all the repository structures for the sample data (which is described in [Understanding the Sample Data and Repository](#understanding-the-sample-data-and-repository) below). 

Before you can generate code the names of the repository structures for the data you want to be exposed must be listed in the DATA_STRUCTURES environment variable. For the sample data and repository, this is already configured, so don’t change this setting.

3. Close regen.bat without saving. 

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

Additionally, for each structure specified in the DATA_STRUCTURES setting,
- a file with a model class is generated to the Services.Models folder (e.g., Customer.dbl).
- a file with a metadata class is generated to the Services.Models folder (e.g., CustomerMetaData.dbl).
- a file with a controller class is generated to the Services.Controllers folder (e.g., CustomersController.dbl).

For more information, see [Code Generation](Code-Generation). And note that the first time you generate files for your own data, you'll need to add the generated files into the Visual Studio projects (e.g., by right-clicking on each project you need to add files to and selecting the **Add Existing Item** option on the context menu).


## Building and Running the Web Service from Visual Studio

Once you have added the newly-generated files to the projects, you should be able to build the solution.

1. Build the solution by typing Ctrl + Shift + B. The output should include something like this:
   ```
   ------ Build started: Project: Services.Models, Configuration: Debug Any CPU ------
   ------ Build started: Project: Repository, Configuration: Debug Any CPU ------
   ------ Build started: Project: Services.Controllers, Configuration: Debug Any CPU ------
   ------ Build started: Project: Services.Isolated, Configuration: Debug Any CPU ------
   ------ Build started: Project: Services, Configuration: Debug Any CPU ------
   ------ Build started: Project: Services.Host, Configuration: Debug Any CPU ------
   ========== Build: 6 succeeded, 0 failed, 0 skipped ==========
   ```
2. If the build succeeds, press F5 to run the self-hosting program. The application should start, and a console window should open with the following:
   ```
   API documentation is available at https://localhost:80806/api-docs
   Hosting environment: Development
   Content root path: D:\fred\Services.Host\bin\Debug\netcoreapp2.1\wwwroot
   Now listening on: http://localhost:8085
   Now listening on: https://localhost:8086
   Application started. Press Ctrl+C to shut down.
   ```
3. To verify that the service is operating, open a web browser and navigate to the following URL: https://localhost:8086/odata/v1. You should see an OData listing of the entities that have been exposed (customers, items, orders, order items, and vendors):  
   ```
    // 20191219143455
    // https://localhost:8086/odata/v1
    {
      "@odata.context": "https://localhost:8086/odata/v1/$metadata",
      "value": [
        {
          "name": "Customers",
          "kind": "EntitySet",
          "url": "Customers"
        },
        {
          "name": "Items",
          "kind": "EntitySet",
          "url": "Items"
        },
        {
          "name": "Orders",
          "kind": "EntitySet",
          "url": "Orders"
        },
        {
          "name": "OrderItems",
          "kind": "EntitySet",
          "url": "OrderItems"
        },
        {
          "name": "Vendors",
          "kind": "EntitySet",
          "url": "Vendors"
        }
      ]
    }
   ```
   This output is formatted because it was accessed via Chrome with the [JSON Viewer plugin](Required-Tools).

## Exploring the Sample Code and Data

The preceding sections demonstrate how a solution created from the `harmonydemo` project template exposes a very simple RESTful API via a self-hosted web service. The following sections describe how this API is implemented and the data and repository for the API.

### Understanding the Sample Data and Repository

When you use the `harmonydemo` project template to create a solution, the solution will include a repository project (named Repository), and the solution folder will contain a SampleData directory. The SampleData directory contains the sample data for the solution, and the Repository project is for the repository that describes that data. 

The sample data contains five ISAM files, each with one structure: customers, orders, order items, inventory items, and vendors. In the repository, these structures have relations that reflect the following: 

- Customers have orders
- Orders have order items
- Order items correspond to inventory items
- Inventory items are provided by vendors
- A customer can have a favorite item 

You can explore these structures and relations by opening the repository in the Repository program. (Select **Tools > Synergy/DE Repository** from the Visual Studio menu, and then when the Repository program opens, use the **Utilities > Set Current Repository** option to open the repository for the sample data. See the [Repository User's Guide](https://www.synergex.com/docs/versions/v111/index.htm#rps/Title_rps.htm) in the Synergy/DE documentation for more information.)

This repository and sample data is basically an extended version of the repository and sample data for ReportWriter and xfODBC. For Harmony Core, we removed the tags (each structure is in its own file), added thousands of orders, and increased the number of items to twenty thousand. There are a few customers and vendors, but every customer has multiple orders. Additionally, we added SYSPARAMS, which is a sample implementation for primary key generation, a requirement for POST operations, which create new items. See [Primary Key Generation](Primary-Key-Generation) for more information.


### Examining a Model Class

Model classes define the attributes of data objects (i.e., records) that are exposed by a Harmony Core web service. Each data object is defined by a model class, and the individual attributes of the object (the fields) are exposed by public properties in the class. To see this, open the source file Services.Models\Customer.dbl in the Visual Studio editor. Customer.dbl has one class:

`public partial class Customer extends DataObjectBase`

Notice that this class has a property for each field in the structure (e.g., the `CustomerNumber` property for the CUSTOMER_NUMBER field). And it has `mSynergyData` and `mOriginalSynergyData` properties to store the current version of the record (with any changes made since the data object was created), as well as a copy of the record as it was when the data object was created. 
See [Data Objects](DataObject) for more information.


### Examining a MetaData Class

Look in the Services.Models project and select and open one of the metadata classes. A metadata class is generated for each structure specified for code generation. Each metadata class has the same name as the structure it represents, suffixed with "MetaData"&#8239;—&#8239;e.g., CustomerMetaData. 

As the suffix suggests, metadata classes expose additional metadata related to the structure being represented. This metadata is used internally for Harmony Core code.

You will notice that code in the metadata class declares information about the fields and keys in the structure, as well as information related to underlying Synergy data type, length of field, position in the record, decimal precision, and so on. The code also declares fields that are involved with the structure’s keys. There is also some utility code&#8239;—&#8239;for example, code to assist in preparing literal key values for the various keys in the structure.


### Examining Code that Creates the EDM

While the model classes define the individual data objects that the web service exposes, the entity data model (EDM) defines the structure of data objects for the Entity Framework. With Harmony Core web services, the Entity Framework directly accesses Synergy data via the [Harmony Core EF provider](https://github.com/Synergex/HarmonyCore#why-entity-framework-core). In more complex environments, the EDM can also describe relationship between entities&#8239;—&#8239;i.e., the hierarchy of the data. 

To see the code that creates the EDM, open the source file Services\EdmBuilder.dbl in the Visual Studio editor. You will see that the code declares all the entity types declared in your environment. In the Harmony Core sample data set, the code that declares the entities looks like this:
```
;;Declare entities
builder.EntitySet<Customer>("Customers")
builder.EntitySet<Item>("Items")
builder.EntitySet<Order>("Orders")
builder.EntitySet<OrderItem>("OrderItems")
builder.EntitySet<Vendor>("Vendors")
```
For structures that have segmented primary keys, you will also see a section of code that declares the individual properties needed to declare these segmented keys:
```
builder.EntityType<OrderItem>().HasKey<OrderItem,int>("OrderNumber")
builder.EntityType<OrderItem>().HasKey<OrderItem,int>("ItemNumber")
```
You won't see any specific information relating to the properties associated with single-segment primary keys. Those are declared elsewhere using a different mechanism.

You may also notice code that declares alternate keys in entity types. For example:
```
data itemType = (@EdmEntityType)tempModel.FindDeclaredType("Services.Models.Item")
tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"VendorNumber",itemType.FindProperty("VendorNumber")}})
tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"FlowerColor",itemType.FindProperty("FlowerColor")}})
tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"Size",itemType.FindProperty("Size")}})
tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"CommonName",itemType.FindProperty("CommonName")}})
```

### Examining the DbContext class

The Entity Framework `DbContext` class represents the overall database being used. It exposes members through which the underlying data can be accessed and manipulated.

To see this class, open the source file Services.Models\DbContext.dbl in the Visual Studio editor. Notice that the `DbContext` class exposes public readwrite properties for each exposed record in the sample data: Customers, Items, Orders, OrderItems, and Vendors.

This class’s primary purpose is to expose properties that represent all the various data types that are being exposed in the environment. For example, you will see a public property named Customers that looks like this:
```
;;; <summary>
;;; Exposes Customer data.
;;; </summary>
public readwrite property Customers, @DbSet<Customer>
```
As you enable additional code generation options for your own development, you will notice that additional code is often generated into the `DbContext` class.

`DbContext` is declared as a “service” in the ASP.NET Web API environment, and instances of it are provided (via dependency injection) to the controller classes that comprise the RESTful Web Services environment. This is all configured in the `Startup` class (see [Examining a Controller Class](#examining-a-controller-class) below).

An instance of the `DbContext` class provides the mechanism by which your code interacts with the back-end data, via the Harmony Core Entity Framework provider.


### Examining a Controller Class

OData controller classes define the operations that comprise the internal interface of the REST API. To see an example of this for the sample code, open the source file Services.Controllers\CustomersController.dbl in the Visual Studio editor. The class in this file defines a simple but typical set of operations. This is the declaration:
```
    public partial class CustomersController extends ODataController
```
There are two important things to note about this:
- The name of the class is `CustomersController`. By convention this means that the operations exposed by the controller should be accessed via the URL path /Customers. 
- The class inherits functionality from a parent class named `ODataController`. This means that the class is an OData controller and has the capabilities of the `ODataController` class (see [OData documentation](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnet.odata.odatacontroller)). The `ODataController` class in turn inherits from the ASP.NET Web API class `ControllerBase`, so it also has all the attributes and behaviors of `ControllerBase` as well (see [ASP.NET documentation](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.controllerbase) for more information).

Notice the constructor method (`CustomersController`), and notice that its `aDbContext` parameter accepts an instance of the `DbContext` class and stores a reference to it in the private field called `_DbContext`. This is the typical dependency injection pattern.
```
public method CustomersController
    aDbContext, @Services.Models.DBContext
    aServiceProvider, @IServiceProvider
    aAppSettings, @IOptions<AppSettings>
proc
    this._DbContext = aDbContext
    this._ServiceProvider = aServiceProvider
    this._AppSettings = aAppSettings
endmethod
```
When the hosting application creates an instance of `CustomersController` (as the result of an incoming request from a consumer), it passes an instance of `_DbContext` into the controller so that code in the controller has an easy way to access the underlying data.

The remaining code in the controller class consists of public methods for DELETE, GET, PATCH, POST, and PUT operations.


#### Method to Get All Customers

The first method after the constructor looks like this:
```
{ODataRoute("Customers")}
{EnableQuery(MaxExpansionDepth=4)}
 
public method GetCustomers, @IActionResult
proc
    mreturn Ok(_DbContext.Customers.AsNoTracking())
endmethod
```
This method defines an endpoint for the REST API. Notice how the code returns `Ok(_DbContext.Customers.AsNoTracking())`. `Ok` is an extension method that generates an HTTP 200 "OK" response back to the consumer. By referencing `_DbContext.Customers`, the code references the collection of data that represents all customers, and by passing that value to the `Ok` method, the data for all customers is embedded within the HTTP response body that is returned to the consumer.

The name of the method includes "Get", which indicates that this method will be called in response to an HTTP GET operation. Also note the `ODataRoute` attribute, which defines routing information. This attribute isn’t required in this case (without it, the URL used to access the method would be the base URL of the controller, which is /Customers), but it does make the routing explicit. If a consumer issues a GET request to the URL that ends with /Customers, the consumer will receive JSON data for all customers in the sample database.

Note that for routing purposes it is important that the method name starts with the name of the HTTP verb used to access the method. The method could just as well be named `GetAllCustomers`, but not `AllCustomers`.


#### Method to Get a Single Customer by Primary Key

The next method in the controller looks like this:
```
{ODataRoute("Customers(CustomerNumber={aCustomerNumber})")}
{EnableQuery(MaxExpansionDepth=4)}
 
public method GetCustomer, @SingleResult<Customer>
    {FromODataUri}
    required in aCustomerNumber, int
proc
    mreturn new SingleResult<Customer>(_DbContext.Customers.AsNoTracking().FindQuery<Customer>(_DbContext, aCustomerNumber))
        endmethod
```
This method has a single parameter that accepts an integer value (a customer number), and it returns a single customer. In this case (as the `ODataRoute` attribute specifies), the parameter value will be provided by consumers as part of the URL used to access the operation, like this:
```
/Customers(1)
```
As with the previous example, the EF provider (`DbContext`) is used to obtain and return the data:
```
_DbContext.Customers.AsNoTracking().FindQuery<Customer>(_DbContext, aCustomerNumber)
```
Notice how this and some of the other methods are decorated with the `EnableQuery` attribute, which enables consumers to use [OData query syntax](OData-Query-Support) in the URL in order to shape the data being returned in specific ways.


### Examining Startup.dbl

The final source file we’ll review in this topic is the `Startup` class, a central and crucial part of any Web API and OData REST service. To see this class, open the source file Services\Startup.dbl in the Visual Studio editor.

The `Startup` class has two main roles: 
- To configure the Web API and OData runtime environment for the hosted REST APIs
- To instantiate and configure the services that will be made available throughout the environment via dependency injection

The runtime environment is set up in the `Configure` method. This method does three things:

- It enables the ASP.NET MVC on which ASP.NET Web API and OData build. It also enables the various OData query options in the environment.
- It enables the serving up of static files and enables the processing of default files. For example, it serves up index.html if no specific file is requested.
- If the service is running in development mode, it enables an option for serving up detailed error pages to the browser when errors occur in the service.

Services are configured in the `ConfigureServices` method. This method is used to make services available to the application, typically via dependency injection in controller classes. It is used to register implementations of types for services that are needed by the application, and it is used to configure options related to those services. 


## Replacing the Sample Code and Data

The sample code and data are provided to give you an understanding of the basics of how an ASP.NET Web API and OData service works, and how Entity Framework can be used to define, represent, and access underlying data. When you’re ready to start developing your own web service and API, you’ll need to replace the sample code and data with your own code and data.

1. Remove the files from the SampleData folder in the solution directory, and add your own data files.

2. In the Repository project, replace the content of the schema file (repository.scm) with your own repository schema.

3. In the Services.Controllers project, delete the source files related to the sample data: CustomersController.dbl, ItemsController.dbl, OrderItemsController.dbl, OrdersController.dbl, and VendorsController.dbl.

4. In the Services.Models project, delete the source files related to the sample data: Customer.dbl, CustomerMetaData.dbl, Item.dbl, ItemMetaData.dbl, Order.dbl, OrderItem.dbl, OrderItemMetaData.dbl, OrderMetaData.dbl, Vendor.dbl and VendorMetaData.dbl.

5. Edit the regen.bat file:
    - Change the content of the DATA_STRUCTURES environment variable so that it lists the structures you wish to expose.
    - Remove the value SYSPARAMS from the value of the environment variable PARAMSTR.
    - Review the ENABLE_ options and make sure the options you want to use are not commented out. Those you don't want to use should be commented out.
    - Execute the regen.bat file to generate code for your environment.
    - Add the newly generated source files into the Services.Controllers and Services.Models projects as necessary.
    - If you wish to maintain the use of a static home page (this page), edit the content of index.html which you will find in the wwwroot folder of the Services project.

To enable consumers to add records, you’ll also need to replace the sample method of creating primary key values (SYSPARAMS). See [Primary Key Generation](Primary-Key-Generation).
