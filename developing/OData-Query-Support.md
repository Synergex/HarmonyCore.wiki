![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Individual-Property-Endpoints) | [Next Topic>](Expanding-Relations)

# OData Query Support

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

## Adding Query Support

[Back to top](#devpartner-2018-workshop)

One of the most powerful features of OData services is the ability to:

* Specify selection criteria to define a subset of properties to be returned, via $select.
* Specify expressions to restrict the entities that are returned in a collection, via $filter.
* Specify ordering criteria for collections, via $orderby.
* Restrict the number of entities that are returned in a collection, via $top.
* Specify that a certain number of entities should be ignored before starting to return a collection, via $skip.

By using one or more of these capabilities it is possible for client applications to really focus in on exactly what data they need, and without the developer of a service to anticipate the needs of client applications and having to provide a myriad of alternate endpoints and 

Again these are all individual features that can be enabled if required, and that’s what we’re going to do now:

116.	Edit `regen.bat` and locate and un-comment the following options:

    ENABLE_SELECT
    ENABLE_FILTER
    ENABLE_ORDERBY
    ENABLE_TOP
    ENABLE_SKIP

117.	Type `Ctrl + S` to save changes.
118.	From the Visual Studio menu select `Tools > Generate`.

No new files were generated, this is what changed:

* Some new OData configuration options were added in the Startup code.
* Additional capabilities were declared in the swagger file.

119.	Type `Ctrl + Shift + B` to build the solution then check the `Output` window and verify that the build was successful.

120.	Press `F5` to start the hosting application.

121.	Use a browser, the API documentation or Postman to explore the new query parameter options. Try these operations:

        a. [All customers, customer number and name only.](https://localhost:8086/odata/Customers?$select=CustomerNumber,Name)

        b. [Customers in Washington state.](https://localhost:8086/odata/Customers$filter=State%20eq%20%27WA%27)

        c.  [Customer credit limits, highest to lowest](https://localhost/odata/Customers?$select=CustomerNumber,Name,CreditLimit&$filter=CreditLimit%20gt%207000&$orderby=CreditLimit%20desc)

        d.  [Three most expensive items](https://localhost/odata/Items?$orderby=UnitPrice%20desc&$top=3&$select=ItemNumber,CommonName,UnitPrice)

        e.  [Next three most expensive items](https://localhost/odata/Items?$orderby=UnitPrice%20desc&$top=3&$skip=3&$select=ItemNumber,CommonName,UnitPrice)

122.	Close the self-host program.

---

[<Previous Topic](Individual-Property-Endpoints) | [Next Topic>](Expanding-Relations)

---