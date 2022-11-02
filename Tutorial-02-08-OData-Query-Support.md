![Harmony Core Logo](images/logo.png)

# OData Query Support

One of the most powerful features of OData services is the ability for consumers to supply query expressions in the URL, and for the OData (and in the case of Harmony Core, the underlying Entity Framework provider) to respond to and leverage those queries when accessing the underlying data.

[![VIDEO: Creating a Basic Solution](https://img.youtube.com/vi/LGz9AeSiZkM/0.jpg)](https://youtu.be/LGz9AeSiZkM)

OData queries allow the consumers of a REST API to do the following:

* Use `$select` to specify which properties of entities are to be returned.
* Use `$filter` to build logical expressions to restrict the entities to be returned.
* Use `$orderby` to specify ordering criteria for collections of entities.
* Use `$top` to constrain the number of entities returned.
* Use `$skip` (in conjunction with `$top`) to access data `pages` with a size of their choosing.

By using one or more of these capabilities, it is possible for client applications to focus in on exactly the data that they need and obtain that data with optimal performance and without the developer of a service having to anticipate the needs of the consumers of the REST API.

Without the capabilities of OData queries, a large-scale REST API might need hundreds of endpoints, with each endpoint designed for a specific use case. With OData queries, APIs typically expose significantly fewer endpoints and are therefore easier and faster to build and maintain and less prone to errors.

## Enabling OData Query Support

In the Harmony Core environment, each of the query features mentioned above can be individually enabled as necessary. This is done by editing the `regen.bat` file and removing the `rem` comment from one or more options.

1. Edit regen.bat and remove the rem comments from the beginning of the following lines:

   ```
   set ENABLE_SELECT=-define ENABLE_SELECT
   set ENABLE_FILTER=-define ENABLE_FILTER
   set ENABLE_ORDERBY=-define ENABLE_ORDERBY
   set ENABLE_TOP=-define ENABLE_TOP
   set ENABLE_SKIP=-define ENABLE_SKIP
   ```

## Generating the Code

2. Save your changes to `regen.bat`.

3. If you don't already have a command prompt open in the solution folder, use the `Tools > Command Prompt (x64)` menu option to open a Windows command prompt, and then type the following command:

   ```
   cd ..
   ```

4. Type the following command to regenerate your code:

   ```
   regen
   ```

5. As the batch file executes, you will see various messages confirming which source files are being generated. Look for the word `DONE` to indicate that all code generation tasks completed successfully.

## What Changed

The OData query options do not cause any additional files to be generated, but they do cause additional content to be generated into various files:

* Additional OData configuration options are specified in the code of the Startup class.
* Additional OData query capabilities are now enabled and active in the [API documentation](Tutorial-02-06-API-Documentation).

## Building the Code

6. Select `Build > Rebuild Solution` from the Visual Studio menu.

7. Check the `Output` window, you should see something like this:

   ```
   1>------ Rebuild All started: Project: Repository, Configuration: Debug Any CPU ------
   2>------ Rebuild All started: Project: Services.Models, Configuration: Debug Any CPU ------
   3>------ Rebuild All started: Project: Services.Controllers, Configuration: Debug Any CPU ------
   4>------ Rebuild All started: Project: Services.Isolated, Configuration: Debug Any CPU ------
   5>------ Rebuild All started: Project: Services, Configuration: Debug Any CPU ------
   6>------ Rebuild All started: Project: Services.Host, Configuration: Debug Any CPU ------
   ========== Rebuild All: 6 succeeded, 0 failed, 0 skipped ==========
   ```

## Testing the Changes

8. In Visual Studio, press F5 (start debugging) to start the self-hosting application.

9. Try using `$select` with any GET query, and try using `$filter`, `$orderby`, `$top` and `$skip` with any endpoint that returns multiple entities. For example, if you are using the Harmony Core sample data and have the `ENABLE_GET_ALL` option enabled, you should be able to use the following URLs:

* Get the customer number and name for customer 1
  * https://localhost:8086/odata/v1/Customers(CustomerNumber=1)?$select=CustomerNumber,Name

* Get all customers in the state of Washington
  * https://localhost:8086/odata/v1/Customers?%24filter=State+eq+%27WA%27

* Get all customers ordered by highest credit limit
  * https://localhost:8086/odata/v1/Customers?$orderby=CreditLimit+desc

* Get the first two customers
  * https://localhost:8086/odata/v1/Customers?$top=2

* Get all customers except the first two
  * https://localhost:8086/odata/v1/customers?$skip=2

## Stop the Service

10. When you are done with your testing, stop the self-hosting application.

***
> Next topic: [Alternate Key Endpoints](Tutorial-02-09-Alternate-Key-Endpoints)
***