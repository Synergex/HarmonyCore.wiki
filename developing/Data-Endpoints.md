![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Basic-Environment) | [Next Topic>](Self-Hosting)

# Read Only Data Endpoints

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

Most developers get started with building their REST API by exposing data-centric endpoints that consumers can use to query for information.

Two endpoints are typically used to expose basic information for each data entity.

* An endpoint that exposes all instances of the entity. These endpoints are generally used by consumers to execute OData queries.

* An endpoint that exposes a specific instance of the entity, by primary key.

This document will demonstrate how to expose these two endpoints for each of your exposed entities.

## Exposing an "All Entities" Endpoint

To create an endpoint that exposes all instances of each entity you must activate the **`ENABLE_GET_ALL`** option in the regen.bat batch file by removing the rem comment from the beginning of the line, like this:

```
    ENABLE_GET_ALL=-define ENABLE_GET_ALL
```

Doing so will cause an additional method to be generated in each of your controller classes. For example:

```
    {ODataRoute("Customers")}
    {EnableQuery(MaxExpansionDepth=4)}
    ;;; <summary>
    ;;; Get all Customers
    ;;; </summary>
    ;;; <returns>Returns an IActionResult indicating the status of the operation and containing any data that was returned.</returns>
    public method GetCustomers, @IActionResult
    proc
        mreturn Ok(DBContext.Customers)
    endmethod
```

## Exposing a "Single Entity" Endpoint

To create an endpoint that exposes a single instances of each entity by primary key, you must activate the **`ENABLE_GET_ONE`** option in the regen.bat batch file by removing the rem comment from the beginning of the line, like this:

```
    ENABLE_GET_ONE=-define ENABLE_GET_ONE
```

Doing so will cause an additional method to be generated in each of your controller classes. For example:

```
    {ODataRoute("Customers({aCustomerNumber})")}
    {EnableQuery(MaxExpansionDepth=4)}
    ;;; <summary>
    ;;; Get a single Customer by primary key.
    ;;; </summary>
    ;;; <param name="aCustomerNumber">Customer number</param>
    ;;; <returns>Returns a SingleResult indicating the status of the operation and containing any data that was returned.</returns>
    public method GetCustomer, @SingleResult<Customer>
        {FromODataUri}
        required in aCustomerNumber, int
    proc
        mreturn new SingleResult<Customer>(DBContext.Customers.FindQuery<Customer>(aCustomerNumber))
    endmethod
```

## Generating the Code

Ensure that you have saved the changes to the regen.bat batch file, then re-execute the file to generate the additional code that results from the two options that were enabled.

## Examine a Controller Class

Look in your **`Services.Controllers`** project and select and open one of the controller classes that you have re-generated.

As mentioned earlier, each controller now has two additional methods (operations or endpoints) defined:

* A Get method that returns all entities in the collection (e.g. all customers).

* A Get method that accepts primary key data and returns a single entity (e.g. a single customer by primary key).

Notice how **`{ODataRoute}`** Attributes are used to declare the “route” (or URL path) that the operation is available at. For example the get all customers operation is available at the base address of the service, suffixed by /Customers.

Notice also how the **`{EnableQuery}`** attribute has been used to configure various behaviors and capabilities of the OData environment. You will learn more about OData queries later in this documentation.

## Build and Run the Project

Ensure that **`Services.Host`** is the StartUp Project, then press **`F5`** to build and run the program. You should see the service start like this:

```
Hosting environment: Development
Content root path: D:\fred\Services.Host\bin\Debug\netcoreapp2.1\wwwroot
Now listening on: http://localhost:8085
Now listening on: https://localhost:8086
Application started. Press Ctrl+C to shut down.
```

> TODO: BUT WE DON'T HAVE ANY DATA YET!!!!


---

[<Previous Topic](Basic-Environment) | [Next Topic>](Self-Hosting)

---