![Harmony Core Logo](images/logo.png)

# OData Query Support

One of the most powerful features of OData services is the ability for consumers to supply query expressions in the URL and for the OData, and in the case of Harmony Core the underlying Entity Framework provider, to respond to and leverage those queries when accessing the underlying data.

OData queries allow the consumers of the REST API to:

* Use `$select` to specify which properties of entities are to be returned.
* Use `$filter` to build logical expressions to restrict the entities to be returned.
* Use `$orderby` to specify ordering criteria for collections of entities.
* Use `$top` to constran the number of entities returned.
* Use `$skip` (in conjunction with `$top`) to access data `pages` with a size of their choosing.

By using one or more of these capabilities it is possible for client applications to focus in on exactly the data that they need, and obtain that data with optimal performance, and without the developer of a service having to anticipate the needs of the consumers of the REST API.

Without the capabilities of OData queries a large-scale REST API might need to define hundreds of endpoints, each of which satisfies a specific use case. With OData queries, API's typically expose significantly less endpoints, and are therefor easier and faster to build and maintain, and as a result are less prone to errors.

## Enabling OData Query Support

In the Harmony Core environment, each of the query features mentioned above can be individually enabled as needed. This is achieved by editing the code generation batch file (`regen.bat`) and removing the `rem` comment from one or more of these options:

```
set ENABLE_SELECT=-define ENABLE_SELECT
set ENABLE_FILTER=-define ENABLE_FILTER
set ENABLE_ORDERBY=-define ENABLE_ORDERBY
set ENABLE_TOP=-define ENABLE_TOP
set ENABLE_SKIP=-define ENABLE_SKIP
```

## Generating the Code

Having enabled the options that you require, save the changes to the batch file and execute it to regenerate your code.

## What Changed

The OData query options do not cause any additional files to be generated, but cause additional content to be generated into various files, specifically:

* Additional OData configuration options were specified in the code of the Startup class.
* If you are generating API Documentation, or have API Versioning enabled, then you will see the additional capabilities documented in the Swagger documentation.

## Testing the Changes

If you build the new code and then run the self-hosting application, you should be able to test the OData query capabilities with your current endpoints.

* Try using $select with any GET query.
* Try using $filter, $orderby, $top and $skip with endpoints that return multiple entities

For example, if you are using the Harmony Core sample data, and have the `ENABLE_GET_ALL` and `ENABLE_API_VERSIONING` options enabled, you should be able to use the following URLs:

* https://localhost:8086/odata/v1/customers(1)?$select=CustomerNumber,Name
  * Get the customer number and name for customer 1

* https://localhost:8086/odata/v1/customers?%24filter=State+eq+%27WA%27
  * Get all csutomers in the state of Washington

* https://localhost:8086/odata/v1/customers?$orderby=CreditLimit+desc
  * Get all customers ordered by highest credit limit

* https://localhost:8086/odata/v1/customers?$top=2
  * Get the first two customers

* https://localhost:8086/odata/v1/customers?$skip=2
  * Get all customers except the first two

***
> Next topic: [Alternate Key Endpoints](Alternate-Key-Endpoints)
***