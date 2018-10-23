![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Result-Set-Counts) | [Next Topic>](OData-Query-Support)

# Individual Property Endpoints

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

## Adding Individual Property Endpoints

[Back to top](#devpartner-2018-workshop)

In addition to returning entire entities, a customer for example, OData services have the ability to return individual properties of an entity. For example a client could request only the Name of a customer, or only the price of an inventory item.

These properties allow client developers to be really specific about exactly what data they need at any point in time, and these endpoints are very efficient and fast because they return such a small amount of targeted data.

An example of the data returned by one of these endpoints might look like this:

        {
            "@odata.context": "https://localhost:8086/odata/$metadata#Customers(8)/Name",
            "value": "Broadway Nursery"
        }

As you can see, the data returned is fairly minimal. But there is another option that is even more efficient in terms of the size of the data returned. By appending “/$value” to the URL it is possible to request that only the raw value of the data is returned, like this:

        Broadway Nursery

The Harmony Core CodeGen templates include an option to generate these individual property endpoints, and that’s what we are going to do now:

110.	Edit `regen.bat`, locate and un-comment the `ENABLE_PROPERTY_ENDPOINTS` option then type `Ctrl + S` to save changes.

111.	From the Visual Studio menu select `Tools > Generate Code`.

Again, no new files were generated, but additional content has been added to several files:

* A large number of new endpoint methods were added to all controllers.
* Additional endpoints were documented in the swagger file.
* Additional tests were added to the postman file.

Let’s build and test the new features:

112.	Type `Ctrl + Shift + B` to build the solution and check the `Output` window and verify that the build was successful.

113.	Press `F5` to start the hosting application.

114.	Use the API documentation or Postman to explore the new individual property endpoints.

115.	Close the self-host program.

---

[<Previous Topic](Result-Set-Counts) | [Next Topic>](OData-Query-Support)

---