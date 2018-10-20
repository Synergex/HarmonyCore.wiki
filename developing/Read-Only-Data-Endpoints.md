![Harmony Core Logo](images/logo.png)

# Read Only Data Endpoints

---

Environments other than Synergy don’t understand Synergy records and fields, so we expose records as data objects, and those data objects have properties that represent the fields in the underlying record.

There is a high probabiluty that the web services that we expose will be consumed by environments other than Synergy, so instead of exposing the alpha, decimal and integer data that is present in the Synergy records, data objects expose properties that are defined using .NET CLS types, making it possible for other environments to consume and interact with the data.

We describe the source code for these data objects in model classes, each of which is a lightweight representation of a Synergy record.

In addition to the model class, a metadata class is also used to represent each synergy record. Where the model class is more concerned with exposing the actual data, the metadata class provided additional information about the properties (fields) in the model class.

As you already know, in the sample environment that we’ll be working with there are five data structures called CUSTOMERS, ITEMS, ORDERS, ORDER_ITEMS and VENDORS.

We’ll be using CodeGen to generate model and metadata classes for these five structures, based on generic code that has been defined in two template files.

We’re not going to spend a lot of time looking at the CodeGen templates in detail, because what they produce is more important that what they contain. The templates as shipped are intended to provide you with a good starting point that will provide what many developers need, but they may not work for everyone, and they may not work with every record layout or data file. Ultimately if you chose to work with Harmony Core then you may need to spend some time learning about CodeGen, and about the supplied templates, so that you can modify them to meet your exact needs.

For now, we’re just going to use some of the templates to generate the data model and metadata classes that we discussed earlier.

## Configure the Code Generation Batch File

We’re almost ready to start generating code, but first we need to configure a batch file that we will be using to issue our CodeGen commands.

1.	Look under Solution Items and edit the regen.bat file.
2.	Near the top of the file look for a comment “Specify the names of the projects to generate code into:”

You will see that three environment variables are set, like this:

    set ServicesProject=Services
    set HostProject=Services.Host
    set TestProject=Services.Test

The ServicesProject, HostProject and TestProject environment variables are used to define the folders and namespaces into which subsequent code will be generated.

3.	Just below look for a comment “Specify the names of the repository structures to generate code from:”

4.	Add the names of our five repository structures, like this:


    `set DATA_STRUCTURES=CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS`


The STRUCTURES environment variable is used to define which repository structures we process with CodeGen, and hence which source files are produced, based also on the templates that we select.

In the sample environment we have also implemented a mechanism that enables appropriate primary key values to be generated when new records are added via POST operations. This basically involves a “system parameters” relative file that defines data such as “next customer number” and “next order number”. You’ll learn more about how this mechanism works later in the workshop, but for now we simply need to name the repository structure that defines the record layout of this relative file:

5.	Scroll down a little and locate the comment “Specify optional "system parameter file" structure”, then name the structure, like this:

    `set PARAMSTR=SYSPARAMS`

6.	Type Ctrl+S to save changes. 

## Generate Initial Code

If you continue to scroll down in regen.bat you will find a comment “Generate a Web API / OData CRUD environment”. Just after that comment you will see two CodeGen commands:

    codegen -s %DATA_STRUCTURES% ^
            -t ODataModel ODataMetaData ODataController ^
            -o %SolutionDir%%ServicesProject% -tf ^
            -n %ServicesProject% ^
               %STDOPTS%

    codegen -s %DATA_STRUCTURES% -ms ^
            -t ODataDbContext ODataEdmBuilder ODataStartup ^
            -o %SolutionDir%%ServicesProject% ^
            -n %ServicesProject% ^
               %STDOPTS%

These commands cause CodeGen to process the structures listed in the STRUCTURES environment variable, in conjunction with various template files named ODataModel, ODataMetaData and ODataController then ODataDbContext, ODataEdmBuilder and ODataStartup for the second command.

The -o option determines where the output files will be created and the -n option determines the namespace that will be used when generating the code.

