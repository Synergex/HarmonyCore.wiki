![Harmony Core Logo](images/logo.png)

# Single Entity Endpoints

Single entity endpoints allow you to a single instance of an entity at a time, via its primary key. For example, "one customer", "one order", etc.

Here is an example of a single entity endpoint URL:

```
  https://api.acme.com/odata/v1/Customers(253934)
```

## Enabling the Feature

To generate endpoints that expose a single entity, by primary key, you must enable the `ENABLE_ODATA_ENVIRONMENT` and `ENABLE_GET_ONE` options in the regen batch file by removing the `rem` comments from the beginning of the lines, like this:

```
  set ENABLE_ODATA_ENVIRONMENT=YES
  set ENABLE_GET_ONE=-define ENABLE_GET_ONE
```

Enabling this option causes an additional GET method to be generated in each of your controller classes. Here is an example method that returns a single customer:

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

***
If you are working on the **Creating a Basic Solution** tutorial, continue with [Api Documentation](Api-Documentation)
***