![Harmony Core Logo](images/logo.png)

# Alternate Key Endpoints

In addition to generating OData endpoints that allow entities to be accessed by their primary key, usually resulting in a single entity being returned, it is also possible to generate endpoints that access data based on any alternate keys that may be defined for each entity type.

Some of these endpoints may result in a single entity being returned; for example you might access a customer entity via a key associated with their main office telephone number. Yet other endpoints may result in multiple entities being returned; for example, a key allowing you to access all customers in a particular city or state.

## Enabling Alternate Key Endpoints

To enable the generation of these additional endpoints, edit `regen.bat` then locate and remove the `rem` comment from the `ENABLE_ALTERNATE_KEYS` option, like this:

```
set ENABLE_ALTERNATE_KEYS=-define ENABLE_ALTERNATE_KEYS
```

## Generating the Code

Make sure you save changes to the batch file, then execute it to regenerate your code.

## What Changed

No additional files will be generated as a result of  this change; the option enables additional areas of code in the template files being used, in turn generating additional code into several source files:

* A new get method (endpoints) will be added in the controller classes, one for each alternate key.
* If API documentation is being generated (either manually via [API Documentation](Api-Documentation) or automatically via [API Versioning](Api-Versioning) then the new alternate key endpoints will appear in the documentaiton.
* If [Postman Tests](Postman-Tests) are being generated (more on this later) then additional test operations will be generated into the Postman file. Note that these new tests will not be automatically imported into Postman, you will need to re-import the file in Postman. 

Here is an example of an alternate key endpoint method:

```
        {ODataRoute("(State={aState})")}
        {Produces("application/json")}
        {ProducesResponseType(^typeof(ODataValue<IEnumerable<Customer>>),StatusCodes.Status200OK)}
        {ProducesResponseType(StatusCodes.Status404NotFound)}
        {EnableQuery(MaxExpansionDepth=4)}
        ;;; <summary>
        ;;; Get customers by alternate key key State.
        ;;; </summary>
        ;;; <param name="aState">State</param>
        ;;; <returns>Returns an IActionResult indicating the status of the operation and containing any data that was returned.</returns>
        public method GetCustomersByState, @IActionResult
            {FromODataUri}
            required in aState, String
        proc
            data result = _DbContext.Customers.AsNoTracking().FindAlternate("State",aState)
            if (result == ^null)
                mreturn NotFound()
            mreturn Ok(result)
        endmethod
```

Bear in mind that the `Produces` and `ProducesResponseType` attributes are associated with the use of [API Versioning](Api-Versioning), so if that option is not in use then you won;t see those attributes in the code.

## Testing the New Functionality

Build the new code and then run the self-hosting program, you should be able to interact with the additional endpoints. The new functionality comes in the form of additional GET methods in controllers, so you can test the functionality in several ways:

1. By typing URLs into a web browser.
2. By using the "Try it Out" functionality in your API Documentation (if in use).
3. By using Postman, with or without the generated Postman tests. 

For example, if you are working with the Harmony Coree sample repository and data, you these are some of the additional operations that should now be available:

* https://localhost:8086/odata/v1/customers(State='WA')
  * Get all customers in the state of Washington.

* https://localhost:8086/odata/v1/items(FlowerColor='white')
  * Get all items with white flowers.

* https://localhost:8086/odata/v1/vendors(PaymentTermsCode='30')
  * Get all vendors with a payment terms code of '30'.

***
> Next topic: [Individual Property Endpoints](Individual-Property-Endpoints)
***