The STDOPTS environment variable contains several other command line options that are used as standard in this environment. The value is defined near the top of the file, so you can check it out if you want to know more.

When the first CodeGen command runs it will produce a source file for each of the five structures, in combination with each of the three templates; a total of fifteen new source files should be produced.

The second CodeGen command operates a little differently; notice the -ms (multiple structures) option, which causes all five of the structures being processed to be available to each template all at the same time, so this command will only produce three source files, one per template, and the code in each of those three files will reference all five of the structures being used.

Although we will be using CodeGen heavily to produce almost all of the code that will be used, this is not a CodeGen workshop and we won’t have time to get into a lot of detail about how CodeGen and template files work. But it is important that you have a basic understanding of what is happening when we run CodeGen, so let’s take a look at one of the template files that we’re about to use to generate code.

7.	Edit Templates\ODataModel.tpl but be very careful not to change anything while editing the file.

At the top of the file you will see some special tokens that look like this:

    <CODEGEN_FILENAME><StructureNoplural>.dbl</CODEGEN_FILENAME>
    <REQUIRES_CODEGEN_VERSION>5.3.5</REQUIRES_CODEGEN_VERSION>
    <REQUIRES_OPTION>TF</REQUIRES_OPTION>
    <CODEGEN_FOLDER>Models</CODEGEN_FOLDER>

These are called file header tokens because if used they must always appear at the top of the template file.

The <CODEGEN_FILENAME> token determines the name of the output file that will be created, in this case it also uses a <StructureNoplural> token to inject the name of the structure that is being processed at the time. So when we process the CUSTOMERS structure, we’ll get an output file named Customer.dbl. Notice the final S of the name was dropped; that’s the nature of the “Noplural” tokens.

The <REQUIRES_CODEGEN_VERSION> token is self-explanatory, and the <REQUIRES_OPTION> and <CODEGEN_FOLDER> tokens work together to specify that when code is generated it will be written to a Models sub-directory of the specified output directory.

The remainder of the template file contains a combination of code (Synergy .NET code in this case) and CodeGen tokens. Some of the tokens result in various values being injected into the output source file, while others influence how the template and repository structure are processed. For example, if you scroll down you will find a <FIELD_LOOP> token, and further down in the code a matching </FIELD_LOOP> token. This determines that any code between those tokens is inserted for each field in the structure.

This template produces a “data class” that implements an OO representation of a Synergy record. The class will have public properties that represent the fields in the record, and those properties will have .NET CLS data types, so that the data can be used in environments other than Synergy. The class has various other members also.

8.	Close the template file.

We’re going to need to execute the regen.bat batch file many times during this workshop, so we’re going to add a custom tool to the Visual Studio Tools menu to make that easy to do:

9.	From the Visual Studio menu select Tools > External Tools

10.	Click the Add button

11.	Set the Title field to Generate Code

12.	Set the Command field to $(SolutionDir)regen.bat

13.	Set the Initial directory field to $(SolutionDir). You can do this by clicking the drill button to the right and selecting Solution Directory

14.	Ensure the Use Output window option is checked

15.	Click OK to create the new tool.
Now we should be able to generate our first code; let’s give it a try.

16.	From the menu select Tools > Generate Code.

17.	Check the Output window and you should see the codegen commands that were executed, and output like this:

        Task complete, 15 files generated.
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
        - CustomersController.dbl
        - ItemsController.dbl
        - OrdersController.dbl
        - OrderItemsController.dbl
        - VendorsController.dbl

        Task complete, 3 files generated.

        - DbContext.dbl
        - EdmBuilder.dbl
        - Startup.dbl

        DONE!

The first CodeGen command caused fifteen new source files to be generated (three per structure), and the second caused a further three files to be generated. We’ll look at each type of file shortly, but first we should add the new files to our project so we can view and build them:

18.	In Services right-click Models folder and select Add > Existing Item, navigate to the Services\Models folder, select all ten source files and click Add.

