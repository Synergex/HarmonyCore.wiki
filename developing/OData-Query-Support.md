![Harmony Core Logo](images/logo.png)

[<Previous Topic](Individual-Property-Endpoints) | [Next Topic>](Expanding-Relations)

# OData Query Support

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

One of the most powerful features of OData services is the ability for consumers to supply query expressions in the URL and for the OData, and in the case of Harmony Core the underlying Entity Framework provider, to respond to and leverage those queries when accessing the underlying data.

OData queries allow the consumers of the REST API to:

* Use `$select` to specify which properties of entities are to be returned.
* Use `$filter` to build logical expressions to restrict the entities to be returned.
* Use `$orderby` to specify ordering criteria for collections of entities.
* Use `$top` to constran the number of entities returned.
* Use `$skip` (in conjunction with `$top`) to access data `pages` with a size of their choosing.

By using one or more of these capabilities it is possible for client applications to focus in on exactly the data that they need, and obtain that data with optimal performance, and without the developer of a service having to anticipate the needs of the consumers of the REST API.

Without the capabilities of OData queries a large-scale REST API might need to define hundreds of endpoints, each of which satisfies a specific use case. With OData queries, API's typically expose significantly less endpoints, and are therefor easier and faster to build and maintain, and as a result are less prone to errors.

In the Harmony Core environment each of the query features mentioned above can be individually enabled as needed. This is achieved by editing the code generation batch file (`regen.bat`) and removing the comment from a number of options:

```
    ENABLE_SELECT
    ENABLE_FILTER
    ENABLE_ORDERBY
    ENABLE_TOP
    ENABLE_SKIP
```

Having enabled the options that you requirs, save the changes to the batch file and execute it to regenerate your code.

The OData query options doen't cause any additional files to be generated, but cause additional content to be generated into various files, specifically:

* Additiona OData configuration options were specified in the code of the Startup class.
* Additional capabilities are documented in the [swagger file](Api-Documentation), if enabled.

If you build the new code and then run the self host program, you should be able to test the OData query capabilities with most of your current endpoints.

---

[<Previous Topic](Individual-Property-Endpoints) | [Next Topic>](Expanding-Relations)

---