![Harmony Core Logo](images/logo.png)

# Alternate Key Endpoints

In addition to generating OData endpoints that allow entities to be accessed by their primary key, usually resulting in a single entity being returned, it is also possible to generate endpoints that access data based on any alternate keys that may be defined for each entity type.

Some of these endpoints may result in a single entity being returned; for example you might access a customer entity via a key associated with their main office telephone number. Yet other endpoints may result in multiple entities being returned; for example, a key allowing you to access all customers in a particular city or state.

## Enabling Alternate Key Endpoints

To enable the generation of these additional endpoints, edit `regen.bat` then locate and remove the `rem` comment from the `ENABLE_ALTERNATE_KEYS` option, like this:

```

```

## Generating the Code

Make sure you save changes to the file, then execute the batch file to regenerate your code.

No additional files will be generated as a result of  this change; the option enables additional areas of code in the template files being used, in turn generating additional code into several source files:

* New endpoint methods were added to controller classes.
* The alternate key endpoints are added additional API documentation is added to the [swagger file](Api-Documentation), if enabled.
* Additional tests are added to the [postman export file](Postman-Tests), if enabled.

Here is an example of an alternate key endpoint method:

```
    {ODataRoute("Customers(State={aState})")}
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
        data result = DBContext.Customers.FindAlternate("State",aState)
        if (result == ^null)
            mreturn NotFound()
        mreturn Ok(result)
    endmethod
```

If you build the new code and then run the self host program, you should be able to interact with the additional endpoints.

***
> Next topic: [Individual Property Endpoints](Individual-Property-Endpoints)
***