19.	Right-click the Controllers folder and select Add > Existing Item, navigate to the Services\Controllers folder, select all five source files and click Add.

20.	Right-click the Services project and select Add > Existing Item, navigate to the Services folder, select all three source files and click Add.
Let’s examine and understand the code that was just generated:

## Examine a Model Class

21.	Edit Models\Customer.dbl.

This is a data class that represents the data of a CUSTOMER record. Instances of this class are customer data objects.

The main purpose of the class is to internally store the value of a CUSTOMER record (in the private field mSynergyData) as well as a copy of the original record (in the private field mOriginalSynergyData) if the instance was originally constructed from an existing record.

There are constructors to create blank and populated instances, and the main bulk of the code consists of properties that represent the fields in the underlying Synergy record, as .NET CLS types.

There are properties that expose the current state of the full record, as well as the original state of the full record, and also a property that exposes a copy of the metadata related to the type. That will be discussed next.

A data class is provided for each of the structures being processed.

## Examine a MetaData Class

22.	Edit Models\CustomerMetaData.dbl

As its name suggests, this class exposes metadata related to the CUSTOMER type to the internals of Harmony Core. You will see that code in the class declares information about the fields and keys in the structure, and provides information relates to things like underlying Synergy data type, length of field, position in the overall record, any decimal precision, and so on.

The code also declares to Harmony Core any and all fields that are involved with the structures keys.

Other utility code is present to, for example, assist in preparing literal key values for the various keys present in the structure.

A metadata class is provided for each of the structures being processed.

## Examine the EdmBuilder Class

23.	Edit EdmBuilder.dbl

EdmBuilder stands for “Enterprise Data Model Builder” and is an Entity Framework class that is responsible for describing the structure of the data being used.

In this case you will see that the code declares that there are five “entities” being used:

    ;;Declare entities
    builder.EntitySet<Customer>("Customers")
    builder.EntitySet<Item>("Items")
    builder.EntitySet<Order>("Orders")
    builder.EntitySet<OrderItem>("OrderItems")
    builder.EntitySet<Vendor>("Vendors")

There is also code that describes information about any segmented keys (primary key information is declared via a different mechanism):

    builder.EntityType<OrderItem>().HasKey<OrderItem,int>("OrderNumber")
    builder.EntityType<OrderItem>().HasKey<OrderItem,int>("ItemNumber")

And there is code that declares any alternate keys that are present in each entity type:

    data itemType = (@EdmEntityType)tempModel.FindDeclaredType("Services.Models.Item")
    tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"VendorNumber",itemType.FindProperty("VendorNumber")}})
    tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"FlowerColor",itemType.FindProperty("FlowerColor")}})
    tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"Size",itemType.FindProperty("Size")}})
    tempModel.AddAlternateKeyAnnotation(itemType, new Dictionary<string, IEdmProperty>() {{"CommonName",itemType.FindProperty("CommonName")}})

## Examine the DbContext Class

24.	Edit DbContext.dbl

A DB Context is an Entity Framework type that represents the overall database being used; it exposes members through which the underlying data can be accessed and manipulated.

In this case you will see that its primary purpose is to expose properties that represent all of the various data types that are being exposed in the environment. For example, you will see the following property related to CUSTOMER:

    ;;; <summary>
    ;;; Exposes Customer data.
    ;;; </summary>
    public readwrite property Customers, @DbSet<Customer>

Additional code will be added to the DbContext class as the workshop progresses. For example, later code will be added that declares the various relationships between all of the data entities.

The DbContext is declared as a “service” in the ASP.NET Web API environment, and instances of it are provided (via dependency injection) to the controller classes that make comprise the RESTful Web Services environment. This is all configured in the startup class, which you will see very soon.

An instance of the DbContext class provides the mechanism by which your code interacts with the back-end data, via the Harmony Core Entity Framework provider.
Examine a Controller Class

25.	Edit Controllers\CustomersController.dbl

