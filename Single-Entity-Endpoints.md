![Harmony Core Logo](images/logo.png)

# Single Entity Endpoints

Single entity endpoints allow you to a single instance of an entity at a time, via its primary key. For example, "one customer", "one order", etc.

An example of a single entity endpoint is:

```
  https://api.acme.com/odata/v1/Customers(253934)
```

## Enabling the Feature

To create an endpoint that exposes a single instances of each entity by primary key you must activate the `ENABLE_GET_ONE` option in the regen.bat batch file by removing the rem comment from the beginning of the line, like this:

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

Ensure that you have saved the changes to the regen.bat batch file, then re-execute the file to generate the additional code that results from the change that you made.

## Examine a Controller Class

Look within your `Services.Controllers` project and select and open one of the controller classes that you have re-generated. Each controller should now have an additional method (or endpoint), a "get" method that accepts primary key data and returns a single entity.

Here is an example of such an endpoint method:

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
