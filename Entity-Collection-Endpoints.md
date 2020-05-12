![Harmony Core Logo](images/logo.png)

# Entity Collection Endpoints

Entity collection endpoints allow you to expose collections of all entities, for example, "all customers", "all orders", etc. Here is an example of an entity collection endpoint URL:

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

2. Saved your changes to regen.bat.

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

   ```
   {ODataRoute("Customers")}
   {Produces("application/json")}
   {ProducesResponseType(^typeof(ODataValue<IEnumerable<Customer>>),StatusCodes.Status200OK)}
   {EnableQuery(MaxExpansionDepth=4)}
   ;;; <summary>
   ;;; Get all Customers
   ;;; </summary>
   ;;; <returns>Returns an IActionResult indicating the status of the operation and containing any data that was returned. 
  </returns>
   public method GetCustomers, @IActionResult
   proc
       mreturn Ok(DBContext.Customers)
   endmethod
   ```

The method accepts no parameters and returns a collection of all customers. You will find similar code in all of your other controllers.

## Testing the Feature

5. In Visual Studio, press `F5` (start debugging) to start the self-hosting application.

Once again you should see the console window appear, with the messages confirming that your service is running.

6. Open your web browser and navigate to the "all customers" endpoint:

   ```
   https://localhost:8086/odata/v1/Customers
   ````

You should see a JSON response that includes the full record for all 38 customers in the sample customer data file. You should also be able to do the same with the "all entities" endpoints for the other four entity types:

* https://localhost:8086/odata/v1/Items
* https://localhost:8086/odata/v1/Orders
* https://localhost:8086/odata/v1/OrderItems
* https://localhost:8086/odata/v1/Vendors

The data returned by the Orders and OrderItems endpoints is relatively large and might take a few seconds to render in your browser. REST assured (pun intended), the Harmony Core service returned the data very quickly, but it takes your web browser a few seconds to deal with all of that incoming data!

7. When you are done with your testing, stop the self-hosting application.

***
> Next topic: [Single Entity Endpoints](Single-Entity-Endpoints)
***