If you have ever worked in an ASP.NET MVC or ASP.NET Web API environment then you will already be familiar with the concept of controller classes, which are the place where the individual operations (the URL’s or “endpoints”) of a web application or service are implemented. The same is true here.

Each of the controller classes has a constructor which receives an instance of the DbContext object via dependency injection and stores the reference in a local instance variable for subsequent use by the various methods in the controller.

Each controller currently has two methods (operations) defined:

* A Get method that returns all entities in the collection (e.g. all customers).
* A Get method that accepts primary key data and returns a single entity (e.g. a single customer).

Attributes are used to declare the “route” (or URL path) that the operation is available at. For example the get all customers operation is available at the base address of the service, suffixed by /Customers.

The EnableQuery attribute can be used to configure various behaviors and capabilities of the OData environment, as you will see later in the workshop.

Many additional methods (operations) will be added to these basic controller classes as we progress through the workshop.

A controller class is provided for each of the structures being processed.

## Examine the Startup Class

26.	Edit Startup.dbl

The final class that was generated was the Startup class, which is responsible for configuring the whole ASP.NET Core MVC, Web API and OData environments, as well as various other optional components.

Currently the code in the file:

* Configures and loads various Harmony Core services
* Configures and loads OData services
* Configures and loads ASP.NET MVC
* Configures the use of HTTPS and redirects all HTTP traffic to an HTTPS endpoints
* Enables the use of the “developer mode” error pages
* Enables dependency injection
* Configures the default route for the service to be “/odata”

Once again additional code will be added to the Startup class as we progress through the workshop and enable additional features.

27.	Close all of the open source files. If you are prompted to save any changes, DO NOT SAVE!

## Build the Code

Let’s verify that the code that we just generated builds successfully:

28.	Type Ctrl+Shift+B to build the solution
29.	Check the Output window and make sure you see output similar to this:

        1>------ Build started: Project: IdentityServer, Configuration: Debug Any CPU ------
        2>------ Build started: Project: Services, Configuration: Debug Any CPU ------
        1>IdentityServer -> D:\Conference2018\06_Harmony_Core_Workshop\HarmonyCoreWorkshop\IdentityServer\bin\Debug\netcoreapp2.1\IdentityServer.dll
        3>------ Build started: Project: Services.Host, Configuration: Debug Any CPU ------
        4>------ Build started: Project: Services.Test, Configuration: Debug Any CPU ------
        ========== Build: 4 succeeded, 0 failed, 1 up-to-date, 0 skipped ==========

## Run the Code

We now have an Entity Framework / OData environment, and a basic (albeit read only) collection of RESTful web service endpoints. And we also have a basic self-hosting environment that was provided by the project templates, so we should be able to run our code, and the host program should know about and expose our services.

30.	Press F5 start the host program.
31.	Open a web browser and go to https://localhost:8086/odata

You should see something like this:

![OData Endpoints](images/ODataEndPoints.png)

The hyperlink at the top of the page exposes the metadata for our services:

32.	Click the metadata hyperlink https://localhost:8086/odata/$metadata 

This metadata is in a standard and well-known form. There are lots of tools available that will consume the meta data and do things like generate client-side code that can simplify the process of interacting with our service, and these tools are available for a wide range of development platforms and languages.

33.	Close the metadata tab.

And the host knows about our service endpoints (our controllers). It is offering up a list of the five main entity types that it has discovered and made available (Customers, Items, Orders, OrderItems and Vendors).

However, we haven’t done anything to make our data available in our hosting environment, so the services may be available, but they can’t currently return any data.

34.	In the browser, go to https://localhost:8086/odata/Customers 

You should see that the response looks like this:
`{"@odata.context":"https://localhost:8086/odata/$metadata#Customers","value":[`

The response is essentially indicating an empty array of type Customer. Our controllers Get method WAS called, but didn’t return any data.

35.	Close the browser window, and type Ctrl+C in the host program window to close the program.

---

Continue with [Self Hosting](Self-Hosting)

---