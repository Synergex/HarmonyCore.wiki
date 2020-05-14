![Harmony Core Logo](images/logo.png)

# Entity Collection Endpoints

Entity collection endpoints allow you to expose collections of all entities, for example, "all customers", "all orders", etc.

Here is an example of an entity collection endpoint URL:

```
https://localhost:8086/odata/v1/Customers
```

Your first reaction might be "why would I want to do that, I don't have a use case for exposing everything at once".  But remember, you're building an OData service, and with OData, the developers writing applications to interact with your service will use OData query URLs to specify the data that they need. So exposing collections of all entities is completely normal. In fact, it is the most common thing that OData services do.

## Enabling the Feature

To generate endpoints that expose a collection of all entities you must enable the `ENABLE_GET_ALL` option:

1. Edit regen.bat and remove the `rem` comment from the beginning of the line, like this:

   ```
   set ENABLE_GET_ALL=-define ENABLE_GET_ALL
   ```

## Generating the Code

2. Save your changes to regen.bat.

3. If you don't already have a command prompt open in the solution folder, use the Tools > Command Prompt (x64) menu option to open a Windows command prompt, and type the following command:

   ```
   cd ..
   ```

4. Type the following command to regenerate your code:

   ```
   regen
   ```

As the batch file executes you will see various messages confirming which source files are being generated. Look for the word DONE to indicate that all code generation tasks completed successfully.

## What Changed

Enabling this feature causes an additional GET method to be generated in each of your controller classes. Here is what the new method looks like in `Services.Controllers\CustomersConroller.dbl`.

5. In Solution Explorer, double click on `Services.Controllers\CustomersConroller.dbl` to edit the file.

If you examine the class declaration you will notice the class is decorated with two attributes like this:

```
{ApiVersion("1")}
{ODataRoutePrefix("Customers")}
;;; <summary>
;;; OData controller for Customers
;;; </summary>
public partial class CustomersController extends ODataController
```

The `ApiVersion` attribute determines that the current version of the API is 1, which will be represented as `v1` in the service base address URL.

The `ODataRoute` attribute determines that the URL to access operations exposed by the controller will be the base address of the service plus the path specified in the ODataRoute attribute for the controller class:

```
https://localhost:8086/odata/v1/Customers
```

If you scroll down a little you will see that several class variables are defined, followed by a constructor method that accepts instances of various objects and saves references to them in these class variables. Like this:

```
;;Services provided via dependency injection
private _DbContext, @Services.Models.DBContext
private _ServiceProvider, @IServiceProvider
private _AppSettings, @IOptions<AppSettings>

;;; <summary>
;;; Constructs a new instance of CustomersController
;;; </summary>
;;; <param name="aDbContext">Database context instance (DI)</param>
;;; <param name="aServiceProvider">Service provider instance (DI)</param>
;;; <param name="aAppSettings">Application settings</param>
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

This code is not new, it was present prior to enabling the entity collection endpoints, but it is useful to have an overall understanding of what all of the code is doing.

What you are seeing here in this constructor method is the dependency injection pattern. The services startup code registers several useful services and makes them available throughout the environment via dependency injection. Classes in the web service can receive instances of those services, as needed, by declaring specifically typed parameters on their constructor methods.

In this case the constructor method doesn't need to use these services directly, so it saves away references to the service objects in local class variables so that they will be accessible to other code in the class that may need to use them later.

Immediately below the constructor method you will find the `GetCustomers` endpoint method that you just caused to be added. It looks like this:

```
{ODataRoute}
{Produces("application/json")}
{ProducesResponseType(^typeof(ODataValue<IEnumerable<Customer>>),StatusCodes.Status200OK)}
{EnableQuery(MaxExpansionDepth=4)}
;;; <summary>
;;; Get all Customers
;;; </summary>
;;; <returns>Returns an IActionResult indicating the status of the operation and containing any data that was returned. 
/returns>
public method GetCustomers, @IActionResult
proc
    mreturn Ok(DBContext.Customers)
endmethod
```

Notice that once again an `{ODataRoute}` attribute decorates the method, but on this occasion does not specify any additional route information. This means that the `GetCustomers` method is available via HTTP GET (because the name of the method starts with the word get) at the base address of the controller:

```
https://localhost:8086/odata/v1/Customers
```

The method accepts no parameters and returns a collection of all customers. You will find similar code in all of your other controllers.

## Building the Code

6. Select `Build > Rebuild Solution` from the Visual Studio menu.

7. Check the Output window, you should see something like this:

   ```
   1>------ Rebuild All started: Project: Repository, Configuration: Debug Any CPU ------
   2>------ Rebuild All started: Project: Services.Models, Configuration: Debug Any CPU ------
   3>------ Rebuild All started: Project: Services.Controllers, Configuration: Debug Any CPU ------
   4>------ Rebuild All started: Project: Services.Isolated, Configuration: Debug Any CPU ------
   5>------ Rebuild All started: Project: Services, Configuration: Debug Any CPU ------
   6>------ Rebuild All started: Project: Services.Host, Configuration: Debug Any CPU ------
   ========== Rebuild All: 6 succeeded, 0 failed, 0 skipped ==========
   ```

## Testing the Feature

8. In Visual Studio, press `F5` (start debugging) to start the self-hosting application.

Once again you should see the console window appear, with the messages confirming that your service is running.

9. Go to the "all customers" endpoint:
   * https://localhost:8086/odata/v1/Customers

You should see a JSON response that includes the full record for all 38 customers in the sample customer data file. You should also be able to do the same with the "all entities" endpoints for the other four entity types:

10. You can also use the entity collection endpoints for all of the other entity types:

    * https://localhost:8086/odata/v1/Items
    * https://localhost:8086/odata/v1/Orders
    * https://localhost:8086/odata/v1/OrderItems
    * https://localhost:8086/odata/v1/Vendors

The data returned by the Orders and OrderItems endpoints is relatively large and might take a few seconds to render in your browser. REST assured (pun intended), the Harmony Core service returned the data very quickly, but it takes your web browser a few seconds to deal with all of that incoming data!

## Stop the Service

11. When you are done with your testing, stop the self-hosting application.

## Suppressing Entity Collection Endpoints

Enabling entity collection endpoints causes endpoints to be created for in all OData Controllers, for all of the repository structures that you are exposing. But it is possible that you may want to exclude the endpoint for certain structures. As documented in [structure specific endpoint control](Repository-Setup#structure-specific-endpoint-control) it is possible to disable the creation of these endpoints on a structure-by-structure basis.

To do so, add the following text into the Long Description field of the structures that you do not wish ho have entity collection endpoints:

```
NO_GET_ALL_ENDPOINT
```

After making this change, regenerate your code to remove any existing endpoints from affected controllers.

***
> Next topic: [API Documentation](Api-Documentation)
***
