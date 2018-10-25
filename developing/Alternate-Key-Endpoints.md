![Harmony Core Logo](images/logo.png)

[<Previous Topic](Postman-Tests) | [Next Topic>](Result-Set-Counts)

# Alternate Key Endpoints

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

In addition to generating OData endpoints that are driven off the primary key of each entity being exposed, it is also possible to generate endpoints that inherently filter the data based on the values associated with the entities alternate keys. For example a customer entity might have an alternate key that allows customer data to be accessed by the state the customer is located in, and Harmony Core can leverage those alternate keys by exposing endpoints that allows the data to be accessed that way. If it made sense for the original application to be able to access the date that way, then it likely makes sense for a web API to offer endpoints to accessed the data the same way.

The generation of additional endpoints to expose data via alternate keys is enabled via an option in the code generation batch file (`regen.bat`). The name of the option is `ENABLE_ALTERNATE_KEYS`. 

To enable the generation of these additional endpoints, edit `regen.bat` then locate and un-comment the `ENABLE_ALTERNATE_KEYS` option. Make sure you save changes to the file, then execute the batch file to regenerate your code.

No additional files will be generated as a result of  this change; the option enables additional areas of code in the template files being used, in turn generating additional code into several source files:

* New endpoint methods were added to controller classes.
* The additional API documentation is added to the [swagger file](Api-Documentation), if enabled.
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

---

[<Previous Topic](Postman-Tests) | [Next Topic>](Result-Set-Counts)

---