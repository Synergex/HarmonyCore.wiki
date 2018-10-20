![Harmony Core Logo](images/logo.png)

# Basic Environment

---

The first step in building any Harmony Core REST API is to generate a base set of files that provide the environment in which your API will operate, and the Entity Framework data access code that will be used to interact with your data.

To build a basic environment you simply need to list the repository structures related to the records that you wish to expose in the **`DATA_STRUCTURES`** environment variable in **`regen.bat`**, leave all of the various optional components disabled for the time being, and then execute the batch file.

You will generate the following files:

* For each of the structures that you list
    * A **`model`** class will be generated in the **`Services.Models`** folder.
    * a **`metadata`** class will be generated in the **`Services.Models`** folder.
    * A **`controller`** class will be generated in the **`Services.Controllers`** folder.
* An entity framework **`DbContext`** class will be generated in the **`Services.Models`** folder.
* An entity framework **`EdmBuilder`** class will be generated in the **`Services`** folder.
* A **`Startup`** class will be generated in the **`Services`** folder.
 
 Having generated the code, your next step is to add the source files into the corresponfing Visual Studio projects.

 Having added the files to the projects, you should be able to build the solution by typing **`Ctrl + Shift + B`**.

 Check the output window, you should see something like this:

 ```
 ------ Build started: Project: Services.Models, Configuration: Debug Any CPU ------
------ Build started: Project: Repository, Configuration: Debug Any CPU ------
------ Build started: Project: Services.Controllers, Configuration: Debug Any CPU ------
------ Build started: Project: Services.Isolated, Configuration: Debug Any CPU ------
------ Build started: Project: Services, Configuration: Debug Any CPU ------
------ Build started: Project: Services.Host, Configuration: Debug Any CPU ------
========== Build: 6 succeeded, 0 failed, 0 skipped ==========

 ```

 If the build succeeds, try to run the project:

 * Right-click on the **`Services.Host`** project and select **`Set as StartUp Project`**
 * Press **`F5`** to run the self hosting program.

You should see a console window open, and the application should start up like this:

```
Hosting environment: Development
Content root path: D:\fred\Services.Host\bin\Debug\netcoreapp2.1\wwwroot
Now listening on: http://localhost:8085
Now listening on: https://localhost:8086
Application started. Press Ctrl+C to shut down.
```

To verify that the service is operating, open a web browser and navigate to the following URL:

https://localhost:8086/odata

You should see an OData listing of the entities that you have exposed, for example if you exposed three structured named CUSTOMERS ITEMS and VENDORS, you should see output like this:

```
// 20181019164736
// https://localhost:8086/odata

{
  "@odata.context": "https://localhost:8086/odata/$metadata",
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
      "name": "Vendors",
      "kind": "EntitySet",
      "url": "Vendors"
    }
  ]
}
```

Thst's pretty much all you can do with your web service at this point, because we havent yet exposed any actual endpoints yet; all we have done so far is to setup a basic operating environment.

---

Continue with [Read Only Data Endpoints](Read-Only-Data-Endpoints).

---