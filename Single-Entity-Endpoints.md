![Harmony Core Logo](images/logo.png)

# Single Entity Endpoints

Single entity endpoints allow you to a single instance of an entity at a time, via its primary key. For example, "one customer", "one order", etc.

Here is an example of a single entity endpoint URL:

```
  https://api.acme.com/odata/v1/Customers(253934)
```

## Enabling the Feature

To generate endpoints that expose a single instance of each entity via the entities primary key you must enable the `ENABLE_GET_ONE` option in the regen batch file. This is done by removing the rem comment from the beginning of the line, like this:

```
    ENABLE_GET_ONE=-define ENABLE_GET_ONE
```

When the code is generated this option causes an additional GET method to be generated in each controller class. Here is an example of such a GET method:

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
