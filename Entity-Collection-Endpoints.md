![Harmony Core Logo](images/logo.png)

# Entity Collection Endpoints

Entity collection endpoints allow you to expose collections of all entities, for example "all customers", "all orders", etc. Here is an example of an entity collection endpoint URL:

```
  https://api.acme.com/odata/v1/Customers
```

Your first reaction might be "why would I want to do that, I don't have a use case for exposing everything at once".  But remember, you're building an OData service, and with OData, the developers writing applications to interact with your service will use OData query URLs to specify the data that they need. So exposing collections of all entities is completely normal. In fact, it is the most common thing that OData services do.

## Enabling the Feature

To generate endpoints that expose a collection of all entities you must enable the `ENABLE_ODATA_ENVIRONMENT` and `ENABLE_GET_ALL` options in the regen batch file by removing the `rem` comments from the beginning of the lines, like this:

```
  set ENABLE_ODATA_ENVIRONMENT=YES
  set ENABLE_GET_ALL=-define ENABLE_GET_ALL
```

Enabling this option causes an additional GET method to be generated in each of your controller classes. Here is an example method that returns all customers:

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

## Generating the Code

## Testing the Feature

***
If you are working on the **Creating a Basic Solution** tutorial, continue with [Single Entity Endpoints](Single-Entity-Endpoints)
***
