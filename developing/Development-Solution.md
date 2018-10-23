![Harmony Core Logo](images/logo.png)

[<Previous Topic](Repository-Setup) | [Next Topic>](Code-Generation)

# Creating a Development Solution

---

[Back to top](#devpartner-2018-workshop)

This document will walk you through the process of using the **`harmonycore`** project template to create a new Harmony Core development environment that consists of a new Visual Studio solution and several projects.

1. Open a Windows command prompt and move to a location where you would like the new developemnt solution to be created. A new sub-folder will be created below that location and all new files will be created in or below that sub-folder.

2. Choose a name for your new development solution.
   
3. Type the following command to create the new solution, replacing solutionName with the name of the solution that you wish to create, and replacing folderName with the name of the folder that you wish to create the soluition in. Often these will be the same value:

```
    dotnet new harmonycore -n solutionName -o folderName
```
You will see various messages scroll by as the new solution is created. The output will look something like this:

```
D:\>dotnet new harmonycore -n MyWebServices -o MyWebServices
The template "Harmony Core Starter Solution" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on MyWebServices\MyWebServices.sln...
D:\MyWebServices\Repository\Repository.synproj : warning NU1503: Skipping restore for project 'D:\MyWebServices\Repository\Repository.synproj'. The project file may be invalid or missing targets required for restore. [D:\MyWebServices\MyWebServices.sln]
  Restoring packages for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj...
  Restoring packages for D:\MyWebServices\Services.Host\Services.Host.synproj...
  Restoring packages for D:\MyWebServices\Services.Models\Services.Models.synproj...
  Restoring packages for D:\MyWebServices\Services\Services.synproj...
  Restoring packages for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj...
  Generating MSBuild file D:\MyWebServices\Services.Models\obj\Services.Models.synproj.nuget.g.props.
  Generating MSBuild file D:\MyWebServices\Services.Models\obj\Services.Models.synproj.nuget.g.targets.
  Restore completed in 574.54 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Generating MSBuild file D:\MyWebServices\Services.Controllers\obj\Services.Controllers.synproj.nuget.g.props.
  Generating MSBuild file D:\MyWebServices\Services.Controllers\obj\Services.Controllers.synproj.nuget.g.targets.
  Generating MSBuild file D:\MyWebServices\Services.Isolated\obj\Services.Isolated.synproj.nuget.g.props.
  Generating MSBuild file D:\MyWebServices\Services.Isolated\obj\Services.Isolated.synproj.nuget.g.targets.
  Restore completed in 648.6 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 652.61 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Generating MSBuild file D:\MyWebServices\Services\obj\Services.synproj.nuget.g.props.
  Generating MSBuild file D:\MyWebServices\Services\obj\Services.synproj.nuget.g.targets.
  Restore completed in 684.31 ms for D:\MyWebServices\Services\Services.synproj.
  Generating MSBuild file D:\MyWebServices\Services.Host\obj\Services.Host.synproj.nuget.g.props.
  Generating MSBuild file D:\MyWebServices\Services.Host\obj\Services.Host.synproj.nuget.g.targets.
  Restore completed in 710.01 ms for D:\MyWebServices\Services.Host\Services.Host.synproj.

Restore succeeded.
Running 'dotnet restore' on MyWebServices\Repository/Repository.synproj...

Restore succeeded.
Running 'dotnet restore' on MyWebServices\Services/Services.synproj...
  Restore completed in 37.01 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 41.62 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 41.61 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 42.09 ms for D:\MyWebServices\Services\Services.synproj.

Restore succeeded.
Running 'dotnet restore' on MyWebServices\Services.Controllers/Services.Controllers.synproj...
  Restore completed in 31.89 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 34.37 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.

Restore succeeded.
Running 'dotnet restore' on MyWebServices\Services.Host/Services.Host.synproj...
  Restore completed in 37.2 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 48.18 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 48.18 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 48.53 ms for D:\MyWebServices\Services\Services.synproj.
  Restore completed in 48.57 ms for D:\MyWebServices\Services.Host\Services.Host.synproj.

Restore succeeded.
Running 'dotnet restore' on MyWebServices\Services.Isolated/Services.Isolated.synproj...
  Restore completed in 35.56 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 37.9 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 37.9 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.

Restore succeeded.
Running 'dotnet restore' on MyWebServices\Services.Models/Services.Models.synproj...
  Restore completed in 29.93 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.

Restore succeeded.


D:\>
```

You may notice that a warning was displayed early on in the creation of the new solution:

```
D:\MyWebServices\Repository\Repository.synproj : warning NU1503: Skipping restore for project 'D:\MyWebServices\Repository\Repository.synproj'. The project file may be invalid or missing targets required for restore. [D:\MyWebServices\MyWebServices.sln]
```

Son't worry about the warning, it occurs because one of the projects that is created by the project template (the Repository project) is not a .NET Core project. Seeing this message is normal and will not prevent anything from working.

You should now be able to build and even run the new environment:

4.	Change directory into the location of the self hosting program like this, replacing folderName with the name of the folder you used earlier:

```
    cd folderName\Services.Host
```

5.	And build the project, like this:

```
    dotnet build
```

You will see various messages displayed as the project builds, like this:

```
D:\MyWebServices\Services.Host>dotnet build
Microsoft (R) Build Engine version 15.8.169+g1ccb72aefa for .NET Core
Copyright (C) Microsoft Corporation. All rights reserved.

  Restore completed in 40.11 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 53 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 52.91 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 53.37 ms for D:\MyWebServices\Services\Services.synproj.
  Restore completed in 53.39 ms for D:\MyWebServices\Services.Host\Services.Host.synproj.
  Restore completed in 36.17 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 47.74 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 46.64 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 46.92 ms for D:\MyWebServices\Services\Services.synproj.
  Restore completed in 45.19 ms for D:\MyWebServices\Services.Host\Services.Host.synproj.
  Restore completed in 7.85 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 13.65 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 8.41 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 18.58 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 11.81 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Restore completed in 33.26 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 42.52 ms for D:\MyWebServices\Services.Models\Services.Models.synproj.
  Restore completed in 44.56 ms for D:\MyWebServices\Services\Services.synproj.
  Restore completed in 44.15 ms for D:\MyWebServices\Services.Isolated\Services.Isolated.synproj.
  Restore completed in 44.16 ms for D:\MyWebServices\Services.Controllers\Services.Controllers.synproj.
  Services.Models -> D:\MyWebServices\Services.Models\bin\Debug\netstandard2.0\Services.Models.dll
  Services.Controllers -> D:\MyWebServices\Services.Controllers\bin\Debug\netstandard2.0\Services.Controllers.dll
  Services.Isolated -> D:\MyWebServices\Services.Isolated\bin\Debug\netstandard2.0\Services.Isolated.dll
  Services -> D:\MyWebServices\Services\bin\Debug\netcoreapp2.1\Services.dll
  Services.Host -> D:\MyWebServices\Services.Host\bin\Debug\netcoreapp2.1\Services.Host.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:11.00

D:\MyWebServices\Services.Host>
```

Hopefully you see a **`Build succeeded`** message towards the end of the output. If so then you are now ready to run your new Harmony Core RESRful web services application for the very first time. 

6. Start the self hosting program by typing the following command:

```
    dotnet run
```

You should see an application start and it should display output like this:

```
D:\MyWebServices\Services.Host>dotnet run
Using launch settings from D:\MyWebServices\Services.Host\Properties\launchSettings.json...
info: Microsoft.AspNetCore.DataProtection.KeyManagement.XmlKeyManager[0]
      User profile is available. Using 'C:\Users\YourUserName\AppData\Local\ASP.NET\DataProtection-Keys' as key repository and Windows DPAPI to encrypt keys at rest.
Hosting environment: Development
Content root path: D:\MyWebServices\Services.Host\bin\Debug\netcoreapp2.1\wwwroot
Now listening on: http://localhost:8085
Now listening on: https://localhost:8086
Application started. Press Ctrl+C to shut down.
```

The environment provided by the project template includes a simple static home page, and implements a single very simple OData web service known as the Books service.

7.	Open a web browser and navigate to the following URL:

    https://localhost:8086

You will see that the web server that is built in to the self hosting program serves up the default home page (index.html)

![Books Data](images/HomePage.png)

Try clicking on the various links offered by the page, which expose:

* A link to the [list of entities](https://localhost:8086/odata) being exposed by the OData environment.
* A link to the [OData service metadata](https://localhost:8086/odata/$metadata).
* Three links to various endpoints qnd queries.

8. Click on the first of the three sample data links.

You should see that the web service responds with a collection of two books, like this:

![Books Data](images/BooksData.png)

This confirms that the base environment is configured and working correctly. For now let’s shut down the server process:

9.	Close the browser and return to the command prompt window that is running the application, then type Ctrl+C to stop the application.

.NET Core is a platform independent environment and does not depend on any particular IDE such as Visual Studio. You could continue to develop using a text editor and the .NET Core CLI tools to build, test and run your application. But there is a more productive way to work!

## Open the Solution in Visual Studio

Continuing to work at the command prompt would not be very productive, so let’s jump into something a little more advanced, like Visual Studio:

10.	Move back up into the solution folder, then open the development environment in Visual Studio, like this, but replacing solutionName with the name of the solution that you picked earlier:

```
    cd ..
    solutionName.sln
```

Visual Studio 2017 should start, and should open your development solution.

11.	If Solution Explorer is not visible then open it by typing:

```
    Ctrl + Alt + L
```

12.	In the Solution Explorer toolbar locate and click the **`Collapse All`** button.

13.	Right-click on the **`Services.Host`** project and then select **`Set as StartUp Project`**.
 
## Explore the Books Sample

As you have already seen, the environment provided by the **`harmonycore`** project template includes code that exposes a very simple REST API. If you would like to understand how that API is defined then continue with this section, otherwise skip forward to the next section where the sample API will be removed from the solution.

### Review BooksModels.dbl

14.	Edit the source file **`Services.Models\BooksModels.dbl`**

Model classes define the attributes of the data entities that are exposed by the web service. Each entity (record) is defined by a class, and the individual attributes of the entity (fields) are exposed by publis properties within the class.

As you can see there are several classes defined in the source file, the main two being **`Book`** and **`Press`**.

If you look closely you will notice that the Book class has two properties that are defined by other classes. These are **`Address`** and **`Press`**.

The Address property is defined as an instance of the **`Location`** class, which in turn has two properties, **`City`** and **`Street`**. But notice that the `Location` class is decorated with an **`{Owned}`** attribute. This is importantm as it tells OData that the attributes of the **`Location`** object are "owned by" the parent class, in other words, to the outside world, they are part of the containing entity. This is essentially very similar to the way a **`GROUP`** works in a Synergy **`RECORD`**.

When the an instance of Book is serialized, the resulting JSON will look like this:

```
    {
      "Id": 1,
      "ISBN": "978-0-321-87758-1",
      "Title": "Essential C# 5.0",
      "Author": "Mark Michaelis",
      "Price": 59.99,
      "Address": {
        "City": "Redmond",
        "Street": "156th Avenue NE"
      }
    }
```

In contrast, the **`Press`** property is defined as being of type **`@Press`**, but the Press class is not decorated with an **`{Owned}`** attribute. This causes a different behavior in OData; the **`Press`** property is known as a **`navigation property`** and defines a relationship to another entity or collection of entities.

In this case the code is defining that the **`Book`** class has a relationship to the **`Press`** class, defining that each book has a relationship to one press, the press that printed the book.

In Harmony Core data models are produced in one of two ways:

* Code generated from metadata defined in a repository structure.
* Hand crafted for use with custom code and endpoints.

### Review BooksData.dbl

15.	Edit the source file **`Services\BooksData.dbl`**

Having defined the individial data entities that are to be exosed by the web service, the next step is to define code that produces an Entity Framework "Entity Data Model" that defines all of the entities that are available in the environment, and in more complex scenarios than this one, can also describe the relationships between those entities; the heirarchy of the data. In this case the relationship between Book and Press is simple, and is defined by the navigation property that was described earlier.

### Review BooksDbContext.dbl

16. Edit the source file **`Services.Models\BooksDbContext.dbl`**

The code in this file defines an Entity Framework "DB Context" class named BooksDbContext, instances of which can be used to actually access and interact with the underlying data.

In the Harmony Core environment, application scaffolding makes instances of DbContext class available to web service controller code via dependency injection. More on that later.

In this code you will see that the BooksDbContext class exposes two public methods named **`Books`** and **`Presses`**. The underlying data is accessed via these properties.

Further down in the source file you will see the code for a class named **`BooksDataSource`**. This class is simply used to provide a small amount of hard-coded data into the environment; you will see how it is used when you review the next source file.

### Review BooksController.dbl

17.	Edit the source file **`Services.Controllers\BooksController.dbl`**

The code in this file defines an OData controller class that defines a simple but typical set of operations that, together with similar code in other controllers, comprise the external interface of the REST API.

```
    public class BooksController extends ODataController
```

There are two important things to note about the statement that declares the class.

* The name of the class is **`BooksController`**. By convention this means that the operations exposed by the controller will be accessed via the URL path /Books.
* The class inherits functionality from a parent class named ODataController. Thhis means that the class IS an OData controller, and has lots of capabilities because of that.

By the way, the ODataController class in turn inherits from an ASP.NET Web API class called **`ApiController`**, so in addition to having all of the attributes and behaviors of an ODataController, our class also has all of the attributes and behaviors of **`ApiController`**.

Notice the constructor method named **`BooksController`**, and specifically its context parameter that accepts an instance of a BooksDbContext class and stores a reference to it in the private field called db. This is the typical dependency injection pattern.

```
    private db, @BooksDbContext

    public method BooksController
        required in context, @BooksDbContext
    proc
        db = context
        if (db.Books.Count()==0)
        begin
            data b, @Book
            foreach b in BooksDataSource.GetBooks()
            begin
                db.Books.Add(b)
                db.Presses.Add(b.Press)
            end
        db.SaveChanges()
        end
    endmethod
```

When the hosting application creates an instance of BooksController (as the result of an incoming request from a consumer), it passes an instance of BooksDbContext into the controller so that code in the controller has an easy way to access the underlying data.

The remaining code in the constructor method simply populates some hard-coded data for testing purposes.

The remaining code in the controller is comprised of two public methods. Notice that they are both named **`Get`**, but have different signatures.

#### Get All Books

The first public method in the controller looks like this:

```
    {EnableQuery}
    public method Get, @IActionResult

    proc
        mreturn Ok(db.Books)
    endmethod
```

This method defines an endpoint of the REST API. Notice how the code returns **`OK(db.Books)`**. **`OK`** is an extension method that generates an HTTP 200 "OK" response back to the consumer. By referencing db.Books the code references the collection of data that represents all books, and by passing that value to the OK method, the data for all books is embedded within the HTTP response body that is returned to the consumer.

The name of the method is **`Get`** which identifies that this method will be called in response to an HTTP GET operation. There is nothing here that defines any **`route`** information, so the URL that is used to access the method is the base URL of the controller, which as noted earlier is **`/Books`**.

So if a consumer issues a GET request to the URL /Books, it will receive JSON data for all books.

By the way, for routing purposes the important thing is that the name of the method STARTS with the name of the HTTP verb that is to be used to access the method. So the method could just as well be named GetAllBooks.

#### Get a Single Book

The second public method in the controller looks like this:

```
    {EnableQuery}
    public method Get, @SingleResult<Book>
        required in key, int
    proc
        mreturn new SingleResult<Book>(db.Books.FindQuery(key))
    endmethod
```

As you can see this method has a single parameter that accepts an integer value (a book Id). So where as the previous method returned a collection of all books, the intent of this method is to return a single book.

In this case, following default OData routing conventions, the parameter value will be provided by consumers as part of the URL used to access the operation, like this:

```
    /Books(1)
```

Again the EF provider (the DB context) is used to actually obtain and return the data:

```
    db.Books.FindQuery(key)
```

By the way, notice how both methods are decorated with the **`{EnableQuery}`** attribute. This means that consumers are allowed to use [OData query syntax](OData-Query-Support.md) in the URL in order to shape the data being returned in specific ways.

### Review Startup.dbl

18.	Edit the source file **`Services\Startup.dbl`**

The final source code to review is the startup class, which is a central and cruicial part of all Web API and OData REST services.

The startup class has two main roles:

* To instantiate and configure the **`services`** that will be made available throughout the environment via dependency injection.

* To configure the Web API and OData runtime environments in which the hosted REST APIs operate.

#### Configuring Services

Services are configured in the **`ConfigureServices`** method, which in the initial sample environment looks like this:

```
    public method ConfigureServices, void
        required in services, @IServiceCollection 
    proc
        lambda dbContextOptions(contextOptions)
        begin
            contextOptions.UseInMemoryDatabase()
        end
        services.AddDbContext<BooksDbContext>(dbContextOptions)

        services.AddOdata()

        services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1)

    endmethod
```

Three services are loaded in this simple sample environment:

* An instance of the BooksDbContext class.
* The OData service
* The ASP.NET Web API service.

#### Configuring the Runtime Environment

The runtime environment is configured in the **`Configure`** method, which in the initial sample environment looks like this:

```
    public method Configure, void
        required in app, @IApplicationBuilder 
        required in env, @IHostingEnvironment
    proc
        ;;If we're in development mode, show detailed error messages
        if (env.IsDevelopment())
            app.UseDeveloperExceptionPage()

        ;;Specify OData options
        lambda odataOptions(options)
        begin
            data model = BooksEdmBuilder.GetEdmModel()
            ;;Enable $select expressions to select properties returned
            options.Select()
            ;;Enable $filter expressions to filter rows returned
            options.Filter()
            ;;Enable $orderby expressions to custom sort results
            options.OrderBy()
            ;;Enable /$count endpoints
            options.Count()
            ;;Enable $expand expressions to expand relations
            options.Expand()
            ;;Specify the maximum rows that may be returned by $top expressions
            options.MaxTop(100)
            ;;Configure the OData route
            options.MapODataServiceRoute("odata","odata",model)
        end

        ;;Enable MVC
        app.UseMvc(odataOptions)

        ;;Allow the server to serve static files
        app.UseDefaultFiles()
        app.UseStaticFiles()

    endmethod
```

The code in thsi initial environment does three things:

* If the service is running in development mode then an option is enabled to serve up detailed error pages to the browser if an error occurs in the service.

* Enables the ASP.NET MVC on which ASP.NET Web API and OData build, and further, enables the various OData query options in the environment.

* Enables the serving up of static files and enables the processing of default files, for example to serve up index.html if no other specific file spec is requested.

## Remove the Books Sample Code

Hopefully the sample books code gave you an understyanding of the basics of how an ASP.NET Web API and OData service works, and how Entity Framework can be used to define, represent and access underlying data. You won’t need to use any of the books data going forward, so now is a good time to remove it.

19.	Use Solution Explorer to remove and delete the following files:

```
    Services\BooksData.dbl
    Services.Controllers\BooksController.dbl
    Services.Models\BooksDbContext.dbl
    Services.Models\BooksModels.dbl
    
```

---

[<Previous Topic](Repository-Setup) | [Next Topic>](Code-Generation)

---