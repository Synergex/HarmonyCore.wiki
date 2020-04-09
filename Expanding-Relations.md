![Harmony Core Logo](images/logo.png)

# Expanding Relations

An extremely powerful feature of OData services, if your repository metadata supports it by including information about relations between structures, is the ability to expose and follow relations between entities when querying.

For example, in the Harmony Core sample repository and data, we have customer data. Each customer may have associated orders, and each order has one or more order line items. Each of those line items refers to an inventory item, and each inventory item is sourced from a specific vendor.

If enabled, OData services allow you to traverse these relationships when constructing queries, the result being the return of hierarchical information from multiple tables.

## Navigation Properties





## Enabling Relation Expansion

To enable the ability to traverse data relationships, edit regen.bat then locate and remove the rem comment from the `ENABLE_RELATIONS` option, like this:

```
set ENABLE_RELATIONS=-define ENABLE_RELATIONS
```

## Generating the Code

Having enabled the options that you require, save the changes to the batch file and execute it to regenerate your code.

## What Changed

Enabling this option does not cause any additional source files to be generated. Rather is causes additional code to be generated into several existing source files, as follows:

* Additional `navigation properties` are added to data model classes to represent relationships to other classes (structures). Some of these properties are defined as collections of entities (representing one-to-many relationships) while others are defined as individual entities (representing one-to-one relationships).

* Additional code is added to the data model metadata classes to declare the presence of the new navigation properties, and to initialize them when new data objects are created.

* A new OData option (builder.Expand()) is added to the OData configuration code in the Startup class.

* If API documentation is being produced then an additional parameter option (support for $expand) is added to the documentation for various operations.

## Testing the New Functionality

Rebuild the solution and start the self-hosting application.

If you are working with the Harmony Coree sample repository and data, these are some of the additional operations that should now be available:

* https://localhost:8086/odata/v1/customers(1)?$expand=REL_Orders
  * Get customer 1 along with all of their orders.

* https://localhost:8086/odata/v1/customers(1)?$expand=REL_Orders($expand=REL_OrderItems)
  * Get customer 1 along with all of their orders, and all items for each order.

***
> Next topic: [Postman Tests](Postman-Tests)
***