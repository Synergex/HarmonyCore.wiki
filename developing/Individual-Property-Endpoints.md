![Harmony Core Logo](images/logo.png)

[<Previous Topic](Result-Set-Counts) | [Next Topic>](OData-Query-Support)

# Individual Property Endpoints

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

In addition to returning entire entities, a customer entity for example, OData services can return individual properties of an entity. For example a consumer could request only the Name of a customer, or only the price of an inventory item.

In many cases, supporting this feature allows client developers to target exactly the data they need, and obtain that data with minimal overhead and optimal performance; the endpoints are very efficient and fast because they return such a small amount of data.

An example of the data returned by one of these endpoints looks like this:

```
    {
        "@odata.context": "https://localhost:8086/odata/$metadata#Customers(8)/Name",
        "value": "Broadway Nursery"
    }
```

As you can see, the data returned is fairly minimal. But there is another option that is even more efficient in terms of the size of the data returned. By appending “/$value” to the URL it is possible to request that only the raw value of the data is returned, like this:

```
    Broadway Nursery
```

In the Harmony Core environment this capability is enabled by editing the code generation batch file (`regen.bat`) and removing the comment from the `ENABLE_PROPERTY_ENDPOINTS` option.

Having done so, save the changes to the batch file and execute it to regenerate your code.

The `ENABLE_PROPERTY_ENDPOINTS` option doen't cause any additional files to be generated, but causes additional content to be generated into various files, specifically:

* Additional endpoint methods are added to controller classes.
* Additional endpoints are documented to the [swagger file](Api-Documentation), if enabled.
* Additional tests are added to the [postman file](Postman-Tests), if enabled.

This is an example of an individual property endpoint method:

```
    {ODataRoute("Customers({key})/Name")}
    ;;; <summary>
    ;;; Get the Name property of a single Customer, by primary key.
    ;;; </summary>
    ;;; <param name="key">Customer name</param>
    ;;; <returns>
    ;;; Returns a string containing the value of the requested property.
    ;;;</returns>
    public method GetName, @IActionResult
        {FromODataUri}
        required in key, int
    proc
        data result = DBContext.Customers.Find(key)
        if (result==^null)
            mreturn NotFound()
        mreturn OK(result.Name)
    endmethod
```

As you can see from the sample code, the entity framework provider (represented by DBContext) is used to obtain the full entity requested, but only the value of a single property (Name in this case) is returned to the consumer of the REST API.

If you build the new code and then run the self host program, you should be able to interact with the additional endpoints.

---

[<Previous Topic](Result-Set-Counts) | [Next Topic>](OData-Query-Support)

---