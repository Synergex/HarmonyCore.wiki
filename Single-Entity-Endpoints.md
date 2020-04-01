![Harmony Core Logo](images/logo.png)

# Single Entity Endpoints

Single entity endpoints allow you to a single instance of an entity at a time, via its primary key. For example, "one customer", "one order", etc. Here is an example of a single entity endpoint URL:

```
https://localhost:8086/odata/Customers(1)
```

## Enabling the Feature

To generate endpoints that expose a single entity, by primary key the `ENABLE_ODATA_ENVIRONMENT` and `ENABLE_GET_ONE` options must be enabled in the regen batch file:

```
set ENABLE_GET_ONE=-define ENABLE_GET_ONE
```

## Generating the Code

Make sure that you have saved your changes to the regen batch file, then use the `Tools > Command Prompt (x64)` menu option to open a Windows command prompt. In the command prompt, type the following commands:

```
cd ..
regen
```
As the regen batch file executes you will see various messages confirming which source files are being generated. Look for the word `DONE` to indicate that all code generation tasks completed successfully.

## What Changed

Enabling this option causes an additional GET method to be generated in each of your controller classes. Here is what the new method looks like in `Services.Controllers\CustomersConroller.dbl`.

```
{ODataRoute("(CustomerNumber={aCustomerNumber})")}
{Produces("application/json")}
{ProducesResponseType(^typeof(Customer),StatusCodes.Status200OK)}
{ProducesResponseType(StatusCodes.Status404NotFound)}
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
    mreturn new SingleResult<Customer>(_DbContext.Customers.AsNoTracking().FindQuery<Customer>(_DbContext, aCustomerNumber))
endmethod
```
The method accepts a single parameter, a customer ID in this case, and returns the customer entity (record) that matches that ID. You will find similar code in all of your other controllers.

## Testing the Feature

In Visual Studio, press `F5` (start debugging) to start the self-hosting application. Once again you should see the console window appear, with the messages confirming that your service is running.

Open your web browser and navigate to the single customer endpoint, specifying the value for the primary key of an exising customer record:

* https://localhost:8086/odata/Customers(7)

You should see a JSON response that includes the full record for the specified customer. You should also be able to do the same with the "single entity" endpoints for the other four entity types:

* https://localhost:8086/odata/Items(17)
* https://localhost:8086/odata/Orders(143)
* https://localhost:8086/odata/OrderItems(143,1)
* https://localhost:8086/odata/Vendors(40)

When you are done with your testing, stop the self-hosting application.

***
If you are working on the **Creating a Basic Solution** tutorial, continue with [Api Documentation](Api-Documentation)
***